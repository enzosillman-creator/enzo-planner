# Enzos Planner — implementation status

## Working in the v0.2 public prototype
- Today, week, month and year calendar views (December 2026 and all of 2027 supported)
- NEW: Calendar events open a full detail dialog with date, time, original Google calendar color, description/location and Google link when supplied. Monthly view shows a +N more indicator instead of silently hiding extra events. Added code and syntax-checked; still needs user-device verification.
- Tasks, Top 3, automatic overdue rollover, local event entry
- A dedicated handwriting canvas attached to each selected date, with pen/highlighter/eraser/undo
- NEW: universal transparent ink overlay on every view with Tap / Write / Highlight / Erase, undo and page-specific persistence. Daily ink follows the exact date; monthly and weekly ink follow their period. App changes need iPad testing.
- Day-linked gym navigation with a return to the originating view
- Course list, notes, private care/income notes, restock entry, basic medication checklist
- Manual .ics import with UID-based duplicate prevention
- Google Calendar **read-only, user-triggered** OAuth import across selected calendars, including Google event-specific and per-calendar colors. Requires a user-created Google Cloud OAuth Web Client ID, Calendar API enabled, and explicit Google consent. Tokens held in memory only. iPad authorization not yet verified.
- Local browser saving and explicit JSON export/restore
- Installable PWA manifest and service worker

## Not yet implemented
- True two-way Google Calendar edits, automatic/background syncing, and verified iPad OAuth flow
- Automatic cross-device data sync and cloud backups
- Full editing of course syllabus attachments and detailed records
- Movable sticker/index-card assets (universal handwriting overlay added but not yet tested with Apple Pencil on iPad)
- Dedicated gym workout sets/reps UI imported from the private legacy planner
- Automated schedule conflict detection

## Privacy and cost
The GitHub repository is PUBLIC and contains only reusable application source code. All personal schedules, medication records, budget data, courses and diary entries must be imported locally and NEVER uploaded into this repo. No paid API or subscription required. Browser storage is device-specific. This project is a work-in-progress, not a finished replacement for the original Goodnotes notebook.

## Calendar refresh (v0.4)
Authorized read-only Google calendars refresh around every 10 minutes while the app is open, plus when returning to the app. Requires a still-valid in-memory OAuth access token; after app restart/expiration, user taps Connect & Sync to reauthorize. It does NOT update while closed or in the background. The header shows last successful sync. Not yet validated on the user's iPad.

## School & Fitness (v0.5)
Each class now has its own editable profile, note areas, assignments/exams synced into the calendar, and a private PDF syllabus attachment in IndexedDB (not included in JSON backups). The documented existing workout schedule is presented by weekday with checkable warmups, sets/reps, weight logging, extra exercises, date-specific notes and return navigation. Unconfirmed exercise details are clearly marked. Changes are committed; actual iPad device test is pending.

## Pencil tools v0.6
Added compact/collapsible tool palette, saved pen colors, pen, translucent highlighter, eraser, undo, line/rectangle/oval shape tools, hold a nearly straight stroke to snap, and manual finger scrolling over the writing canvas. Gesture behavior requires physical iPad testing. Browser-based app cannot receive Apple's native Pencil hardware double-tap events; native PencilKit app needed for that. Existing per-page strokes preserved.

## Pencil scroll fix v0.7
Replaced glitchy manual pointermove window.scrollBy handling with Safari-native touch panning (touch-action: pan-y pinch-zoom). Touch pointers no longer call preventDefault or pointer capture; pen pointer behavior unchanged. Requires iPad testing, with fallbacks subject to browser support.

## Visual update v0.8 — espresso leather binder
A CSS-only visual theme adds espresso leather backdrop and stitched sidebar, warm cream paper, decorative brass ring spine, serif titles, vintage folder tabs and refined borders. No JavaScript application/data logic or storage keys changed. Handwriting and Google Calendar code preserved. Actual iPad visual regression testing still needed. Git history allows rolling back the visual commit if needed.

## Exact artwork edition (separate)
`exact-mode.html` is a standalone image-backed, interactive leather edition, built to use the approved user artwork at `assets/approved-binder-art.jpg`. It reads the same on-device `enzos-private-v2` data as the live `index.html`, supports live local events/tasks/notes/date navigation, and keeps its Pencil annotations separate under `photo-ink:*` keys. It DOES NOT replace the main app or handle direct Google OAuth; use the original Settings page for syncing. The artwork binary is not in this repo until deliberately uploaded to `assets/approved-binder-art.jpg` through GitHub; without it, the exact-edition page displays an asset-missing message. No claim of finished deployment or real-device testing before the asset exists.
