---
name: morphing-attachment-picker
description: Build the ChatGPT / Grok Bot iOS 26 Liquid Glass morphing attachment picker in SwiftUI — one continuous glass surface morphing from a 34pt '+' trigger into a 3-row menu and a concentric floating 3-column PhotoKit grid or inline camera, with shared-element photo flight back into the composer. Use when implementing iOS 26 Liquid Glass attachment pickers, morphing popovers, or recreating the OpenAI / Grok iOS 26 file picker.
---

# Morphing Attachment Picker (iOS 26 Liquid Glass)

Build a native SwiftUI attachment picker where a composer's `+` button morphs directly into a 3-row Liquid Glass menu, expands into a concentric floating 3-column photo grid or inline camera viewfinder, and flies selected photos straight into the composer strip as the glass collapses back into `+`.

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

## Non-Negotiable iOS 26 Liquid Glass Rules

1. **One continuous morphing surface**: Never dismiss a menu and present a modal `.sheet`. Drive `.closed` (`34 pt` circle) -> `.menu` (`256 x 184 pt`) -> `.photos`/`.camera` (`10 pt`-inset floating card) from one `RoundedRectangle(cornerRadius:style: .continuous)`.
2. **Never animate `.opacity` on `.glassEffect(_:in:)`**: Animating opacity on a glass view breaks iOS 26 backdrop refraction. Transition `.regular` <-> `.identity` instead.
3. **Unclipped glass, clipped sibling overlay**: Never apply `.clipped()` directly to the `.glassEffect` layer (it cuts off the specular rim). Keep glass unclipped on the background shape and clip inner content in a sibling `.overlay` with `.clipShape(shape)`.
4. **Natural-size transform scaling**: Render inner views (menu, grid, camera) at their full natural size and scale by `currentWidth / naturalWidth` anchored to `.bottomLeading` so text never re-wraps and grid cells never reflow mid-spring.
5. **Morphing floating controls**: Wrap the bottom `<` back button and `All Photos` / `Add N Photos` pill in a `GlassEffectContainer` with `.glassEffectID(_:in:)` so the pill reshapes fluidly as selection count changes.

## Shared-Element Photo Flight & System Pickers

- **Shared coordinate space**: Wrap the composer, morphing picker, and flight overlay in `.coordinateSpace(name: "stage")`. Capture `+` trigger, grid cell, and composer slot rects with `PreferenceKey`s.
- **Flight on confirm**: Keep newly appended composer thumbnails hidden (`opacity(0)`) while in flight, animate a transient overlay from source cell rect -> composer slot rect (`.spring(duration: 0.44, bounce: 0.14)`), and collapse the sheet back into `+` (`.spring(duration: 0.34, bounce: 0.0)`).
- **Avoid presentation collisions**: Attach `.photosPicker`, `.sheet`, and `.fullScreenCover` to separate view nodes—never stack multiple presentation modifiers on the same view.
- **Front camera mirroring**: Flip horizontally only with `.scaleEffect(x: isFrontCamera ? -1.06 : 1.06, y: 1.06)` (never scalar negative scale).
- **Swift 6 & iOS 26 hygiene**:
  - Use `@Environment(\.displayScale)` instead of deprecated `UIScreen.main`.
  - Mark `UIImagePickerControllerDelegate` / `UIDocumentPickerDelegate` callbacks `nonisolated` and bridge back with `MainActor.assumeIsolated`.
  - Hide inactive state views with `.accessibilityHidden(state != .target)` and assign distinct `.accessibilityIdentifier` values (`"photos-back"`, `"camera-back"`).

## Additional Resources

- Copy-paste SwiftUI glass, `GlassEffectContainer`, shared-element flight, Swift 6 UIKit delegate, and spring presets: [references/liquid-glass-morphing.md](references/liquid-glass-morphing.md)
- Full reference implementation (single-file drop-in, Swift Package, and demo app): [Alhwyn/morphing-attachment-picker](https://github.com/Alhwyn/morphing-attachment-picker)
