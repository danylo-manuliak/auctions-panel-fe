# Auctions Panel — Frontend

Web panel for an internal platform of a car import company that works with European B2B car auctions: Alcopa Auction, AUTO1, Ayvens Carmarket, Athlon Car Plaza, VPauto and Fraikin Ventes VO.

The main feature is **remote auction sessions**: the auction website runs in a headless browser on the server and is streamed to this app over **WebRTC**. The user sees it as a live video in a tab and controls it with the mouse and keyboard, without ever seeing the account password, with forbidden pages and "Buy" buttons locked according to their access status. Around it the panel provides user groups and access management, session monitoring and an audit log, notifications and reminders, a client CRM, training materials and the company's working tools: customs calculator, VIN analytics, orders, purchases, stock, car pipeline and balances.

Backend and browser worker: [auctions-panel-be](https://github.com/danylo-manuliak/auctions-panel-be)

## Features

### Remote auction sessions
- **Session tabs**: one tab for each auction account, like browser tabs above the stream. Tabs are personal, survive a page reload and are restored after login
- **Request-scoped signaling**: each tab asks the server to join an account with its own `requestId` and then listens only to its own `sessionId`, so answers never get mixed up when several tabs connect at once
- **WebRTC viewer**: `RTCPeerConnection` with Socket.IO signaling, a VP8 video track from the browser worker and a `DataChannel` for input. STUN/TURN servers come from env (TURN helps in corporate networks and Firefox)
- **Fits the screen**: the remote browser opens at the size of the stream area (window minus the tab bar), so the video fills it without empty bars
- **Remote control**: mouse move, down/up, wheel and key down/up are captured on the `<video>`; coordinates are normalized to 0–1, mouse move and wheel are throttled, and events go to the worker over the DataChannel
- Connection status for each tab (connecting / ready / error / ended) and a reason when a session ends

### Users and access (Admin and SuperAdmin)
- **Workers**: users table with role and status filters, create/edit, employee "control card" (contract, deposit, admin comment, group, activity)
- **Access status**: read only / purchases / purchases + sales / purchases without sales, block with a reason
- **Personal access**: deny particular group accounts to one user
- **User groups**: list, details page, create/edit (name, administrator, session limit, whether accounts are shown, whether the GA can deny accounts and manage rules), members panel
- **Access tree** for a group: auction groups → auctions → accounts, showing what comes from the group and what does not work because a parent level is off
- **Auction settings**: forbidden routes (address, path or `*` pattern), forbidden elements (CSS selectors), allowed pages list
- **Global settings** (SuperAdmin): inactivity timeout, global session limit, users per session, log and history retention, stream FPS, frame quality and bitrate, logging level
- Pages are protected by role on the client too (`RoleRoute`); the backend checks the same rules

### Monitoring
- **Session logs**: all actions, forbidden actions and incidents, with readable event labels
- **Audit log**: logins, logouts and administrators' changes

### Notifications
- Live notifications over Socket.IO, list with read state, settings by type and channel
- **Auction end reminders**: create a reminder for a lot (what ends, when, how early to remind) and manage the list

### CRM and company tools
- **Clients**: client cards (name, phone, city, what they are looking for, comments) with a purchase stage pipeline, search and the responsible manager
- **Responsible managers** for clients from the company database, which decides who sees whose processes and balances
- **Customs calculator**: brand → model → type → year from the customs value tables, import and final cost forms, cost breakdown (duty, excise, VAT, broker fee) in EUR and USD; **import of sold cars** with an option to update existing records
- **Analytics by VIN**: charts (MUI X Charts) for price over time, mileage vs price, price distribution, sales volume, trends, day-of-week activity, auction types and countries
- **Inventory**: car cards with photo upload, add/edit forms, details dialog, statuses
- **Purchases**: won cars with a "sell" action, **Orders**, **Processes** (car pipeline with stage dates), **Balances** (client debts by currency)
- **Training** materials and **information** pages

### Auth & UX
- Login with **Cloudflare Turnstile**, form validation with react-hook-form + zod
- Auth through `httpOnly` cookies (`withCredentials`), protected, guest and role routes, password reset by link
- API address set from env, so moving to another server needs no code changes
- Responsive layout (MUI)

## Tech stack

React 19 · TypeScript · Vite · React Router · TanStack Query · Zustand · MUI (Material, Data Grid, Charts) · Tailwind CSS · Socket.IO client · WebRTC · react-hook-form · zod · axios · Day.js · Husky

## Project structure

Feature-based structure, in the spirit of Feature-Sliced Design:

```
src/
  app/        router, ProtectedRoute / GuestRoute / RoleRoute
  pages/      route pages (auctions, session, workers, user groups, clients, settings,
              analytics, calculation, inventory, purchases, processes, balances, ...)
  features/   auth, sessions, auctions, accounts, user-groups, groups, Workers, settings,
              notifications, crm-clients, trainings, information, all-actions, profile
              └─ each has model/ (API, hooks, stores, types) and ui/
  shared/     http client and sockets, hooks, UI kit, constants, utils
```

## Routes

| Route | Page | Access |
|---|---|---|
| `/login` | Login | guest |
| `/auctions` | Auctions and accounts, start a session | all |
| `/session/:accountId` | Remote session tabs | all |
| `/favorites` | Favorite accounts | all |
| `/clients` | Client CRM | all |
| `/workers` | Users | Admin, SuperAdmin |
| `/user-groups` | User groups and access | Admin, SuperAdmin |
| `/logs` | Session logs, incidents, audit | Admin, SuperAdmin |
| `/settings` | Settings (tabs by role) | all |
| `/notifications/list` | Notifications and reminders | all |
| `/learning`, `/info` | Training, information | all |
| `/accounting` | Customs calculator | all |
| `/analytics` | VIN analytics | all |
| `/purchases`, `/orders`, `/inventory`, `/processes`, `/balances` | Company operations | all |
| `/me` | Profile | all |

## Getting started

```bash
npm install
cp .env.example .env   # fill in the values
npm run dev            # http://localhost:5173
```

| Variable | Description |
|---|---|
| `VITE_API_URL` | Backend address (API and sockets), default `http://localhost:8000` |
| `VITE_TURNSTILE_SITE_KEY` | Cloudflare Turnstile site key |
| `VITE_STUN_URLS`, `VITE_TURN_URLS` | STUN/TURN servers, comma-separated |
| `VITE_TURN_USERNAME`, `VITE_TURN_CREDENTIAL` | TURN credentials |

## Scripts

- `npm run dev`: dev server
- `npm run build`: type-check and production build
- `npm run lint`: ESLint (with Husky pre-commit hooks)

Deployment: a GitHub Actions workflow builds the app on the VPS and reloads nginx on every push to `main`.
