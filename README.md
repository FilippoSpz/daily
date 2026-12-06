# Daily

A personal day manager that I use every day. It keeps work and training schedules aligned with Google Calendar and tracks tasks, reminders, meals, gym sessions and spending in one place. It runs as a web app, a phone view, a Windows desktop widget and a taskbar companion.

This repository is a showcase: it describes the project and the engineering behind it. The source lives in two private repositories.

## What it does

| Module | What it does |
|---|---|
| Calendar | Schedule rules (work hours, gym, karate, pay days, local holidays) generate events. A reconciliation step syncs them with Google Calendar. |
| Tasks | A to-do list with optional due date and priority. Done items stay in history. |
| Reminders | Web Push notifications to the phone, driven by a cron that fires every minute. |
| Diet | Meal log with calories and protein per food. A personal food library learns portions ("my flatbread weighs 90 g") and recalculates past meals. Meals typed without numbers get an estimate from a free model hosted on the same platform, and are flagged until verified. |
| Gym and activities | Editable training program, per-day interval timers, session history and progress charts. Activities outside the program (karate, running) feed the daily calorie balance. |
| Spending | Movements in cents, categories, fixed costs, purchase planning, savings goals, a month forecast, import from bank exports. |
| Home and PC | Light scenes, weather, and a remote view of the PC screen with clipboard handoff from the phone. |

## Architecture

```mermaid
flowchart LR
  subgraph Clients
    W[Web app, PWA]
    P[Phone view and iOS app]
    D[Desktop widget, Tauri]
    T[Taskbar companion, Windows]
  end
  subgraph Cloudflare
    API[Worker, Hono API]
    DB[(D1, SQLite)]
    DO[Durable Objects]
    CR[Cron, every minute]
    MCP[MCP server]
  end
  G[Google Calendar]
  W --> API
  P --> API
  D --> API
  API --> DB
  CR --> API
  API <--> G
  MCP --> API
  T -- bridge service --> DO
  DO --> API
```

- One Worker serves the API, the static app and the MCP endpoint. D1 holds the data. Migrations are numbered SQL files (23 so far).
- A cron runs every minute: notifications on every tick, Google sync and the events cache every 10 minutes.
- Durable Objects hold a live channel between the PC and the web app, so the PC screen is reachable from outside home without opening a port.
- The MCP server exposes 40 tools (events, tasks, meals, gym, spending). The same tools are callable over an authenticated admin route when MCP is not available.

## Stack

- Server: TypeScript, Cloudflare Workers, D1, Durable Objects, KV, Hono.
- Web: Svelte 5, Vite, PWA with a service worker, Web Push (VAPID).
- Auth: passkeys (WebAuthn) for login, OAuth for the MCP connector, Google OAuth tokens stored encrypted.
- Desktop: Tauri 2 (Rust) for the widget and the second-screen window.
- Phone: native iOS shell in Swift (web view, home-screen widgets, timer Live Activity).
- Taskbar companion: a modded Windows taskbar widget (C++) and a Windows service (C#) that reports PC state, relays the screen channel and receives clipboard text.
- Tests: Vitest.

## Engineering choices

- **Sync that does not fight the user.** The reconciler writes only the events it owns. Events edited on the phone stay edited, deleted ones do not come back, and pre-existing events are not duplicated. A dry-run mode shows what a sync would change before it writes.
- **Rules as pure functions.** Schedules, holidays, recurrence, diet math, spending sums and notification timing live in a shared module with no I/O. That is why they are easy to test: the suite has 46 test files covering schedule rules, reconciliation, recurrence, diet, foods, gym timers, spending import, notifications and the PC bridge.
- **Money as integers.** All amounts are stored in cents.
- **Security by default.** The Worker runs first on every request and adds security headers. The API is gated behind passkey sessions, secrets live in Worker secrets, and the PC bridge authenticates with a derived key.
- **No inbound ports.** The PC opens an outbound WebSocket to the Worker. Video and audio go peer to peer between PC and phone.
- **Free tiers only.** Hosting, database, push and the estimation model all fit in free plans.

## CI and releases

Two GitHub Actions workflows:

- Desktop widget: on changes under `desktop/`, a Windows runner compiles the Tauri app. Pull requests only build. A push to main also publishes the installer as a numbered GitHub release.
- iPhone app: a macOS runner generates the Xcode project and builds an unsigned IPA, which is signed on the device and installed by sideloading.

Worker deploys and remote database migrations are run manually.

## Layout, in outline

```
src/shared   pure rules: schedule, reconcile, diet, spending, notify
src/worker   API, sync, push, auth, MCP tools, Durable Objects
src/web      Svelte app
desktop      Tauri widget
ios          Swift app and widgets
migrations   numbered D1 schema changes
test         Vitest suites
```

## Status

In daily use since November 2026. The taskbar companion runs only on my own PC.

The source is private and available on request.
