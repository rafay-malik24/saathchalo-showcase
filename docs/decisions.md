# SaathChalo decisions

I keep architecture decision records (ADRs) in the private repository. Each one records a decision that would be expensive to reverse: the context, what I decided, and what follows from it. I don't rewrite an accepted record. A later record supersedes or amends it, and implementation notes are added as the code lands, which is why several of the summaries below cover both the original decision and how it was built.

These are my summaries of all 18 records, in my own words, with each record's status today.

| # | Decision | Status |
|---|---|---|
| [0001](#0001-record-architecture-decisions) | Record architecture decisions | Accepted |
| [0002](#0002-one-typescript-repository-for-the-api-and-the-app) | One TypeScript repository for the API and the app | Accepted, workspaces deferred |
| [0003](#0003-hono-on-cloudflare-workers) | Hono on Cloudflare Workers | Accepted, database choice superseded by 0014 |
| [0004](#0004-seat-counts-are-never-wrong) | Seat counts are never wrong | Accepted, mechanism changed by 0014 |
| [0005](#0005-sign-in-with-a-work-email-code-and-opaque-sessions) | Sign-in with a work-email code, opaque sessions | Accepted |
| [0006](#0006-recurring-commutes-and-standing-seats) | Recurring commutes and standing seats | Accepted |
| [0007](#0007-a-transactional-notification-outbox) | A transactional notification outbox | Accepted |
| [0008](#0008-one-expo-app-for-ios-android-and-web) | One Expo app for iOS, Android and web | Accepted |
| [0009](#0009-google-maps-curated-pickup-spots-and-an-adjustable-pin) | Google Maps, curated pickup spots and an adjustable pin | Accepted, amended |
| [0010](#0010-design-system-and-theme) | Design system and theme | Accepted, type amended by 0017 |
| [0011](#0011-widgets-live-activity-and-a-live-ride-notification) | Widgets, Live Activity and a live ride notification | Accepted |
| [0012](#0012-women-only-rides-and-contact-privacy) | Women-only rides and contact privacy | Accepted |
| [0013](#0013-security-baseline) | Security baseline | Accepted |
| [0014](#0014-cloudflare-d1-instead-of-postgres) | Cloudflare D1 instead of Postgres | Accepted |
| [0015](#0015-a-ledger-of-who-owes-whom-with-money-moving-outside-the-app) | A ledger of who owes whom, with money moving outside the app | Accepted |
| [0016](#0016-ride-day-chat-with-a-hand-off-to-whatsapp-or-a-call) | Ride-day chat with a hand-off to WhatsApp or a call | Accepted |
| [0017](#0017-english-urdu-and-roman-urdu-in-v1) | English, Urdu and Roman Urdu in v1 | Accepted |
| [0018](#0018-office-groups-and-route-groups) | Office groups and route groups | Accepted |

---

## 0001. Record architecture decisions

**Context.** I build SaathChalo on my own. Context gets lost between work sessions, and decisions made in conversation disappear.

**Decision.** Every decision that is expensive to reverse gets a short, numbered record in the repository, written from a shared template. Accepted records are not rewritten. A new record supersedes an old one, and implementation notes are appended when the work lands.

**Options considered.** The alternative was the status quo, where decisions live only in conversations and are lost.

**Why.** Anyone changing the code later, including me, can read why it looks the way it does first. A record takes minutes to write; skipping one can cost a rewrite.

**Consequences.** The records double as the project's design history. Several of them now carry dated implementation notes that explain how a decision was built and where it had to change.

## 0002. One TypeScript repository for the API and the app

**Context.** One developer maintains a backend, an iOS and Android app, and a web build. Types drift when an API and its clients live apart.

**Decision.** A single repository holds the API and the Expo app as separate apps, with TypeScript in strict mode everywhere. A shared contract package, generated from the API's OpenAPI document and imported by the app, is planned.

**Options considered.** Python for the backend was rejected: the client is React Native, so a second language would add nothing. npm workspaces were tried and deferred, because they hoisted the app's packages to the repository root and Expo's bundler then failed to resolve them.

**Why.** One language and one place to search for the whole product.

**Consequences.** Until the contract package exists, the two apps install separately and the app's API types are written by hand against the API's schemas. The API already serves its OpenAPI 3.1 document in development, ready to generate those types.

## 0003. Hono on Cloudflare Workers

Status: accepted. The database part (Postgres on Neon through Hyperdrive) is superseded by 0014.

**Context.** Hosting had to start near free, and I prefer Cloudflare. Two riders can try to take the last seat at the same moment, and the system must never over-book. Users are in Pakistan, so the nearest regions matter.

**Decision.**
- Hono as the HTTP framework. It runs on Workers as well as on Node.
- Drizzle ORM, for SQL-level control (constraints, partial unique indexes) with readable SQL migrations.
- Zod schemas that define validation, TypeScript types and the OpenAPI document in one place.
- Cron Triggers for scheduled jobs, with no public jobs endpoint.
- Originally, Postgres on Neon in Singapore, reached through Cloudflare Hyperdrive for connection pooling.

**Options considered.** Fastify was rejected because it needs Node APIs that Workers don't have. Cloudflare D1 was rejected at first because it has no interactive transactions and the seat guarantee in 0004 used row locks. A day later D1 won anyway (0014).

**Why.** Hono, Drizzle and Zod give a typed API on the Workers runtime with SQL I can read, and Cron Triggers keep scheduled work on the same platform.

**Consequences.** No Node-only libraries in request paths, so there is no Node mail library and no in-process cron. Email goes through an HTTP adapter (Resend today, with Cloudflare's own email sending as an alternative behind the same interface).

## 0004. Seat counts are never wrong

Status: accepted. The rules stand; the mechanism changed when the database moved to D1 (0014).

**Context.** "Seat truth" is the product's core promise: the number of seats left is never wrong. Riders and drivers act from flaky mobile connections, double-tap buttons and retry.

**Decision.**
- A seat is used when a booking is accepted, either by the driver or at once on an auto-accept ride.
- Every seat-changing operation checks that the ride is scheduled, in the future and has a free seat, and changes nothing otherwise.
- A check constraint keeps free seats between zero and the total, as the last line of defence.
- A partial unique index allows one active booking per rider and ride, so retries can't create duplicates.
- When a ride fills, the remaining pending requests are declined automatically and those riders are told.

On D1 this is built from conditional writes. A request is inserted, and an acceptance applied, only while the ride still has a free seat, decided inside the same statement. In the same batch the ride's free seats are recomputed as its total minus its accepted bookings, and the leftover requests on a full ride are declined.

**Options considered.** The original design took row locks in a fixed order (commute, then ride, then booking) inside a transaction. D1 has neither row locks nor interactive transactions, so that became single-statement guards grouped in one batch. For the count, I chose recomputing over decrementing, because repeating or racing a recomputation can't drift.

**Why.** The guarantee holds even if the application code has a bug: an over-booking would violate the check constraint and fail the whole batch.

**Consequences.** Every write path that touches seats has to follow the same pattern and prove it with concurrent tests. The tests fire 20 simultaneous accepts or auto-accepted requests for the last seat and expect exactly one success and nineteen `409 RIDE_FULL` answers. After every test the invariant (free seats equal the total minus accepted bookings) is checked on every ride, and each seat guard was removed in turn to confirm that a test fails without it. Standing seats (0006) use the same guard for each day.

## 0005. Sign-in with a work-email code, and opaque sessions

**Context.** Only verified colleagues may join. SMS codes cost money for every login, prove only that someone holds a SIM, and are reported not to arrive on some Pakistani networks. Corporate carpool apps elsewhere verify employees by work email.

**Decision.**
- Passwordless sign-in: a 6-digit code is emailed. An address on an allow-listed work domain activates the account straight away; anyone else signs up with a personal email and waits for admin approval.
- Codes are short-lived, allow a limited number of attempts, and are stored only as an HMAC bound to their challenge. They are rate-limited per email in the database and per IP at the edge.
- Sessions are 256-bit opaque tokens, stored as SHA-256 hashes, with a sliding expiry. The phone app keeps the token in the OS secure store. The web build gets an HttpOnly, Secure, SameSite=Lax cookie and never sees the token, and cookie-authenticated writes must come from an allowed origin.

**Options considered.** SMS codes were rejected for cost, delivery and weak proof of employment. JWTs were rejected: at this scale a session lookup per request is cheap, and opaque tokens can be revoked at once.

**Why.** A work email is both the cheapest and the strongest available signal that someone belongs to the office group.

**Consequences.** Suspending a user takes effect on their next request. SMS or WhatsApp codes can be added later as another channel on the same challenge table. The admin screen for approving sign-ups is planned with the admin module. The concurrency rules are tested directly: simultaneous code requests, simultaneous wrong guesses and simultaneous correct verifies each produce exactly the allowed outcome.

## 0006. Recurring commutes and standing seats

**Context.** Drivers post the same Monday-to-Friday commute in WhatsApp every week, and riders want to ask once rather than every day. None of the big ride apps supports this; BlaBlaCar Daily comes closest.

**Decision.**
- A commute is a template: days, time, route and seats. A job creates concrete rides for a rolling 14-day window, idempotently, with one ride per commute and date.
- A standing seat is one request for every day of a commute. Accepting it books the rider onto every upcoming ride with a free seat, and newly generated rides pre-book standing riders. Standing seats can never exceed the commute's seats.
- A rider skips one day by cancelling that day's booking. Leaving the commute cancels every upcoming day.
- Changing a commute's time, days or route means ending it and posting a new one.

**Options considered.** Editing a commute in place was ruled out, because ending it and posting a new one guarantees that every rider is told.

**Why.** Search and seat guards work on plain ride rows, which keeps both simple.

**Consequences.**
- The generation job must run at least daily. Whether a ride has left is worked out from the time on every read, so a late job never shows wrong data.
- A pending standing seat is not declined when every day is full. It stays pending, and the driver's accept reports how many days were booked and how many were full; the rest are booked as seats free up.
- Generation works in chunks and batches its inserts, so one run stays within the Worker's limits and a rerun only reads.
- Times are stored with a fixed UTC+5 offset, since Pakistan has no daylight saving.

## 0007. A transactional notification outbox

Status: accepted. The in-app feed and push are built; email is planned.

**Context.** Requests, acceptances and cancellations must reach the other person reliably, but email and push providers fail and retry. In Pakistan WhatsApp has the highest open rates, and push needs a native app.

**Decision.** The notification is written in the same transaction as the change that caused it. After commit, the Worker sends it in the background, and a Cron Trigger retries failures with backoff. Channels are the in-app feed (always), push through Expo (APNs and FCM), and email. iOS Live Activity updates and Android live notifications are treated as push channels. WhatsApp Business templates and SMS are later adapters.

**Options considered.** The record is written against sending directly from the request handler, which can lose a notification when a provider fails or send one for a change that rolled back. During implementation I also moved the creation of per-device delivery rows from the moment of the event to the first send, because a person's devices can change in between (a new phone, a sign-out).

**Why.** There are no lost or phantom notifications when a transaction rolls back, and a retry goes only to the devices that missed it.

**Consequences.**
- One table is both the outbox and the in-app feed. A row holds ids and numbers only, never message text, because chat messages are deleted after 7 days while notifications are kept for 30.
- Every event has a dedupe key per person, so a retried or raced change can't notify twice.
- Delivery leases due rows with one conditional update, so overlapping runs never send the same one.
- A push is dropped at send time if it is no longer appropriate, for example between a pair who have since blocked each other.
- Each new channel is one adapter plus a provider secret.

## 0008. One Expo app for iOS, Android and web

Status: accepted. It replaced a React web test client from the first plan.

**Context.** I wanted home-screen widgets on both platforms, a Live Activity in the iPhone's Dynamic Island, Google Maps, smooth animation and a system-aware dark mode. Widgets, Live Activities and native push are impossible from a website or a PWA.

**Decision.** Expo SDK 58 with Expo Router (file-based routes), React 19, React Native 0.88 and strict TypeScript. One codebase targets iOS, Android and web; the web build is for previews and admin use. Native features are configured through config plugins and Continuous Native Generation, so the native folders are never committed. Builds run on EAS Build in the cloud, so iOS builds don't need a Mac.

**Options considered.** A React web client was the first plan. A website or PWA can't do the native features above.

**Why.** One codebase reaches all three platforms and still gets real native widgets, Live Activities and push.

**Consequences.** Every native library must support the current SDK. Expo Go can't run the app's native extensions, so development needs a development build. Publishing needs Apple Developer and Google Play Console accounts.

## 0009. Google Maps, curated pickup spots and an adjustable pin

Status: accepted, amended with the adjustable pin and the decision to leave live driver location out of v1.

**Context.** People in Pakistan describe places by sector and landmark ("the petrol pump gate"), not by street address, and bad GPS pins are a top complaint about ride apps there. Uber's venue pickups at airports and universities solve this with named, numbered spots. I chose Google Maps.

**Decision.**
- Google's Maps SDKs on Android and iOS and the Maps JavaScript API on web, with a custom light and dark map style.
- Places API (New) for area search and the Routes API for route lines and durations, called from the backend so the key stays on the server.
- Curated pickup spots: named, numbered points attached to areas and offices, with a landmark note.
- The amendment: the rider sets the pickup with a pin fixed in the centre of the map while the map moves under it. Within about 40 m of a curated spot on the ride, it snaps to that spot. Further away, the rider can keep a custom point if it is within 500 m of the driver's route, and the label names the nearest spot ("80 m from Spot 2"). Beyond that, the app says the point is too far and offers the nearest spot. A list of nearby spots is the alternative for people who can't drag a map.
- The driver sees the chosen point and can accept it or suggest a curated spot. Custom points never become curated spots automatically.
- The driver's live location is not shown in v1. Ride day shows the pickup point, the plate and the status instead.

**Options considered.** Expo's own maps module was rejected because it uses Apple Maps on iOS and has no web support, so the app uses React Native Maps with the Google provider. Spot-only picking was the original rule; the amendment allows a custom point near the route. Calling Places and Routes from the app was rejected because the key would ship with it. Reverse geocoding for pin labels was avoided by naming the nearest spot instead.

**Why.** Named spots match how people already describe pickups, and the reach rule keeps custom points on the driver's way. Costs stay low by design: a place search is billed as one session from the first keystroke to the chosen place, route requests ask only for distance, duration and the line, route results are cached by rounded start and end, and posting a ride never calls Google. The server endpoints are only for signed-in, approved members and only accept coordinates inside Pakistan.

**Consequences.** The app depends on Google billing being enabled, so usage needs monitoring. Pickup spots are data that admins maintain. Without a Maps key, the app draws an illustrated, theme-aware map, so it stays usable in previews and development. The API returns the exact reach line a booking will be checked against, so the app classifies a point the same way the server will.

## 0010. Design system and theme

Status: accepted. The typefaces were changed by 0017.

**Context.** I wanted a polished look in the style of the big ride apps with a carpool feel: soft rounded surfaces, bold type, a vivid pink and purple brand, friendly car illustrations and some Lottie animation. Earlier prototypes looked unfinished because each screen invented its own styling.

**Decision.**
- One token set (colour, type, spacing, radius, elevation, motion) with light and dark palettes. Components never use raw colours.
- A pink and purple brand on warm neutral surfaces. The brand gradient is used for one hero element per screen at most.
- The theme follows the system by default, and Settings offers System, Light and Dark, stored on the device.
- Car illustrations are my own SVGs, drawn in each car's real colour. Lottie animations come from free-licensed assets, recoloured to the brand and credited.
- The app borrows Lyft's patterns (a map-first home, bold cards, the selected option growing) but never its logo, name or exact colours.

**Options considered.** Per-screen styling, which is what the earlier prototypes did. The original typeface, Plus Jakarta Sans, was replaced by Figtree with Noto Nastaliq Urdu once Urdu was added (0017).

**Why.** A single token set keeps screens consistent and lets the brand change in one file.

**Consequences.** New screens are assembled from existing components. A screen that needs a new style adds a token or a component first.

## 0011. Widgets, Live Activity and a live ride notification

Status: accepted. The widget and Live Activity layouts are built; server-sent updates and Android 16 Live Updates are planned.

**Context.** On a ride morning, a rider needs one thing at a glance: when and where to be, and who is coming. Uber and Lyft show this on the lock screen and in the Dynamic Island. SaathChalo has no live GPS, so the "live" part is a countdown plus the driver's status updates.

**Decision.**
- iOS: a "Next ride" widget for the Home Screen and Lock Screen, and a Live Activity on the Lock Screen and in the Dynamic Island from about 30 minutes before pickup until arrival. It shows a native countdown, the pickup spot, the driver and car, and the latest status, and is updated by Live Activity pushes from the backend through the outbox.
- Android: a "Next ride" home-screen widget and an ongoing ride notification with the same countdown and status, promoted to a Live Update where the OS supports it.

**Options considered.** A community Live Activity package was archived in mid-2026 and points to Expo's own widgets module, which is what I use, with Expo UI components that compile to SwiftUI on iOS and Jetpack Compose on Android. No Expo package covers Android 16 Live Updates yet, and the existing custom notifications can't be promoted, so a small native module is planned for that, falling back to the current notification on older Android versions.

**Why.** The countdown is a system timer, so it keeps ticking with the app closed and without any pushes. Pushes are only needed when the status changes.

**Consequences.** These features need a development build and EAS builds. The backend will store Live Activity push tokens per booking and send status updates through the outbox.

## 0012. Women-only rides and contact privacy

**Context.** Research on carpooling in Islamabad points to women's reluctance to ride with men and strangers as the main barrier to carpooling. Harassment after rides, through phone numbers shared in apps, is a reported problem in Pakistan.

**Decision.**
- Profiles have an optional gender, used only for women-only rides. It is never shown publicly, is sent only to its owner, can be set once, and after that only an admin can change it.
- Only women can post, see or join women-only rides and groups. Everyone else gets the same 404 as for something that doesn't exist.
- Phone numbers, WhatsApp links and number plates are shown only between a driver and a rider whose booking was accepted, and are hidden again 7 days after the ride. Co-riders never see each other's contact details, which is stricter than the original wording.
- Members can report and block. A block has no undo in v1. It cancels the pair's upcoming bookings and standing seats without notifying anyone, hides each from the other's rides (including rides that already left), and a blocked pair is never matched again. Two riders who blocked each other are never seated together.

**Options considered.** Labelling women-only rides in the UI alone was ruled out. The rule is that the server enforces it, because the UI can never leak what the API doesn't send.

**Why.** Putting every visibility rule in one policy module, with its own tests, means each rule is decided in one place and every module asks the same question the same way.

**Consequences.** Every module calls the policy module. Later features extended it: chat threads follow the contact rule exactly (0016), and the ledger hides a blocked pair from each other's balances and shows payment details only to someone who owes the owner (0015).

## 0013. Security baseline

**Context.** I wanted security to be part of each feature from the start rather than a later phase.

**Decision.**
- Authorization first: every query is scoped to the caller's organisation, object-level checks live in services, and a test reads every route from the OpenAPI document and checks how it treats signed-out callers and accounts still waiting for approval.
- Input: strict Zod schemas with length and range limits on every request, and parameterised SQL only.
- Secrets live only in the platform's secret stores and in local files that git ignores. Map keys are restricted per platform and per API.
- Transport and headers: HTTPS only, HSTS, a strict content security policy, no framing, and no third-party scripts or trackers in v1.
- Abuse: rate limits in layers (per IP on sign-in, per user elsewhere, plus Google's own quotas), and caps on things like pending requests and rides posted per day.
- Logs never contain codes or tokens, and emails and phone numbers are redacted.
- Before launch, an API penetration test, with fixes retested.

**Options considered.** Hiding things in the client was rejected as a control: anything the app ships or calls can be read by the person running it. So the only keys that ship are restricted ones that are safe in a browser, production web builds have no source maps, the OpenAPI document is served only in development, errors are generic, and an unknown route and a forbidden one return the same 404. Relying on the edge rate limiter alone was also rejected for limits that must be exact, because its counts are approximate and per location, so those limits are also counted in the database.

**Why.** Each rule is cheap when it is part of the feature and expensive to retrofit.

**Consequences.** Security work is part of every feature's definition of done. On D1 every cap is counted inside the insert it limits, so parallel requests can't slip past it. Long lists are paged with cursors and never silently cut off. The sign-in guard runs exactly once per request, and a test fails if a route is guarded twice.

## 0014. Cloudflare D1 instead of Postgres

**Context.** 0003 chose Postgres on Neon through Hyperdrive and rejected D1, because D1 has no interactive transactions and the seat guarantee used row locks. A day later I moved the API to D1 and wrote this record to catch up with the code.

**Decision.** Cloudflare D1 (SQLite) through Drizzle. Ids are UUIDv7 text generated in the app, times are integer milliseconds, and enumerations are check constraints plus TypeScript unions. Anything that must be exact happens in one statement or in one D1 batch, which runs as a single transaction, with constraints as the last line of defence.

**Options considered.** Postgres on Neon through Hyperdrive (0003), with row locks, advisory locks and Docker-based integration tests, against D1 with single-statement guards.

**Why.** The whole backend stays on Cloudflare, with one provider and one bill. There is no connection-pooling layer to run. Tests use a real SQLite engine in-process, with no Docker.

**Consequences.** Tests run against Miniflare's in-memory D1, loaded with the real migrations and seed data. The sign-in limits, which had used a Postgres advisory lock, were rewritten as conditional inserts. Every write path that must hold a limit needs a test that fires parallel requests. D1's limit on bound parameters per statement rules out large `IN` lists, which shaped some queries.

## 0015. A ledger of who owes whom, with money moving outside the app

Status: accepted. The API is built; the app's screens are built against sample data; the Raast QR code is planned.

**Context.**
- v1 has no in-app payments. Colleagues settle fuel money themselves, in cash or by bank transfer.
- In the WhatsApp groups nobody keeps a record of who rode which day or who has paid. The app already knows who rode from the bookings, so it can keep that record, which is a clear advantage over WhatsApp.
- Holding or moving people's money in Pakistan needs a State Bank licence or a licensed partner. Taking a cut would also make a colleague carpool look like ride-hailing.
- Pakistan has no UPI-style payment link. Raast publishes no person-to-person payment link, and the mobile wallets document no deep links. Two things do work across banks and wallets: a Raast ID (usually the mobile number) and a Raast person-to-person QR code, which can carry an amount. WhatsApp click-to-chat links are documented and work everywhere.

**Decision.**
- An append-only ledger per route group. Each entry has a payer and a payee, an amount in whole rupees, a kind (ride share, settlement or adjustment), and a status (pending, confirmed or disputed). Balances are sums of confirmed entries, netted per pair, so colleagues who take turns driving see one figure. Mistakes are fixed with a new adjustment entry, never by editing a row.
- Charges. The driver sets a fuel share per commute: either a per-seat amount on each ride, or a monthly amount shared across the days ridden. Ride shares are written automatically after a ride. Skipped days and cancelled bookings add nothing.
- Settling. An entry that favours its writer waits for the other person to confirm or dispute it; an entry that costs its writer stands at once. Nothing confirms itself.
- Paying happens outside the app. The Pay sheet offers cash, Raast (the receiver's Raast ID and the amount, with copy buttons), and JazzCash or Easypaisa (copy the details, then open the wallet app). When the rider comes back, the app asks "Did you send Rs X to Y?" and only a yes records it.
- Reminders. The person who is owed can tap Remind, at most once a day per colleague, which sends a push plus an optional WhatsApp message with the amount and their Raast ID. A monthly statement is the only message the app sends on its own.
- Payment handles (a Raast ID, an IBAN or a wallet number) are opt-in, stored apart from the phone number, and shown only to a member who owes that person, for as long as the debt is open.
- The driver's month split. The driver types the month's fuel cost and chooses to split it equally, by rides taken, or by distance. The server works out the shares in whole rupees, so the app can't drift from the calculator.

**Options considered.**
- In-app payments or escrow: rejected, because they need a licence or partner, turn colleagues into customers, and look like ride-hailing.
- Raast Request to Pay: person-to-merchant only, through a licensed bank or payment provider.
- Wallet deep links: none are documented.
- No tracking at all: gives up the main advantage over WhatsApp.

**Why.** The app holds no money, so there is no money liability and no licence needed, while colleagues still get one shared record instead of memory and screenshots.

**Consequences.**
- The database enforces the append-only rule with two triggers. A row can never be deleted, and the only update allowed is a pending entry becoming confirmed or disputed by the other person in it, with nothing else changed. A bug in the API can't edit an amount or answer for the wrong person.
- Rounding is exact and deterministic: everyone gets the floor of their share, and the leftover rupees go to the largest remainders, with ties broken by user id.
- Payments, corrections and month splits carry idempotency keys, and each month of a commute can be split only once.
- One lesson is now built into the schema: in SQLite a check constraint passes when its expression is NULL, so every constraint that needs a value says so explicitly, and a test writes the bad row to prove it.
- Before the QR code ships it must be tested against the State Bank's QR standard and in the main banking and wallet apps. Where an app ignores the amount, the UI falls back to copying it.
- Android needs package-visibility entries to check whether the wallet apps are installed.

## 0016. Ride-day chat with a hand-off to WhatsApp or a call

Status: accepted. The API is built; the app's chat screens are built against sample data.

**Context.** The product brief originally kept in-app chat out of v1, under the principle "hand off, don't trap". I changed that: chat is useful between colleagues who share a car on the morning of a ride ("Gate pe hoon", Roman Urdu for "I'm at the gate"), but I also wanted a one-tap redirect for anyone who prefers other apps. Chat is also a channel for harassment, which 0012 exists to prevent.

**Decision.**
- A thread exists between a driver and a rider only while the rider has an accepted booking with that driver, for a ride within 7 days either side of now. Threads are one to one in v1.
- Messages are quick replies (stored as codes, so each reader sees them in their own language), free text up to 500 characters shown as typed, seat request cards, and system lines such as "seat confirmed" or "pickup changed".
- Every thread has Call and WhatsApp buttons, using the normal phone number that the accepted booking already reveals. WhatsApp opens with the message typed but not sent, and the sheets say who will see whose number.
- Report and block are in every thread. A block closes the thread for both people. Messages are deleted 7 days after the pair's last shared ride. Admins see reported messages only.
- While a thread is open, the app polls every few seconds, and new messages also go out as push notifications through the outbox.

**Options considered.**
- No chat at all, which was the original brief.
- WebSockets, or a Durable Object per thread, deferred until polling proves too slow or costly.
- Masked-number calling, rejected because it needs a paid telephony provider.
- Group threads, left for later.

**Why.** Chat is scoped to the ride itself, follows the same contact rule as phone numbers, and disappears after the same 7-day window, so it adds coordination without becoming a new place for strangers to reach people.

**Consequences.**
- The rules are SQL that the policy module evaluates at the moment of each request, never stored flags. There are separate rules for writing, reading and keeping a thread, so a cancelled seat keeps the thread readable until the window closes but no longer writable, and the other person's words stay reportable after a block. Any thread that isn't allowed returns the same 404 as one that doesn't exist.
- Sending is idempotent through a client key. A push is written only if the other person hasn't looked at the thread in the last 45 seconds.
- A seat request card is drawn from the booking's live status, so it never goes stale.
- A reported message is copied into the report, because the original is deleted with the thread. The copy is erased after 30 days.
- A daily job deletes expired messages, and the product brief's principle now reads "hand off, don't trap": chat is for the ride, and anything else goes to WhatsApp or a call.

## 0017. English, Urdu and Roman Urdu in v1

**Context.** The product brief left "Urdu in v1 or later" open. Many colleagues read Urdu more comfortably than English, and Roman Urdu is how they already type in WhatsApp. I decided to ship Urdu in v1.

**Decision.**
- Three languages: English, Urdu (Nastaliq script, right to left) and Roman Urdu (Latin script, left to right). The language is chosen on the first screen, with the device language as the suggestion, and can be changed in Settings.
- All user-facing text lives in one message catalogue per language, and screens never hard-code copy. Quick replies and system lines are stored as codes and rendered in the reader's language.
- Urdu mirrors the layout the platform's native way, and directional icons flip. Maps, number plates, times, prices and phone numbers don't. Numbers use western digits, kept left to right inside Urdu text.
- Type: Figtree for Latin text and Noto Nastaliq Urdu for Urdu, with a taller line height and a minimum body size. The Urdu font loads only when Urdu is chosen.
- Urdu and Roman Urdu copy is written, not machine-translated. First-person strings follow the user's own gender when it is known and are neutral otherwise. Because the app never knows another member's gender (0012), strings about other people are written so the verb doesn't mark gender.

**Options considered.** English only in v1, with Urdu later (the open question in the brief). Machine translation was ruled out in favour of written copy.

**Why.** Language is a real barrier for some colleagues, and adding right-to-left support later would have meant reworking every screen.

**Consequences.** Every screen has to be checked in all three languages and at the largest system font size, since Nastaliq is much taller than Latin text and clips easily. Strings are added to all three catalogues in the same change, and a check script enforces that. A missing key falls back to English with a warning in development. Switching between left-to-right and right-to-left may need an app restart for native system chrome, and the language screen says so.

## 0018. Office groups and route groups

**Context.** Colleagues already organise carpools as one WhatsApp group per route ("G-11 to head office"). 0006 models commutes and standing seats but has no group, and the money screens work per group. I wanted a Groups tab built around that habit.

**Decision.**
- The office group is the organisation a member belongs to. A verified work email on an allow-listed domain puts the member in it automatically; others join after admin approval. Everything else is visible only inside your office group.
- A route group is a set of colleagues in one office group who travel the same way. It has a name, a home area, an office, members, and at least one admin (its creator). Drivers post commutes into it, and its rides, standing seats, balances, monthly fuel share and chat hand-offs live inside it.
- Joining: a member browses route groups on their route and asks to join several at once, and a group admin accepts or declines each request. Or a member creates a group with a short form and shares an invite link, WhatsApp first. The link shows a preview, can be turned off, and expires after 14 days.
- Women-only groups can be found, seen and joined only by women, through the same policy module as women-only rides.
- Membership doesn't book anything. Seats are still requested per ride or as standing seats. Membership is required to request a seat on a group's ride, and a ride posted outside any group stays open to the whole office group.

**Options considered.** The record builds on the existing WhatsApp habit rather than weighing other group models. For finding groups it chose matching by area and office now, and left route matching by polyline for later.

**Why.** It mirrors how people already organise, and it gives the ledger a natural boundary: who owes whom only makes sense inside a group.

**Consequences.**
- A multi-group join request is all or nothing. If any group in it isn't visible to the caller, the whole request is a 404, so the endpoint can't be used to probe hidden groups.
- A group always keeps an admin. The last admin can't leave until they promote someone, and that check is part of the delete itself, so two admins leaving at once can't both succeed.
- Leaving or being removed ends the member's seats and rides in that group in the same batch, recounts seats, and tells each affected person once. Rides outside the group are untouched.
- A removed member's invite link stops working until an admin accepts a new request from them. Repeatedly declined requests close a group to that member for a while.
- An invite link for a women-only group tells a signed-out visitor nothing about the group.
