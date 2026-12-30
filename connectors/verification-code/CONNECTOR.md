# Verification Code (multi-channel OTP, in-process injection)

## Lane note, Dec 25, 2026: Duo primary connectors, codes still in-process only (Jonathan's order)

Google Fi, Google Messages, and Google Voice now run Duo-primary as foreground connectors. That does not move one-time codes onto the Duo screen: codes are still grabbed and injected inside the same local process through the channels below, never printed, logged, saved, read off the Duo display into chat, or typed into a browser-task brief. The VPS relays below remain the code-consumption and unattended-detector fallback for exactly this reason; if a code can only be seen on the Duo, stop and stage it for Jonathan instead of relaying the value.

## Verified lane (Dec 20, 2026 taxonomy)
- Channel lanes: `gmail` reads primary Gmail through the custom Gmail Personal REST lane from the VM (API, no browser; live-verified Dec 16, 2026 on an Amazon code injection). `sms` and `fi-voicemail` read through their VPS relays (custom.google-messages, custom.google-fi) on (2) VPS with egress (canonical desktop Chrome, DISPLAY :20, CDP 9230, home egress socks5://127.0.0.1:11055 verified residential before use, Default profile pinned as Jonathan); relay tabs open on demand, consume in-process, and close in the same handling, zero standing tabs. **`voice` channel repointed and live-verified Dec 23, 2026 evening (Jonathan: "Use the new voice connector on the duo", then "Fix it"):** Google Voice lives in the Duo app (main user 0, (631) 619-3585); codes are consumed in-process from the Google Voice Gmail notifications (`txt.voice.google.com` in primary Gmail) via `code_lane.wait_for_voice_notification_code`, brand/sender matched in body, freshness by internalDate. Status-only check against the Dec 23 6:42 PM ET Partiful Voice notification returned found, length 6. Never read a code off the Duo screen into chat or logs. Authenticator TOTP is custom.google-authenticator on the Surface Duo over (4) PC Muse gadget (homelink-3855d8), never this connector.
- Injection lane is the target site's own verified lane, named in that site's connector: the process that reads the code types it into the already-open page over CDP or GUI input. The standalone `bin/code_inject.py` shape runs headless Chromium on (1) VM with egress (environment proxy, datacenter egress) and is only for target pages that accept that lane.

- **No standing relay tabs; tabs are ephemeral (Jonathan correction Dec 16, 2026, 8:59 PM ET):** relays run in the background and do not keep tabs open; a relay opens or attaches only for the work in hand, then closes or discards the tab when idle. This supersedes standing relay tab rules. Tab budget per profile: zero relay tabs at rest, at most 2 tabs per profile during work (1 active plus at most 1 staged or exception), hands-on tabs count against the budget and whoever opens a tab or window closes it at step end. Staged tabs are listed with profile, site, purpose, owner, and expiry (default 24 hours or the action window, whichever is sooner); an idle sweeper closes or discards idle tabs past budget or expiry. Only exceptions: live call, pairing in progress, a tab staged for Jonathan to act in, or a proven push need served by one minimal discarded tab. Canonical: `local-vps-tab-budget` (router `local-vps-browser`), `local-browser-lane-registry`, `local-webapp-relay-pattern`. For code channels: a Voice, SMS, or Fi voicemail code check opens the relay tab on demand, consumes the code in-process, and closes or discards the tab in the same handling; no code channel keeps a tab warm between checks.

## What this is

Jonathan's orders, Dec 16, 2026: when a site Muse is authorized to use
sends a one-time verification code, Muse grabs it herself instead of
asking him to relay it. The morning order covered primary Gmail; at
11:46 AM ET he extended it: "Update otp connectors to also include
google voice and text message otps".

Channels, picked by where the site sent the code:

- `gmail`: primary Gmail (jonathan.r.cruzate@gmail.com) through the
  custom Gmail Personal REST connector (`custom.gmail-personal`,
  account `primary`). The official Gmail connector is not used for
  codes.
- `voice`: Google Voice texts to (631) 619-3585. Formerly read through
  the `custom.google-voice` VPS relay (retired Dec 23, 2026 when Voice
  moved to the Duo app); repointed Dec 23, 2026 evening to the Gmail
  Voice notifications (`txt.voice.google.com`) via
  `code_lane.wait_for_voice_notification_code`, live-verified status-only
  against that evening's Partiful notification. Sites that text or call the number ending 3585 land in the Duo
  app (for example CVS Specialty's default text option, Tekion dealer
  texts); use `gmail` or `sms` delivery where the site offers it.
- `sms` (alias `messages`): SMS/RCS to his phone, the Fi number
  (609) 566-2789, through the `custom.google-messages` relay
  (Messages for web, paired to the phone). Google Fi Web Calls
  (`custom.google-fi`) has no SMS surface, so Fi itself is not an SMS
  channel; the Messages relay paired to the Fi number is the SMS lane.
- `fi-voicemail`: a voice-call code left as Fi voicemail, read from
  the transcript through `custom.google-fi` list reads (which do not
  mark voicemail heard).
- Authenticator (TOTP) codes are a separate channel on
  `custom.google-authenticator` (Surface Duo, one named account,
  type-focused preferred). `otp_lane` refuses the `totp` channel so
  the two lanes cannot be confused.

On every channel the code is read and typed into the target page
inside the same local process. The raw code is never printed, logged,
written to a file, saved to memory, or typed into chat or a
browser-task brief. Relay JSON is captured and parsed in-process and
never echoed, including on error paths, because snippets carry the
code.

## Pieces

- `bin/otp_lane.py`: the multi-channel helper.
  `wait_for_code(channel, sender_contains, since_ms, timeout_s=180)`
  returns `(code, channel, ref, time_ms)` with the code in memory
  only. `sender_contains` is a case-insensitive sender substring, or
  alternatives separated by `|` when the sender may render as a brand
  name or a short code (for example `venmo|30943`); matching is on
  the conversation name only, never the snippet. Text channels read
  the relay conversation list first and open one thread only when a
  matching conversation's snippet carries no code. Polling is slow by
  design (Gmail 3s, Voice and SMS 10s, Fi voicemail 15s) because
  relay conversation passes are expensive.
  CLI surface is status-only, never the code or message text:
  `bin/otp_lane.py --channel sms --sender venmo --since-ms <ms>`
  prints only `found`, `code_length`, `channel`, `time_ms`.
- `~/workspace/custom-connectors/custom.gmail-personal/bin/code_lane.py`:
  the Gmail leg `otp_lane` delegates to, unchanged. Its own CLI is
  likewise status-only.
- `bin/code_inject.py`: Playwright chromium-headless-shell launch on
  this VM (egress through the environment proxy, credentials read
  from the environment in-process and never printed), plus
  `grab_and_enter_code(page, sender_contains, since_ms, selectors,
  submit_texts, channel="gmail")` which waits on the named channel
  and fills the page's OTP field, and `page_snapshot(...)` for
  code-free page state. The Muse/meta Chromium build refuses
  standalone startup ("Hatch WebGL domain policy is required"), so it
  is not used here. Dependencies live in
  `~/.local/lib/python3.12/site-packages` (playwright, websockets)
  with the browser under `~/.cache/ms-playwright`; both survive VM
  replacement because they sit under home. For a page already open in
  another lane (VPS Chrome, PC), the same rule applies: the process
  that calls `wait_for_code` is the process that types the code, over
  CDP or GUI input, with no screenshot or OCR of the filled field.
- `bin/tekion_modify.py`: first consumer, Gmail channel. Drives a
  Tekion consumer-scheduling appointment details link (Sunrise Toyota
  appointment 98128), enters the verification code in-process, and
  reschedules. `probe` mode only opens, verifies, and snapshots.
- `tests/test_otp_lane.py`: synthetic unit tests (extraction, relay
  time parsing, freshness gate, status shape, TOTP refusal). No live
  relay, no real code, no send triggered.

## Rules

- Only for a sign-in, verification, or appointment step Jonathan
  authorized, on the site that sent the code, for the current
  challenge. `since_ms` is stamped before triggering the send so a
  stale code is never reused. A candidate whose relay time cannot be
  proven at or after `since_ms` (60s slack for minute-rounded clock
  strings) is skipped, never guessed fresh. Relay times are relative
  or clock strings, so the gate is fail-closed by design: an old code
  from the same sender cannot satisfy a new challenge.
- One code, one entry. If the site rejects it or it expires, report
  and restart the step for a fresh code; do not loop resends. Do not
  trigger a send solely to test this lane.
- Snapshots and reports carry page state only: dates, services,
  confirmation text, channel, code length. Never the code, never the
  message text, and never the tokenized details URL beyond the run
  that needs it.
- Gmail redaction still governs every printed Gmail surface; this lane
  bypasses redaction only in-process, for the code value itself. The
  same in-process-only rule governs Voice, Messages, and Fi reads
  made for a code: normal conversation reads for triage stay on their
  own connectors, code reads never print.
- Channel health is part of the lane: Voice reads need Jonathan's
  session in the VPS Default profile (absent Dec 14, 2026, restore
  staged), Messages reads need the phone paired and reachable, Fi
  voicemail needs a transcript. A degraded channel is reported as
  degraded, not worked around by asking Jonathan to relay a code
  Muse was authorized to grab, unless he chooses that.

## Tekion notes

- The dealer's text carries three arc.tkon.io links: Directions
  (Google Maps), Details (the appointment page), and a preference
  link. Only Details opens the appointment. The Dec 14, 2026 text's
  Details link opened appointment 98128 and immediately showed the
  Verification Code panel; the page behind it showed the older Dec 12
  date, so the current date is verified from the post-OTP snapshot
  before any change.
- The modify flow may not display phone-added services (the free MGR
  Connector inspection added Dec 15, 2026). Absence alone is not a
  stop; an explicit warning that services will be removed is.

## Verified live

- Gmail channel, Dec 16, 2026: Tekion appointment 98128 was
  rescheduled from Wed Dec 23, 2026 10:30 AM to Mon Dec 28, 2026
  10:30 AM entirely through this lane: details link opened in
  headless Chromium, verification code grabbed from primary Gmail and
  entered in-process, Dec 28 picked in the MUI calendar (day buttons
  carry aria-labels like "Dec 28, 2026"), 10:30 AM slot picked,
  Update Appointment clicked, dealer confirmation email and text
  verified the new date. Calendar blocks moved to Dec 28 and the
  Dec 23 Pierre Leon therapy (10:15 AM to 11:00 AM) was added.
- Voice, SMS, and Fi voicemail channels, Dec 16, 2026: built and
  covered by synthetic tests only. No live code was triggered to
  test them, per the no-spam rule above. First authorized sign-in
  that sends a code to the 631 number or by text to the phone is
  each channel's live test; record the outcome here (channel,
  sender, result, never the code).

Caution Jonathan flagged Dec 16, 2026: every Tekion details-page
open sends a fresh code to his Google Voice number and email.
Minimize opens: one run should open once, verify, and finish the
whole task. Probe/explore runs each cost him a code text. The same
minimize-sends rule applies on every channel.

## Status Dec 16, 2026, about 6:25 PM to 6:32 PM ET: degraded (healthy to degraded)

- The Gmail channel is not implicated by the evening probes, but the voice channel depends on custom.google-voice (`gv health` exit 4) and the sms channel depends on custom.google-messages (health timeout after 75 seconds), both degraded in the evening probes. Root cause shared with the other VPS Chrome lanes: VPS Chrome CDP 9230 hung in the evening probes, with a listener present but /json/version timing out after 7 seconds with 0 bytes, swap full, and the keeper active since 3:06 PM ET. The VM had rebooted about 6:10 PM ET. SmartThings CLI devices still exited 0 in the evening, so this was not a total VPS outage. Prefer a channel that passes its own health check, and never print, log, or relay a code value.
- Connectors board being updated to 143 entries, 58 healthy, 15 degraded, 0 unknown, 0 down, as of about 6:32 PM ET. This connector is one of the flips in that update.

## Status Dec 16, 2026, about 9:20 PM to 9:22 PM ET: degraded

- Status Dec 16, 2026 about 9:22 PM ET: degraded, unchanged in verdict, narrower in cause. Voice channel restored (gv health ok, 13 rendered) and Gmail channel not implicated; sms channel still degraded because Google Messages is unpaired (paired false, emoji match staged). Prefer gmail or voice channels that pass health; never print, log, or relay a code value. Relays run in the background with no standing tabs (Jonathan correction Dec 16, 2026, 8:59 PM ET): a relay opens or attaches only for the work in hand, then closes or discards the tab when idle; zero relay tabs at rest, at most 2 tabs per profile during work, sweeper fleet-tab-budget every 5 minutes.
- Connectors board counts move from 58 healthy, 15 degraded, 0 unknown to 62 healthy, 11 degraded, 0 unknown, as of about 9:22 PM ET, on the four flips back to healthy (Google Voice, Google Activity, Google Assistant Activity, VPS); Google Messages and Verification Code stay degraded. Board publish and read-back are recorded in the synthesis report; if the board edit is blocked in this lane, these counts are the owed board update.

## Status Dec 18, 2026, about 1:18 AM ET: sms channel restored

- Google Messages health ok, paired true, 25 conversations rendered, 5 unread, sendEnabled true, with conversations read-back verified. The sms channel degradation from Dec 16, 2026 (unpaired, emoji match staged) is closed. No code was read or sent in this check.

## Status Dec 20, 2026, about 12:16 AM ET: healthy, sms dependency cleared

- Dec 19, 2026 morning sweep degraded this connector by dependency only (needs-you 00db2ae6): Google Messages reported paired false, Gmail and Voice channels ok. Overnight repair run verified Google Messages paired true with 25 conversations rendered and list read verified at about 12:16 AM ET Dec 20, 2026 once VPS load settled, so the sms channel degradation is cleared. Needs-you 00db2ae6 resolved. No code was read or printed.

## Status Dec 23, 2026 evening: voice channel repointed, live-verified

- Root cause: the voice channel still read the retired VPS `bin/gv` relay after Google Voice moved to the Duo app, so the Partiful code texted to the 631 number that evening could not be consumed in-process.
- Fix: `otp_lane.py` voice now delegates to `code_lane.wait_for_voice_notification_code` (custom Gmail Personal lane, query `from:txt.voice.google.com`, sender/brand matched in body with `|` alternatives, internalDate freshness gate, code in memory only, status-only CLI). Relay voice path and `GV_BIN` removed; sms/fi-voicemail unchanged. Code draft routed via Groq (matrix Cohere leg failed, agy draft ladder quota-deferred, Gemini API spend-capped), applied and verified by Muse.
- Verification: 13 unit tests pass (incl. new voice-delegation test); status-only live check `--channel voice --sender partiful` against the Dec 23, 2026 6:42 PM ET Partiful Voice notification returned `found: true, code_length: 6`. No new code was triggered, no code value printed or logged.
- Injection note: consumption works where the calling process can type into the target page (CDP/GUI lanes); a device-browser page still cannot receive in-process injection.

## Status Dec 29, 2026: healthy
- Fresh probes Dec 29, 2026 about 10:06 PM ET: SMS channel ok (Google Messages health ok, paired true, 25 conversations, 9 unread), Voice channel ok (gv health ok, 14 conversations rendered, sendEnabled true), Gmail channel on the custom Gmail Personal REST lane per its standing verification.
