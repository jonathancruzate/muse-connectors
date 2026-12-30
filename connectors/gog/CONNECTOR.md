# GOG

## PC claiming lane (Jonathan order Dec 21, 2026)

- GOG claiming lane: PC primary per Jonathan Dec 21, 2026 order (PC lane verified that day on Epic). GOG is signed out on PC and VPS as of Dec 21, 2026, no giveaway that day; Circle Empires expired unclaimed. Needs Jonathan sign-in once before the next giveaway can be claimed; do not force sign-in or trigger a code unattended.


- **Game-claiming scheduled task lane (Jonathan order Dec 20, 2026, 9:06 PM ET):** claiming scheduled task runs on the VPS canonical desktop Chrome (DISPLAY :20, CDP 9230, home egress socks5://127.0.0.1:11055 verified residential, Default profile pinned/proven) as the primary and default lane. Do not route automated claiming through the VM/cloud browser, phone in-app browser, Surface Duo, or PC lanes; those are attended exceptions only when Jonathan explicitly directs that attempt. Existing CAPTCHA/sign-in stop rules stand: one attempt, stage for Jonathan, no solver/retry loops. Verify $0.00 before claim and In Library/Collected/library read-back after; a clicked button is not a claim.
- **Verified lane (Dec 20, 2026 taxonomy):** standing claiming lane is staged on lane (2) VPS with egress: canonical desktop Chrome on the VPS, DISPLAY :20, CDP 9230, home egress socks5://127.0.0.1:11055 verified residential before use, Chrome profile Default (Jonathan personal), ephemeral tab closed after use, zero standing tabs; a signed-in GOG session on the VPS lane is not verified (CDP attempt hit an uncleared Turnstile check, and the Dec 16, 2026 GUI tab was lost in a Chrome restart). Verified sign-in evidence is on other shapes, recorded honestly: Dec 9, 2026 via the browser sign-in lane, which is lane (1) VM with egress (Muse VM/cloud browser via egress proxy, datacenter egress), verified PowerAverage64; Dec 16, 2026 about 12:24 PM ET a parent device browser session was already signed in as PowerAverage64. Neither verifies the VPS session.

- Use `custom.gog` when the user asks about his GOG account, library, or claiming GOG giveaways. It is documentation only. GOG offers no supported consumer API for claims, so there are no helpers and no API credential.

- The daily claiming workflow is the `free-games-daily-claim` cron. Read its state file at `~/workspace/goals/free-games-auto-claimer-muse-version/hidden_files/state.json` before claiming, so a giveaway is never claimed or reported twice.

## Account and sign-in lane

- Status on 2026-12-09: a saved gog.com login was added to the Secure Vault on 2026-12-09 through the secure card flow, but no signed-in GOG session has been verified yet, so claiming is documented but untested. Never ask for the password in chat.

- Duo attempt, tested and blocked on 2026-12-09 (not a verified sign-in lane): in Chrome on the Surface Duo (reached over the PC adb lane), the login form at login.gog.com loaded, Google Password Manager autofill filled the one saved login.gog.com credential, and the credential was accepted with no Cloudflare Turnstile failure, unlike the desktop lanes, which failed Turnstile on every attempt that day. Sign-in then stopped at GOG's two-step verification: because the device/browser is new, GOG emailed a 4-digit security code to his account email and waits for it on the two-step page. Sign-in was not verified and the giveaway check was not reached in a signed-in session. Follow-up attempt on 2026-12-09 at about 10:21 PM EST, with Jonathan's explicit authorization to read the code from his email during the attempt: the Duo two-step page was still live, a fresh code was triggered (a new GOG two-step email arrived at 10:22 PM EST), and the credential/Turnstile state was unchanged, but the Outlook Mail connector returns the code only as a protected credential reference, not as digits that can be typed through the adb lane, so the code could not be entered and sign-in is still NOT verified on the Duo. Finishing this lane needs the protected browser sign-in flow that can consume the credential reference, or Jonathan entering the code himself during a live attempt. The Duo is therefore still a tested-and-blocked lane for GOG, not a verified sign-in lane.

- Run GOG work in the canonical desktop Chrome on the VPS, CDP 9230, Default profile, which is launched with the VPS home egress proxy (`--proxy-server=socks5://127.0.0.1:11055`). Any ad-hoc Chrome on the VPS must name that same proxy or it egresses from the box datacenter IP (167.233.41.12). Verify egress before a claim run, per the full egress rule in the Epic Games connector doc (`custom.epic-games`). Pin the tab to Default first (proven 2026-12-13): a context-less new tab over CDP 9230 opens in the last-active profile window, often Profile 6 (the agent account), where the store renders signed out; launch/activate a Default window (`--profile-directory=Default --new-window` on DISPLAY :20), verify the tab's Profile Path via `chrome://version` is `/home/muse/chromedesktopprofile/Default`, and work only in that verified tab. Full rule: the pinning bullet in `custom.epic-games` and `local-vps-profile-check`.

## Claiming a giveaway (documented, untested)

1. Open gog.com in the signed-in session and look for the giveaway banner on the homepage. On 2026-12-09 there was no homepage giveaway.
2. Use the banner's claim action (Get it free or the giveaway's own button) and complete it at $0.00. If anything asks for payment, stop and report.
3. Verify by read-back: the game appears in his GOG library (gog.com/account). A banner click alone is not a claim. Only then record it in the claimer state file and report it.

- GOG sign-in VERIFIED 2026-12-09 via the browser sign-in lane: Turnstile showed Success and did not block, the two-step code was entered through the protected code flow under Jonathan's per-attempt authorization to read the code from his email, and the signed-in homepage showed the account as PowerAverage64. No giveaway was on the homepage that night. The Surface Duo lane also clears Turnstile and gets the credential accepted, but its two-step code cannot be entered from the Duo because mail tools only expose the code as a protected reference, so the browser lane is the verified full sign-in lane and the Duo remains partial (credential accepted, two-step pending a code channel).

## Heal attempt Dec 16, 2026: staged, degraded
- Sign-in attempt on the VPS canonical Chrome Default profile (pinned explicitly) hit a Cloudflare Turnstile check that did not clear on interaction (no-op).
- Verdict: degraded. Staged ask: Jonathan clears the Turnstile check in the staged VPS Default tab, then Muse re-checks signed-in state. Context-less CDP tabs land in the last-active profile, so pin Default explicitly.

## Non-CDP GUI retry Dec 16, 2026: staged, degraded
- Lane: VPS gadget homelink-fc4edd GUI (xdotool/scrot, DISPLAY :20) driving the canonical Chrome Default profile (~/chromedesktopprofile) with proxy socks5://127.0.0.1:11055, exit node Shield 100.82.130.50, egress verified residential (value not recorded). The CDP interface was not used, though the keeper listener was present. GOG succeeded this far with the keeper listener present, so the listener alone was not the blocker.
- Attempt: login.gog.com autofilled the saved login, Log in now at about 11:15 AM ET, no Turnstile block, credential accepted, two-step code sent to Outlook. The tab was lost in a Chrome restart at 11:22 AM ET before the code was entered.
- Changed vs CDP: the CDP attempt hit a Turnstile check that did not clear; the GUI lane passed sign-in to the two-step step.
- Verdict: degraded until signed-in state is verified. Staged ask: Jonathan enters the two-step code (reopen the login first if needed), then Muse verifies signed-in state by read-back.

## Code completion attempt Dec 16, 2026 about 11:42 AM ET: blocked on protected reference consumption
- Jonathan authorized Muse to use the codes herself. The 11:15 AM ET GUI attempt code email was confirmed in Outlook at 11:15:43 AM ET (metadata only, code never read or recorded), but the GOG tab was lost in the Chrome restart and no GOG window was present on the VPS GUI at 11:42 AM ET. Egress through socks5://127.0.0.1:11055 verified residential via the Shield exit at that check, keeper active, no CDP used.
- The Outlook code is exposed only as a protected credential reference. It cannot be unwrapped into digits for GUI typing, and the custom Gmail in-process injection lane does not apply because GOG sends this code to Outlook, not primary Gmail.
- Historical proven completion route is the Dec 9, 2026 browser sign-in lane consuming the protected reference, which verified PowerAverage64; per Jonathan Dec 20, 2026 order that is an attended exception only, not the claiming scheduled task lane, which is VPS canonical Chrome. If Jonathan explicitly directs that exception, that lane must trigger a fresh code in its own sign-in attempt (the 11:15 AM ET code is stale and its tab is gone), read the fresh Outlook message through the protected path, consume the reference in the browser sign-in step, and verify PowerAverage64 plus giveaway state by read-back.
- Verdict: still degraded, signed-in state not verified Dec 16, 2026. No giveaway check or claim was made in a signed-in session in this attempt.

## Signed in verified Dec 16, 2026 about 12:24 PM ET: healthy
- Parent device browser lane found an already signed-in session: account menu read Your account PowerAverage64, no Turnstile and no code needed in that check. Homepage had no current free giveaway; nothing claimed, bought, or changed.
- Lane honesty: this verifies the device browser session, not the VPS GUI session, whose tab was lost in the Chrome restart. Do not overclaim a VPS signed-in session from this evidence.
- Verdict: healthy on signed-in verified evidence Dec 16, 2026.

Status Dec 27, 2026 about 5:05 PM ET: degraded, signed out on VPS, homepage no Turnstile wall. Sign-in not forced, no code triggered. Jonathan step: sign in once (VPS Default or PC primary claiming lane) and clear emailed two-step code if prompted.

Status Dec 29, 2026: degraded, signed out on PC and VPS, homepage shows no current giveaway (state file record Dec 29, 2026). Memoria giveaway expired unclaimed Dec 28, 2026 at 9:00 AM ET. Jonathan step unchanged: sign in once as PowerAverage64 (PC primary claiming lane) and clear the emailed two-step code if prompted. Do not force sign-in or trigger a code unattended.
