# Epic Games Store

## PC claiming lane (Jonathan order Dec 21, 2026)

- Epic claiming lane is now Jonathan's PC live Chrome (gadget homelink-3855d8 GUI clicks + screenshot OCR), verified Dec 21, 2026 about 3:55 PM ET: sign-in presented no hCaptcha, emailed two-factor code consumed in-process via custom.verification-code Gmail channel and typed into the segmented Security Code boxes by a one-shot localhost listener in the interactive session (code over SSH tunnel, memory only, never printed/logged/typed through tool arguments; SSH session alone cannot see the desktop), Demonic Mahjong $0.00 checkout completed with no purchase-step hCaptcha, verified In Library as PowerAverage64. This supersedes the Dec 20, 2026 VPS-primary order for Epic; VPS canonical Chrome (CDP 9230, home egress) is documented fallback, where purchase-step hCaptcha still blocks. Window geometry shifts between PC sessions: re-OCR and re-locate controls before every click, never reuse stale coordinates. Daily workflow: free-games-daily-claim cron, PC primary.


- **Game-claiming scheduled task lane (Jonathan order Dec 20, 2026, 9:06 PM ET; superseded Dec 21, 2026 by the PC lane above):** claiming scheduled task ran on the VPS canonical desktop Chrome (DISPLAY :20, CDP 9230, home egress socks5://127.0.0.1:11055 verified residential, Default profile pinned/proven) as the primary and default lane. Do not route automated claiming through the VM/cloud browser, phone in-app browser, Surface Duo, or PC lanes; those are attended exceptions only when Jonathan explicitly directs that attempt. Existing CAPTCHA/sign-in stop rules stand: one attempt, stage for Jonathan, no solver/retry loops. Verify $0.00 before claim and In Library/Collected/library read-back after; a clicked button is not a claim.
- **Verified lane (Dec 20, 2026 taxonomy):** lane (2) VPS with egress: canonical desktop Chrome on the VPS, DISPLAY :20, CDP 9230, home egress socks5://127.0.0.1:11055 verified residential, Chrome profile Default (Jonathan personal), ephemeral tab closed after use, zero standing tabs. Verified live Dec 9, 2026: Strange Antiquities claimed for $0.00 and read back In Library as PowerAverage64; signed-in state re-verified Dec 17, 2026 evening and Dec 18, 2026 about 8:29 AM ET, with purchase-step hCaptcha still able to stage a claim for Jonathan.

- Use `custom.epic-games` when the user asks about his Epic Games account, his Epic library, or claiming Epic free games. It is documentation only. Epic offers no consumer API for library reads or claims, so there are no helpers and no API credential.

- The daily claiming workflow is the `free-games-daily-claim` cron (owned by the Free games auto-claimer tracked item). Read that job and the state file at `~/workspace/goals/free-games-auto-claimer-muse-version/hidden_files/state.json` before claiming anything, so a game is never claimed or reported twice.

## Account and sign-in lane

- The Epic account is PowerAverage64. A saved epicgames.com login exists in the Secure Vault (saved 2026-12-09 through the secure card in chat). Sign in only through the saved-login flow. Never ask the user for the password in chat and never store a password, cookie, or token in this doc.

- Run Epic work in the canonical desktop Chrome on the VPS, CDP 9230, Default profile. That Chrome is launched by `fleet-chrome-desktop.service` with `--proxy-server=socks5://127.0.0.1:11055`, the VPS home egress (see the egress rule below).
- **Pin the tab to Default, applies to every store connector (proven 2026-12-13).** A context-less new tab over CDP 9230 (`/json/new` or `Target.createTarget`) opens in the last-active profile window, often Profile 6 (the agent account), not Default; the store renders signed out there, which reads as a lost session that was never lost. Launch/activate a Default window (`google-chrome --user-data-dir=/home/muse/chromedesktopprofile --profile-directory=Default --new-window about:blank` on DISPLAY :20), verify in code that the tab's Profile Path (via `chrome://version`) is `/home/muse/chromedesktopprofile/Default`, and work only in that verified tab. A signed-out store page in an unverified tab is a profile error: re-pin and re-check before reporting a sign-in blocker. Full rule: `local-vps-profile-check`.

## Egress rule for the VPS, applies to every store connector

- Egress on the VPS is per-process, not system-wide. The box itself egresses from its Hetzner datacenter IP (167.233.41.12). Only a process pointed at the dedicated vps-egress SOCKS server (`socks5://127.0.0.1:11055`, the userspace tailscaled in `fleet-vps-egress.service`, exit node at his home) egresses residentially. Verified 2026-12-09: direct curl from the box returned 167.233.41.12, curl through the SOCKS returned his home IP.

- The canonical desktop Chrome carries the proxy flag, so it uses home egress. Any ad-hoc Chrome launched on the VPS without `--proxy-server=socks5://127.0.0.1:11055` silently egresses from the datacenter IP instead. That is why the first Epic and Prime attempts on 2026-12-09 hit store bot and agent blocks: they ran in browsers that were on the VPS but not on its egress.

- Before any store claim run on the VPS, verify egress: the browser in use must be the canonical Chrome (CDP 9230) or a launch that names the SOCKS proxy, and a check through the SOCKS must return a residential IP, never 167.233.41.12. If egress verification fails, fix the launch first, do not retry the store from the datacenter IP.

## Claiming free games (live-verified 2026-12-09)

- Open the free games section on epicgames.com in the canonical Chrome, open the game's page, and use its Get button. Complete the $0.00 checkout. If the total is not $0.00, stop and report instead of paying.

- Verify the claim on the product page or in the library: the game shows In Library. A clicked Get button alone is not a claim.

- Verified example: Strange Antiquities, claimed 2026-12-09 for $0.00 before its Dec 10, 11:00 AM ET deadline, product page read back as In Library on PowerAverage64.

## Scope

- Claim weekly free games, any 100 percent-off game, and free mobile games where they are claimable from the web. Do not buy paid games through this connector, do not add a payment method, and do not claim paid DLC.

## Heal attempt Dec 16, 2026: staged, degraded
- Sign-in attempt on the VPS canonical Chrome Default profile (pinned explicitly) reached an hCaptcha challenge. The tab was left staged for Jonathan to clear the challenge.
- Verdict: degraded until the hCaptcha is cleared and a signed-in account read-back verifies. Context-less CDP tabs land in the last-active profile, so pin Default explicitly.

## Non-CDP GUI retry Dec 16, 2026: staged, degraded
- Lane: VPS gadget homelink-fc4edd GUI (xdotool/scrot, DISPLAY :20) driving the canonical Chrome Default profile (~/chromedesktopprofile) with proxy socks5://127.0.0.1:11055, exit node Shield 100.82.130.50, egress verified residential (value not recorded). The CDP interface was not used, though the keeper listener was present.
- Attempt: email prefilled, Continue at 11:26 AM ET reached an hCaptcha drag challenge. Same wall as the CDP attempt earlier Dec 16, 2026; the non-CDP GUI lane did not change the outcome.
- Verdict: degraded. Staged ask: Jonathan solves the hCaptcha, then Muse verifies signed-in state by read-back before any claim work.

- Update Dec 16, 2026 about 3:46 PM ET: Epic store free games page and epicgames.com/id/login rendered blank white on the VPS non-CDP GUI lane with Shield egress verified residential; no hCaptcha challenge was presented to solve, PowerAverage64 not verified, no free games checked or claimed, no purchase. Staged for Jonathan to solve hCaptcha in the staged tab if it appears, or retry on a settled box.

## Sign-in fixed Dec 17, 2026; purchase hCaptcha remains
- Jonathan cleared the sign-in hCaptcha Dec 17, 2026 evening ("epic games fixed", 11:47 PM ET). Session verified signed in as PowerAverage64 about 11:50 PM ET on accounts.epicgames.com/account/personal (display name field matches), canonical Chrome CDP 9230 Default profile, egress verified residential.
- Claiming My Time at Sandrock (free until Dec 18, 2026, 11:00 AM ET) immediately presented a second, purchase-step hCaptcha challenge on the Get click; the page TRY AGAIN button re-presented it. No checkout reached, nothing charged, game not claimed. The Sandrock tab is staged in the Default profile with the purchase challenge open for Jonathan to clear before expiry; once cleared, complete the $0.00 checkout and verify In Library. Daily holiday claims may hit the same purchase challenge.

- Update Dec 18, 2026 about 8:29 AM ET: free-games page renders fully and signed-in state re-verified as PowerAverage64 on the VPS non-CDP GUI lane. The staged Sandrock tab reached the $0.00 checkout modal; Add to library clicked 8:28 AM ET, then hCaptcha presented over checkout. Tab left staged in Default profile for Jonathan to solve before expiry Dec 18, 2026, 11:00 AM ET; then verify In Library and close tab. Nothing charged or claimed. Verdict stays degraded until the claim completes.

- Retry Dec 18, 2026 about 2:24 PM ET at Jonathan's request: canonical Chrome CDP 9230, Default profile pinned and verified in code, home egress verified residential. No staged Epic tab remained (the 11:00 AM ET run had closed the expired Sandrock tab). My Time at Sandrock product page now shows $39.99 with Buy Now and no In Library marker, so the free offer expired unclaimed and nothing was charged. Current free game is PlateUp!, free until Dec 19, 2026, 11:00 AM ET, and its product page shows In Library on PowerAverage64, so no claim action was needed and no hCaptcha appeared. Work tab closed, nothing left staged. Verdict stays degraded: sign-in and library reads work, but a $0.00 checkout completion is still unproven since the purchase-step hCaptcha blocked Sandrock; the next daily game that is not already owned is the real test.

## Purchase hCaptcha fix hunt Dec 20, 2026 (1000xRESIST)
- Root cause 1, mouse no-ops explained: after an hCaptcha challenge hides, a full-checkout dimmer overlay (div, z-index 99, rgba(0,0,0,0.65), pointer-events auto) stays over the checkout iframe and intercepts every real mouse click on Add to library. Coordinates and scaling were correct; elementFromPoint returns the overlay. Never click a staged checkout modal with the mouse expecting it to land; start a fresh flow instead.
- Root cause 2, no API bypass: the checkout bundle (payment-web-node) posts confirm-order to payment-website-pci.ol.epicgames.com/v2/purchase/confirm-order with a captchaToken obtained from window.talon (Epic's hCaptcha wrapper); for discount-to-free orders a missing talon script is a hard error. A token only comes from an hCaptcha pass, silent or challenged. Do not pursue API claiming.
- Approaches tried Dec 20, 3:45 AM to 4:22 AM ET, all challenged (Get step or Add step): dwell plus human mouse trajectory with trusted press/release; keyboard focus plus Enter (activation works, challenge follows); fresh flow after 4-minute cooldown with scroll/dwell; background-tab extension-style single dispatched clicks after 20-minute cooldown; mobile emulation (Android UA, touch viewport, tap). navigator.webdriver is false and Chrome carries no scheduled task flags; egress residential verified.
- Extension model (spin311/epic-free-games-claim source read Dec 20): one dispatched mousedown/mouseup/click per step, never a second click mid-transition (it cancels the purchase), 30 to 90 second pause between Epic checkouts, captcha waits for the user up to 10 minutes with the tab brought forward. It has no captcha bypass; it succeeds when the profile/IP risk score lets hCaptcha pass silently.
- Durable method for the daily claimer: exactly one attempt per game per run, extension-style single clicks, fresh navigation (never a staged modal), no retries in the same run, and if challenged, stage the tab for Jonathan and stop. Repeated attempts raise the risk score and make later passes less likely. A final 1000xRESIST attempt after a long cooldown was armed for Dec 20, 2026, 10:00 AM ET (cron epic-1000xresist-final-attempt-dec20).
- Final attempt Dec 20, 2026 about 10:10 AM ET: egress residential verified, Default profile pinned and verified, product page showed Get with no In Library and a signed-in header. Background tab (visibility hidden), exactly one dispatched mousedown/mouseup/click sequence on Get, no second click. hCaptcha challenge presented at 520x570 within about 12 seconds, no checkout iframe, nothing charged. Tab 9413FF6E9DD67147D698DA626B67D796 left staged and activated with the challenge visible for Jonathan to clear and complete the $0.00 checkout, or claim in the Epic app, before 11:00 AM ET Dec 20, 2026. Verdict stays degraded: sign-in and library reads work, purchase-step hCaptcha still blocks automated $0.00 claims.

## Status Dec 29, 2026: healthy, PC lane proven
- PC claiming lane verified repeatedly after the Dec 21, 2026 lane change: Sea of Stars: Sunset Edition claimed Dec 24, 2026 about 10:40 PM ET, DEATHLOOP Dec 25, 2026 about 11:19 AM ET, UNBEATABLE Dec 26, 2026 about 11:13 AM ET, Monument Valley 3 Dec 27, 2026 about 11:41 AM ET, each $0.00 on PC Chrome, verified In Library as PowerAverage64, no hCaptcha (state file record).
- Dec 28, 2026: Alien: Isolation already In Library when checked about 11:15 AM ET, no claim needed.
- Dec 29, 2026: The Survivalists is the current free game, free until Dec 30, 2026 at 11:00 AM ET, not yet claimed. The Dec 29, 2026 11:05 AM ET run made no attempt because the PC user-active guard was tripped (Jonathan active on the PC); the next daily run claims it if the PC is idle. Verdict: healthy.
