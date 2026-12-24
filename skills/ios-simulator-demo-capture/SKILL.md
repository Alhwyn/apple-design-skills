---
name: ios-simulator-demo-capture
description: Build, automate, and record 30fps iOS Simulator demo videos and multi-panel README preview images on macOS using xcodebuild, simctl, axe, and ffmpeg. Use when capturing iOS UI demos for PRs, READMEs, or social posts without hitting simctl framebuffer locks.
---

# iOS Simulator Demo Capture

Automate iOS Simulator UI flows and capture crisp 30fps MP4 videos and multi-panel preview images on macOS.

## 1. Build & Launch on a Booted Simulator

Reuse an already-booted simulator to save memory and CPU:

```bash
# Find booted simulator UDID
UDID=$(xcrun simctl list devices booted -j | python3 -c '
import json, sys
d = json.load(sys.stdin)["devices"]
for devs in d.values():
    for dev in devs:
        if dev.get("state") == "Booted":
            print(dev["udid"]); sys.exit(0)
')

# Build for simulator
xcodebuild \
  -project MyApp.xcodeproj \
  -scheme MyApp \
  -destination "platform=iOS Simulator,id=$UDID" \
  -derivedDataPath /tmp/app-dd \
  build CODE_SIGNING_ALLOWED=NO

# Install and launch
xcrun simctl install "$UDID" /tmp/app-dd/Build/Products/Debug-iphonesimulator/MyApp.app
xcrun simctl launch "$UDID" com.example.myapp
```

## 2. Make Controls Unambiguously Automatable

Before automating taps with `axe`:
- Hide inactive state layers with `.accessibilityHidden(state != .target)` so hidden views do not cause `Multiple accessibility elements matched` errors.
- Assign unique `.accessibilityIdentifier` strings (such as `"photos-back"` vs `"camera-back"`) to controls that share a visual icon or label.

## 3. Record 30fps Video with `axe`

Prefer `axe record-video` over `xcrun simctl io recordVideo` when driving UI taps concurrently—`simctl io recordVideo` often fails with `Resource busy` against active simulator daemons.

```bash
axe record-video --udid "$UDID" --fps 30 --output demo.mp4 &
REC_PID=$!

sleep 0.6
axe tap --udid "$UDID" --label "Attach"
sleep 0.8
axe tap --udid "$UDID" --label "Photo or video"
sleep 0.9
axe tap --udid "$UDID" --id "photos-back"
sleep 0.6

# Send SIGINT so the MP4 moov atom finalizes cleanly
kill -INT "$REC_PID"
wait "$REC_PID"
```

## 4. Extract a Multi-Panel README Preview Image

```bash
mkdir -p /tmp/preview_frames
ffmpeg -y -i demo.mp4 -vf "fps=1" /tmp/preview_frames/f_%02d.png

# Pick 4 representative frames and stitch side-by-side with dark gutters
ffmpeg -y \
  -i /tmp/preview_frames/f_03.png \
  -i /tmp/preview_frames/f_06.png \
  -i /tmp/preview_frames/f_10.png \
  -i /tmp/preview_frames/f_13.png \
  -filter_complex \
    "[0:v]scale=320:-1,pad=344:ih+24:12:12:color=#0B0B0D[a];\
     [1:v]scale=320:-1,pad=344:ih+24:12:12:color=#0B0B0D[b];\
     [2:v]scale=320:-1,pad=344:ih+24:12:12:color=#0B0B0D[c];\
     [3:v]scale=320:-1,pad=344:ih+24:12:12:color=#0B0B0D[d];\
     [a][b][c][d]hstack=inputs=4[out]" \
  -map "[out]" assets/preview.png
```

Always visually inspect extracted keyframes from `demo.mp4` and `assets/preview.png` before committing or posting.
