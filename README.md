# Taking a real-estate CRM from Laravel to Symfony without stopping the brokers

*Case study — Lev Starikov, backend engineer on the migration. OF.RU, 2022–2026.*

A broker's CRM is not a back office. It is the tool someone stares at for nine hours a day: leads arriving from three or four channels, client cards, listings, calls, follow-ups, deals. When it is slow, people stop using it and go back to spreadsheets — and the leads that were supposed to be captured are lost somewhere between the phone call and the first entry. That is the context this migration had to respect.

## The system

- A CRM for real-estate brokers: incoming leads from CIAN, Avito, the company website and phone calls; client and object cards; the deal pipeline; tasks and reminders.
- PHP backend. It started on Laravel and by the time I joined it was the operational core of the company, not a side project.
- One API for several clients: GraphQL and JSON:API for the web frontend and the mobile apps, plus a few internal services in Python and Go on the performance-critical paths.
- External integrations: CIAN, Avito, Yandex Maps, Central Bank of Russia rates, telephony and notification providers.
- Load: read-heavy, with sharp bursts right after listing imports and in the morning when brokers open their pipelines — the kind of traffic where a slow page is measured in lost calls, not in seconds.

## Why migrate at all

Laravel was the right choice when the product was smaller: conventions, fast CRUD, an ecosystem that solves the boring parts. Three things changed as the system grew.

**The domain outgrew the conventions.** Real estate has its own vocabulary — objects, listings, viewings, offers, commissions — and half of it ended up encoded in model names and service classes that only made sense to the people who wrote them.

**Team boundaries became invisible.** With several teams committing to one Laravel application, everything was one layer away from everything else. There was no cheap way to say "this module may not touch that one" — only code review and memory.

**The upgrade path got expensive.** Framework and dependency upgrades touched the whole application at once, so every upgrade competed with feature work.

Symfony was not a silver bullet. It was a bet that explicit configuration, a service container with real boundaries and a stricter framework would make the next five years cheaper than staying.

## How: strangler, not rewrite

The one option we ruled out immediately was a parallel rewrite with a big-bang switch. The brokers could not lose a day, and a two-year rewrite with no production feedback is how teams end up with two systems and no migration.

Instead:

- **Both frameworks in production at the same time.** Traffic was cut over route by route through nginx, with a feature flag per route and per user cohort. Old and new application shared one database.
- **API contracts frozen before the first line of Symfony code.** We captured real responses from the existing API and turned them into contract tests. The clients — web, mobile, partner integrations — were never supposed to notice which framework answered.
- **One owner for the schema.** Doctrine and Eloquent coexisted for a while, but migrations belonged to exactly one side at any moment. Mixed ownership of the schema is how you get two truths about a column.
- **Shared identity.** Sessions and authentication had to work across both applications, otherwise every cutover logged users out.
- **Queues with one semantic.** Background jobs existed in Laravel's queue; the new side used Symfony Messenger. During the transition both had to agree on retries, idempotency and dead-letter behaviour.
- **Observability before traffic.** The same request ID propagated through both applications, dashboards were split per application, and errors went to one place. Without that, "it got slower after the cutover" is unanswerable.

## What broke

The interesting part of any migration is the list of things nobody planned for. Five of them showed up in ours — and in every migration of this shape I have seen or read about:

1. **Serialization drift.** Laravel and Symfony did not agree on how to represent empty values: `null` versus an omitted key, empty object versus empty array. Mobile clients crashed on fields that simply disappeared. Fixed by explicit serialization contracts and contract tests per endpoint.
2. **Sessions.** Two session implementations, two cookie configurations, one confused user base. A cutover quietly logged out a cohort of brokers mid-shift.
3. **Dates and time zones.** The two stacks handled time zone conversion and date formatting differently at the edges, which surfaced as viewings and reminders shifted by hours for some users.
4. **Double side effects.** While both applications were live, both could react to the same domain event — duplicate SMS, duplicate tasks, duplicate notifications to clients. Fixed by making one side the single owner of each event and routing side effects through an outbox.
5. **N+1 queries in new clothing.** Doctrine's lazy loading hid the same class of problem Eloquent had, just in different places: listing pages that were fine in staging fell over under real broker traffic.

None of these were architecture problems. All of them were contract problems — between frameworks, between applications and clients, between a system and the people using it.

## Result

Every route that moved stayed behind a flag until its contract tests and its canary cohort were clean. The brokers' workflow, the data and the API stayed the same; only the engine under them changed — and the next framework upgrade started touching one application instead of everything at once.

## What I would do differently

- **Contract tests first, not second.** We wrote them early, but not early enough to be the thing that defined the migration order.
- **Measure per route, not per application.** "Symfony is slower" was almost always one endpoint with a bad query.
- **Do not start with the easy CRUD.** Migrating the simple modules first felt productive and taught us nothing about the parts that would actually hurt.

## Why this matters for deployment safety

The whole exercise is the same problem Proofline works on from the other side: a change should fail where it is cheap — in a contract test, in a canary cohort, in a shadow comparison — and not in front of the person whose day depends on it. Migrating a live system teaches you exactly where those cheap failure points have to be.

---

Lev Starikov — backend engineer, 12+ years in production PHP (Laravel, Symfony), Go and Python.
Yerevan (UTC+4) · [github.com/Leouix](https://github.com/Leouix) · proleadly.com
