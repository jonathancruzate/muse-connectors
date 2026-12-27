---
name: local-stackchan
description: Operate Jonathan's M5Stack StackChan desk robot running Muse Gadget SDK firmware: animated head face, voice notes, realtime call, head gestures, theme LEDs, lean firmware build/flash on his PC, recovery. Final state Dec 27, 2026.
---

# StackChan (Pingwina desk robot)

Device gadget-xxxxxx, M5Stack Stack-Chan (CoreS3, ESP32-S3, 16MB flash, 8MB PSRAM), gift from David Dec 24, 2026. Goal goal. Adapted from MuseChan AGENT-RULES at Jonathan's order Dec 26, 2026.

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
- Pet/expressions already SDK: touch pet muse_state_make_happy, happy hop, hearts, blush, sparkles, blink/gaze per mode. No separate head-touch sensor API, screen touch is pet surface.
- Audio didn't start caption means voice task/audio init failed that boot (speaker unavailable). Fix: reset device, verify sound.play chime, then call_start. Verified Dec 27, 2026.
- Automatic problem message after note is backend noise, ignore.
- Commands: device.health, stackchan.look yaw -80..80 pitch -15..55, stackchan.gesture name nod/shake/look_around/dance, stackchan.call_start, stackchan.lights r/g/b hold_s, face.set, display.show_animation, sound.play, wakeword.disable. Not head commands while listening.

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
- Never WASM apps (disables commands), Secure Boot, flash/NVS encryption, eFuse attestation, BLE standalone, bench options. Camera cannot wire in current SDK for StackChan/CoreS3: camera Kconfig only SenseCAP Watcher, Waveshare P4, ESP-Mosaico, no CoreS3 driver or camera.capture, DMA against 48KB internal. Use PC webcam at Pingwina discretion instead.
- Verify health, lights, nod, face on device after every flash. Check repos/docs before guessing settings.
- Secrets never committed: tokens, Wi-Fi, MAC/serial, state/pending, generated sdkconfig. Renderer/board/build script scrubbed may go GitHub.
- PC webcam discretion Dec 27, 2026: if StackChan camera cannot wire, Pingwina may use PC webcam at her discretion as her eyes instead.
