<h1 align="center">
  <img src="docs/assets/logo.svg" width="88" height="88" alt=""><br>
  SaathChalo
</h1>

<p align="center"><b>A carpooling app for office colleagues in Pakistan: drivers post their commute once, riders see real seat counts, and the group keeps one record of who owes whom for fuel.</b></p>

<p align="center">
  <img alt="Expo SDK 58" src="https://img.shields.io/badge/Expo-SDK%2058-000020?style=flat-square&logo=expo&logoColor=white">
  <img alt="React Native 0.88" src="https://img.shields.io/badge/React%20Native-0.88-61DAFB?style=flat-square&logo=react&logoColor=black">
  <img alt="TypeScript strict" src="https://img.shields.io/badge/TypeScript-strict-3178C6?style=flat-square&logo=typescript&logoColor=white">
  <img alt="Google Maps Platform" src="https://img.shields.io/badge/Google%20Maps-Platform-4285F4?style=flat-square&logo=googlemaps&logoColor=white">
  <img alt="Cloudflare Workers and D1" src="https://img.shields.io/badge/API-Cloudflare%20Workers%20%2B%20D1-F38020?style=flat-square&logo=cloudflare&logoColor=white">
</p>

<p align="center">
  <a href="#architecture"><b>Architecture</b></a> ·
  <a href="docs/architecture.md"><b>All diagrams</b></a> ·
  <a href="docs/decisions.md"><b>Decisions</b></a> ·
  <a href="#why-the-code-is-private"><b>Why the code is private</b></a>
</p>

<table>
  <tr>
    <td width="25%"><img src="docs/assets/screens/home-light.png" alt="Home: a map, the where-to search, saved places and tomorrow's confirmed ride"></td>
    <td width="25%"><img src="docs/assets/screens/ride-light.png" alt="Ride detail: the route with numbered pickup spots, seats left, the driver and car, and a Request standing seat button"></td>
    <td width="25%"><img src="docs/assets/screens/ride-day-dark.png" alt="Ride day in dark mode: the driver is 6 minutes from the pickup spot, with the car, number plate, Call and WhatsApp"></td>
    <td width="25%"><img src="docs/assets/screens/widgets-light.png" alt="Previews of the Dynamic Island, the Lock Screen Live Activity and home screen widgets"></td>
  </tr>
  <tr>
    <td>Home</td>
    <td>A ride and its pickup spots</td>
    <td>Ride day, dark mode</td>
    <td>Widgets and Live Activity</td>
  </tr>
</table>

<p align="center"><sub>Screens from the app running on sample data. The people are invented and the phone number is blurred.</sub></p>

> This repository holds documentation and architecture diagrams only. The application source is private. See [Why the code is private](#why-the-code-is-private).

## What it is

In Pakistani cities, a lot of office commuting is organised in WhatsApp groups. A driver with spare seats posts an offer, a few people reply, and the offer is buried under the messages that follow. Nobody knows how many seats are left, the same Monday-to-Friday commute is posted again every week, and the "where exactly do I stand?" conversation happens every morning. Fuel money is settled in cash or by bank transfer, with no record of who rode which day or who has paid.

SaathChalo ("saath chalo" means roughly "let's go together" in Urdu) is for colleagues at the same employer who travel the same way. Drivers with spare seats post a ride or a recurring commute; riders request a seat, or a standing seat on every day of a commute. The same person can be both. It is closed to verified colleagues and built around commutes rather than on-demand trips, so it is not a taxi app: there is no fare set by the app, no live tracking and no money moving through it. Most people will use it on mid-range or low-end Android phones on mobile data, early in the morning and again in the evening, in English, Urdu or Roman Urdu.

## What it does

### Built

The backend API has these features, each with its own tests:

- Sign-in with a one-time code sent to a work email. A work domain on the allow-list puts the person in their office group straight away; anyone else signs up with a personal email and waits for admin approval.
- A profile with name, Pakistani mobile number, home area, office and an optional gender that is used only for women-only rides. Members can add their cars.
- Office groups, set by the work email, and route groups inside them ("G-11 to head office"). Members browse groups on their route and ask to join several at once, or create a group and share an invite link that expires after 14 days. Group admins accept or decline requests, remove members and promote other admins.
- One-off rides and recurring weekday commutes. A daily job turns each commute into concrete rides 14 days ahead.
- Seat requests that the driver accepts or declines, or that are accepted at once on an auto-accept ride. Standing seats book a rider onto every day of a commute, with the option to skip one day. Either side can cancel, and the other is told.
- Curated, named pickup spots, plus a custom pickup point that is accepted only near the driver's route and snaps to a nearby spot.
- Place search and route previews through the API (Google Places and Routes), so the paid Google key never ships in the app.
- Women-only rides and groups, enforced by the server. Phone numbers, WhatsApp links and number plates are shared only after a seat is accepted.
- Report and block.
- Notifications through a transactional outbox: an in-app feed and push notifications, written in the reader's language.
- Ride-day chat between a driver and a booked rider: quick replies, short messages, system lines ("seat confirmed", "pickup changed") and seat request cards. Messages can be reported and are deleted 7 days after the ride. Every thread hands off to a phone call or WhatsApp.
- A fuel-share ledger per route group: a per-ride or monthly fuel share set by the driver, automatic ride-share charges after each ride, payments recorded by one side and confirmed by the other, corrections, netted balances per colleague, reminders, a monthly statement, and the driver's month split (equally, by rides taken, or by distance).

The mobile app has these screens and features:

- A first-launch flow: language choice, email code, a few profile questions one per screen, and the office group.
- Four tabs: Today, Groups, Chat and Profile.
- Search and results, ride details with the pickup picker, the request-sent screen, the offer-a-ride flow, a weekly view with a switch to skip a day, and the ride-day screen with a safety sheet.
- Group pages, balances with a Pay sheet (cash, Raast, JazzCash, Easypaisa, bank), and the monthly fuel-share screen.
- Chat threads with hand-off sheets that say who will see whose number before a call or WhatsApp opens.
- English, Urdu (right to left, Nastaliq script) and Roman Urdu throughout, and light, dark and system themes.
- Google Maps on iOS, Android and web, with an illustrated fallback map when no key is configured.
- A "Next ride" home-screen widget on iOS and Android, an iOS Live Activity with the Dynamic Island, and an Android ongoing ride notification.

### In progress

- Sign-in and the onboarding questions already use the real API, and so do the groups screens in release builds. The Today, ride, chat and money screens still run on clearly labelled sample data in development builds and are being wired to the API next, each with empty, loading, error and offline states.
- So far everything has been checked in the web build. Native builds on real phones are the next check.

### Planned

- Email as a notification channel (today only sign-in codes are emailed).
- Admin screens for approving sign-ups without a work email and reviewing reported messages.
- A Raast P2P QR code with the amount on the Pay sheet, after it has been tested against the State Bank's QR standard and the main banking and wallet apps.
- Live Activity updates pushed from the server, and Android 16 Live Updates through a small native module.
- A ride PIN issued by the server.
- Later, outside v1: in-app payments, the driver's live location on the map, group chat threads, and ratings.

## Architecture

```mermaid
flowchart LR
  subgraph Client["Expo app (iOS, Android, web)"]
    UI["Screens<br/>Expo Router"]
    Map["Map view<br/>Google Maps SDKs"]
    Widget["Widgets and<br/>Live Activity"]
  end
  subgraph CF["Cloudflare"]
    API["Hono API<br/>Worker fetch handler"]
    Cron["Cron Triggers<br/>scheduled handler"]
    DB[("D1<br/>SQLite")]
  end
  UI -->|"HTTPS /v1, JSON"| API
  UI --> Map
  UI --> Widget
  API --> DB
  Cron --> DB
  API -->|"Places, Routes"| Google["Google Maps Platform"]
  API -->|"sign-in codes"| Mail["Resend email"]
  API -->|"outbox, after commit"| Push["Expo Push<br/>APNs and FCM"]
  Cron -->|"retries, receipts"| Push
  Push --> UI
```

There is one Expo app for iOS, Android and web, and it talks to the backend only through a versioned HTTPS API under `/v1`. The API is a Hono app running on a Cloudflare Worker, with Cloudflare D1 (SQLite) as the database, accessed through Drizzle. The same Worker has a scheduled handler: Cron Triggers run the daily jobs (generating rides from commutes, charging finished rides to the ledger, closing monthly fuel shares, deleting expired chat messages) and retry the notification outbox every few minutes. The Worker calls Google Places and Routes on the app's behalf with a server-side key, sends sign-in codes through Resend, and sends push notifications through Expo Push. Anything that has to be exact under concurrent requests, such as seat counts, caps and ledger answers, is a single guarded SQL statement or one D1 batch, which D1 runs as one transaction.

More detail, including the data model, the request lifecycle and the state diagrams, is in [docs/architecture.md](docs/architecture.md).

## Key flows

### Requesting a seat

```mermaid
sequenceDiagram
  participant R as Rider app
  participant W as Worker API
  participant DB as D1
  participant P as Expo Push
  participant D as Driver app
  R->>W: POST seat request with pickup point
  W->>W: session, policy and pickup reach checks
  W->>DB: one batch with guarded insert and outbox row
  DB-->>W: booking pending
  W-->>R: 201 request sent
  W->>P: deliver outbox after the response
  P->>D: New seat request
  D->>W: POST accept
  W->>DB: one batch with guarded accept, seat recount, notify
  alt a seat is still free
    W-->>D: 200 accepted
    W->>P: deliver outbox
    P->>R: Seat confirmed
  else the ride filled first
    W-->>D: 409 RIDE_FULL
  end
```

The seat is taken only when the request is accepted. The accept is a conditional write that changes a row only while the ride still has a free seat, and the seat count is then recomputed from the accepted bookings in the same batch rather than decremented. If the last seat goes, the other waiting requests on that ride are declined in the same batch and those riders are told. On an auto-accept ride, the request and the acceptance happen in one step.

### Settling fuel money

```mermaid
sequenceDiagram
  participant R as Rider app
  participant W as Worker API
  participant DB as D1
  participant D as Driver app
  Note over W,DB: Daily job, two hours after a ride leaves
  W->>DB: confirmed ride share per accepted seat
  R->>W: GET group balances
  W-->>R: netted figure and the Raast ID of the driver
  R->>R: pays outside the app in cash, Raast or a wallet
  R->>W: POST payment sent, with an idempotency key
  W->>DB: pending settlement and notification in one batch
  W->>D: push asking to confirm
  D->>W: POST confirm
  W->>DB: pending to confirmed, by the other party only
  W->>R: push saying it is confirmed
```

No money moves through SaathChalo. The app keeps an append-only record of ride shares, payments and corrections, and each person sees their own entries plus one netted figure per colleague. An entry that benefits the person who writes it, such as "I paid you", waits for the other person to confirm or dispute it. An entry that costs the writer stands at once.

## Tech stack

| Layer | Choice | Why |
|---|---|---|
| Mobile app | Expo SDK 58, React Native 0.88, React 19, Expo Router, TypeScript strict | One codebase for iOS, Android and web. Widgets, Live Activities and native push are not possible from a website or PWA. |
| Maps | React Native Maps with the Google provider on phones, vis.gl React Google Maps on web, an illustrated fallback | Google Maps on both phone platforms and the web. Expo's own maps module uses Apple Maps on iOS and has no web support. |
| Widgets | Expo Widgets with Expo UI (SwiftUI on iOS, Jetpack Compose on Android) | Widget and Live Activity layouts are written in the same JSX as the app. |
| Motion | Reanimated and Lottie | Small transitions, with Lottie kept for moments like success and empty states. Reduced motion is respected. |
| Localisation | My own typed message catalogue (en, ur, ur-Latn), Figtree and Noto Nastaliq Urdu | Three languages with right-to-left Urdu, gendered first-person strings and plurals. The Urdu font loads only when Urdu is chosen. |
| API | Hono on Cloudflare Workers, with Zod and OpenAPI | Runs on the Workers runtime. One Zod schema gives validation, TypeScript types and the OpenAPI document. |
| Database | Cloudflare D1 (SQLite) through Drizzle ORM | One provider and one bill, no connection pooling to run, and tests use a real SQLite engine in-process. |
| Jobs | Cron Triggers on the same Worker | Ride generation, ledger charging, monthly close, chat expiry and outbox retries, all idempotent. |
| Notifications | Transactional outbox, delivered through Expo Push (APNs and FCM) | A notification is written in the same transaction as the change that caused it, so none are lost or sent for a change that failed. |
| Email | Resend over HTTPS | Node-only mail libraries don't run on Workers, so email goes through an HTTP adapter. |
| Sessions | Opaque tokens; the OS secure store on phones, an HttpOnly cookie on web | Sessions can be revoked at once, and the web build never sees the token. |
| Testing | Vitest with Miniflare's in-memory D1 | Tests run against the real migrations and seed data without Docker. |

## Key decisions

| Decision | Why | Tradeoff |
|---|---|---|
| Cloudflare D1 instead of Postgres | Everything stays on one provider, with no pooling layer, and tests run in-process. | D1 has no interactive transactions, so every rule that must be exact is written as one guarded statement or one batch, and each needs a parallel-request test. |
| The app tracks who owes whom; money moves outside it | Holding or moving money in Pakistan needs a licence or a licensed partner, and taking a cut would make a colleague carpool look like ride-hailing. | The app can't collect anything. Disputes stay between colleagues, who at least now share one record. |
| Seat counts protected by guarded writes and recomputed totals | "Seats left" being right is the product's core promise, and people double-tap and retry on flaky connections. | Every write path that touches seats has to follow the same pattern and prove it with concurrent tests. |
| Ride-day chat in the app, with a hand-off to WhatsApp or a call | Coordinating on the morning of a ride is useful, but chat is also a channel for harassment. | Chat is limited to a driver and a booked rider around the ride, and messages are deleted after 7 days. Delivery is polling plus push rather than WebSockets. |
| An adjustable pickup pin that snaps to curated spots, no live driver location | People describe places by landmark and sector, and bad GPS pins are a common complaint. | There is no moving car on the map in v1. Ride day shows the pickup point, plate and a countdown instead. |
| English, Urdu and Roman Urdu in v1 | Many colleagues read Urdu more easily, and Roman Urdu is how they already type. | Every string is written three times, Urdu needs right-to-left layout, and Nastaliq is much taller than Latin text. |
| Office groups and route groups | Colleagues already organise carpools as one WhatsApp group per route, and balances belong to a group. | Requesting a seat on a group's ride needs membership, which adds join, invite and leave flows. |
| Sign-in with a code sent to the work email | It proves employment, while SMS codes cost money on every login and are unreliable on some networks. | People without a work email have to wait for an admin to approve them. |

All 18 decision records are summarised in [docs/decisions.md](docs/decisions.md).

## Safety, privacy and trust

SaathChalo is closed to colleagues. A verified work email puts you in your office group, and everything (rides, groups, people) is visible only inside it. Anyone without a work email waits for an admin to approve the account.

Contact details are the main privacy rule. A phone number, WhatsApp link or number plate is shown only between a driver and a rider whose booking was accepted, from the moment of acceptance until 7 days after the ride. Co-riders never see each other's contact details. Before a call or WhatsApp opens from a chat, the app says who will see whose number.

Women-only rides and groups are enforced by the server, not just labelled in the UI. Only women can post, see or join them; for everyone else the API answers exactly as if they did not exist. Gender is optional, is sent only to its owner, and can be set once, after which only an admin can change it. The app never learns another member's gender, so Urdu text about other people is written without gendered verbs.

There is no live driver location in v1, and the app does not read the phone's location at all. Riders place the pickup pin by moving the map. On ride day the app shows the pickup point, the plate, a countdown and a safety sheet with emergency numbers, a way to share trip details with family, an arrival check-in and a ride PIN.

Blocking ends a pair's dealings. It cancels their upcoming bookings, hides each from the other's rides, chats and balances, and two riders who blocked each other are never seated together. People and individual chat messages can be reported. A reported message is kept for 30 days, because the message itself is deleted with the chat.

The ledger has its own privacy rules. Each person sees their own entries and one figure per colleague, never what two other people owe each other. A colleague's payment details (Raast ID, IBAN or wallet number) are shown only to someone who owes them money, and only while the debt is open.

On the backend, every query is scoped to the caller's organisation, and all visibility rules live in one policy module with its own tests. Request bodies are validated by strict schemas. Sign-in codes and session tokens are stored only as hashes. Errors are generic and never include stack traces, sign-in and other routes are rate-limited, and secrets live only in the platform's secret stores. Map keys that ship in the app are restricted per platform and per API, and the paid Google APIs are called only from the Worker.

## Testing and quality

The API is tested with Vitest against Miniflare's in-memory D1, loaded with the real migrations and seed data. On main there are 36 test files with about 630 test cases. I counted the `it` and `test` definitions in the API's test folder; I did not run the suite for this write-up.

A few testing habits shape the codebase:

- Concurrency is tested directly. For example, 20 simultaneous accepts for the last seat must produce exactly one success and nineteen `409 RIDE_FULL` answers, and after every seat test the database is checked so that each ride's free seats equal its total minus its accepted bookings.
- Every guard is checked by removing it. For seats, the ledger, chat and notifications, each guard was taken out in turn to confirm that a test failed without it.
- Idempotency is tested with parallel retries. Twenty parallel sends with one idempotency key must produce one chat message (or one ledger entry) and one notification.
- Access rules are tested route by route. One test reads every route from the OpenAPI document and checks that the signed-in routes refuse signed-out callers and accounts still waiting for approval. Chat and the ledger have their own access matrices (driver, booked rider, co-rider, stranger, blocked pair, former member).
- Database constraints are tested by writing bad rows. The ledger's append-only triggers and check constraints each have a test that tries to break them.

The app is checked with strict TypeScript, Expo's lint rules (including the React Compiler rules), and a script that checks the message catalogue: no empty strings, every English key present in Urdu and Roman Urdu, and the same placeholders in all three. The app has no automated UI tests yet. So far its screens have been checked by hand in the web build; a full pass over every screen in all three languages, both themes and the largest font size is the final build phase.

## Status and roadmap

As of December 2026, SaathChalo is pre-launch, and nothing has been deployed yet.

| Phase | What it covers | Status |
|---|---|---|
| 1. Foundations | Sign-in on D1, route groups, rides, bookings, standing seats with the seat guarantee, pickup spots, contact rules; the app's language catalogue, tab structure, motion and the adjustable pickup pin | Done |
| 2. Screens | Onboarding, Groups, Today, Profile, Chat and money screens | Done |
| 3. Server features and wiring | Notifications outbox, ride-day chat and the ledger on the API (done); wiring the remaining app screens to the API (next) | In progress |
| 4. Polish | A final pass over every screen in English, Urdu and Roman Urdu, light and dark, at the largest font size | Not started |

After that come native builds on real phones, deployment to Cloudflare, and a closed pilot. The planned features listed under [What it does](#planned) follow from there.

## Why the code is private

SaathChalo is an early-stage product that I am building as a business. While it is pre-launch I am keeping the source private: it protects the work, and it keeps integration and security details out of public view until the product has been through its launch checks.

This repository is here to show how the app is designed and built: the architecture, the data model, the decisions and the reasoning behind them. If you would like to see the code itself, I am happy to do a code walkthrough or a screen-share on request. You can reach me through my GitHub profile, [rafay-malik24](https://github.com/rafay-malik24).

---

© 2026 Rafay Malik. All rights reserved. This repository contains documentation only.
