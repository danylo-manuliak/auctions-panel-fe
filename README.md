# Auctions Panel — Frontend

Web panel for an internal platform of a car import company that works with European B2B car auctions (Alcopa Auction, AUTO1, Ayvens Carmarket).

The main feature is **remote auction sessions**: the auction website runs in a headless browser on the server and is streamed to this app over **WebRTC**. The user sees it as a live video and controls it with the mouse and keyboard, without ever seeing the account password, with forbidden pages and "Buy" buttons locked according to their rights. Around it the panel provides user and group management, session monitoring, notifications, training materials and the company's working tools: customs calculator, VIN analytics, orders, purchases, stock and balances.

Backend and browser worker: [auctions-panel-be](https://github.com/danylo-manuliak/auctions-panel-be)

## Features

### Remote auction sessions
- **WebRTC viewer**: `RTCPeerConnection` with Socket.IO signaling through the API, a VP8 video track from the browser worker, and a `DataChannel` for input
- **Remote control**: mouse move, down/up, wheel and key down/up are captured on the `<video>` element; coordinates are normalized to 0–1 (independent of screen size), mouse move and wheel are throttled, and events go to the worker over the DataChannel
- **Several sessions at once** with a session list and menu; they come back after a page reload (`useRestoreSessions`)
- **Leak protection**: if a different user logs in in the same tab, all old WebRTC connections are closed before new ones open
- Account picker and favorite accounts for quick start; session finish and exit dialogs

### Administration (by role)
- **Workers**: users table with role and status filters, pagination, create/edit, block/deactivate and an employee "control card" (group, managed group, activity, status)
- **Settings**, tabs shown by role:
  - global settings (SuperAdmin): inactivity timeout, session limits, logging policy
  - user settings (everyone)
  - notification settings (Admin+)
  - group settings (Admin+): members, auctions, account access, limits
  - auction settings (Admin+): allowed/forbidden paths, forbidden selectors, "buy action" selectors, assigned users
- **Logs (dispatcher)**: all session actions, forbidden actions and incidents

### Notifications
- Live notifications over a separate Socket.IO namespace
- Notification list with read state, settings by type and channel

### Training & information
- Training materials (create, edit, publish, images, visibility by group/role)
- Information pages

### Company tools
- **Customs calculator**: brand → model → type → year from the customs value tables, import and final cost forms, full cost breakdown (duty, excise, VAT, broker fee) in EUR and USD; customs tables and sold cars archive
- **Analytics by VIN**: charts (MUI X Charts) for price over time, mileage vs price, price distribution, sales volume, trends, day-of-week activity, auction types and countries
- **Purchases**: won cars, their status and totals
- **Orders**, **Inventory** (cars in stock), **Processes** (car pipeline and documents), **Balances** (client debts by currency)

### Auth & UX
- Login with **Cloudflare Turnstile**, form validation with react-hook-form + zod
- Auth through `httpOnly` cookies (`withCredentials`), protected and guest routes, password reset by link
- Responsive layout (MUI) and loaders

## Tech stack

React 19 · TypeScript · Vite · React Router · TanStack Query · Zustand · MUI (Material, Data Grid, Charts) · Tailwind CSS · Socket.IO client · WebRTC · react-hook-form · zod · axios · Day.js · Husky

## Project structure

Feature-based structure, in the spirit of Feature-Sliced Design:

```
src/
  app/        router, ProtectedRoute / GuestRoute
  pages/      route pages (auctions, session, workers, settings, analytics, calculation, ...)
  features/   auth, sessions, auctions, accounts, groups, Workers, settings,
              notifications, trainings, information, all-actions, profile
              └─ each has model/ (API, hooks, stores, types) and ui/
  shared/     http client and sockets, hooks, UI kit, constants, utils
```

## Routes

| Route | Page |
|---|---|
| `/login` | Login |
| `/auctions` | Auctions and accounts, start a session |
| `/session/:sessionId?` | Remote session viewer |
| `/favorites` | Favorite accounts |
| `/workers` | Users (admin) |
| `/settings` | Settings |
| `/logs` | Session logs and incidents |
| `/notifications/list` | Notifications |
| `/learning`, `/info` | Training, information |
| `/accounting` | Customs calculator |
| `/analytics` | VIN analytics |
| `/purchases`, `/orders`, `/inventory`, `/processes`, `/balances` | Company operations |
| `/me` | Profile |

## Getting started

```bash
npm install
echo "VITE_TURNSTILE_SITE_KEY=<your site key>" > .env
npm run dev   # http://localhost:5173
```

The API and socket URLs are set in `src/shared/http/index.ts`; by default they point to `http://localhost:8000`.

| Variable | Description |
|---|---|
| `VITE_TURNSTILE_SITE_KEY` | Cloudflare Turnstile site key |

## Scripts

- `npm run dev`: dev server
- `npm run build`: type-check and production build
- `npm run lint`: ESLint (with Husky pre-commit hooks)

Deployment: a GitHub Actions workflow builds the app on the VPS and reloads nginx on every push to `main`.
