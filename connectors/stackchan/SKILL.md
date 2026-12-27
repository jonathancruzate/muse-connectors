---
name: local-stackchan
description: Operate Jonathan's M5Stack StackChan desk robot running Muse Gadget SDK firmware: animated head face, voice notes, realtime call, head gestures, theme LEDs, lean firmware build/flash on his PC, recovery. Final state Dec 27, 2026.
---

# StackChan (Pingwina desk robot)

Device gadget-XXXXXX, M5Stack Stack-Chan (CoreS3, ESP32-S3, 16MB flash, 8MB PSRAM), gift from David Dec 24, 2026. Goal goal_XXXX. Adapted from MuseChan AGENT-RULES at Jonathan's order Dec 26, 2026.

## Final face (Dec 27, 2026, Jonathan approved perfect)
- Base: goal hidden_files/avatar/pingwina-head-base.webp, wide short head, small tuft, pre-chullo original penguin. No hat (chullo is a hat, she embodies robot), no scarf (Diglett), no body/belly/feet.
- Pixel renderer hash 17d87c40 flashed Dec 27, 2026 12:42 AM EST, health ok. Bottom straight line flush with display bottom, empty black space above, natural proportions, not elongated, chin close under beak.
- Do not crop hat out of an image; redraw from approved head base. Generated no-hat edit had giant forehead, do not use.
- Static face: no outfit automation redraw. Morning 6:00 AM weather and night 8:00 PM pajama automations keep theme LED leg only.
- Settings: Watch face Pixel, size Large, source Built-in, avatar sync on, small-full-reply off, face.jpg plain black. Avatar pick is static picture; removing sync blacks face; small-full-reply steps avatar aside for text.
- Never stack face.set backdrop under pixel avatar. One head only.

## Talking
- Hold talk: voice note, transcribed, reply brief text on face, full answer chat. Spoken note replies unreliable upstream.
- Tap: realtime voice call, greeting, tap-to-interrupt. Wake word Hey Muse compiled, listening off until Settings > Sound enables, starts call.
- Call start by Muse verified Dec 27, 2026 1:27 AM EST: stackchan.call_start handler must call muse_input_call(), NOT muse_voice_call_start() (that alone does nothing visible). Registry entry in esp32/main/noise_control.cpp add_command block beside look/gesture/lights, else device.invoke says not declared. Dance gesture STACKCHAN_DANCE in moves/commands plus app.c gesture table.
- Pet/expressions already SDK: screen touch pet muse_state_make_happy, happy hop, hearts, blush, sparkles, blink/gaze per mode. Top three-zone touch sensors (Si12T I2C 0x68, CH1-3, strength>=2 rising edge, 1s cooldown, 10s boot grace) toggle call/hangup, flashed Dec 27, 2026 1:52 AM EST: not in call muse_input_call() starts, in call muse_voice_call_end() hangs up. Top touch is call toggle, not pet.
- Audio didn't start caption means voice task/audio init failed that boot (speaker unavailable). Fix: reset device, verify sound.play chime, then call_start. Verified Dec 27, 2026.
- Automatic problem message after note is backend noise, ignore.
- Commands: device.health, stackchan.look yaw -80..80 pitch -15..55, stackchan.gesture name nod/shake/look_around/dance, stackchan.call_start, stackchan.look_at_me, stackchan.lights r/g/b hold_s, face.set, display.show_animation, sound.play, wakeword.disable. Not head commands while listening.

## LEDs and theme
- Theme color Pingwina pink ff69b4 (255,105,180): renderer accents idle/listening/thinking/speaking/working pink, error red, pending LED pink, dynamic strip state colors preserved.
- Anytime theme color changes, StackChan LEDs change same run: update state.json theme_color, renderer accents, stackchan.lights immediately, rebuild if accent changed, verify device.
- Idle breathing dim pink LED, all boot/listening/thinking/speaking states pink ratio, low battery dark.
- Red outline flashing in call reported Dec 27, 2026, unverified after pink accents.

## Firmware lean recipe (verified)
- Stock stackchan plus AVATAR_SYNC, AVATAR_FACE, REALTIME_VOICE, REALTIME_VOICE_GREETING, TAP_TO_INTERRUPT, REPLY_NOTIFY, WAKEWORD_ENABLE, WAKEWORD_STARTS_CALL, STATIC_BUFFERS_IN_PSRAM, STACKS_IN_PSRAM, SETUP_TASKS_IN_PSRAM, BRIGHTNESS_FLOOR. Board patch: avatar_px 240, speaker_speech_chain true, speaker_dsp_hpf_hz 400.
- All-options fails flash and DMA RAM. Custom partitions 6M OTA slots keep. RAM Dec 27: internal free about 48KB, PSRAM about 2.3MB.
- Build/flash PC C:\sc, all.bat, COM7 921600, log C:\sc\all-run.log, gadget invoke timeout normal build continues. Short path required, delete build dir when defaults change, hash verify transfers.
- Token/Wi-Fi/pairing in NVS survive reflash. Token serial provisioned, secure file and Google Keep, never print/commit. Factory backup on PC, copy owed, M5Burner restore.
- Never WASM apps (disables commands), Secure Boot, flash/NVS encryption, eFuse attestation, BLE standalone, bench options.
- Verify health, lights, nod, face on device after every flash. Check repos/docs before guessing settings.
- Secrets never committed: tokens, Wi-Fi, MAC/serial, state/pending, generated sdkconfig. Renderer/board/build script scrubbed may go GitHub.

- Look at Jonathan: prefer StackChan own camera stackchan.look_at_me (below), its angle is hers, no webcam calibration. PC webcam camera.snap remains fallback at Pingwina discretion.

## Camera look_at_me (working Dec 27, 2026)
- Superlight only, for knowing where to look: GC0308, QQVGA 160x120 RGB565 PSRAM fb_count=1, discard settle frames, skin-tone centroid sampled, deinit every capture, nothing streamed, no image leaves robot. Command stackchan.look_at_me returns found/cx/cy/coverage/yaw/pitch/heap; parent then stackchan.look yaw/pitch if found. Never while listening/in call/low battery.
- Verified found cx 0.41 cy 0.66 Dec 27, 2026. Closed loop: capture, look part way, re-capture, error shrinks, auto-calibrates sign/FOV.
- Key fixes: CAM_RST is AW9523B P1_0 (IO_EXPANDER_PIN_NUM_8), BSP resets expander low and never raises it, so cam_rst_release() sets output high before esp_camera_init, pin_reset=-1. RGB565 from GC0308/esp32-camera is byte-swapped, centroid must bswap16-decode or skin count is about zero. SCCB borrows BSP I2C bus (CONFIG_BSP_I2C_NUM, pin_sccb -1), XCLK GPIO2 in flashed build.
- Files: goal hidden_files/build/camera/ (stackchan_look_camera.c/.h, look_centroid.c/.h, CMake/idf_component esp32-camera gated, manifest). Registry noise_control.cpp, handler app.c.
- Desk presence: look_at_me found=true/false feeds HA emit below.

## Additions (Dec 27, 2026)
- LED patterns goal hidden_files/build/led_patterns.py: sparkle, party, rainbow, heartbeat, celebrate, breathe as stackchan.lights sequences, whole strip one color per call, end restoring theme pink.
- Clock/weather face goal hidden_files/build/clock_weather.py: 320x240 black/pink JPG for display.draw_file, America/New_York, weather supplied by parent, zero device RAM.
- Expressions inventory goal hidden_files/build/EXPRESSIONS.md: boot/idle/listening/thinking/speaking/error/off plus happy overlay compiled in, no named-expression command, combine LED pattern + sfx + gesture/look for on-demand.
- SFX goal hidden_files/build/sfx/: chirp, happy, sleepy, approval. Approval chirp below.

- Desk presence HA (Dec 27 2026): after look_at_me or PC webcam snap, emit `workspace/bin/muse-bus emit --event muse_stackchan_desk_presence --data '{"found": true|false, "source": "stackchan_look_at_me|pc_webcam"}'`. HA automation.stackchan_desk_presence sets input_boolean.jonathan_at_desk on immediately, off after 5 min debounce (mode restart, fresh found cancels pending off). Event-driven on-demand only, no polling cron, no LLM cost between checks. Example consumers: logbook (on), desk lamp automation.desk_lamp_when_jonathan_at_desk_example_disabled (off by default).
- Approval notification: when something needs Jonathan approval, play sfx/approval.mp3 via sound.play and pulse theme pink lights, once per approval, respect quiet hours unless urgent. Two-tone 880/1320Hz, made Dec 27, 2026.

## Everything additions (Dec 27, 2026, no pomodoro)
- Expressions: stackchan.expression wink/sleepy/surprised/none, allocation-free renderer overlay IDLE/THINKING only, dropped listening/speaking/error, heap gate internal <32KB refuse.
- Motion proximity: inside on-demand camera capture, PSRAM motion centroid, no resident polling camera, heap gate, abort on heap drop/audio regression.
- IR: stackchan.ir send/learn, NEC, TX GPIO5 RX GPIO10, RMT on-demand init/deinit with_dma=false, PSRAM RX, heap gates refuse <32KB abort <20KB, return heap before/during/after.
- Host zero-device-RAM: follow_loop closed-loop delta-yaw pose tracking gain/deadband/caps/stops, greeting sit-down, approval face/count, next-event/weather face, meeting indicator, sleep schedule, music dance. Files goal hidden_files/build/everything/.
- NFC parked: ST25R3916 bare RF, whole ISO14443-A firmware, always-on shared I2C polling, antenna under top call-toggle surface, footprint unprovable vs ~43KB internal. Alternative phone/HA tag automation.
- Daylight centroid: relaxed chromaticity skin heuristic plus clustering, night and day regimes, bswap16 RGB565.
- Draw faces: display.draw_file 320x240 generated faces approval/next-event/weather/meeting/sleep/clock, Watch face Pixel Large remains home face, return after.
- RAM rule: internal ~43KB hard budget, host/HA first, PSRAM, on-demand init/deinit, heap gates, one firmware feature build at a time, verify health/lights/nod/face/chime/call.
