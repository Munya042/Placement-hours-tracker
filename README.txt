PLACEMENT HOURS — VERSION 6.0

A single-page web app (PWA) for students tracking placement, practicum,
internship or professional-experience hours. No build step, no dependencies:
index.html contains the whole app.

FILES
  index.html      the entire app (markup, styles, logic)
  about.html      what the app does
  privacy.html    privacy policy
  manifest.json   PWA install metadata
  sw.js           service worker (offline app shell)
  firestore.rules Firestore security rules
  icon-192.png    app icon
  icon-512.png    app icon

--------------------------------------------------------------------
WHAT'S NEW IN V6.0 — "Studio" redesign
--------------------------------------------------------------------

A completely new look, same app underneath
  Warm stone canvas, indigo accent (Teal and the other colours are
  still in Settings), floating rounded cards and rounded numerals.
  Desktop gets a dark ink sidebar for navigation; tablets get pill
  tabs; phones get a floating pill tab bar. The timer is now a dark
  feature card with a white Start button. Report colours moved to a
  deep indigo. No markup IDs or logic changed.

--------------------------------------------------------------------
WHAT'S NEW IN V5.2
--------------------------------------------------------------------

The Progress tab is now a working panel, not a wall
  The calendar was drawing 140x140px cells - an 855px-tall card to show
  thirty numbers, because .cal-day had aspect-ratio:1/1 inside a
  full-width grid. It now sits in a 300px column at 34px cells (card
  384px), capped so a wide card can never blow it up again. The "Today"
  button was also being sized to 30px by the generic .cal-nav button
  rule, clipping its label to "Tod".

Tap a day, see the day
  Calendar days are buttons now. Selecting one fills the panel beside it
  with that day's shifts and supervision sessions, each editable, plus an
  add button already set to that date. Days shade across four steps of
  one hue by how long you worked, so a half day reads differently from a
  double.

Three new panels
  - Which days you work: total hours by weekday. A different question
    from the 8-week chart, which is chronological - this is where your
    hours actually land.
  - Supervision due: pick weekly, fortnightly or monthly and it tracks
    due/overdue against your last logged session.
  - Days you might have missed: weekdays you normally work with nothing
    logged in the last three weeks, with add and dismiss.

Hours by activity
  Shifts can be tagged - direct practice, shadowing, admin & recording,
  training, meetings, travel, other. The Progress tab shows the split as
  a part-to-whole bar with a legend carrying every name, duration and
  share, and the report gains an "Hours by activity" table. The shift
  record table and the CSV export both carry the activity too.

  The category colours are a fixed-order categorical palette validated
  for both themes on the adjacent pairlist (worst CVD dE 9.1 light /
  8.4 dark; worst normal-vision dE 19.6 / 19.3). Three light slots fall
  under 3:1 on the card, so the legend carries every value as text -
  identity is never colour alone.

Hover layer
  The calendar, the weekday chart and the activity bar all answer to
  hover and to keyboard focus. Tooltips only enhance: every value is
  also printed on the page.

--------------------------------------------------------------------
WHAT'S NEW IN V5.1
--------------------------------------------------------------------

Eight accent colours
  Settings -> Appearance has a swatch row: teal, blue, violet, rose,
  crimson, amber, forest, slate. Each has a separate lighter variant for
  dark mode so text stays readable, and the browser/OS chrome colour
  follows the choice. Theme and accent are stored per device.

Back button on every sheet
  Settings, the shift and supervision editors, account, backup and the
  report all have a back arrow in a sticky header. Settings now writes
  each field as you type (with a brief "Saved" marker), so backing out
  can never lose an edit. A blank or zero required-hours figure mid-
  keystroke is ignored rather than resetting the target.

Supervision log in the report
  The report previously carried a one-line summary row per session. It
  now has a supervision summary block (sessions, hours, how many signed
  off, date range, types used) followed by the full log: topics,
  reflection and learning, actions agreed, and sign-off state per
  session, plus a supervisor signature line for the log itself.

Movement and automation
  - Figures count up to their new value, and a stat that changes gets a
    small nudge. Suppressed while a shift is running, since those numbers
    move every second, and under prefers-reduced-motion.
  - Shift rows, stat tiles, milestones and chart bars fade in in
    sequence; the timer card breathes and shows a live dot while
    tracking.
  - Adding a shift is prefilled from your usual hours, worked out from
    the most common start, finish and break in your last ten shifts,
    instead of a generic 9-to-5.
  - If you are not signed in and have eight or more shifts, a prompt
    offers a backup at most once a week.

Fixes
  - The report's sheet header printed at the top of the PDF.
  - A4 minus margins is narrower than the mobile breakpoint, so the
    signature block and stat grid collapsed to one column when printed.
  - Content scrolled into the gap above the sticky sheet header.

--------------------------------------------------------------------
WHAT'S NEW IN V5.0
--------------------------------------------------------------------

Built for more than one person
  - Every signed-in account now gets its own separate store on the device,
    plus a separate store for use before anyone signs in.
    In v4 all local data shared one set of keys. On a shared laptop that
    meant person A's records could be uploaded into person B's Firestore
    document the first time B signed in. That can no longer happen.
  - Signing out returns the app to the device store, so the next person
    does not see your hours.
  - Signing in for the first time on a device that already has records asks
    whether to add them to your account or leave them where they are. It
    never moves data on its own. The merge is by record id, so nothing is
    duplicated or lost.
  - First-run setup asks for your name, programme, organisation, required
    hours and dates, with one-tap presets from 100 to 1000 hours. Nothing
    is hard-coded to one programme any more.
  - Your name and student ID appear on the professional report.
  - Settings has a "Delete everything" control.

Interface rebuild
  - Four tabs (Today, Shifts, Supervision, Progress) instead of one long
    scroll. Segmented tabs on desktop, a bottom bar on phones.
  - New progress ring, refined type, spacing, colour and shadows.
  - Toasts and in-app dialogs replace browser alert() and confirm().
  - Proper empty states, paginated shift list, month-by-month calendar.
  - Live "net hours" preview while entering a shift.
  - Dark mode now follows the system by default; Light / Dark / System in
    Settings.
  - Fixed: the shift list rendered .shift-card markup that had no CSS at
    all in v4.1, so recent shifts were completely unstyled.

Under the hood
  - Timer state, milestone history and settings all sync with the cloud
    record, so a shift started on your phone can be finished on a laptop.
  - The service worker no longer caches cross-origin responses (it was
    caching Firebase's SDK), and falls back to the app shell for offline
    navigations.
  - Heavy sections only re-render when their markup actually changes,
    rather than once a second while a timer runs.
  - Settings are normalised to a fixed schema before being stored.

--------------------------------------------------------------------
DATA SAFETY
--------------------------------------------------------------------
v5.0 migrates v3 and v4 local data into the new device store on first
load. The old localStorage keys are left in place untouched as a safety
net. Cloud data stays in the same Firestore user document and the old
document shape is still read correctly.

--------------------------------------------------------------------
RUNNING IT
--------------------------------------------------------------------
Any static host works. To try it locally:

    python3 -m http.server 8000

then open http://localhost:8000

Service workers and Google Sign-In need http://localhost or HTTPS; opening
index.html directly with file:// will not work.

--------------------------------------------------------------------
DEPLOYMENT
--------------------------------------------------------------------
Push to the GitHub Pages branch. Bump the CACHE constant at the top of
sw.js whenever you change the app shell, otherwise returning visitors may
keep the previous version until their cache clears.

For Google Sign-In, the domain must be listed under
Firebase Console -> Authentication -> Settings -> Authorised domains.

--------------------------------------------------------------------
EARLIER VERSIONS
--------------------------------------------------------------------
V4.1  dismissible 8-hour reminder; timer never stops on its own
V4.0  custom icon, insights, 8-week chart, milestone celebration,
      professional report
V3.1  goal/progress presentation, completion forecast, weekly pace
V3.0  redesigned dashboard, milestones, calendar, Google Sign-In,
      Firestore sync, offline storage, CSV, PDF, backup, dark mode
