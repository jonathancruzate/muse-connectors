# Google Workspace

## Lane update, Dec 25, 2026: Surface Duo for the no-API surface (Jonathan's order)

This router has no API credential of its own. Its sub-apps keep their own lanes: Gmail, Calendar, Drive, Docs, Sheets, Slides, Forms, and Contacts are API connectors and stay API-primary. The no-API surface here, Google Vids, now runs on the Surface Duo: Vids in Duo Chrome, main Android user 0 (Jonathan personal; work profile user 11 has no Google account, never use it for this), driven via DroidPod first or ADB only under the device:surface-duo turn-taking lease (exit 7 means stand down), foreground user 0 and account verified before work, Duo display left as it is at closeout (never turned off; Jonathan order Dec 29, 2026). The staged VM/VPS Vids browser lanes below are fallback only, when the Duo cannot complete the work, and the report says so. No Duo Vids session is verified yet; first use verifies sign-in by read-back.

- **Status (Dec 25, 2026): installed as an umbrella router.** Created at Jonathan's order to install every app in the Gemini Customize > Connectors bundles (Travel planning, Money tracker, Business, Productivity suite), each of which lists Google Workspace. Docs-only connector, no `bin/` helpers, no API credential of its own. It duplicates no procedure: each sub-app keeps its own connector, lane, and rules, and this doc only routes.

## Routing

- **Gmail:** `custom.gmail-personal` first for all primary-account work (his Dec 16, 2026 order); official `gmail` connector is fallback only.
- **Calendar:** `custom.google-calendar-personal` first for API-suitable primary-account work; official `google_calendar` and signed-in browser are fallbacks.
- **Drive, Docs, Sheets, Slides, Forms, Contacts:** official system connectors `google_drive`, `google_docs`, `google_sheets`, `google_slides`, `google_forms`, `google_contacts`.
- **Cross-service search** (find a thing across mail, files, and calendar): search each owning connector and consolidate; never present one app's results as whole-Workspace coverage.
- **Google Vids:** no dedicated Muse connector and no consumer API lane recorded. Browser work is staged on lane (1) VM with egress (Muse VM/cloud browser via egress proxy, datacenter egress), signed in as Jonathan, fallback lane (2) VPS with egress, canonical desktop Chrome DISPLAY :20, CDP 9230, home egress socks5://127.0.0.1:11055 verified residential, Default profile pinned, ephemeral tab closed after use. Vids sign-in/read is **staged, not yet verified** on either lane; verify identity in the tab before trusting a read, and record the result here in the same handling.

## Gates

- This router grants no new permission. Sending mail, changing calendar events, sharing files, and every other write follow the owning connector's rules and Jonathan's approvals for that action.
- Account identity matters: Jonathan's primary account is the default; the agent account and rcruzate1 are separate and are used only where their own connector docs say so. Never read one account and report it as another.

## Related

- Bundle skills that use this app: the Travel planning, Money tracker, Business, and Productivity suite skill sets installed Dec 25, 2026 under `~/workspace/custom-skills/`.
- Inventory: `~/workspace/gemini-bundles-install/INVENTORY.md`.
- Duo first read Dec 25, 2026 about 8:01 AM ET: Google Vids in Duo Chrome loads signed in (docs.google.com/videos/u/0, Recent videos empty, create options shown). Vids Duo surface verified signed-in, read-only check, nothing created.
