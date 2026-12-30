# Google Verification

- Use `custom.google-verification` when a sign-in Jonathan authorized offers a Google device prompt that can be accepted on his Surface Duo ("Tap Yes on your phone or tablet", "Check your phone", or a number to match), or when Duo-side Google verification acceptance is needed generally. This connector is the one documented front door for that lane, so a future sign-in that offers a device prompt does not re-derive it each time.

- Docs-only connector: no API, no credential to register, and no helper of its own. It documents a device lane, its boundaries, and its dated evidence, exactly like its neighbors `custom.google-authenticator` and `custom.verification-code`. The lanes it rides belong to other connectors and keep their own rules: DroidPod (`custom.droidpod`) for screen work, Device Assistance (`custom.device-assistance`) as the Duo Companion host and report ground truth, and ADB over the PC Muse gadget for launch and closeout.

## Scope

- Accepting Google sign-in prompts and number matching on the Surface Duo, for Jonathan's Google account (jonathan.r.cruzate@gmail.com) only, and only for a sign-in or verification step Jonathan authorized.
- His Google account lives on the Duo's main user 0 only. User 11 (the Public work profile, Pingwina) has no Google account and is never used for this connector. User 10 is the failed clone and is never used for anything.
- A prompt acceptance is a tap on a Google prompt that Google itself delivered to the Duo: "Yes, it's me", the matching number in a number-matching challenge, or the notification's Yes action. Nothing else is in scope: no password entry, no account changes, no prompt creation.

## Lane

1. Confirm the waiting step first: the sign-in side (browser task, connector run, or Jonathan) names the account and the prompt type Google is showing. Act only while that step is actually waiting; prompts expire.
2. Acquire the `device:surface-duo` lease before any foreground use, via `~/workspace/event-listener-consolidation/bin/send_claim.py` (the DroidPod helper enforces the same lease through its `--owner` flag). Exit 7 means another owner holds the foreground: stand down and report, never fight the lease and never force.
3. Verify the foreground Android user is 0 before touching anything. If the foreground context is user 11 or user 10, stop: a Google prompt for Jonathan's account can only be accepted in user 0.
4. Drive the screen with DroidPod first (`custom.droidpod`, VPS helper `~/.local/bin/droidpod.py`, `call run` with a TypeScript body per the `droidpod` skill). ADB over the PC Muse gadget (homelink-3855d8, Duo serial 900008402667, adb at `C:\Users\jonat\muse\platform-tools\adb.exe`) covers launch and closeout and any system surface DroidPod cannot reach.
5. Find the prompt before tapping: check the notification list (DroidPod `notifications`, lease-exempt, read-only), then the expanded notification shade, then the window tree for the Google Play services prompt (package `com.google.android.gms`). Verify the prompt on screen is the sign-in verification for jonathan.r.cruzate@gmail.com before any tap; an unrelated or stale gms notification is never tapped.
6. Tap exactly what the waiting step asks for: "Yes, it's me" or the notification's Yes action for a tap-Yes prompt; the number the sign-in side displays for a number-matching challenge. Then confirm on the sign-in side that Google advanced the step.
7. Closeout: release the lease, and leave the Duo display exactly as it was found. Never turn the display off (Jonathan's order Dec 29, 2026, superseding the Dec 11, 2026 display-off rule; canonical in `custom.droidpod`).

## Boundaries

- This connector accepts prompts. It does not read, store, print, log, or relay any code, ever.
- Authenticator TOTP codes stay with `custom.google-authenticator`: Authenticator is a protected app under DroidPod's Sensitive App Guard and is never routed around; its lane is the PC-side helper over ADB, one named account code at a time, for immediate in-process use, never bulk-read or relayed.
- Emailed, texted, and Google Voice codes stay in-process under `custom.verification-code` (Gmail, SMS, Voice, and Fi voicemail channels, status-only CLI, code typed by the process that read it). If a code can only be seen on the Duo screen, that is not this connector either: stop and stage it for Jonathan, per the Dec 25, 2026 lane note in `custom.verification-code`.
- Never override an account rule that Jonathan completes a verification himself. Where that rule stands, he taps and this connector stays out.
- If the Duo or an app asks for a fingerprint, PIN, or privacy-screen unlock, stop and ask Jonathan. Do not work around an unlock.
- Jonathan's own use of the Duo always wins over a lease held for this lane.

## Evidence, Dec 30, 2026

- Readiness verified about 7:55 AM ET: Duo reachable, DroidPod `status` answered clean (Surface Duo, DUO-DE Android 16, DroidPod 1.1.0, accessibility and notification listener enabled, Tailnet Only, Tailscale online, device unlocked), and the Google account is present on user 0, with Google Voice and Google Authenticator on user 0 signed in as Jonathan. No prompt was pending at that check, which is expected: a prompt only appears once a sign-in triggers it.
- Live attempt about 7:56 AM to 7:58 AM ET, during the ChatGPT Google sign-in retry Jonathan ordered that morning ("Try chat gpt again, try accepting codes on the duo"): Google sent the tap-Yes prompt, the browser side waited at "Check your phone", and the Duo was checked under lease for about two minutes (notification list twice, expanded shade once, window tree once; foreground context user 0, device unlocked). No fresh sign-in prompt arrived on the Duo; the only gms notifications present were old, including a "Did you request help signing in?" item roughly 14 hours old, which was not touched. Jonathan approved on another signed-in device (his Galaxy Z Fold 8 is his primary phone) and the sign-in advanced.
- Outcome of that same sign-in, Dec 30, 2026: after Jonathan approved the prompt on the other device, the ChatGPT sign-in completed and the Muse MCP server was created and connected in ChatGPT (muse_ping ok at 7:59:43 AM ET; see custom.chatgpt). The Duo received nothing at any point in that flow, so this remains evidence about prompt delivery routing, not a Duo acceptance.
- Lesson: Google delivers sign-in prompts to the primary device first. The Duo is a valid acceptance surface when the prompt lands there, but absence on the Duo is not a Duo failure and not a Duo block. Check the Fold8 before re-sending a prompt, and never burn extra resends while a prompt may be waiting on another device; resends are bounded by the one-resend rule in `custom.verification-code` and by the waiting step's own limits.

## Status

- Installed Dec 30, 2026 at Jonathan's order ("Create a connector for this", then named Google Verification by him the same morning). Readiness verified Dec 30, 2026 about 7:55 AM ET. Prompt delivery to the Duo is not yet observed live: the first live attempt (Dec 30, 2026 about 7:56 AM to 7:58 AM ET) delivered to the Fold8 instead. The first prompt that actually lands on the Duo and is accepted through this lane is this connector's live proof; record it here with its date and outcome.

## Related connectors and skills

- `custom.droidpod`: the screen-driving lane and the lease gate this connector rides; its operating rules govern every Duo foreground step.
- `custom.device-assistance`: Duo Companion host and report ground truth on the Duo.
- `custom.google-authenticator`: the TOTP channel, deliberately separate from prompt acceptance.
- `custom.verification-code`: the emailed, texted, Voice, and Fi voicemail code channels, in-process only.
- `droidpod` skill (`~/workspace/custom-skills/droidpod/SKILL.md`): screen navigation, selectors, scripts, and recovery on the Duo.
