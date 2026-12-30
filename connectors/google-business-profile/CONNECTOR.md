# Google Business Profile

## Lane update, Dec 25, 2026: Surface Duo primary (Jonathan's order)

The Business Profile APIs are not usable here (project access unapproved, quota zero), so this connector now runs on the Surface Duo: the business profile surfaces in Google Maps and Google Search on the Duo, main Android user 0 (Jonathan personal; work profile user 11 has no Google account, never use it for this). Drive foreground work via DroidPod first or ADB, only under the device:surface-duo turn-taking lease (exit 7 means stand down), verify foreground user 0, the signed-in account, and the exact business before reading or editing, and leave the display as it is at closeout (do not turn it off; Jonathan order Dec 29, 2026). The staged VM/VPS browser lanes below are fallback only, when the Duo cannot complete the work, and the report says so. No Duo Business Profile read is verified yet; first use verifies sign-in and business identity by read-back. Never reply to reviews, edit profile facts, or post without Jonathan's approval of the exact text or change.

- **Status (Dec 25, 2026): installed, staged.** Created at Jonathan's order to install every app in the Gemini Business bundle, which lists Google Business Profile (installed in Gemini). Docs-only connector, no `bin/` helpers. Neither an API call nor a signed-in browser read has been verified in Muse yet; do not claim either works until one is.

## API research (checked Dec 25, 2026)

- The Business Profile APIs are a family: Google My Business API (`mybusiness.googleapis.com`, v4 reviews/posts/media), My Business Account Management, Business Information, Lodging, Place Actions, Notifications, Verifications, and Business Profile Performance APIs. Setup per developers.google.com/my-business: enable the APIs in a Google Cloud project, request an OAuth 2.0 client ID, authorize with scope `https://www.googleapis.com/auth/business.manage`.
- Access is **approval-gated**: the APIs are not public, project access is requested with a legitimate business reason, and quota stays at zero until Google approves the project. Approval also does not grant data access by itself; the authorizing Google account must own or manage the specific profile.
- Because of the approval gate, the API lane is staged, not assumed. If Jonathan wants API access, the application (project number, business, website, use case) is prepared for his review and submitted only with his go-ahead.

## Lanes until API approval

- **Local Falcon** system connector: manages Google Business Profile content and reviews plus local search ranking scans, where connected. Check its connection status before relying on it; it is a third-party service, so what it can see is what Jonathan connected there.
- **Browser:** staged lane (1) VM with egress (Muse VM/cloud browser via egress proxy, datacenter egress) signed in as Jonathan at the Business Profile manager; fallback lane (2) VPS with egress, canonical desktop Chrome DISPLAY :20, CDP 9230, home egress socks5://127.0.0.1:11055 verified residential, Default profile pinned, ephemeral tab closed after use. Verify the managed profile identity in the tab before any read or edit; record the first verified read here.

## Gates

- Reads (reviews, insights, profile state) are the default. Replying to a review, editing hours/address/categories/photos, publishing a post, or responding to a Google-suggested edit all need Jonathan's approval of the exact text/change first; public-facing business facts are never changed on inference.
- Which business(es) Jonathan manages is not recorded here; establish it from the signed-in account on first use and record only the business name, never customer personal data from reviews beyond what a reply needs.

## Related

- Business bundle skills: `marketing-campaign-builder`, `business-performance-reviewer`.
- Inventory: `~/workspace/gemini-bundles-install/INVENTORY.md`.
- Duo first read Dec 25, 2026 about 8:00 AM ET: Maps signed in as Jonathan on user 0, You tab checked top and scrolled, no Your business entry found. No Business Profile identity present on this account surface; GBP read stays staged until a profile exists or Jonathan names one. Location permission denied at prompt, location services off.

Status Dec 27, 2026: healthy, nothing to read. Duo Maps signed in Dec 25, 2026, no Your business entry exists; lane works, no profile to read. API lane remains staged on project approval.
