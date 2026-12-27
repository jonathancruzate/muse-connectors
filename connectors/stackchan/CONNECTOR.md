# StackChan

- Use StackChan when Jonathan asks about his M5Stack StackChan desk robot, Pingwina's embodied face, voice notes or realtime call through it, head gestures, LEDs, wake word, firmware build/flash, or recovery. Docs-only connector, no helpers, no credentials stored here.
- Hardware: M5Stack Stack-Chan, CoreS3 ESP32-S3, 16MB flash, 8MB PSRAM, 320x240 touch display, dual mics, 1W speaker, two feedback servos, 12 base RGB LEDs. Gift Dec 24, 2026, Muse Gadget SDK firmware flashed Dec 26, 2026, final face Dec 27, 2026.
- Lane: paired Muse gadget device commands for operation; PC lane for build/flash over USB serial. No browser lane, no API key in this doc.

## Final state Dec 27, 2026
- Face: wide short head base, small tuft, pre-chullo original penguin, no hat, no scarf, no body. Pixel renderer flashed Dec 27, 2026 12:42 AM EST, health ok, Jonathan approved perfect.
- Bottom straight flush with display bottom, empty black above, natural proportions. Watch face Pixel Large, source Built-in, avatar sync on, small-full-reply off, face backdrop plain black.
- Static face: morning/night outfit automations do not redraw StackChan, theme LED leg only.
- Theme LED Pingwina pink ff69b4 (255,105,180) accents and pending; error red. Theme change updates LEDs same run.
- Lean firmware: avatar sync/face, realtime voice greeting tap-interrupt, reply notify, wakeword starts call (listening off until Settings Sound), PSRAM buffers/stacks, brightness floor, board avatar_px 240, speaker speech chain 400Hz HPF, custom 6M OTA partitions.
- All-options build OOM flash/DMA, do not retry. Camera parked upstream.

## Commands
- device.health, device.guide, display.show_animation, face.set, sound.play, stackchan.look, stackchan.gesture, stackchan.lights, wakeword.disable.
- Hold talk voice note brief text reply; tap realtime call; wake Hey Muse after enabling.

## Safety
- Never commit or print SDK token, Wi-Fi, MAC/serial, state, generated sdkconfig. Token serial provisioned, pairing in NVS survives reflash.
- Factory backup before first flash, M5Burner restore route. Verify health/lights/nod/face after flash.
- Skill: local-stackchan.
