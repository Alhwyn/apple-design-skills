---
name: reverse-engineering-ios-ui
description: Reverse-engineer iOS animations, geometry, corner radii, sRGB colors, and spring timings from screen recordings before implementing in SwiftUI. Use when recreating an Apple or third-party iOS UI interaction from a video or screen capture.
---

# Reverse-Engineering iOS UI from Screen Recordings

Measure exact layout geometry, colors, and spring choreography from a reference screen recording instead of guessing.

## Workflow

```
Task Progress:
- [ ] Step 1: Inspect video metadata (resolution, fps, duration)
- [ ] Step 2: Extract keyframes and build a contact sheet
- [ ] Step 3: Measure exact pixel bounds, insets, corner radii, and sRGB values
- [ ] Step 4: Count settle frames to derive SwiftUI spring duration and bounce
- [ ] Step 5: Side-by-side verify the recreation against the reference frames
```

## 1. Extract Keyframes (`ffmpeg`)

```bash
# Inspect resolution and frame rate
ffprobe -v error -select_streams v:0 \
  -show_entries stream=width,height,r_frame_rate,duration \
  -of default=noprint_wrappers=1 reference.mp4

# Extract frames at 10fps for overview (use 30fps around fast morphs)
mkdir -p /tmp/ref_frames
ffmpeg -y -i reference.mp4 -vf "fps=10" /tmp/ref_frames/frame_%03d.png

# Build a contact sheet without relying on drawtext
ffmpeg -y -i /tmp/ref_frames/frame_%03d.png -vf "scale=240:-1,tile=6x4" /tmp/ref_sheet.png
```

Divide pixel measurements by the device scale factor (`3` for modern `@3x` iPhones like `1170x2532` -> `390x844 pt`) to obtain SwiftUI points.

## 2. Sample Exact Pixel Bounds & sRGB Colors (macOS Native)

When Python lacks Pillow, run an inline Swift script using `CoreGraphics` and `ImageIO` directly on macOS:

```swift
import CoreGraphics
import Foundation
import ImageIO

let url = URL(fileURLWithPath: CommandLine.arguments[1])
guard let src = CGImageSourceCreateWithURL(url as CFURL, nil),
      let img = CGImageSourceCreateImageAtIndex(src, 0, nil) else { exit(1) }

let w = img.width, h = img.height
var pixels = [UInt8](repeating: 0, count: w * h * 4)
let ctx = CGContext(
    data: &pixels, width: w, height: h, bitsPerComponent: 8,
    bytesPerRow: w * 4, space: CGColorSpaceCreateDeviceRGB(),
    bitmapInfo: CGImageAlphaInfo.premultipliedLast.rawValue
)!
ctx.draw(img, in: CGRect(x: 0, y: 0, width: w, height: h))

func rgb(_ x: Int, _ y: Int) -> (Int, Int, Int) {
    let i = (y * w + x) * 4
    return (Int(pixels[i]), Int(pixels[i + 1]), Int(pixels[i + 2]))
}
print("Size: \(w)x\(h), sample:", rgb(w / 2, h / 2))
```

Measure:
- **Trigger & container bounds** (`minX`, `maxX`, `minY`, `maxY` in points)
- **Row pitch**: center-to-center distance between consecutive menu icon circles
- **Bezel inset**: distance from display edge to floating card edge (typically `8-12 pt` on iOS 26)
- **Corner concentricity**: inner card radius ~= display corner radius - bezel inset (`~45 pt` for `10 pt` inset)

## 3. Derive SwiftUI Springs from Frame Counts

At `30 fps` (`33.3 ms` per frame):
- Count frames from first movement to visual settle (e.g., `12 frames` ~= `0.40 s`).
- Check whether the container overshoots its target size by `2-6 pt` before settling:
  - Subtle overshoot -> `bounce: 0.14...0.20`
  - Critically damped dismiss -> `bounce: 0.0`
- Encode all measured constants in a dedicated `Metrics.swift` enum so geometry and animation tuning stay in one place.
