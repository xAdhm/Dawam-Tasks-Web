# Dawam (frontend: dawam-web)

Dawam (دوام, "continuity") is Adham's personal task and habit tracker. It's his flagship portfolio project and it's live.

- Live: https://dawam-tasks.vercel.app
- This repo: xAdhm/Dawam-Tasks-Web (Next.js frontend, deployed on Vercel)
- Backend repo: xAdhm/Dawam-Tasks-Backend (Spring Boot API, Docker on Render, https://dawam-api.onrender.com)
- Auth + Postgres: Supabase (same project for frontend and backend)

This file was written from the chat where all of the current code was built. If something here doesn't match the code, trust the code and tell Adham what was different.

## Working with Adham

- Keep responses short and direct. No em dashes.
- One step at a time. Give one step, then wait for him to report back.
- Do only what he asks. If something else seems needed, ask first.
- Read the relevant files before proposing a fix. Never guess at a cause. If a fix is a guess, say so plainly.
- When there are real options (like two ways to handle timezones), lay them out and let him choose. Don't pick for him.
- Edit files directly. After a change, say which files changed and what to test.
- He runs and tests the app himself. Don't start dev servers or run long chains of terminal commands unless he asks.
- Commit or push only when he asks. Before any push, run `git status` and make sure no secrets (`.env.local`, keys, passwords) are staged.
- Anything public-facing (README, LinkedIn, copy on the site) should be polished.
- He develops on macOS (moved from a Windows PC in Dec 2026).

## Stack

- Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS 4
- Supabase Auth via `@supabase/ssr` and `@supabase/supabase-js` (cookie sessions)
- `@dnd-kit` (core, sortable, utilities) for drag and drop
- `next-themes`, `next/font/google` (Nunito for the wordmark, Geist for the UI)
- No database or ORM here. All task data comes from the Spring Boot backend.

Env (`.env.local`, never committed): `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY`, `NEXT_PUBLIC_API_BASE_URL` (falls back to `http://localhost:8080`).

Scripts: `npm run dev`, `npm run build`, `npm run lint`.

## Routes

- `/` : `LandingPage` if logged out, `TodayView` if logged in (server component fetches sections and tasks)
- `/login`, `/signup` : split layouts (visuals left, form right). Login has 1 visual, signup has 3. Example content is generic, not religious.
- `/auth/confirm` : email confirmation route handler, handles both `code` and `token_hash`
- `/forgot-password`, `/reset-password`
- `/calendar` : server component only checks auth and passes `token` and `displayName` to `CalendarView`, which fetches on the client
- `/settings` : display name, email, password (email and password changes require the current password)
- `/feedback` : bug / suggestion / other, inserted straight into the Supabase `feedback` table (RLS plus `GRANT INSERT, SELECT ... TO authenticated`)

`middleware.ts` only refreshes the session. It does not protect routes, so every authenticated page needs its own auth check.

## Key files

- `src/lib/api/client.ts` : typed wrapper for every backend call. Sends `Authorization: Bearer <supabase access token>`. Throws a plain `Error("API error <status>: <body>")`.
- `src/lib/api/types.ts` : mirrors the backend DTOs exactly (`Section`, `Task`, `TaskType`, `Frequency`, `DayOfWeek`)
- `src/lib/dueDate.ts` : urgency labels (minutes, hours, days). Overdue by under 24h shows "Overdue today", otherwise "Nd overdue". `parseDue` reads the API's `dueDate` as UTC.
- `src/components/TodayView.tsx` : main view. Greeting is "Hey, {displayName}".
- `src/components/AddTaskForm.tsx` : modal (bottom sheet on mobile via `items-end`, centered on desktop via `sm:items-center`)
- `src/components/DateTimePicker.tsx` : custom picker (see Time rules)
- `src/components/CalendarView.tsx` : month and week views, overdue highlighting, day panel with toggle
- `src/components/Sidebar.tsx`, TopBar : collapsible sidebar (see Layout)
- `src/app/icon.svg` : favicon (Dal logo, transparent). `public/og_image.png` : OG/Twitter image.

## Time rules (important)

The model: the user picks a time in their local timezone, it's stored in UTC, and it's shown back in their local timezone.

- Sending: `DateTimePicker` builds a local `Date`, then emits `localDate.toISOString().slice(0, 19)`. That's UTC with no `Z`, because the backend field is a `LocalDateTime`.
- `AddTaskForm` sends `dueDate: type === 'ONE_TIME' ? (dueDateTime || null) : null`. Don't append `:00` (that caused 400s once).
- Reading: a `dueDate` from the API is UTC with no `Z`. Parse it as UTC by appending `Z` before showing it, like `DateTimePicker` and `parseDue` in `dueDate.ts` do: `new Date(value + (value.includes('T') && !value.endsWith('Z') ? 'Z' : ''))`.
- Timezone param: `client.ts` adds `timezone=<browser IANA zone>` (the `tz()` helper) to every task call and to `getCalendar`. The backend uses it to decide what "today" is for recurring tasks (toggle, `doneToday`, `dueTodayFlag`) and to group the calendar by day.
- Server render: `page.tsx` runs on Vercel, where `Intl` reports the server's zone, so it reads a `tz` cookie instead and passes it to `getTasks`. `TodayView` sets that cookie from the browser and refetches tasks if it was missing or stale (first visit).
- Never use `toISOString()` to build a date-only string. It shifts the day. `fetchMonth` builds `YYYY-MM-DD` strings by hand for this reason.

DateTimePicker details: 12-hour hour select, free-text minutes (not 5-minute steps), AM/PM. On desktop it's a dropdown. On mobile it's a bottom sheet with a backdrop and a close button. The click-outside listener is only attached when `window.innerWidth >= 640`, because the mobile sheet renders outside the ref and was closing on every tap. Adham doesn't want it full screen.

## Calendar time bug (fixed Nov 2026)

Fixed and verified on production: due labels parsed UTC as local (`dueDate.ts`), and the backend used the server's UTC date for "today" (now the `timezone` param). A Supabase query found no backfilled `T00:00:00` one-time tasks, so no old data needed fixing.

## Open to-dos (found in a Nov 2026 scan, not started)

Login speed (measured: one server render of `/` takes about 1.3s warm):
1. `login/page.tsx` calls `router.push('/')` then `router.refresh()`, so `/` renders on the server twice. Keeping one should save about 1.3s.
2. Backend N+1 queries make each `/tasks` call take 180 to 390ms (see backend CLAUDE.md).
3. Middleware and `page.tsx` both call `getUser`, then sections and tasks load in sequence. A combined endpoint would cut round trips.

Cleanup:
- `npm run lint`: 9 errors, 4 warnings. Mostly unescaped quotes, plus two `setState`-in-effect errors (login, calendar), one `any`, and unused `userEmail` / `user`.
- `npm audit` reports issues (not reviewed).

## Drag and drop

- Sections: one `DndContext` for section reordering (`PUT /sections/reorder`).
- Tasks: a single task-level `DndContext` that spans all sections, nested inside the section one. Same-section drops call `reorderTasks`. Cross-section drops call `moveTask` (appends to the end of the target section).
- `DroppableSection` makes each section a drop target. A `DragOverlay` shows the dragged task, and sections expand on hover with a placeholder so they're easy to drop into.
- The drag handle has to stay visible (it used to be easy to miss).
- Updates are optimistic with revert on failure. When updating nested state, build new references at every level.

## Layout

- Collapsible sidebar with the logo and "Dawam" wordmark at the top. On mobile it's full screen.
- When it's closed, the hamburger is in the top-left corner. The TopBar logo shows top-left on desktop and centered on mobile, and is hidden while the sidebar is open.
- Sidebar order: Tasks, Calendar at the top. Bottom: display name, Feedback, Account settings, Log out. Active state comes from `usePathname()`.
- The old Navbar was deleted. Don't bring it back.

## Design system

- Colors only through CSS variables (`--bg`, `--surface`, `--border`, `--text`, `--text-dim`, `--violet`, `--blue`, `--blue-soft`). Never hardcode hex in components.
- Violet is for primary actions only. Pastel blue is for secondary and urgency signals (like overdue). Don't mix those roles.
- Hairline borders (`border border-[var(--border)]`), `rounded-lg` / `rounded-xl`, no heavy shadows. Calm and restrained, like Linear.
- Mobile first: base classes for phones, then `sm:` / `md:`.
- Logo: the Arabic letter Dal (د) as one rounded stroke with a gradient from `#8B7CF6` to `#6E5FE0`, plus a `#8FC1F0` dot at the end. In Nov 2026 Adham looked at other logos and palettes and decided to keep the name, logo and violet palette. Don't change them unless he asks.
- No global state library. Local state and props only.

## Deployment notes

- Vercel deploys from GitHub. Test on the production URL: preview URLs are blocked by the backend's CORS on purpose (only `localhost:3000` and `dawam-tasks.vercel.app` are allowed).
- The backend is on Render's free tier. UptimeRobot pings `/health` every 5 minutes so it doesn't cold start.
- Supabase's built-in email is capped at about 2 emails per hour (confirmations, resets). Fine for now.

## Backlog (not started, only when Adham asks)

- Email reminders (needs an owned domain and SMTP like Brevo)
- Deadline and calendar notifications
- Alarms (needs a mobile app)
- React Native / Expo mobile app (backend stays the same)
