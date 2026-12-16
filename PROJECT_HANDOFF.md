# PROJECT HANDOFF — Routine + Residency Reminder System

**هدف این فایل:** انتقال کامل وضعیت، تصمیمات و مراحل بعدی پروژه به یک AI/Agent دیگر بدون نیاز به بازخوانی کل گفت‌وگوی قبلی.

## 1. Project purpose

پروژه یک داشبورد شخصی برای اجرای روتین روزانه و برنامه مطالعه آزمون دستیاری بیهوشی ۱۴۰۶ است. داشبورد از فایل روتین اصلی کاربر توسعه یافته و تقویم شمسی، الگوی شیفت‌های ثابت و ثبت ساعات مطالعه را در خود دارد. اکنون Stage A یادآوری‌های زمان‌بندی‌شده درون‌داشبورد به آن اضافه شده است.

## 1b. Latest change (2026-12-16, Azar 25)

Next week (Azar 28 – Dey 4 1405) was re-transcribed from the user's new Word table «بازه زمانی.docx» (Dey 1405) and pushed/published on request. Versus the earlier transcription only three days differ: Mon 2026-12-21 (Azar 30) «مهمونی» 18:00–22:00, Tue 2026-12-22 (Dey 1) «مهمونی» 20:00–24:00, Fri 2026-12-25 (Dey 4) Di 08:00–14:00 plus «اصفهان» 14:00–24:00. The new events are `ev` (display-only) like the existing ones. **The rest of the Dey table (Dey 5 – Bahman 2) is NOT entered** — the user asked for next week only; re-read the file when they ask for later weeks.

## 2. User operating preferences / constraints

- زبان تعامل و مستندات: فارسی؛ نام APIها، شناسه‌ها و کد به انگلیسی.
- فونت اسناد فارسی Word/PDF: **B Nazanin**.
- Word/PDF: راست‌چین واقعی و RTL، بدون رنگ زمینه، مناسب چاپ سیاه‌وسفید؛ کاربر قالب A4 را ترجیح می‌دهد.
- روش مطالعه، مرور، تست و انتخاب منبع کاملاً در اختیار کاربر است؛ در برنامه، روش مطالعه یا مرور اجباری تعریف نشود.
- اولویت: دقت و بررسی واقعی قبل از تحویل؛ از ادعای تست‌نشده خودداری شود.
- کاربر اشتراک ChatGPT Go دارد و می‌خواهد مصرف توکن/پیام کنترل شود؛ کارهای بعدی باید به واحدهای مستقل و کم‌هزینه تقسیم شوند. در هر تحویل فایل `PROJECT_HANDOFF.md` و `TEST_REPORT.md` را به‌روز کن.

## 3. User-provided source files

### `Routine.html`

فایل اصلی روتین کاربر است. رفتارها و ساختار مهمی که باید حفظ شوند:

- چهار بخش: روتین بیدارشدن، صبح، روز، روتین خواب؛
- مجموعه اولیه ۱۶ فعالیت/عادت؛
- انتخاب فعالیت اصلی روز؛
- تایمر فعالیت اصلی؛
- ثبت انجام فعالیت‌ها و پیشرفت روزانه؛
- مدیریت فعالیت‌ها: افزودن، ویرایش، حذف و جابه‌جایی ترتیب؛
- تغییر عنوان بخش‌ها؛
- انتخاب چند چینش بصری.

### `بازه زمانی(2).docx`

فایل زمان‌بندی مرجع کاربر؛ جدول هفت روزه از شنبه تا جمعه با ردیف‌های زمانی دو ساعته از ۰۶:۰۰ تا ۰۰:۰۰. این فایل مبنای ترتیب جدول و مدل برنامه هفتگی است.

### `بازه زمانی.docx` (Dey 1405)

Sent 2026-12-16. Same two-hour grid, five week-blocks: Azar 28 – Dey 4, Dey 5–11, Dey 12–18, Dey 19–25, Dey 26 – Bahman 2. Only the first block (next week) is applied. The later blocks also contain one event cell unknown to the app so far («بانک», Wed Dey 9 08:00–10:00) and a Fri Dey 11 Parsian night whose Saturday 06:00–08:00 tail overlaps «اصفهان» on Sat Dey 5 — settle that overlap with the user before entering week 2.

### `B_NAZANIN.zip`

کاربر فونت B Nazanin را بارگذاری کرده است. برای اسناد چاپی از همین فونت استفاده شود. فایل فونت را در بسته تحویلی بازنشر نکن.

## 4. Study capacity decisions (locked unless user changes them)

ظرفیت پایه مطالعه در هفته:

| روز | ظرفیت |
|---|---:|
| شنبه | ۲.۵ ساعت |
| یکشنبه | ۱ ساعت |
| دوشنبه | صفر پایه؛ ۰.۵ ساعت اختیاری |
| سه‌شنبه | ۳ ساعت |
| چهارشنبه | ۳ ساعت |
| پنج‌شنبه | ۲ ساعت پایه؛ تا ۳ ساعت توسعه‌ای |
| جمعه | صفر ساعت |

جمع هدف پایه = ۱۱.۵ ساعت در هفته. دوشنبه اختیاری در هدف پایه نیست. جمعه روز دو شیفت است و مطالعه اجباری ندارد.

**Important:** برنامه فقط ظرفیت زمانی را نشان می‌دهد. نوع مطالعه، منابع، مرور، تست و محتوای مطالعاتی را به کاربر تحمیل نکن.

## 5. Shift pattern — exact Azar 1405 plan first, fixed pattern as fallback

**Exact plan (2026-11-21 .. 2026-12-25, Aban 30 – Dey 4 1405):** transcribed from the user's Word table «بازه زمانی» into the `exactPlan` constant in `index.html`. It governs the calendar display and the reminder shift-conflict engine day by day; dates inside the range with no entry are explicitly shift-free. Conventions (user-confirmed): Sina nights run 20:00–02:00 next day (including the one-off Monday night of 2026-12-14), Parsian nights 20:00–08:00 next day, Di nights end at 24:00. Grid tails at 06:00–08:00 are the previous night shift itself; the two orphan tails (Saturdays of Azar 14/28) are stored verbatim. Wednesday «امادگی جلسه»/«جلسه» and the one-off «پرداخت اقساط» (2026-12-17 16:00–18:00) are display-only in the calendar day detail; «استراحت» blocks are display-only and never suppress reminders. **Update 2026-12-16:** the last week (Azar 28 – Dey 4) now follows the Dey 1405 table — see section 1b; the plan holds 34 dated entries, and 2026-11-30 is the only in-range day without one. After 2026-12-25 the fixed weekly pattern below applies again (user choice).

## 5b. Fixed work-shift pattern (fallback outside the exact plan)

- Saturday / شنبه: Sina ۲۰:۰۰–۰۲:۰۰ Sunday.
- Sunday / یکشنبه: Parsian ۲۰:۰۰–۰۸:۰۰ Monday.
- Tuesday / سه‌شنبه: Pardis ۱۴:۰۰–۲۰:۰۰.
- Wednesday / چهارشنبه: Di ۲۰:۰۰–۰۰:۰۰ Thursday.
- Thursday / پنج‌شنبه: Sina ۰۸:۰۰–۱۴:۰۰.
- Friday / جمعه: Parsian ۰۸:۰۰–۱۴:۰۰.
- Friday / جمعه: Parsian ۲۰:۰۰–۰۸:۰۰ Saturday.

The engine treats overnight shifts as continuous intervals crossing midnight. No reminder is generated for a shift itself.

## 6. Prior artifact / reliability history

Previous HTML builds failed because of JavaScript Temporal Dead Zone issues:

- `$` selector helper was accessed before its initialization.
- During reminder integration, `partsOf` and timezone formatter dependencies were also referenced before initialization.
- The Windows launcher had an earlier Python literal/bytes comparison defect in a different build.

These caused the dashboard not to render or not to start. The current Stage A release has those initialization problems addressed. Do not copy code from earlier broken HTML versions unless necessary; use the `index.html` in this package as the current source of truth.

## 7. Current release: Stage A + B + C + exact Azar 1405 plan implemented

The latest print schedule artifacts produced earlier in the project are also available as a four-week, single-page A4 RTL Word/PDF template using B Nazanin. Current Stage A work only modifies the HTML dashboard; do not unnecessarily regenerate those Word/PDF files unless requested.

Files in this package:

- `index.html` — merged dashboard + Stage A schedule editor and in-page reminder engine.
- `run_dashboard.py` — local HTTP server using Python Standard Library, bound only to `127.0.0.1:8765`. Restored on 2026-11-20 (it was missing from the export that reached this machine, which broke the launcher); supports `--no-browser` for automated checks, and reuses an already-running instance instead of erroring.
- **The server is optional for daily use.** `index.html` is fully self-contained (verified: zero external references) and runs from `file://` — double-click on Windows, or copy the single file to a phone for view-only use. The schedule itself (shifts, capacities, calendar) is embedded in the file. Caveats: `file://` and `http://127.0.0.1:8765` are different storage buckets (migrate with backup/restore), and the Stage B notification path was verified via the server origin. The server is required once for PWA install (Stage C) and afterwards only to deliver updates; the installed app launches offline from the service-worker cache. Service workers cannot register from `file://` — the registration in `index.html` is protocol-guarded and skipped there.
- `اجرای_داشبورد.bat` — Windows launcher (unchanged; calls `py run_dashboard.py`).
- `tests/run-tests.mjs` — reproducible Node-only regression suite: extracts the inline script, runs `node --check`, executes it in a `vm` sandbox with DOM/localStorage/Notification shims and a controllable clock, and asserts shift/reminder/notification logic plus the PWA manifest and service-worker behaviour. No browser, no downloads, ~1 s.
- `run_tests.bat` — one-click Windows runner for the suite.
- `manifest.webmanifest` — PWA manifest (Stage C): name «روتین و دستیاری», rtl/fa, standalone display, `start_url ./index.html`, 192/512 icons.
- `sw.js` — service worker (Stage C): versioned cache `toloe-aram-pwa-v3` (bumped v2→v3 with the Dey week-1 update); precached shell; network-first for navigations (updates flow when the server runs), cache-first for other same-origin assets; activate prunes old cache versions. **Rule: bump the `CACHE` string whenever `index.html` or a shell asset changes.**
- `icons/icon-192.png`, `icons/icon-512.png` — generated sunrise icons; regenerate with `py tools/make-icons.py` (pure stdlib).
- `tools/make-icons.py` — icon generator (zlib/struct PNG writer, no image packages).
- `.gitignore` — version-control exclusions (Python cache, test tmp, `node_modules/`, tooling workspace).
- `README_FA.md` — Persian setup/use guide.
- `PROJECT_HANDOFF.md` — this project context.
- `TEST_REPORT.md` — test record.

**Version control & deployment:** the folder is a git repository pushed to `https://github.com/Alimobiny/start-to-study` (public since 2026-11-21, by user choice). GitHub Pages serves the app from the `main` root: `https://alimobiny.github.io/start-to-study/`. Note the Pages origin has its own empty localStorage — migrate data with backup/restore; the user accepted that the repo contents (shift names, schedule, docs) are publicly viewable at that URL.

### Reminder UI per activity

Each activity can have:

```json
{
  "enabled": true,
  "time": "09:00",
  "days": [0, 2, 5],
  "leadMinutes": 10
}
```

Day index convention: `0=Saturday`, `1=Sunday`, `2=Monday`, `3=Tuesday`, `4=Wednesday`, `5=Thursday`, `6=Friday`.

UI additions:

- reminder enable checkbox per task;
- time-of-day input;
- weekdays selector;
- lead time options 5/10/15 minutes;
- global reminder on/off control in header;
- in-dashboard reminder cards with “ثبت انجام” and “بستن”.

### Reminder engine behavior

- `Asia/Tehran` is the authoritative timezone.
- Checks every 15 seconds, on page focus and when tab becomes visible.
- Fires if current time is within a small 3-minute due window; does not replay stale reminders after long suspension.
- Does not remind for a task already marked complete that day.
- Prevents duplicate alerts by a unique key containing task id, event date, time and lead value.
- Checks both the reminder firing instant and the activity-duration interval against the shift pattern. If either conflicts with a shift, that occurrence is suppressed.
- Shift intervals include overnight spans and are evaluated across adjacent civil dates.
- Reminders are disabled per task by default; user configures them manually.
- Global master switch (`state.remindersEnabled`) pauses all reminders without deleting per-task settings.
- Reminder history stored in `state.reminderSent`, with pruning to keep a bounded set.
- Every occurrence shows an **in-page reminder card** (the only place with a «ثبت انجام» button).
- Stage B addition: when enabled, the same occurrence also raises a Windows/browser OS notification (`Notification API`), RTL Persian, tagged with the occurrence key so duplicates cannot stack; clicking it focuses the window. Construction failures fall back silently to the card.

### Stage B system-notification controls

- Header button «اعلان سیستم: روشن/خاموش» next to the reminder master switch.
- `Notification.requestPermission()` is called **only inside that button's click handler** (user gesture), never at load.
- Explicit handling for: unsupported browser, previously denied permission, declined prompt, and granted.
- Toggling off only flips `state.systemNotifications`; browser permission is left as-is.
- At fire time the engine re-checks live `Notification.permission === 'granted'`, so a permission revoked later in browser settings silently degrades to card-only.

### Storage and backup

- Existing storage key retained: `toloe-aram-v1`.
- Reminder settings are stored in each task's `reminder` object.
- Global toggle, system-notification preference (`state.systemNotifications`, default false) and de-duplication history are stored in top-level state properties.
- Export JSON backup `schemaVersion` is 4 (raised from 3 in Stage B). Older backups still import; missing fields fall back to defaults.
- Backup includes reminder settings and state; import logic preserves them, including the notification preference.
- `localStorage` is local to one browser profile/device. There is no automatic cross-device sync in Stage A.

## 8. Limitations (explicit, Stages A+B)

- The browser must remain open (any tab) and JavaScript running at reminder time. OS notifications work while the browser runs, including when the dashboard tab is in the background.
- Closing the browser entirely, OS sleep, shutdown, or aggressive tab throttling can delay or prevent alerts. Background-tab timers may fire late (engine window is 3 minutes).
- Windows Focus Assist / do-not-disturb can suppress the OS toast.
- No Service Worker, PWA, Push API, VAPID, backend or cloud scheduler: nothing is delivered while the browser is closed.
- No cross-device synchronization; each device/browser profile has independent local data. JSON backup/restore is manual transfer only.
- The real Windows toast and the real browser permission prompt are not covered by the automated suite; a manual check list is in `TEST_REPORT.md`.

## 9. Current tests

Two layers:

1. **Local reproducible suite (run before/after every change):**
   `node tests/run-tests.mjs` — **37/37 passed** on the user's Windows machine (2026-12-16).
   Covers script syntax, initial state shape, all seven shift intervals incl. overnight spans,
   end-exclusive boundaries, free-interval checks, reminder firing/dedup/shift-suppression/
   done-skip/global-pause, Stage B system-notification paths, backup schemaVersion-4,
   Stage C manifest/service-worker behaviour, the exact Azar 1405 plan (range coverage,
   night conventions, pattern differences, morning tails, display, revert after Dey 4,
   rest/events never suppressing), and the Dey-table week (changed vs unchanged days,
   the new Friday Di shift suppressing while «مهمونی»/«اصفهان» stay display-only, day-detail rows).
2. **Prior browser-level run (container, 2026-11):** **19/19 passed** — details in `TEST_REPORT.md`.

Covered:

- initial render of four routine sections;
- three main navigation views;
- adding/saving a reminder;
- firing during a free non-shift interval;
- duplicate suppression;
- settings stored in the persistence adapter;
- suppression when a scheduled task intersects a shift;
- shift helper boundary checks;
- all seven configured shift categories, including overnight shifts;
- global reminder pause;
- backup JSON contains reminder fields;
- zero browser JavaScript/console errors.

Test environment note: browser navigation to container-local URLs was blocked by the execution environment, so DOM/interaction tests used Chromium `set_content` and a localStorage adapter shim. The scheduling logic and controls were exercised in a real Chromium runtime with controlled time, but a real Windows machine/browser has not yet been tested by the user. Do not claim Windows end-to-end verification.

## 10. Architecture decisions (do not silently supersede)

1. No paid API is required for Stage A.
2. Do not build a paid API dependency.
3. No reminders for shifts; only routine/study/non-shift activities.
4. No automatic rescheduling of missed activities.
5. Timezone is always `Asia/Tehran`, regardless of device timezone.
6. Stage A only; do not add PWA/Web Push/backend unless user explicitly selects the next stage.
7. Keep the Routine.html features when extending the dashboard; avoid replacing it with a stripped-down app.
8. Every code change must include regression tests and updated handoff/test files.

## 11. Next steps / possible future stages

These are options, not authorization to implement automatically:

### Exact plan — remaining weeks of Dey 1405

- Weeks Dey 5–11, 12–18, 19–25 and 26–Bahman 2 exist in the user's «بازه زمانی.docx» (Dey 1405) but are not in `exactPlan`; after 2026-12-25 the weekly pattern applies. When the user asks, extend `exactPlanRange.end` and the entries, apply the confirmed night conventions (or re-confirm them), update the weekly-panel note and tests.

### Stage D — Web Push, closed-browser and cross-device

- Requires HTTPS, Service Worker, Push API, VAPID keys, backend, database, push subscriptions per device, scheduler and lifecycle handling.
- Candidate low-cost infrastructure discussed: Cloudflare Workers + D1 + Cron Triggers. Re-check current free plan limits and platform compatibility before implementation.
- Backend becomes source of truth; localStorage alone is insufficient for device sync.

## 12. Agent execution protocol

Before changing the project:

1. Read this file and README.
2. Inspect current `index.html`; do not assume older versions are equivalent.
3. Preserve the user's locked schedule and UI behavior.
4. Make one small scoped change at a time.
5. Run the local suite: `node tests/run-tests.mjs` (it includes the `node --check` syntax pass). All green before and after the change.
6. Commit each scoped change to the git repository with a clear message; never rewrite the baseline commit.
7. Update `TEST_REPORT.md` and this handoff.
8. If the user asks for a delivery ZIP, export it after tests and commit are green.

User prefers incremental work and explicit tradeoffs. Do not propose doing the entire architecture in one large task.
