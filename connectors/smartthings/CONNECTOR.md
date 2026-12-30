

> **Canonical copy: ~/workspace/custom-connectors/custom.smartthings/ — the skills-tree copy at ~/workspace/skills/smartthings/ is a byte-identical mirror bound by live instructions (REFERENCED, left in place 2026-11-27 split-brain consolidation); keep the two in sync.**

# SmartThings

## Verified lane (Dec 20, 2026 taxonomy)
- API-primary, not a browser connector for normal work: SmartThings MCP (`stmcp`) and the `st` CLI user-token lane run from the VM; CLI fallback verified Dec 16, 2026 at 29 devices.
- Browser work (Advanced web app rule creation, Bridge re-auth) standing lane is (2) VPS with egress (canonical desktop Chrome, DISPLAY :20, CDP 9230, home egress socks5://127.0.0.1:11055 verified residential before use, Default profile pinned as Jonathan, never the assistant Samsung account). Status: staged, not verified signed in. Dec 16, 2026 attempts on that lane reached Samsung sign-in with no autofill and, at about 3:52 PM ET, a login page stuck on Loading; Bridge re-auth still needs Jonathan to complete Samsung sign-in in VPS Default Chrome.
- Recorded non-taxonomy-adjacent evidence: the Nov 22, 2026 HA Samsung sign-in path that worked was (4) PC Muse gadget (homelink-3855d8) driving PC Chrome; that remains the proven gadget route for that sign-in shape. (3) PC with Muse Windows app reached only a Sign in title on Dec 15, 2026 (page-load only, login unverified), so it is not the SmartThings sign-in lane.

> **Registration upgraded 2026-11-07:** this is the plain first-class registration `custom.smartthings`, upgraded from `custom.legacy-smartthings` under the parity protocol in `~/workspace/custom-connectors/LEGACY-UPGRADE-2026-11-07.md` (baseline vs new-lane reads matched exactly; legacy folder retired to trash only after parity + consumer migration). The credential was already registered as `custom.smartthings` and was NOT re-registered or churned.

## Purpose
Use SmartThings with the user-connected `custom.smartthings` credential.

## Tooling

**Primary route (switched 2026-10-11 at Jonathan's order): the SmartThings MCP**
(veonua/smartthings-mcp, the server linked from the SmartThings org page;
registry: `~/workspace/mcp-servers/README.md`). Pingwina calls it through the
one-shot wrapper `stmcp` (`~/workspace/bin/stmcp` → `~/workspace/mcp-servers/stmcp.py`),
which spawns `smartthings-launch.sh` (fresh Muse Bridge OAuth token at startup):

- `stmcp rooms` — room UUID → name map
- `stmcp devices [--capability X]... [--room <uuid>] [--no-status]` — device list (short form)
- `stmcp status <deviceId>` — live capability states (same values/timestamps as the API; shape is `{"main": {...}}`, no `components` wrapper)
- `stmcp command <deviceId> <capability> <command> [args-json]` — execute (maps to `execute_commands`)
- `stmcp history <deviceId> <attribute> <delta_start>` — device history (MCP-only)
- `stmcp hub-time`, `stmcp tools`, `stmcp call <tool> '<json>'` — generic access

Local patches that make the MCP work on this estate (in the clone, documented
in the registry README): stdio transport; `ConnectionType` enum extended
(VIRTUAL/OCF/VIDEO/... — upstream validation rejected his virtual switches and
cameras, breaking `get_devices` entirely); `Command.capability` relaxed to a
free string (upstream Literal omitted colorControl/colorTemperature/etc.).

**Fallback route: the `st` CLI** — for everything the MCP has no tool for:
location modes (`modes`/`mode-current`/`mode-set`), scenes, locations,
virtual-switch creation, and full-fidelity device payloads. Scheduled task
machinery (hooks, mode-sync) keeps its direct API reads — the switch is the
agent's route, not the hooks' internals.

CLI: `~/workspace/custom-connectors/custom.smartthings/bin/st` (executable, Python). The skills-tree copy `~/workspace/skills/smartthings/bin/st` is kept byte-identical with this copy — all hook scripts bind to the skills-tree copy.

- `st devices` — list all devices (id, label, type)
- `st device <deviceId>` — device details
- `st status <deviceId>` — live capability states
- `st command <deviceId> <capability> <command> [args-json] [--component <name>] [--arg <json>]... [--confirm <effect>]` — execute, e.g. `st command <id> switch on`, `st command <id> switchLevel setLevel '[80]'` or `... setLevel --arg 80`. Args come from `[args-json]` OR repeatable `--arg` (each JSON-parsed), never both; `--component` defaults to `main`. **High-risk gate (2026-10-19, hardened port from the catalog entry):** capability `lock` (any command) and `doorControl`/`garageDoorControl` `open|close` are refused unless `--confirm` exactly equals `<capability>:<command>:<deviceId>`. Production census 2026-10-19 found no CLI caller issuing lock/door commands (production uses switch/switchLevel/fanSpeed + mode-set), so the gate breaks nothing. `st scene`, `st mode-set`, `st vswitch`, and `st delete` print a risk notice to stderr and proceed — mode-set has live non-interactive callers (mode-sync.sh, braava_control.py), so it stays notice-only.
- `st scenes` / `st scene <sceneId>` — list / execute scenes
- `st history [locationId] [--device <deviceId>] [--limit N]` — location device-event history (`GET /history/devices`; added 2026-10-19 from the REA pilot, verified live; locationId defaults to Home)
- `st health <deviceId>` — device health ONLINE/OFFLINE (`GET /devices/{id}/health`; added 2026-10-19, verified live)
- `st mqtt-broker [locationId]` — MQTT broker URL for a location (`GET https://api.smartthings.com/mqtt/broker/{id}`, no `/v1`; app-surface endpoint found by the REA APK pilot, probed live 2026-10-19: returns `ssl://mqtt-regional-useast1.api.smartthings.com:8883`. Connecting needs MQTT client auth beyond the URL — open research thread)
- `st locations` / `st rooms <locationId>` — locations and rooms
- `st modes <locationId>` — list location modes (Home/Away/Night...)
- `st mode-current <locationId>` — get current location mode
- `st mode-set <locationId> <modeId|name>` — set location mode by id or name
- `st vswitch <name> <roomId> [locationId]` — create a cloud virtual switch (for Google Home routine bridges)

Creating a virtual switch (cloud): POST `/v1/virtualdevices/prototypes` (NOT
`/v1/virtualdevices` — that path 422s with `providedProfileNull`). Body:
`{"name","roomId","prototype":"VIRTUAL_SWITCH","executionTarget":"CLOUD",
"owner":{"ownerType":"LOCATION","ownerId":"<locationId>"}}`.
Omit `hubId` for cloud execution. The response carries `deviceId`.

Bridge virtual switches (created 2026-10-03, all CLOUD VIRTUAL_SWITCH) —
STATUS 2026-10-07: all four are GONE from SmartThings (verified against the
live device list; removed outside Pingwina's scheduled tasks). Do NOT build new
scheduled tasks on these IDs; see the "Bridge retirement" section in
~/workspace/goals/manage-my-smart-home/GOAL.md for what replaced each path.
- Braava Mop: `935593ed-f9ec-441c-b185-4ec6f40e22ce` [GONE — MCP direct]
- Kitchen Purifier: `ec8b592b-8724-4fa1-a504-0cfc048c0d21` [GONE — no control path; Winix CLI is reads-only]
- Bedroom Purifier: `5bf4565c-65d5-4acc-b16f-ce5ccbb25fb8` [GONE — no control path; Winix CLI is reads-only]
- Announce Arrival: `1a0c0653-63c2-4af5-af16-9eb28d92d9ac` [GONE — MCP AssistantBroadcast]
Each is wired in Google Home household routines: ST flips the switch, the
routine drives the real appliance (Braava start/stop, purifier on/off,
speaker announcement). The switches appear in Google Home via the
SmartThings linked service (sync devices if a new one is missing).

Lux example: `st status <aeotec-device-id>` returns `components.main.illuminanceMeasurement.illuminance.value` in lux. Use this instead of reading lux from any web portal.

## Room presence (motion)
The three Aeotec Multisensor 6 devices double as room motion sensors:
- Bedroom: `fcd19958-ba81-4eb8-9b32-a2ad466bfd96`
- Living Room: `9e08c894-086c-460f-9ecd-44b961be0e8d`
- Front door: `d91b9634-bdc2-476a-bff0-b08e7ee87a89`

Read via `stmcp status <id>` → `main.motionSensor.motion.value` (`active`/`inactive`) plus its timestamp (CLI equivalent: `st status <id>` → `components.main.motionSensor...`). Active means someone was recently in that room; inactive means no recent motion. Always check the timestamp: a stale `inactive` only means no motion since that time, not that the room is empty right now. Motion is a recency signal, not true occupancy.

**Bedroom sensor placement (Jonathan, confirmed 2026-11-13): the bedroom Aeotec sits on the nightstand RIGHT NEXT TO THE BED.** Its motion therefore means *in-bed movement* — his or Stephany's, asleep or awake (rolling over trips it) — never, by itself, "awake", "up", or "present in the bedroom" for targeting/lighting/wake logic. Any consumer needing awake presence must corroborate with non-bedroom evidence (living-room/front-door motion, phone activity, mode/display state); this is the same rule the wake-broadcast fallback already carries (bedroom motion alone never stops it). Conversely its temperature / humidity / illuminance readings ARE bed-accurate by design — it is the sleep-environment sensor (bedroom temp guard, goodnight temp check). `room-router.py` caps bedroom motion below its winner threshold so bedroom motion alone routes structure-wide.

Base URL `https://api.smartthings.com/v1`; auth is the `custom.smartthings` connector surrogate (Bearer header), applied inside the CLI. Never handle the raw token.

## Auth
The credential is already stored; nothing here collects one. Never ask the user to paste a raw key in chat, set a secret environment variable, pass a secret flag, or write an auth file.

A 401 or 403 is a question about the request before it is a question about the key. Check that the credential was attached at all: a request built without the helper carries nothing, and that looks exactly like a wrong or under-scoped token. Only once a request that did carry the credential is still rejected, call `credentials.request_api_access` with `reconnect=true` to replace it. The connector is stored as `custom.smartthings`.

### Muse Bridge OAuth re-auth (verified 2026-10-07)
Connector 401 on token refresh (access expired ~23:06 EDT Oct 6; refresh rejected with empty body twice ~30s apart = auth/config, not transient): the refresh client was sending client credentials in the POST body against the old `/oauth/token` endpoint — the provider needs HTTP Basic auth against `/v1/oauth/token`. Fix every caller of the same provider API when correcting one. The completed OAuth flow rewrites the token store (~08:29 EDT, 2026-10-07 precedent); verify with `st devices`. Then FORCE one live `refresh_token` grant cycle and confirm 200 + persisted rotation before calling it done — "authorized" is not "durable" (AGENTS.md).

**Fleet-browser verdict (2026-11-07, Jonathan's order):** the fleet browser / Fleet Login Hub was completely deprecated and deleted in favor of Chrome web apps on the VPS. The old recovery instruction — spawn a browser task "SmartThings - Authorize" on the saved fleet Google session — is DEAD; do not present the fleet browser as available. The only browser surfaces that exist now are the VPS Chrome web apps (`/home/muse/.local/share/applications/` on the box, muse@167.233.41.12) and the box desktop Chrome profiles. **Re-auth still needs Jonathan's Samsung sign-in (unchanged)** — that human step did not change. If a re-auth is ever needed, the documented route is: Jonathan signs in to Samsung through a VPS Chrome web app / desktop Chrome profile surface so the OAuth flow can complete and rewrite the token store, then verify with `st devices` and force one refresh cycle as above. **FLAG: this VPS-Chrome re-auth route is documented but UNVERIFIED (recorded 2026-11-07 during the plain-registration upgrade; the upgrading worker cannot operate a browser).** Core lanes (REST API via `st`, MCP via stmcp, SmartThings Find) are API-based and unaffected by the fleet-browser deletion. Per the upgrade brief: if a credentialed call 401/403s, STOP and report it as a flag — do not churn the OAuth token store or force a refresh cycle.
Benign-alert rule: a Samsung/Gmail "new sign-in, Chrome / United Kingdom" alert within minutes of YOUR re-auth = your own session (CDN geolocation artifact, same class as the hCDN WAF-403 quirk; precedents Oct 5, Oct 7). Log it, no user ping.

## Home Link relationship (2026-11-07)

The DIY Muse Home Link (`homelink-dda658`, 192.168.1.185 on the home LAN,
live since 2026-11-06) does NOT change this connector's lanes. The
SmartThings hub exposes no documented local API, so the Link cannot carry
SmartThings traffic: location modes, presence, scenes, rules, and device
state/commands stay on the SmartThings cloud API routes above (MCP first,
`st` CLI fallback), exactly as before. The Link is a complement, not a
route — it gives Muse direct LAN reach to specific devices (Roborock
local control, Samsung TV local reads, Cast discovery/status; see the
gadget-* skills), while everything SmartThings-owned remains
SmartThings-owned. Never describe a device read taken through the Link
tunnel as a SmartThings read, or vice versa.

## Operating Rules
1. Use this connector when the user asks for SmartThings or this provider's API.
2. Restrict authenticated requests to: api.smartthings.com and client.smartthings.com (the Client API host for app Routines, added 2026-11-19).
3. Do not print, log, or persist raw credentials.
4. If auth is missing or rejected, follow the Auth section rather than asking for a key.
5. Route order for SmartThings reads and simple commands (switched 2026-10-11): MCP via `stmcp` first (device list/status, lux from multisensors, device commands, history); the `st` CLI for what the MCP lacks (location mode read/set, scene list/execute, full device payloads). For rules and app Routines, use the `bin/st_client.py` API lanes in the SmartThings Rules section below (the Bridge token 403s on rules; the CLI user token is the rules credential). Never use or suggest the mobile app. **Browser surface (2026-11-07 fleet-browser verdict):** the fleet browser is deleted; Advanced-web-app work would now go through a VPS Chrome web app / desktop Chrome profile on the box (muse@167.233.41.12) — that is the documented route, flagged unverified in the Auth section; it is not an API lane.

## SmartThings Rules

- **TWO API lanes exist, split by principal (all verified live 2026-11-19).** The Muse Bridge token gets 403 on every rules surface and is NOT a rules lane. The working credential is the **official SmartThings CLI's stored user OAuth login** (`~/.config/@smartthings/cli/credentials.json`, profile `default`, scope `controller:stCli`; the CLI binary at `~/workspace/smartthings-cli/node_modules/.bin/smartthings` refreshes it). Helper: `bin/st_client.py` (list/get/update for both lanes, backup-before-write, auto-refresh on 401).
  - **Public Rules API** — `api.smartthings.com/v1/rules?locationId=` with the CLI user token: the **44** Advanced/Muse-created rules, full bodies, full CRUD (PUT update proven 2026-11-19). Same grammar as `references/rules-reference.md`.
  - **Client API (the app-Routine edit lane)** — `client.smartthings.com/rules?locationId=` with the SAME CLI user token: the **mobile-app Routines** (40 at first census 2026-11-19) with full IF/THEN bodies in the client dialect (every node carries `type` and `id`; top level carries `timeZoneId` and `meta`). **PUT to `client.smartthings.com/rules/{id}?locationId=` edits a Routine's logic in place** (proven 2026-11-19 on the disabled "Desk Lamp Turn off" routine: condition flipped, read back, restored, semantically identical). **POST to the same collection CREATES a Routine** (proven 2026-11-19 building "Bedroom temp — pre-bed" with an `every` time trigger and a push `notification` action, the two constructs the public Rules API cannot express; create-schema quirk: the array operand object takes no inner `type` field on create, though its element operands keep theirs). The two sets are disjoint and together are what the Advanced web app lists.
  - **Client-API write rules:** always PUT the full body `{name, actions, timeZoneId, meta}` from a fresh GET with only the intended changes. Omitting `meta` drops the routine's icon/creator metadata server-side (proven). The server regenerates node `id`s on save; compare read-backs semantically with ids stripped. Status is preserved when not sent; to enable/disable a Routine, include `"status": "Enabled"|"Disabled"` in the PUT body (proven 2026-11-19). Public rules reject a status field in PUT (422), so a public rule's enable/disable toggle is still the Advanced web app's status button. A PUT whose payload references devices the token cannot access fails 403 "At least one specified device cannot be accessed" (several pre-2023 routines reference deleted devices; those cannot be saved unchanged until their device refs are fixed or removed).
  - The Advanced web app still cannot edit Routines (banner: "Routines are read-only in the SmartThings Advanced Web App") and remains a read/visual surface: `my.smartthings.com/advanced` → **Rules** → **"Add rule" button, top right** for creating NEW Rules by hand (mobile view fine, Jonathan's direction 2026-10-10). Sign in ALWAYS as Jonathan himself, never as the assistant@ Samsung account.
- **Full working reference:** `references/rules-reference.md` in this connector folder (`~/workspace/custom-connectors/custom.smartthings/references/rules-reference.md`) — rule JSON grammar, conditions (including the `remains` duration construct), time windows, trigger/precondition semantics, API endpoints, and a worked example. Read it before authoring or editing any rule; do not re-fetch the vendor docs.
- After any create or edit, read the rule/routine back through the same API lane (conditions, action, enabled state) before calling it done. Never leave an old Routine and a replacement Rule both live.

## SmartThings Find — SmartTag locations (the `smartthings-find` skill — absorbed 2026-10-10)

**Front door (2026-12-10):** the standalone Samsung Find connector (`~/workspace/custom-connectors/custom.samsung-find/CONNECTOR.md`) fronts this section at Jonathan's request; this section remains the canonical home for the Find API lane, its auth, and its tracker inventory.

### Purpose
Read Galaxy SmartTag locations via the SmartThings Find API. Primary use: Daisy's collar ("Daisy's Collar"). The SmartThings API returns nulls for SmartTags (end-to-end encrypted GPS), so this is the only API route — it replaced the old browser handoff to smartthingsfind.samsung.com on 2026-10-06.

**Native Home Assistant entry (2026-11-22):** HA now holds its own native `smartthings_find` config entry (entry 01M82SNG3GKA5911DM7KVFXP15, loaded), signed in separately on 2026-11-22 via the PC gadget lane (see the execution log in the smart-home goal). HA trackers are the native entities (`device_tracker.<name>_2` set plus per-tag battery/location/ring entities). The old REST mirror (`bin/stfind_ha_feed.py`) was retired the same day: the `stfind-ha-feed` cron is DISABLED and the ghost entities it fed (`device_tracker.daisys_collar` etc.) are stale history, not a source. This section's `stfind.py` CLI remains the lane for the non-HA consumers (collar watch, essentials checker) with its OWN Samsung token family — never share tokens with the HA entry; both rotate refresh tokens and would invalidate each other.

### CLI
`~/workspace/goals/manage-my-smart-home/bin/stfind.py`

Commands:
- `locate` — print collar location JSON (passive read, no fresh fix requested to save tag battery)
- `collar` — locate + write `~/workspace/goals/manage-my-smart-home/hidden_files/daisy-collar.json`
- `battery` — print battery string only
- `auth-url` — print the Samsung OAuth login URL (one-time setup)
- `auth-complete <redir_url>` — exchange the ms-app:// redirect URL for tokens

### Auth
- Samsung OAuth2 PKCE flow (reverse-engineered from rreverser/ha-smartthings-find, MIT).
- Auth state: `~/workspace/goals/manage-my-smart-home/hidden_files/stfind-auth.json` (tokens auto-refresh).
- Authenticated 2026-10-06 via browser (Jonathan signed in manually after saved password was rejected twice — stopped to avoid lockout).
- If auth breaks (Samsung revokes, tokens invalid): re-auth needs Jonathan's Samsung sign-in. Generate a fresh URL with `auth-url`, have him open it on his phone (ms-app:// resolves natively there), paste back the redirect URL, run `auth-complete`.
- **Browser re-auth trick (learned 2026-10-06):** if doing the OAuth in desktop Chrome, the ms-app:// redirect won't resolve — but the full redirect URL (with the auth code) sits in the signInComplete page's HTML body onload handler. Copy it from there, converting `&amp;` to `&`. The code expires in 300s, so exchange it promptly.
- **Samsung sign-in caution:** the saved samsung.com password was rejected twice on 2026-10-06; stopped to avoid lockout. If automated fill fails, have Jonathan sign in manually via browser takeover rather than burning attempts. **Update 2026-11-22:** the saved password was accepted on every pass that day (the HA native entry sign-in), so the 2026-10-06 rejection looks like a stale-password episode, not a standing state — still stop after two rejections in any single run. That sign-in's working path on the PC gadget lane: drive the signInGate form from the DevTools console (inputs exist in the DOM but never paint), use "Verify with one-time email" on the password page (user reads the code from his own Gmail; connector reads redact it), then "Try another verification method" → "Verify with Galaxy device" for the 2FA step (user supplies the device code). Capture the ms-app:// URL from the signInComplete body `onload` via console `copy()` + clipboard read-back, and submit it to the HA flow immediately (this gadget path remains the verified one; Dec 15, 2026 tests: my.smartthings.com through the Muse Windows app was page-load only and reached only a Sign in title, so console capture and login flows are NOT verified through it (clipboard round-trip itself did pass that night), and computer.control skips password managers and Windows sign-in prompts) — HA config flows are in-memory only and Samsung codes expire in 300s.

### Location output
```json
{"name": "Daisy's Collar", "location_found": true, "lat": 40.75, "lng": -73.91,
 "accuracy_m": 19, "updated_utc": "2026-10-06T11:33:56+00:00", "battery": "Very low"}
```

### Tracker inventory (10 SmartTags, verified 2026-11-22)
| Tracker | Device ID | Reports location? |
|---------|-----------|-------------------|
| Wallet | 37ab7965-61cf-45f6-acf2-49d6905fef94 | NO (silent as of 2026-10-06 — possible dead battery) |
| Car Keys | 1158079b-5247-43b0-bc3b-70cd162a9f3c | YES |
| Suitcase | 0cb2864d-74da-4bc8-b58e-db422d1b9239 | — |
| Car | 62dcced0-4840-437e-8ac9-d2266b855c69 | — |
| Earbuds | 76ff5201-b5f3-448e-ba60-69e67d5a3932 | YES |
| Daisy's Collar | de097986-56af-4900-b550-000ec04c7e06 | YES — SmartTag3, added 2026-11-22, battery Full at pairing |
| Daisy's Collar (Old) | 713925a6-ccdc-4f93-8330-7e9b266c22b0 | YES — SmartTag2, retired from collar duty 2026-11-22, battery ~5% |
| Backpack | aae3e58d-61eb-4e44-a05b-ced909b6db91 | YES |
| Badge | 9dec47e4-101a-4459-90ce-ca68260d2f69 | YES |
| Apartment Keys | 10a4f229-cac6-4bbc-98fa-c56bdc398d57 | NO (silent as of 2026-10-06 — possible dead battery) |

### Companion script
`~/workspace/goals/manage-my-smart-home/bin/tracker_essentials.py` — checks essentials against a reference location.
- `check --ref-lat <lat> --ref-lng <lng> --context daily|workday|travel` — JSON with present/missing/errors lists. Exit 1 if anything missing.
- `where <name>` — locate a single tracker by fuzzy name match.
- Contexts: daily (Wallet, Car Keys, Apartment Keys), workday (+Badge, Backpack), travel (+Suitcase, Backpack, Earbuds).
- 100m threshold = "with him". Only alerts on confirmed far-away; silent trackers go to errors, never trigger alerts.

### Scheduled tasks using Find
- `departure-essentials-check` (every 15m): when zone transitions home→away, checks essentials via the API; broadcasts if any confirmed left behind. Workday mornings (Tue/Thu/Fri 8AM) use workday context.
- `daisy-collar-watch` (every 30m): reads the collar via `stfind.py` (pinned to the SmartTag3 DID above), alerts on zone exit/return and battery below 20% or a 30+ point drop.

### SmartThings Pet Care (incorporated 2026-11-24)
Samsung's free in-app pet service, fed by Daisy's SmartTag3: a Daisy pet profile and vet records, automatic walk detection (a phone notification prompts confirming the walk), activity levels, rest/sleep with weekly and monthly sleep analysis, location history, and Place Notification (a per-place geofence alert; Home is the one that matters). Pet Care data is app-only: no SmartThings API or Find API surface exposes activity, sleep, or walk records, so no scheduled task reads it directly. The Daisy lane uses it as corroboration and as a Samsung-native twin: `daisy-collar-watch` notes Place Notification on zone exits, `daisy-checkin-away` treats a Pet Care walk-detection notification during an away window as evidence Daisy is out with someone, and the monthly `daisy-care-sweep` carries a Pet Care leg (tag feeding the basis, app-side review items flagged honestly as unread automatically). The pet tracker records remain the source of record for treatments and vaccinations over Pet Care's parallel vet records.

### Rules
- Passive reads only: never request a fresh fix, never ring the tag (saves battery).
- Read-only: never navigate, share, or change Find settings.
- The collar watch reads passively on its 30-minute cadence regardless of home/away (a passive read costs the tag nothing); alerting is change-based (zone exit/return, battery), never a per-read ping.

## Post-cutover role (2026-11-21)

SmartThings linked to the VM Home Assistant on 2026-11-21 via the
**Home Assistant Cloud** implementation of HA's SmartThings config
flow (routes through HA Cloud's own SmartThings app; Jonathan's
developer-account 402 quota block does not apply to it, and support
ticket 1630085 no longer blocks anything). SmartThings is now the
device hub behind HA's native integration. This connector's lanes
keep their roles: the Muse Bridge lane is untouched and backs live
non-HA consumers; SmartThings Find (above) serves the non-HA
consumers, and HA holds its own native `smartthings_find` entry
(signed in 2026-11-22; the read-only REST mirror and its
`stfind-ha-feed` cron were retired the same day after parity
verified against all tags). **Finishing run
2026-11-21 (Jonathan's explicit deletion authorization for this
scope):** the public rules for floor guard (×7), dark check (×4),
arrival lights, Roborock legs (×3), Departure-Away, and the Tell
Muse cores (×4) were DELETED via this connector's Rules API after
their full definitions were archived (execution log Appendix A in
the smart-home goal); their HA twins are the live writers now
(Roborock leg twins were built fresh as HA scheduled tasks on the same
virtual-switch latches). The Tell Muse leg is retired outright —
no HA replacement. 24 public rules remain (the single-writer
guard/watcher set). No HA departure scheduled task exists: Stephany's
presence sensor is still frozen.

## Lane status update + interim HA bridge (2026-12-04)
- **Bridge token lane DOWN, MCP lane DOWN, user-token lane UP and strongest.** On the morning of 2026-12-04 the `st` Bridge CLI returned HTTP 401 (openresty) on every call and stmcp's server would not answer initialize (it spawns with a fresh Bridge token). The official CLI's stored user OAuth token (`bin/st_client.py`) verified live for: device list/status, device commands, rules CRUD, and a **direct location-mode PUT (HTTP 200)** — the mode-set 403 wall is Bridge-token-specific and does not apply to this lane. ST mode had drifted to Night overnight and was set back to Home through this lane.
- **HA native entry state:** re-linked 2026-12-03 via a one-time token (HA created its own SmartThings app), but its event-subscription create is refused while the developer plan sits at 236% of its API limit; the plan resets **Dec 14, 2026** and the entry is expected to recover then (support ticket 1630085; the Nov 17 approved exemption was never actually applied by SmartThings).
- **Interim bridge (retire after Dec 14):** `~/workspace/goals/manage-my-smart-home/hidden_files/st-bridge/` (runbook: its README.md). A 5-minute poll on the user-token lane feeds HA template entities that reproduce the native integration's entity ids; commands return over a loopback HTTP server (:18788) called by HA rest_command entries. Both systemd units are registered in the durability manifest (units-manifest.tsv) — the first install was wiped by a VM replacement within the hour, so manifest registration is mandatory, not optional.

## SSE entitlement status update (2026-12-13)

The entitlement is intermittent, not durably restored. At about 11:44 AM EST on Dec 13, 2026, POST /v1/sse/subscriptions returned HTTP 200, the test subscription was deleted, and HA entry 01M9J23SQ757K2QZ5F06RYP4TJ reloaded to loaded; kitchen Slate Switch entities appeared in HA but stayed unavailable because that switch has been offline since late morning Dec 11, 2026. After a later HA restart the entry returned to setup_error with "SmartThings subscription required", and a fresh probe with the HA entry token at about 1:37 PM EST returned HTTP 403 ForbiddenError, requestId 6b1ee562000000001aa980ed502a6392. Keep the interim st-bridge and the daily smartthings-sse-entitlement-watch in place. Ticket 1630085 remains open; support asked about Account Data Access, access was not enabled, and the open question is whether support still requires it or can close the ticket. Do not retire the bridge or disable the watch until a fresh probe returns 200 and the HA entry survives a restart loaded.

## Quota budget and guard (2026-12-04)

**Standing mandate (Jonathan, 2026-12-04): "Do everything in your power to make sure we never burn through our quota again."** The API Developer Plan allows **100,000 API calls per monthly cycle; the cycle runs the 4th to the 3rd** (re-subscribed 2026-12-04 after Support's cancel/refund/repurchase reset, Order ID 8803466, $5.43/mo, renews on the 4th). The previous cycle died at 244% of the cap. Note: as of 2026-12-04 evening the plan is active but SSE subscription creation still returns 403 (ticket 1630085, chased again 2026-12-04 with requestId 6b1352cd00000000293a04bdc4ea19d1); the HA native entry loads the moment Support restores that entitlement, and the Dec 15, 2026 cutoff for the old integration stands.

### Rules
1. **No new polling consumer of api.smartthings.com without a budget line in this section.** Event-driven (SSE/webhook/HA-native) beats polling; a local cached read (bridge snapshot, HA state, mode-sync-state) beats any live call.
2. **Every consumer is instrumented.** The `st` Bridge wrapper and the st-bridge CLI lane append one line per API call to `hidden_files/quota/calls-*.log` in the smart-home goal; `bin/st_quota_watch.py` aggregates them daily.
3. **Thresholds (projected cycle-end vs the 100k cap):** under 50% silent; 50% log only; **75% WARN in the Smart Home lane**; **90% EMERGENCY: automatic load shed** (quota-shed.flag raises the settle-heal SmartThings reload cooldown to 24h and the st-bridge sync timer slows to 15 min) plus a report to Jonathan. The watch runs daily as cron `smartthings-quota-watch`; state lives in `hidden_files/quota/quota-state.json`. A Developer Console usage read can be recorded there as `console_anchor` and supersedes counter sums for usage-to-date.
4. **Failed lanes do not retry on tight cadences.** A consumer erroring repeatedly gets throttled or retired, never left hot-looping (the pre-guard HA setup-reload burst every 30 min is the canonical example).

### Consumer budget (post-guard state, 2026-12-04)
| Consumer | Lane | Cadence | Calls | Status |
|---|---|---|---|---|
| st-bridge sync (HA template feed) | CLI user token | 5 min, tiered | ~6.8 avg/sync (~1,970/day) | Active; fast tier (mode + 3 multisensors + Smart Plug) every cycle, slow tier (lights + phones) every 6th, device list cached 24h. Retires when the HA native entry loads. |
| HA native integration | HA's own app | SSE + setup | setup burst ~15/attempt; steady state event-driven | Blocked on the SSE 403; settle-heal reload cooldown for this entry is 2h (24h under shed), was 30 min. |
| `st` Bridge wrapper (mode-sync verification, Tell Muse, ad hoc) | Muse Bridge OAuth | on demand | a handful/day | Lane currently dead (401, grant revoked server-side); counted anyway. |
| Dashboard push, entity store, TV ambient, home_context | (were Bridge OAuth) | 5 min / 10 min / 60 s / on demand | **0** | Rewired 2026-12-04 to local sources (bridge snapshot + HA API). Previously ~13 + ~10 + ~8 calls per cycle respectively (~50k+/month combined). |
| CSI calibration capture | Bridge OAuth history | hourly | 0 | **Retired 2026-12-04** (cron disabled): feed stalled since 2026-11-30, verdict weight 0.0, calls were failing 401. Re-enable only with a fixed board stream and a budget review. |
| Roborock ST night latch | Bridge OAuth | nightly | 0 | **Retired 2026-12-04**: dead-lane call; HA legs own night-clean state. |
| SmartThings Find (SmartTags) | Find API surface | HA integration polling | not counted | Different API family; presumed outside the developer-plan meter. Revisit if the console shows otherwise. |

### Worst-case projection at guard build time
Bridge ~59k/month if the CLI lane is metered (unverified; the console anchor will settle it), HA setup bursts ~0.4k/month at the 2h cooldown, wrapper ~0.1k. Total worst case ~60% of cap, inside the LOG band; the projection logic warns weeks ahead if the pace rises (e.g. bridge + native overlap before the bridge retires).

### Metering correction (2026-12-16)
The CLI lane is NOT metered: Samsung meters registered OAuth API Access Apps, and the bridge rides the official CLI user token (controller:stCli). Console proof Dec 11, 2026: Plan Usage 3,088 of 100,000 while the CLI counter alone stood above 16,000. The watch now excludes the CLI lane from used/projected (reported as `st_bridge_cli_lane_unmetered`) and anchors on the Dec 11 console read; corrected projection Dec 16, 2026: 3,088 used (3.09%), about 7,554 projected (7.55%), verdict OK, replacing the bogus 76.4% WARN. The counted CLI pace was still wasteful in its own right: circadian re-sent the same Kelvin to 8 lights every 10 min all night (about 650 commands + 640 verify reads/day). The bridge `/reassert` lane now dedupes repeat adjustments to the same target within an hour (Kelvin bucketed to 100K) with no API call, and skips the command when the verified state is already within tolerance; direct `/cmd` clears the cache. Verified with simulated calls Dec 16, 2026 and the server restarted active.


## VPS home egress (added 2026-12-09)

- The core lanes of this connector are APIs and do not run through the VPS. The one VPS route in this doc, a Samsung re-auth completed through a VPS Chrome surface, is VPS browser traffic when it is used and follows the rule below. Use the canonical Chrome for that route, never an ad-hoc launch.

- Traffic on this lane goes through the VPS home egress. The canonical desktop Chrome on the VPS (CDP 9230) is already launched with `--proxy-server=socks5://127.0.0.1:11055`, the dedicated vps-egress SOCKS server whose exit node is at his home. Egress on the box is per-process, not system-wide, so any other browser or process launched on the VPS for this connector must be pointed at `socks5://127.0.0.1:11055` the same way, or it egresses from the box datacenter IP 167.233.41.12. Verify before working: a check through the SOCKS (for example curl --socks5-hostname 127.0.0.1:11055 to an IP echo service) must return a residential IP, never 167.233.41.12. If verification fails, fix the launch first and do not retry the service from the datacenter IP. Full rule: `local-vps-egress-verify` and the Egress rule in `custom.epic-games`.

## Lane status update (2026-12-15 heal, about 9:36 PM ET)
- Fresh probe: `st devices` died with a traceback, Bridge OAuth refresh HTTP 401. The official CLI user-token lane answered GET /devices HTTP 200 with 29 devices at 9:29 PM ET. `stmcp devices --no-status` still fails: the MCP server does not answer initialize, because it spawns with the dead Bridge token.
- Heal landed: `bin/st` (and its skills-tree mirror, byte-identical again after this fix) now falls back to the official CLI user token when Bridge refresh fails or returns HTTP 401, refreshes that token once through the official CLI on a user-token 401, counts every call in the quota log on both copies, and exits cleanly with the HTTP status instead of a traceback. Re-probe at 9:36 PM ET: `st devices` exit 0, 29 devices.
- Still degraded, not healthy: the MCP primary route and the Bridge grant remain down. Restoring them needs Jonathan's Samsung sign-in for a Bridge re-auth through a VPS Chrome surface (documented in the Auth section, still unverified as a route), then `st devices` verification and one forced refresh cycle. Do not churn the token store before that sign-in.

## Lane status update (2026-12-16 heal attempt, about 9:55 AM to 10:21 AM ET)
- Re-probe: `st devices` exit 0 with 29 devices through the official CLI user-token fallback. `stmcp devices --no-status` still fails with MCP server did not answer initialize, so the Bridge grant and MCP primary route remain down. The working CLI token was not touched.
- Bridge re-auth attempt: my.smartthings.com/advanced in the VPS canonical Chrome CDP 9230 Default profile (pinned and verified by Profile Path, home egress residential) redirected to Samsung account sign-in. The Google sign-in option did not navigate, and no autofill filled the Samsung email field. No token store churn, no refresh forced.
- Verdict: staged, not fixed. Exact ask: Jonathan completes Samsung sign-in (Google-linked account) in the VPS Default Chrome surface, then Bridge re-auth, `st devices` verification, one forced refresh cycle, and an stmcp re-probe can run.

## Non-CDP GUI retry Dec 16, 2026: staged, degraded
- Lane: VPS gadget homelink-fc4edd GUI (xdotool/scrot, DISPLAY :20) driving the canonical Chrome Default profile (~/chromedesktopprofile) with proxy socks5://127.0.0.1:11055, exit node Shield 100.82.130.50, egress verified residential (value not recorded). The CDP interface was not used, though the keeper listener was present.
- Attempt: my.smartthings.com/advanced redirected to Samsung sign-in (German), with no autofill in the Samsung fields. The CLI lane is unchanged: 29 devices through the official CLI user-token fallback.
- Verdict: degraded (Bridge grant and MCP primary route still down). Staged ask: Jonathan completes Samsung sign-in, then Bridge re-auth, st devices verification, one forced refresh cycle, and an stmcp re-probe can run.

- Update Dec 16, 2026 about 3:52 PM ET: CLI fallback verified again at 29 devices. my.smartthings.com/advanced redirected to account.smartthings.com login, which stayed on Loading and never presented Samsung sign-in on the VPS non-CDP GUI lane, so Bridge re-auth and MCP verification remain staged. Human step: complete Samsung sign-in as Jonathan in VPS Default Chrome when the page renders, then Bridge re-auth plus st devices and stmcp verification. No device commands sent, no token store touched.

Status Dec 27, 2026 about 5:00 PM ET: degraded stands. CLI fallback probe exit 0, 32 devices; Bridge/MCP still fails initialize. Jonathan step: Samsung sign-in in VPS Default Chrome for Bridge re-auth, then verification probes.

Status Dec 29, 2026: degraded. Fresh probe: CLI st devices returned 32 devices clean. Bridge and MCP still fail to initialize per the Dec 29, 2026 auto-repair run. Jonathan step unchanged: Samsung sign-in in VPS Default Chrome for Bridge re-auth. CLI fallback reads only until then.
