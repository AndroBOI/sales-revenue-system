# Sales Revenue System

A desktop app for recording business revenue and expenses, tracking profit, and reviewing financial performance over time. It runs locally with Electron and stores data in SQLite.

## Features

- Daily revenue entries with notes and categorized expenses
- Everyday, one-time, and date-range expenses
- Fixed expenses that are prorated across their active date range
- Dashboard with revenue, expense, profit, and trend summaries
- Daily, weekly, monthly, and yearly analytics with charts
- Entry history and exportable reports (PDF)
- Manage fixed expenses and corporate tax settings
- Local database storage; no separate API server is required

## Tech stack

- **Desktop:** Electron 40
- **Frontend:** React 19, TypeScript, Vite 7, React Router
- **Styling and UI:** Tailwind CSS 4, Radix UI, shadcn-style components, Lucide
- **Charts:** Recharts
- **Local database:** SQLite with `better-sqlite3`
- **Build and packaging:** electron-builder

## Project structure

```text
src/       React application, pages, components, and UI helpers
electron/  Electron main process, preload bridge, and database seed script
build/     Packaging assets
```

The app pages are Dashboard, Analytics, Entry, History, Settings, and Export. The Electron main process owns database access and exposes selected operations to the frontend through the preload bridge.
