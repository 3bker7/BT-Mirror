# BT Mirror — شاشة التليفون على اللابتوب بالبلوتوث

**تحميل:** [btmirror.apk](download/btmirror.apk) (33 KB) · **صفحة المشروع:** https://3bker7.github.io/BT-Mirror/

![صفحة التحكم](https://3bker7.github.io/BT-Mirror/screenshot.png)

Phone screen + mouse/keyboard control on a Windows laptop over Bluetooth only, with nothing installed on the laptop: the phone serves a page, the laptop opens it in a browser.

## How it works

```
[Android phone]                         [Windows laptop]
MediaProjection -> JPEG (360x800, q50)  Browser page  http://192.168.44.1:8080/
  |                                        |
  +-- HttpServer (0.0.0.0:8080) <---- Bluetooth PAN (BR/EDR, 1.0-1.45 Mbit/s) ---->|
  |     /          page                   <img src="/stream">   MJPEG
  |     /stream    multipart/x-mixed-replace
  |     /status    JSON (fps, bytes, size)
  |     /config    width/quality/fps/bandwidth cap
  |     /input     form POST: tap|swipe|scroll|text|key
  +-- AccessibilityService (dispatchGesture / ACTION_SET_TEXT / global actions)
```

- Transport: Bluetooth PAN (NAP on the phone, PANU on Windows). Also works unchanged on a Wi-Fi hotspot because the server binds 0.0.0.0.
- No external asset, no CDN, no analytics: the page is 6 KB of inline HTML/CSS/JS served by the phone, with a CSP that blocks anything external.
- Frames are WebP by default (30-40% smaller than JPEG at the same quality) and JPEG on Android 10 and older.
- Adaptive: the server keeps the stream inside a byte budget (120 KB/s on Bluetooth, 1200 on Wi-Fi), lowering quality first, then fps.

## Files

- `src/com/ingobia/btmirror/MainActivity.java` — one screen: three one-time permissions, live URLs per interface.
- `src/com/ingobia/btmirror/MirrorService.java` — foreground service: capture, JPEG encode, bandwidth control, input mapping.
- `src/com/ingobia/btmirror/Injector.java` — Accessibility service that applies touch and typing.
- `src/com/ingobia/btmirror/Network.java` — finds the address to open (Bluetooth tethering is 192.168.44.1).
- `src/com/ingobia/btmirror/core/HttpServer.java` — plain-Java HTTP server (keep-alive, MJPEG, form input). No Android imports, so it is testable on a desktop JVM.
- `src/com/ingobia/btmirror/core/Page.java` — the controller page.
- `test/.../ServerTest.java` — desktop harness: serves a folder of JPEGs so the protocol can be exercised with curl or a browser.
- `build.sh` — builds and signs the APK with aapt2/d8/apksigner (no Gradle, no network).

## Decisions and why

- **Bluetooth PAN, not BLE.** BLE GATT gives tens of KB/s; BR/EDR PAN gives 1.0-1.45 Mbit/s of real TCP. DuoDesk (GPL-3.0) uses BLE as a byte pipe for its control channel and moves the video to the network for exactly this reason.
- **WebP, not JPEG.** Measured on the same UI frame: 480x1066 q50 is 16 KB as WebP and 27 KB as JPEG; 360x800 q50 is 12 KB vs 17 KB. That buys 480-wide instead of 360-wide at the same bandwidth. `multipart/x-mixed-replace` with `image/webp` parts was verified to update live in Chromium.
- **MJPEG over plain HTTP, not WebSocket/H.264.** One direction, whole frames, no keyframes, auto-reconnects by itself; a WebSocket server would add ~150 lines for no gain at 5 fps.
- **Accessibility, not root or wireless debugging.** dispatchGesture for touch, ACTION_SET_TEXT for typing, global actions for back/home/recents.
- **Nothing installed on Windows.** The phone is the server; the laptop only needs a browser.

## Measured

| capture | format | q | frame | 5 fps needs |
|---|---|---|---|---|
| 360x800 | WebP | 50 | 12 KB | 0.5 Mbit/s |
| 360x800 | JPEG | 50 | 16 KB | 0.7 Mbit/s |
| 480x1066 | WebP | 50 | 16 KB | 0.65 Mbit/s (default) |
| 480x1066 | JPEG | 50 | 25 KB | 1.0 Mbit/s |
| 720x1600 | JPEG | 50 | 45 KB | 1.8 Mbit/s (too much for Bluetooth) |

- Server on loopback: 64.7 Mbit/s, 460 fps (so the link is the limit, not the code).
- Through a 120 KB/s throttle (a Bluetooth budget): 5.1 fps sustained, 88 KB/s, no stall.
- Real server serving 480x1066 WebP: 5.2 fps, 82 KB/s (0.67 Mbit/s), verified in Chromium with live input.
- Bluetooth PAN practical throughput: 1.0-1.45 Mbit/s (theoretical 2.1), per a vendor iperf3 measurement of PAN.

## Limits

- MediaProjection consent cannot be avoided on Android 14+: one tap per session. It stays valid while the service runs.
- Android does not give third-party apps the tethering switch: enabling Bluetooth tethering is one tap in Settings, and it is remembered.
- Screen capture stops when the phone screen turns off; the service holds a SCREEN_DIM wake lock, which needs confirming on HyperOS.
