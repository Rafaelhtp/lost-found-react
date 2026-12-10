# Lost & Found (React)

![React 19](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=white)
![Vitest](https://img.shields.io/badge/Tested_with-Vitest-6E9F18?logo=vitest&logoColor=white)
![Line Coverage 100%](https://img.shields.io/badge/Line_Coverage-100%25-brightgreen)

A single-page web app for reporting and finding lost and found items. Users sign up, post reports of items they lost or found, track them until they are resolved, and browse other users. All data comes from the [Delcom Open API](https://open-api.delcom.org).

**[Live Demo](https://your-vercel-url.vercel.app)**

---

## Features

- **Authentication**: register, log in and log out with a token-based session.
- **Lost & found reports (full CRUD)**
  - Create a report marked as *lost* or *found*.
  - List reports with search, filters (lost / found / completed / mine) and summary stats.
  - View a report's detail page.
  - Edit a report and mark it as completed.
  - Delete a report.
- **Cover image**: upload or replace a report's cover photo (`ChangeCoverModal`).
- **Users**: browse the list of registered users (`UsersPage`).
- **Profile**: update name and email, change profile photo and change password (`ProfilePage`).

## Tech Stack & API

| Layer | Tools |
| --- | --- |
| UI | React 19, Tailwind CSS 4, Tabler Icons, SweetAlert2 |
| State | Redux Toolkit, React Redux |
| Routing | React Router 7 (lazy-loaded protected routes) |
| Build | Vite 8, Bun |
| Testing | Vitest, React Testing Library, jsdom, V8 coverage |
| API | REST: [`open-api.delcom.org`](https://open-api.delcom.org) (`/api/v1`) |

## Screenshots

<!--
  To add screenshots, save these three files in docs/screenshots/:
    login.png  -> login page
    home.png   -> report list (home)
    detail.png -> report detail
  Recommended width: 1280 px. These images live outside public/ so they are not bundled into dist/.
-->

| Login | Report list | Report detail |
| :---: | :---: | :---: |
| ![Login page](docs/screenshots/login.png) | ![Report list](docs/screenshots/home.png) | ![Report detail](docs/screenshots/detail.png) |
| Sign in to start reporting items. | Search, filter and track all reports. | Full report with cover image and actions. |

## Getting Started

### Prerequisites

- [Bun](https://bun.sh) 1.x. Bun is the only package manager for this repo: `bun.lock` is the single lockfile.

### Installation

```bash
git clone https://github.com/Rafaelhtp/lost-found-react.git
cd lost-found-react
bun install
cp .env.example .env
```

### Environment Variables

| Variable | Required | Default | Purpose |
| --- | --- | --- | --- |
| `DELCOM_BASEURL` | Recommended | `https://open-api.delcom.org/api/v1` | Base URL of the Delcom API. |
| `APP_PORT` | No | `3000` | Port for `bun run dev` and `bun run preview`. |

`DELCOM_BASEURL` does **not** use the `VITE_` prefix. `vite.config.js` reads it with `loadEnv(mode, cwd, "")` from `.env` files or the shell environment. At build time it injects the value into the bundle as the global constant `DELCOM_BASEURL` through Vite's `define` option. If the variable is not set, the app uses the default URL above.

### Commands

| Command | Description |
| --- | --- |
| `bun install` | Install dependencies. |
| `bun run dev` | Start the Vite dev server at `http://localhost:3000`. |
| `bun run test` | Run all unit and integration tests once. |
| `bun run test:coverage` | Run the tests with a V8 coverage report (`coverage/`). |
| `bun run build` | Build the production bundle into `dist/`. |
| `bun run preview` | Serve the production build locally. |

## Project Structure

```text
src/
├── components/          # Shared UI (Avatar, TextField)
├── features/
│   ├── auth/            # Login, register, auth layout, auth state
│   ├── lost-founds/     # Home, detail, add/edit/cover modals, navbar, sidebar
│   └── users/           # Users list and profile pages
├── helpers/             # API fetch wrapper and formatting utilities
├── hooks/               # useInput
├── App.jsx              # Routes
└── store.js             # Redux store
```

Each feature contains its own `api/`, `states/` (actions and reducer) and `pages/`. Test files (`*.test.js(x)`) sit next to the code they test.

## Quality & CI/CD

- **Testing**: 315 tests pass with **100% line coverage** (Vitest + React Testing Library).
- **CI/CD pipeline**: a Jenkins pipeline ([`Jenkinsfile`](Jenkinsfile)) installs dependencies with Bun, runs the tests with coverage, scans for HIGH/CRITICAL vulnerabilities with **Trivy**, sends the analysis to **SonarQube** and must pass its **Quality Gate** before it packages and deploys the app.
- **Web quality**: performance and accessibility were tuned from **Lighthouse** and **axe-core** audits. The app lazy-loads routes, splits vendor chunks, loads CSS without blocking rendering, connects to the API early and uses semantic landmarks.

## Deployment (Vercel)

[`vercel.json`](vercel.json) rewrites every route to `index.html`, so React Router deep links such as `/lost-founds/:id` work after a page refresh. It also sets long-term caching for `/assets/*` and basic security headers.

| Setting | Value |
| --- | --- |
| Framework Preset | Vite |
| Install Command | `bun install` |
| Build Command | `bun run build` |
| Output Directory | `dist` |
| Environment Variable | `DELCOM_BASEURL` = `https://open-api.delcom.org/api/v1` |
