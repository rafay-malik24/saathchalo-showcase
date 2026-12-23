# SaathChalo architecture

This document goes one level below the [README](../README.md). It covers the system's containers, the backend's modules and request lifecycle, the data model and its state machines, sign-in, notifications and scheduled jobs, the mobile app's structure, localisation, the planned deployment and the repository layout. The reasoning behind each choice is in [decisions.md](decisions.md).

Everything described here is on the main branch unless it is marked as planned. Nothing has been deployed yet.

## Containers

```mermaid
flowchart TD
  subgraph Clients["Phones and browser"]
    App["Expo app<br/>iOS and Android"]
    Web["Web build<br/>previews and admin"]
    Widget["Widgets, Live Activity,<br/>ride notification"]
  end
  subgraph Worker["Cloudflare Worker"]
    Fetch["fetch handler<br/>Hono API under /v1"]
    Sched["scheduled handler<br/>daily and 5-minute jobs"]
  end
  DB[("Cloudflare D1")]
  RL["Workers Rate Limiting"]
  Google["Google Places<br/>and Routes APIs"]
  Maps["Google Maps SDKs<br/>and Maps JavaScript API"]
  Mail["Resend"]
  Expo["Expo Push"]
  Native["APNs and FCM"]
  App -->|"bearer token"| Fetch
  Web -->|"session cookie"| Fetch
  App --> Maps
  Web --> Maps
  App --> Widget
  Fetch --> DB
  Fetch --> RL
  Sched --> DB
  Fetch -->|"server key"| Google
  Fetch --> Mail
  Fetch --> Expo
  Sched --> Expo
  Expo --> Native
  Native --> App
```

The client is one Expo app. Phones get native builds; the web build is for previews and, later, admin use. The phone app sends its session token as a bearer token, and the web build uses an HttpOnly cookie on the same origin as the API.

The backend is a single Cloudflare Worker with two entry points. The `fetch` handler serves the Hono API, and the `scheduled` handler runs the jobs fired by two Cron Triggers. Both use the same D1 database binding. Rate limiting uses Cloudflare's Workers Rate Limiting bindings, per IP for sign-in and per user everywhere else. The limits that must be exact are also counted in the database, because the binding's counts are approximate and per location.

The map tiles come straight from Google's SDKs in the app, with keys restricted per platform and per API. Place search and route lines go through the API instead, so the server key for those paid APIs never ships in the app.

## Backend components

```mermaid
flowchart LR
  Req["Request"] --> MW["Global middleware<br/>headers, CORS, origin, body size"]
  MW --> Deps["Per-request deps<br/>db, clock, maps, mail, push"]
  Deps --> Guard["Route guard<br/>session, status, rate limit"]
  Guard --> Routes["Module routes<br/>Zod-validated"]
  Routes --> Services["Module services"]
  Services --> Policy["Policy module<br/>who may see what"]
  Services --> Events["Notification events<br/>and chat system lines"]
  Services --> Helpers["DB helpers<br/>guarded insert, batch"]
  Events --> Helpers
  Helpers --> D1[("D1")]
```

The API is split into feature modules. Each has a routes file (OpenAPI route definitions with Zod schemas) and a service file (the logic). The modules share one policy module for visibility rules: women-only rides and groups, blocks, contact details and chat access. A rule therefore changes in one file and is tested in one file. Services never send notifications directly. They build the notification and chat-line statements and put them in the same batch as the change.

| Module | What it covers | Example routes |
|---|---|---|
| auth | Email-code sign-in, sessions, sign-out | `POST /v1/auth/email/start`, `POST /v1/auth/email/verify`, `POST /v1/auth/logout` |
| me | Profile, and the admin-only gender change | `GET /v1/me`, `PATCH /v1/me` |
| groups | Offices, route groups, join requests, invite links, membership | `GET /v1/route-groups`, `POST /v1/route-group-requests`, `POST /v1/invites/{token}/join`, `POST /v1/route-groups/{id}/leave` |
| vehicles | Members' cars | `GET /v1/vehicles`, `POST /v1/vehicles` |
| rides | One-off rides, commutes, ride generation, seat counts | `GET /v1/rides`, `POST /v1/rides`, `POST /v1/commutes`, `POST /v1/commutes/{id}/end` |
| bookings | Seat requests, standing seats, skipping a day, changing the pickup | `POST /v1/rides/{id}/bookings`, `POST /v1/bookings/{id}/accept`, `POST /v1/standing-seats/{id}/accept`, `POST /v1/bookings/{id}/pickup` |
| spots | Curated pickup spots and a ride's reach line | `GET /v1/pickup-spots`, `GET /v1/rides/{id}/pickup-spots` |
| maps | Place autocomplete and details, route preview | `GET /v1/places/autocomplete`, `POST /v1/routes/preview` |
| safety | Blocks and reports | `POST /v1/blocks`, `POST /v1/reports` |
| notifications | Outbox delivery, in-app feed, push tokens | `GET /v1/me/notifications`, `POST /v1/me/push-tokens` |
| chat | Threads, messages, read markers, message reports, expiry | `GET /v1/me/chats`, `POST /v1/chats/{id}/messages`, `POST /v1/chats/{id}/messages/{messageId}/report` |
| ledger | Balances, history, payments, corrections, confirm and dispute, reminders, month split, fuel share, payment handles | `GET /v1/route-groups/{id}/ledger`, `POST /v1/route-groups/{id}/ledger/payments`, `POST /v1/route-groups/{id}/ledger/month-split` |

The OpenAPI 3.1 document is generated from the same Zod schemas. It is served only in development, where it will be used to generate the app's API types.

## Request lifecycle

```mermaid
sequenceDiagram
  participant C as App
  participant M as Middleware
  participant G as Route guard
  participant S as Service
  participant DB as D1
  C->>M: request with bearer token or cookie
  M->>M: security headers, CORS, origin check on writes, body size
  M->>G: attach db handle, clock and clients
  G->>DB: find session by token hash
  G->>G: suspended check, per-user rate limit, approved member check
  G->>S: input validated by a strict Zod schema
  S->>S: policy checks for this viewer
  S->>DB: one batch of guarded writes and outbox rows
  DB-->>S: rows changed, or none
  S-->>C: JSON, or a problem+json error with a code
  M->>M: after a successful write, deliver the outbox via waitUntil
```

1. Global middleware sets security headers (a strict content security policy, HSTS, no framing) on every response. On `/v1` it applies CORS against an allow-list, refuses state-changing requests from unknown origins, and caps the body size.
2. A per-request dependency object is attached: the database handle, an injectable clock, the mail, maps and push clients, and a `wake` function. Tests swap in a fixed clock and stub clients through the same object.
3. Each module guards its route prefixes once. The guard looks up the session by the SHA-256 hash of the token, rejects revoked, expired or suspended sessions, consults the per-user rate limiter, and slides the session expiry forward at most once a day. A second guard admits approved members only; sign-in and `/v1/me` stay open to accounts still waiting for approval, so onboarding can finish first.
4. Request bodies and queries are validated by Zod schemas. A validation error names the failing field but never echoes the value back.
5. The service checks the policy rules, then writes. Anything that must hold under concurrency is one statement or one D1 batch (see below). Something the caller may not see gets the same 404 as something that does not exist.
6. Errors are `application/problem+json` with a stable code (`RIDE_FULL`, `ALREADY_DECIDED`, and so on) and no stack trace. Unknown routes get the same 404.
7. After a successful write, the Worker hands outbox delivery to `waitUntil`, so a push goes out a moment after the response instead of waiting for the next cron run.

## Concurrency without interactive transactions

D1 has no interactive transactions, so the API can't lock a row, check it and then write it. Every rule that must be exact is instead built from a few patterns:

- A guarded write. An insert or update carries its own condition inside the same SQL statement: a seat request is inserted only while the ride has a free seat, an acceptance only changes a booking that is still pending while a seat is free, and a cap is counted inside the insert it limits. SQLite runs writes one at a time, so a single statement can't race itself. Whether a row changed tells the service who won.
- Recompute, don't decrement. In the same batch as any booking change, a ride's free seats are set to its total minus its accepted bookings. Repeating or racing that step can't drift.
- One batch, one transaction. Related statements (the change, the seat recount, declining the leftover requests on a full ride, the notification rows, the chat system line) go in one D1 batch, so they all apply or none do. Notification and chat-line inserts are themselves guarded by "the change really happened", so a refused or lost change writes nothing.
- Backstops in the schema. Check constraints keep seat counts between zero and the total and keep each enumeration valid. Partial unique indexes allow one active booking per rider and ride, one active standing seat per rider and commute, and one pending join request per person and group. Ledger entries are protected by triggers.
- Idempotency keys. Chat messages, payments, corrections and month splits carry a client-generated key, so a retry returns the original result instead of writing twice. Notifications carry a dedupe key per event and person.

## Data model

Conventions: ids are UUIDv7 text generated in the app; times are integer milliseconds; enumerations are check constraints plus TypeScript unions; money is whole rupees in integer columns; local dates and times are Pakistan time (UTC+5, no daylight saving). The diagrams show the main entities and relationships with a few key columns each, not every column.

### People, groups and rides

```mermaid
erDiagram
  ORGANIZATIONS ||--o{ EMAIL_DOMAINS : "allow-lists"
  ORGANIZATIONS ||--o{ OFFICES : has
  ORGANIZATIONS ||--o{ USERS : "has members"
  USERS ||--o{ SESSIONS : has
  OFFICES ||--o{ ROUTE_GROUPS : "serves"
  ROUTE_GROUPS ||--o{ GROUP_MEMBERS : has
  USERS ||--o{ GROUP_MEMBERS : "belongs via"
  ROUTE_GROUPS ||--o{ JOIN_REQUESTS : receives
  ROUTE_GROUPS ||--o{ INVITES : shares
  USERS ||--o{ VEHICLES : owns
  USERS ||--o{ COMMUTES : drives
  ROUTE_GROUPS |o--o{ COMMUTES : contains
  COMMUTES |o--o{ RIDES : generates
  ROUTE_GROUPS |o--o{ RIDES : contains
  RIDES ||--o{ BOOKINGS : has
  USERS ||--o{ BOOKINGS : requests
  COMMUTES ||--o{ STANDING_SEATS : has
  STANDING_SEATS |o--o{ BOOKINGS : "books each day"
  PICKUP_SPOTS |o--o{ BOOKINGS : "pickup at"

  USERS {
    text id PK
    text org_id FK
    text office_id FK
    text status
    text gender
  }
  ROUTE_GROUPS {
    text id PK
    text org_id FK
    text office_id FK
    text home_area
    integer women_only
  }
  COMMUTES {
    text id PK
    text driver_id FK
    text route_group_id FK
    integer days
    text depart_time
    integer seats
    text status
  }
  RIDES {
    text id PK
    text commute_id FK
    text driver_id FK
    integer depart_at
    integer seats_total
    integer seats_available
    text status
  }
  BOOKINGS {
    text id PK
    text ride_id FK
    text rider_id FK
    text standing_seat_id FK
    text pickup_spot_id FK
    text status
  }
  STANDING_SEATS {
    text id PK
    text commute_id FK
    text rider_id FK
    text status
  }
  PICKUP_SPOTS {
    text id PK
    text org_id FK
    text office_id FK
    text name
  }
```

An organisation is the "office group": a work email on one of its allow-listed domains places the member in it. Offices belong to an organisation, and a route group belongs to one office. A commute is a template (weekdays as a bit mask, a departure time, a route, seats), and rides are concrete trips on a date. A one-off ride has no commute. A ride or commute outside any route group is open to the whole office group. A booking is one rider on one ride; a standing seat is one request for every day of a commute, and the daily bookings link back to it. A booking stores its pickup point as coordinates, plus the curated spot when it snapped to one. There are also tables for sign-in codes, cached Google routes and group removals.

### Safety, chat, notifications and money

```mermaid
erDiagram
  USERS ||--o{ USER_BLOCKS : blocks
  USERS ||--o{ USER_REPORTS : files
  USERS ||--o{ PUSH_TOKENS : registers
  USERS ||--o{ NOTIFICATIONS : receives
  NOTIFICATIONS ||--o{ NOTIFICATION_PUSHES : "sent as"
  PUSH_TOKENS |o--o{ NOTIFICATION_PUSHES : targets
  USERS ||--o{ CHAT_THREADS : "takes part in"
  CHAT_THREADS ||--o{ CHAT_MESSAGES : holds
  USERS ||--o{ CHAT_REPORTS : "reports a message"
  ROUTE_GROUPS ||--o{ LEDGER_ENTRIES : records
  USERS ||--o{ LEDGER_ENTRIES : "owes or is owed"
  RIDES |o--o{ LEDGER_ENTRIES : "charged by"
  COMMUTES ||--o{ LEDGER_MONTH_SPLITS : "split by month"
  USERS ||--o{ PAYMENT_HANDLES : saves
  ROUTE_GROUPS ||--o{ LEDGER_REMINDERS : logs

  NOTIFICATIONS {
    text id PK
    text user_id FK
    text kind
    text dedupe_key
    text push_state
  }
  CHAT_THREADS {
    text id PK
    text user_a FK
    text user_b FK
    integer a_read_seq
    integer b_read_seq
  }
  CHAT_MESSAGES {
    integer seq PK
    text thread_id FK
    text sender_id FK
    text kind
    text code
    text body
  }
  LEDGER_ENTRIES {
    text id PK
    text group_id FK
    text from_user_id FK
    text to_user_id FK
    integer amount_rupees
    text kind
    text status
    text created_by FK
  }
  LEDGER_MONTH_SPLITS {
    text id PK
    text commute_id FK
    text period
    integer cost_rupees
    text method
  }
  PAYMENT_HANDLES {
    text user_id PK
    text kind PK
    text value
  }
```

One `notifications` table is both the outbox and the in-app feed. A row is one event for one person and holds ids and numbers only, never message text. Per-device delivery rows are created at the first send, because a person's devices can change between the event and the send. A chat thread is one row per pair of people, with each side's read marker. Messages are ordered by an autoincrement sequence that is never reused, so it works as both the paging cursor and the polling cursor. Quick replies and system lines are stored as codes and rendered in the reader's language. A chat report keeps a copy of the reported message and deliberately has no foreign key to the thread or message, because both are deleted when the chat expires while the report lives on.

Ledger entries are append-only, and the database enforces it. One trigger blocks deletes. Another allows only one kind of update: a pending entry becoming confirmed or disputed, by the person in it who did not write it, with nothing else changed. Check constraints tie each kind to its shape: only a settlement has a payment method, a ride share always has a month, and a dispute is always answered by the other party.

## State machines

### Booking (and standing seat)

```mermaid
stateDiagram-v2
  [*] --> pending: rider requests
  [*] --> accepted: auto-accept with a free seat
  pending --> accepted: driver accepts while a seat is free
  pending --> declined: driver declines, or the ride fills
  pending --> cancelled: rider withdraws, or ride cancelled
  accepted --> cancelled: either side cancels or skips the day
  declined --> [*]
  cancelled --> [*]
  accepted --> [*]: ride leaves
```

A standing seat uses the same four states. Accepting it books the rider onto every upcoming ride of the commute that has a free seat, and the daily job books later days as rides are generated. If no day has room, the acceptance is refused and the standing seat stays pending. Skipping a day cancels that day's booking and leaves the standing seat in place. A block, leaving a route group, or being removed from one also cancels bookings, recorded as cancelled by the system or by the side that left.

### Ride

```mermaid
stateDiagram-v2
  [*] --> scheduled: posted, or generated from a commute
  scheduled --> cancelled: driver cancels, or the commute ends
  scheduled --> departed: departure time passes
  departed --> charged: daily job, two hours after departure
  cancelled --> [*]
  charged --> [*]
```

Only `scheduled` and `cancelled` are stored. `departed` is worked out from the departure time on every read, so a late job never shows a stale state. `charged` is a timestamp on the ride, set in the same batch that writes its ride-share entries (or set with nothing owed when no amount applies). A commute itself has two states, `active` and `ended`; ending it cancels its upcoming rides and tells each rider once.

### Ledger entry

```mermaid
stateDiagram-v2
  [*] --> pending: entry that favours its writer
  [*] --> confirmed: entry that costs its writer, or an app ride share
  pending --> confirmed: other party confirms
  pending --> disputed: other party disputes
  confirmed --> [*]
  disputed --> [*]
```

"I sent you Rs X" and "you owe me Rs X" wait for the other person. "I received Rs X" and "I owe you Rs X" stand at once. Ride shares that the app writes after a ride stand at once; a month split that the driver writes waits for each rider. Balances count confirmed entries only. A disputed entry counts nowhere and can't be reopened; the right amount is recorded as a new entry.

Route group join requests follow a simpler path: `pending`, then `accepted`, `declined` or `withdrawn`.

## Sign-in

```mermaid
sequenceDiagram
  participant A as App
  participant W as Worker
  participant DB as D1
  participant M as Resend
  A->>W: POST email start
  W->>DB: guarded insert of a hashed code, within limits
  W->>M: send the 6-digit code
  M-->>A: code arrives by email
  A->>W: POST email verify with the code
  W->>DB: count the attempt, then consume the code once
  alt work domain on the allow-list
    W->>DB: create or find user as ACTIVE
  else personal email
    W->>DB: create or find user as PENDING_APPROVAL
  end
  W->>DB: store the hash of a new session token
  alt native app
    W-->>A: token in the body, kept in the OS secure store
  else web build
    W-->>A: HttpOnly Secure cookie, never visible to scripts
  end
```

Codes are short-lived and stored only as an HMAC bound to their challenge, so a stored hash is useless for any other challenge. A new code replaces older ones. Cooldowns and hourly caps are checked inside the insert that creates the code, attempts are counted with an atomic update before the code is compared, and a code is consumed by a conditional update, so parallel verifies with the right code produce exactly one session. Sessions are 256-bit opaque tokens stored as SHA-256 hashes with a sliding expiry. A suspended account is refused on its next request. Writes made with the web cookie must also come from an allowed origin.

## Notifications

```mermaid
flowchart LR
  Change["Write request"] --> Batch["One D1 batch<br/>change and event row"]
  Batch --> Resp["Response sent"]
  Resp --> Wake["waitUntil"]
  Wake --> Deliver["Lease due events<br/>one row per device"]
  Cron["Cron, every 5 minutes"] --> Deliver
  Deliver --> ExpoPush["Expo Push"]
  ExpoPush -->|"ok"| Sent["Sent, receipt checked later"]
  ExpoPush -->|"temporary failure"| Retry["Back off and retry"]
  ExpoPush -->|"device not registered"| Drop["Remove the token"]
```

A delivery run leases a set of due events with one conditional update, so a cron run and a post-request run never send the same one, and a run that dies leaves a lease that expires. Failed sends are retried with growing backoff and marked failed after a fixed number of attempts. Push receipts are read later, and tokens for uninstalled apps are removed. Before sending, the event is checked again: a push is dropped if the person is no longer active, has left the group a money event is about, is now blocked with the person who caused it, or if the token has moved to another account. Push text is written on the server in the language the device registered (English, Urdu or Roman Urdu). A chat push is written only if the other person has not looked at the thread in the last 45 seconds, which avoids a double ping while someone is reading (the open thread polls every few seconds instead). Old notifications are deleted by the daily job.

Email notifications and Live Activity pushes are planned as further adapters behind the same outbox.

## Scheduled jobs

```mermaid
flowchart TD
  Daily["Daily trigger<br/>02:00 Pakistan time"] --> Rides["Generate rides 14 days ahead<br/>and book standing seats"]
  Rides --> Prune["Delete old notifications"]
  Prune --> Chat["Delete expired chat messages<br/>and report copies"]
  Chat --> Charge["Charge rides that left<br/>at least 2 hours ago"]
  Charge --> Months["Close monthly fuel shares<br/>on the 1st"]
  Months --> Statements["Send monthly statements"]
  Statements --> Push["Deliver the outbox"]
  Every5["Every 5 minutes"] --> Push
  Push --> Receipts["Check push receipts"]
```

Every job is idempotent and works in chunks, so a late, repeated or overlapping run is harmless, and one job failing never stops the next. Ride generation reads which days already have a ride and inserts only the missing ones, guarded by a unique index on commute and date. Charging names each entry after its booking, so a repeated run writes each charge once. The monthly close splits a monthly amount by the days each rider rode, in whole rupees that add up exactly: everyone gets the floor of their share, and the leftover rupees go to the largest remainders, with ties broken by user id so the result doesn't depend on row order.

## Mobile app structure

```mermaid
flowchart TD
  Root["Root stack"] --> Onb["First launch"]
  Root --> Tabs["Tabs"]
  Onb --> Lang["Language"]
  Lang --> SignIn["Email code"]
  SignIn --> About["About you<br/>one question per screen"]
  SignIn --> Waiting["Waiting for approval"]
  About --> Office["Your office group"]
  Tabs --> Today["Today"]
  Tabs --> Groups["Groups"]
  Tabs --> ChatTab["Chat"]
  Tabs --> Profile["Profile"]
  Today --> Search["Search and results"]
  Search --> Ride["Ride detail<br/>and pickup picker"]
  Ride --> Sent["Request sent"]
  Today --> RideDay["Ride day"]
  Today --> Offer["Offer a ride"]
  Today --> Week["Your week"]
  Groups --> Group["Group page"]
  Group --> Balances["Balances and Pay sheet"]
  Group --> Fuel["Monthly fuel share"]
  Groups --> FindGroups["Find groups"]
  Groups --> NewGroup["New group and invite"]
  ChatTab --> Thread["Chat thread"]
  Profile --> Settings["Settings"]
  Profile --> Vehicles["Vehicles"]
```

Routes are files under the app's routes folder (Expo Router). iOS uses the system tab bar, and Android and web use a custom tab bar with press-and-slide. Visited tabs stay mounted, so scroll position and state survive tab switches. Invite links open a preview page that can be seen before signing in (a women-only group's preview shows nothing to a signed-out visitor); joining needs an account, and a signed-out visitor is brought back to the invite after signing in.

The rest of the app is organised in layers:

- Components are grouped by area: today, ride, map, groups, chat, money, profile, onboarding, motion and navigation, plus a small set of shared primitives.
- The data layer has one facade per area (rides, groups, chat, money). Each facade exposes typed calls in the API's shapes. In development builds, the facades that are not wired yet answer from a sample module with clearly invented people and places. That module is loaded only inside a development-only branch, so the bundler drops it from production builds. A production build that reaches an unwired facade behaves like a lost connection and shows the offline state, never invented data.
- A small API client adds the bearer token on phones (kept in the OS keychain or keystore) or relies on the cookie on web, and turns problem+json errors into typed errors with their codes.
- Theme tokens (colour, type, spacing, radius, motion) come from one place, with light and dark palettes. The theme follows the system by default and can be overridden in Settings.
- A widgets facade wraps the native widget and Live Activity modules. On web and in Expo Go its calls do nothing instead of crashing.

The pickup picker keeps the pin fixed in the centre while the rider moves the map underneath. The pin lifts while the map moves and drops when it settles. Within about 40 m of a curated spot on the ride it snaps to that spot. Further away, a custom point is allowed if it is within 500 m of the driver's route, and the label names the nearest spot ("80 m from Spot 2"), so no reverse-geocoding call is needed. The API returns the same reach line the booking will be checked against, so the app classifies a point exactly as the server will. People who can't drag a map can pick from a list of nearby spots instead. When no Maps key is configured, the same screens draw an illustrated, theme-aware map.

## Localisation

The app ships in English, Urdu (Nastaliq script, right to left) and Roman Urdu (Latin script, left to right). The language is chosen on the first screen, with the device language as the suggestion, and can be changed in Settings.

- All user-facing text is in a typed message catalogue, one module per area, with English, Urdu and Roman Urdu in the same file. Message keys are a TypeScript union, so a typo is a compile error. A missing translation falls back to English and logs a warning in development.
- Messages support plural variants and gendered first-person variants. The app knows only the viewer's own gender, so text about another person is written so the verb doesn't mark gender.
- Switching to Urdu mirrors the layout and flips directional icons. Maps, number plates, times, prices and phone numbers don't flip. Numbers always use western digits and are wrapped in Unicode isolates, so they read left to right inside Urdu sentences.
- Latin text is set in Figtree and Urdu in Noto Nastaliq Urdu, with a taller line height and a minimum body size. The Nastaliq font is loaded only when Urdu is chosen, so English and Roman Urdu users on low-end phones don't pay for it.
- Chat quick replies and system lines are stored as codes and drawn in each reader's language. Free-text messages are shown as typed.
- The server writes push text in the language registered with each device.
- A catalogue check script fails if any string is empty, if a key that exists in English is missing in Urdu or Roman Urdu, or if placeholders differ between languages.

## Deployment (planned)

Nothing has been deployed yet. The configuration for production is in place, and this is the intended shape:

```mermaid
flowchart LR
  subgraph Build["Build"]
    Export["Expo web export"]
    EAS["EAS Build in the cloud<br/>iOS and Android"]
  end
  subgraph Prod["Cloudflare production"]
    W["One Worker<br/>API and web app"]
    D[("D1 database")]
    C["Cron Triggers"]
    S["Worker secrets"]
  end
  Export -->|"static assets"| W
  Migr["Drizzle SQL migrations"] -->|"applied with Wrangler"| D
  W --> D
  C --> W
  S --> W
  EAS --> Stores["App Store and<br/>Google Play"]
```

One Worker serves both the web app (as static assets) and the API on the same origin, so the web session cookie is first-party. API paths reach the Worker code first, and every other path falls back to the single-page app. Schema changes are versioned SQL migrations generated by Drizzle and applied with Wrangler. Secrets are set as Worker secrets and are never in configuration files or the repository. Phone builds run on EAS Build in the cloud, with development, preview and production profiles, so no local Xcode or Android Studio is needed. The native `ios` and `android` folders are generated at build time and never committed.

## Repository layout

The private repository is a single TypeScript repository with two apps, each installed separately:

- `apps/api` holds the Worker. Its source has the entry point and app composition, the scheduled jobs, the database layer (Drizzle schema, batch and guarded-insert helpers, seed data), shared libraries (geometry, time, phone numbers, paging, errors), the mail and Google Maps clients, middleware, one folder per feature module, and the policy module. Alongside it are the SQL migrations and the test suite.
- `apps/mobile` holds the Expo app: routes, components grouped by area, the data facades, the i18n catalogue, the API client, theme tokens, widget and Live Activity layouts, assets (fonts, Lottie animations and their credits) and a script that checks the message catalogue.
- `docs` holds the architecture decision records, the build plan, competitor and UX research, and screenshots.
- The product brief sits at the root.
