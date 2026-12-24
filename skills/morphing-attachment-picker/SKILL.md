---
name: morphing-attachment-picker
description: Implement the ChatGPT / Grok Bot iOS 26 Liquid Glass morphing attachment picker in SwiftUI with a 3-row menu, inline PhotoKit grid, PhotosPicker handoff, camera capture, and UIDocumentPickerViewController file picker. Use when building chat composer attachment pickers or recreating the OpenAI / Grok iOS 26 file picker.
---

# Morphing Attachment Picker (iOS 26)

Build a native SwiftUI attachment picker where a composer's `+` button morphs directly into a 3-row Liquid Glass popover menu and expands into a concentric floating 3-column photo grid or inline camera viewfinder.

## Measured Geometry (390x844 pt @3x Baseline)

| Element | Value |
| --- | --- |
| Composer capsule | `16 pt` horizontal inset, min height `52 pt`, leading padding `10 pt` |
| `+` trigger circle | `34 x 34 pt` (`17 pt` corner radius) |
| Menu popover | `256 x 184 pt` (`3` rows x `52 pt` + `14 pt` vertical padding, `34 pt` continuous radius) |
| Menu icon badges | `34 pt` circles: Photo or video `#1EA043`, Take photo `#8E8E93`, Choose file `#0271FF` |
| Floating sheet | `10 pt` inset from left/right/bottom display bezel, `45 pt` continuous corner radius |
| Photo grid | `3` columns, `1:1` square cells, `1.5 pt` spacing, ordered blue selection badges (`1`, `2`, ...) |
| Composer thumbs | `72 x 72 pt`, `8 pt` spacing, `16 pt` continuous corner radius |

## Implementation Steps

1. **Capture the `+` trigger anchor**: Wrap the composer and picker overlay in a shared `.coordinateSpace(name: "stage")` and publish the `+` button rect through a `PreferenceKey`.
2. **Drive 3 states from one container**:
   - `.closed`: `anchor` frame, corner radius `anchor.width / 2`
   - `.menu`: `256 x 184 pt` anchored bottom-left over the `+` well (`x = max(16, anchor.minX - 10)`, `bottomY = anchor.maxY + 10`)
   - `.photos` / `.camera`: `width = min(stageWidth - 20, 430)`, `height = min(max(stageHeight * 0.575, 440), 530)`, inset `10 pt` from physical bottom
3. **Follow iOS 26 Liquid Glass rules**: Keep `.glassEffect(isOpen ? .regular : .identity, in: shape)` unclipped in the background and clip inner content in a sibling overlay scaled by `currentWidth / naturalWidth` from `.bottomLeading`.
4. **Wire media pickers cleanly**:
   - **Inline grid**: `PHCachingImageManager` + `PHAsset` (`@Environment(\.displayScale)` instead of deprecated `UIScreen.main`), showing video duration labels (`m:ss`) and ordered selection count badges.
   - **Full library handoff**: Present SwiftUI `PhotosPicker` from the bottom-right `All Photos` glass pill.
   - **Files**: Bridge `UIDocumentPickerViewController` via `UIViewControllerRepresentable`.
   - **Camera**: Use an inline viewfinder or `UIImagePickerController` bridge; flip front-camera preview horizontally only with `.scaleEffect(x: isFrontCamera ? -1.06 : 1.06, y: 1.06)` (never scalar negative scale).

## SwiftUI Pitfalls to Avoid

- **Presentation collisions**: Never stack `.photosPicker`, `.sheet`, and `.fullScreenCover` on the same view node—attach each presentation modifier to a separate sibling or child view.
- **Swift 6 strict concurrency**: Mark `UIImagePickerControllerDelegate` and `UIDocumentPickerDelegate` callbacks `nonisolated` and hop back with `MainActor.assumeIsolated`:

```swift
nonisolated func documentPicker(
    _ controller: UIDocumentPickerViewController,
    didPickDocumentsAt urls: [URL]
) {
    MainActor.assumeIsolated {
        onPick(urls)
    }
}
```

- **Accessibility isolation**: Apply `.accessibilityHidden(state != .photos)` on inactive state views and distinct `.accessibilityIdentifier` values (`"photos-back"`, `"camera-back"`) so VoiceOver and UI tests target only the visible controls.

## Reference Implementation

Full single-file drop-in, Swift Package, and runnable Xcode demo app:
[Alhwyn/morphing-attachment-picker](https://github.com/Alhwyn/morphing-attachment-picker)
