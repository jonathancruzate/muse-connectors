# Google Messages (custom.google-messages)

## Lane update, Dec 25, 2026: Surface Duo primary (Jonathan's order)

Google Messages has no consumer API, so this connector now runs on the Surface Duo: Jonathan's Messages web app on the Duo personal profile, verified standalone, signed in, paired, and rendering conversations Dec 24, 2026 (Fi and Messages are the only Duo web apps), main Android user 0 (work profile user 11 has no Google account, never use it for this). Drive foreground work via DroidPod first or ADB, only under the device:surface-duo turn-taking lease (exit 7 means stand down), verify foreground user 0 before reading or sending, verify every send by thread read-back, and leave the display as it is at closeout (do not turn it off; Jonathan order Dec 29, 2026). Opening a thread can mark it read; open threads only when the task needs them. The VPS messages-relay below is demoted to fallback and unattended-detector duty only (verbatim audit and space refresh reads, and in-process SMS code consumption through custom.verification-code, never codes read off the Duo screen into chat): use it when the Duo cannot complete the work or no foreground session is possible, and say so in the report.

- **Verified lane (Dec 20, 2026 taxonomy):** lane (2) VPS with egress: canonical desktop Chrome on the VPS, DISPLAY :20, CDP 9230, home egress socks5://127.0.0.1:11055 verified residential before use, Chrome profile Default (Jonathan personal), ephemeral tab closed after use, zero standing tabs, driven by the messages-relay service on the box. Verified live Nov 18, 2026 (paired, conversations and thread read, send verified end to end) and restored healthy Dec 18, 2026 about 1:18 AM ET (health ok, paired true, 25 conversations rendered, sendEnabled true). Lane (1) VM with egress is not this connector's lane.

- **No standing relay tabs; tabs are ephemeral (Jonathan correction Dec 16, 2026, 8:59 PM ET):** relays run in the background and do not keep tabs open; a relay opens or attaches only for the work in hand, then closes or discards the tab when idle. This supersedes standing relay tab rules. Tab budget per profile: zero relay tabs at rest, at most 2 tabs per profile during work (1 active plus at most 1 staged or exception), hands-on tabs count against the budget and whoever opens a tab or window closes it at step end. Staged tabs are listed with profile, site, purpose, owner, and expiry (default 24 hours or the action window, whichever is sooner); an idle sweeper closes or discards idle tabs past budget or expiry. Only exceptions: live call, pairing in progress, a tab staged for Jonathan to act in, or a proven push need served by one minimal discarded tab. Canonical: `local-vps-tab-budget` (router `local-vps-browser`), `local-browser-lane-registry`, `local-webapp-relay-pattern`. For Messages: the relay opens the Messages tab on demand and closes or discards it when idle; pairing in progress is the exception, and a paired resting state needs no open tab.

Use this connector when Jonathan asks about his Google Messages (SMS/RCS) conversations, or to read or send a text through Google Messages for web. There is no Google Messages API for this data.

## Backend chain

- `messages-relay.service` on the VPS (Hetzner box): `~/messages-relay/relay.js` (systemd, User=muse, Restart=on-failure, enabled), bound to the box tailnet IP 100.85.53.70:8796 only. It attaches via CDP 9230 to the box desktop Chrome's Default profile, where Messages for web (messages.google.com/web) is signed in as Jonathan and paired with his phone (verified live 2026-11-18).
- Backend nature: **phone relay** (Ditto/Gaia pairing). Reads and sends depend on the paired phone being reachable through Google's relay service; never sell this lane as phone independent. Health reports the paired state honestly.
- The relay verifies the page account before any read or send. The /web app shell does not carry the account in WIZ_global_data (only 2 unrelated keys, verified 2026-11-18); the account is read from the Google Account anchor's aria-label ("Google Account: Jonathan Cruzate (jonathan.r.cruzate@gmail.com)"). A mismatch refuses with `wrong_account` and touches nothing.
- New pages are created only in the Default profile (the 2026-11-18 drift rule, same as the Google Activity lane): a page that cannot be proven Default is closed and creation fails loudly with `profile_drift`.
- The bearer token lives only on the box in `~/messages-relay/token.txt` (mode 600). Never print it. The client uses the SSH-in pattern: the remote shell expands the token on the box.
- Client: `bin/messages` (Python stdlib), SSH to the box + local curl to the relay.
- Relay source of record: `~/workspace/relay-rollout/messages-relay/relay.js` (deployed copy in `~/messages-relay/` on the box).

## Commands

```text
~/workspace/custom-connectors/custom.google-messages/bin/messages health
~/workspace/custom-connectors/custom.google-messages/bin/messages conversations [--limit N]
~/workspace/custom-connectors/custom.google-messages/bin/messages thread <conversation-id>
~/workspace/custom-connectors/custom.google-messages/bin/messages send <conversation-id> <text>
```

- `health`: `{status, ok, paired, conversationsRendered, unread, sendEnabled}`. Paired means the conversation list rendered under the verified account.
- `conversations`: the rendered conversation list as `{count, conversations: [{index, id, name, snippet, time, unread, muted, pinned}]}`. Unread comes from the item's `data-e2e-is-unread` attribute, not font weight.
- `thread <id>`: opens the conversation and returns the last 30 rendered messages as `{id, count, messages: [{msg_id, direction, text}]}`. Direction comes from each `mws-message-wrapper`'s `is-outgoing` attribute. Known cosmetic limit: link preview cards duplicate their text inside the message text.
- `send <id> [--owner OWNER] [--purpose TEXT] [--claim-thread KEY] [--force-claim] <text>`: **send-claim gated in code (2026-12-17, Jonathan's order "Use a lock"):** acquires the `google-messages:<conversation-id slug>` one-owner lease (`~/workspace/event-listener-consolidation/bin/send_claim.py`, flock, 30-minute expiry) before the relay call and re-validates the fencing token immediately before it; an unexpired other-owner claim refuses exit 7, nothing sent. Owner from `--owner` or `$SEND_CLAIM_OWNER` (shared `messages-cli` fallback, loud warning, lanes must set theirs); `--force-claim` is the ledgered override; lock-infra errors warn loudly and fail open; expiry bounds blocks to 30 minutes. The send itself opens the conversation, types into the compose box (a contenteditable div inside `mws-message-compose`, no textarea exists), clicks the send button, and verifies the text appears in an outgoing message wrapper. Conversation ids come from `conversations`; sending to a brand new number is not a verb yet (use the Start chat flow in the browser lane).

## One-time codes sent by text to the phone (Dec 16, 2026)

- A verification code texted to his phone (Fi number (609) 566-2789) is consumed through `custom.verification-code`, channel `sms`: `otp_lane.wait_for_code("sms", sender_contains, since_ms)` polls this connector's relay conversation list, parses the code in-process, and the calling process types it into the waiting page. The code and message text are never printed, logged, or relayed in chat; the status CLI reports only found, length, channel, and time.
- `since_ms` is stamped before the send is triggered; stale or unproven-fresh candidates never return. One code, one entry, no resend loops, and no send triggered solely to test the lane.
- Do not read a code thread with `messages thread` or `messages conversations` in a printed surface to relay a code by hand. Normal triage reads are unaffected; code reads go through `otp_lane` only.
- Google Fi Web Calls (`custom.google-fi`) has no SMS surface; this Messages relay paired to the Fi number is the SMS lane, and Fi voicemail transcripts are the separate `fi-voicemail` channel for voice-call codes. This lane is a phone relay, so code reads need the phone paired and reachable. Authenticator codes are a different channel: `custom.google-authenticator`.

## Send and write state

- Read-write by design under the standing rule (Jonathan, 2026-11-15: "Always allow send too"): health reports `sendEnabled: true` and there is no arming flag. Per-action judgment (who, what) stays with the agent layer, as with every relay.

## Exit codes

- 0: success. 2: usage. 3: relay error (including guard refusals). 4: transport failure. 7: send-claim conflict (other owner, nothing sent). 8: fencing validation failed (nothing sent).

## Verification (2026-12-08, live re-verification)

- Descriptor repaired 2026-12-08: `connector.yaml` still used the retired `name` / `display_name` fields, which the connector catalog rejects (`unknown field name`), so the connector was invisible to `muse.connector_search`. It now uses the current schema (`id`, `title`, `description`, `include_in_prompt`, `require_auth`, `aliases`), matching the sibling Google relay connectors.
- `messages health` on 2026-12-08: ok, paired true, 25 conversations rendered, 10 unread, sendEnabled true, relay URL https://messages.google.com/web/conversations.
- Jonathan also shared the live Messages for web tab (messages.google.com/web/conversations) in chat the same day as the front-door surface for this connector. That tab verified signed in with no pairing wall, 50 conversations rendered in its list, and the Start chat control present. Its rendered count differs from the relay session's 25 because they are different browser surfaces.
- `messages conversations --limit 3` on 2026-12-08: count 25, all 3 returned rows carried the full field set (index, id, name, snippet, time, unread) with ids present. A `thread 0` probe the same night returned an empty message list for that conversation, so thread reads were not re-verified in this pass; the last live thread verification remains 2026-11-18 below.

## Verification (2026-11-18, live)

- Pairing discovery: the Muse browser session and, decisively, the VPS Default profile both show Messages signed in as Jonathan and paired (conversation list renders). The rollout's R3 entry had recorded pairing as still owed; that was stale for the VPS profile by the time of this build.
- `messages health`: ok, paired true, 25 conversations rendered, 12 unread, sendEnabled true.
- `messages conversations --limit 5`: full field set on every row (Taskrabbit, Uber, payment code, Annaliese Bronz, Stephany Garces at the top).
- `messages thread` on his self conversation: 4 messages with correct directions and msg ids (his own sent watch face link reads out; two voicemail transcription messages read in).
- Send: verified live end to end through the relay (`sent: true, verified_in_thread: true`, test SMS to his Google Voice number conversation, 2026-11-18). The hard-won lesson: the relay tab is a background tab, so input must be real, meaning bringToFront first, then keyboard.type into the contenteditable compose box, then a mouse click at the visible `button[data-e2e-send-text-button]` coordinates. Synthetic DOM clicks and execCommand insertText fill the box visually but never register as the app's draft, so sends silently no-op while looking successful; the relay now refuses with `send_unverified` unless the text appears in an outgoing wrapper.

## Related

- Rollout record: `~/workspace/relay-rollout/INVENTORY.md` entry R3 and `OVERNIGHT-CHECKPOINT.md`.
- Sibling relays on the same host: `custom.google-voice` (8791), `custom.google-assistant-activity` (8794), `custom.google-fi` (8795).
- The read companions that maintained Messages state files before this relay keep working; this relay is the structured lane going forward.


## VPS home egress (added 2026-12-09)

- This connector's messages-relay service runs on the VPS and attaches to the desktop Chrome on the box, so its traffic is VPS traffic.

- Traffic on this lane goes through the VPS home egress. The canonical desktop Chrome on the VPS (CDP 9230) is already launched with `--proxy-server=socks5://127.0.0.1:11055`, the dedicated vps-egress SOCKS server whose exit node is at his home. Egress on the box is per-process, not system-wide, so any other browser or process launched on the VPS for this connector must be pointed at `socks5://127.0.0.1:11055` the same way, or it egresses from the box datacenter IP 167.233.41.12. Verify before working: a check through the SOCKS (for example curl --socks5-hostname 127.0.0.1:11055 to an IP echo service) must return a residential IP, never 167.233.41.12. If verification fails, fix the launch first and do not retry the service from the datacenter IP. Full rule: `local-vps-egress-verify` and the Egress rule in `custom.epic-games`.

## Default profile logged out: Verify it's you first (Dec 16, 2026)

If this connector reads through the VPS canonical Chrome **Default** profile session and that session comes back signed out (`signed_out`, `wrong_account`, sign-in wall), first prove the tab is really in Default, then unblock with Chrome's **"Verify it's you"** phone prompt before staging a needs-you or asking Jonathan to re-sign in manually. Canonical procedure: `~/workspace/custom-connectors/custom.vps/CONNECTOR.md`, section "Default profile logged out: Verify it's you first". One prompt at a time, relay any match number to Jonathan immediately, and verify restoration by read-back plus this connector's own health check.

## Status Dec 16, 2026, about 6:25 PM to 6:32 PM ET: degraded (healthy to degraded)

- Fresh probe: messages health timed out after 75 seconds. Root cause shared with the other VPS Chrome lanes: VPS Chrome CDP 9230 hung in the evening probes, with a listener present but /json/version timing out after 7 seconds with 0 bytes, swap full, and the keeper active since 3:06 PM ET. The VM had rebooted about 6:10 PM ET. SmartThings CLI devices still exited 0 in the evening, so this was not a total VPS outage. Pairing state was not re-verified in this probe, so do not claim pairing is broken or intact from this result alone. Do not treat SMS reads, sends, or the sms code channel as verified until health passes again and a read-back succeeds.
- Connectors board being updated to 143 entries, 58 healthy, 15 degraded, 0 unknown, 0 down, as of about 6:32 PM ET. This connector is one of the flips in that update.

## Status Dec 16, 2026, about 9:20 PM to 9:22 PM ET: degraded

- Status Dec 16, 2026 about 9:20 PM ET: degraded, unchanged. Fresh probe: messages health degraded, paired false, 0 conversations rendered, welcome page, sendEnabled true. Pairing emoji match is staged for Jonathan on his phone; the staged pairing tab is the exception kept for him to act in. Relays run in the background with no standing tabs (Jonathan correction Dec 16, 2026, 8:59 PM ET): a relay opens or attaches only for the work in hand, then closes or discards the tab when idle; zero relay tabs at rest, at most 2 tabs per profile during work, sweeper fleet-tab-budget every 5 minutes. Do not treat SMS reads, sends, or the sms code channel as verified until pairing completes and health passes.
- Connectors board counts move from 58 healthy, 15 degraded, 0 unknown to 62 healthy, 11 degraded, 0 unknown, as of about 9:22 PM ET, on the four flips back to healthy (Google Voice, Google Activity, Google Assistant Activity, VPS); Google Messages and Verification Code stay degraded. Board publish and read-back are recorded in the synthesis report; if the board edit is blocked in this lane, these counts are the owed board update.

## Status Dec 18, 2026, about 1:18 AM ET: healthy, restored

- Jonathan reported Google Messages fixed on the VPS. Fresh probe: `messages health` ok, paired true, 25 conversations rendered, 5 unread, sendEnabled true. `messages conversations --limit 5` read-back returned count 25 with ids present on returned rows. Pairing emoji staging is closed; SMS reads and the sms code channel are verified again at the health/list level. No message sent in this check.

## Duo Messages web app (Dec 24, 2026 afternoon)

- Jonathan created the Messages web app on the Surface Duo himself (his ruling the same afternoon: Google Fi and Google Messages are the only web apps on the Duo; Snapchat and Facebook are native apps). Verified live: installed web app (standalone, name Messages) in the personal profile (user 0), signed in as Jonathan, pairing completed, conversation list rendering verbatim. This supersedes the Dec 24, 2026 midday finding that the Duo native Messages copy was signed in but empty and unprovisioned; the web app surface is paired and populated.
- Polling stays on the VPS messages-relay: the daily unread/unanswered audit and the 2-hour Messages space refresh need verbatim threads, drafts, and sourceUrls; foreground-scraping the Duo web app on that cadence would fight the `device:surface-duo` lease, risk mark-read, and duplicate the already-paired VPS relay. Event-driven refresh already exists via the notification ledger. The Duo web app is a surface, not a replacement detector; do not repoint those jobs to it without a verified equivalent read.

## Status Dec 20, 2026, about 12:16 AM ET: healthy, verified in overnight repair run

- Dec 19, 2026 morning sweep had this degraded (paired false, unableToConnect, 0 conversations after a relay restart, needs-you 22862af1). Overnight repair run authorized by Jonathan Dec 19, 2026 at 11:53 PM ET found the VPS in a tab-leak load spiral instead: load average peaked above 50 with swap full, 62 CDP targets including many duplicate WhatsApp tabs, relay health timing out. Closed 6 duplicate empty-title WhatsApp tabs via CDP, load fell, and health then returned ok, paired true, 25 conversations rendered, 5 unread, sendEnabled true at about 12:16 AM ET Dec 20, 2026. Conversations list read verified count 25 with ids present. Pairing itself had not been lost; no emoji re-pair was needed. Needs-you 22862af1 resolved. Lesson: probe timeouts under VPS load mimic pairing loss; check box load and tab count before staging a re-pair.

## Status Dec 29, 2026: healthy
- Fresh probe Dec 29, 2026 about 10:06 PM ET: messages health ok, paired true, 25 conversations rendered, 9 unread, sendEnabled true.
