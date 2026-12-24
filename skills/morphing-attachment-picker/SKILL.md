---
name: morphing-attachment-picker
description: Build the ChatGPT / Grok Bot iOS 26 Liquid Glass morphing image and attachment picker in SwiftUI — one continuous glass surface morphing from a 34pt '+' trigger into a 3-row menu and a concentric floating 3-column PhotoKit image picker with ordered multi-select, video durations, PhotosPicker handoff, shared-element photo flight into the composer, camera capture, and file picker. Use when implementing iOS 26 Liquid Glass image pickers, morphing attachment menus, or recreating the OpenAI / Grok iOS 26 file and photo picker.
---

# Morphing Attachment Picker (iOS 26 Liquid Glass)

Build a native SwiftUI image and attachment picker where a composer's `+` button morphs into a 3-row Liquid Glass menu, expands into a concentric floating 3-column PhotoKit image grid or inline camera, and flies selected photos straight into the composer strip as the glass collapses back into `+`.

## Measured Geometry (390x844 pt @3x Baseline)

| Element | Value |
| --- | --- |
| Composer capsule | `16 pt` horizontal inset, min height `52 pt`, leading padding `10 pt` |
| `+` trigger circle | `34 x 34 pt` (`17 pt` corner radius) |
| Menu popover | `256 x 184 pt` (`3` rows x `52 pt` + `14 pt` vertical padding, `34 pt` continuous radius) |
| Menu icon badges | `34 pt` circles: Photo or video `#1EA043`, Take photo `#8E8E93`, Choose file `#0271FF` |
| Floating photo sheet | `10 pt` inset from left/right/bottom display bezel, `45 pt` continuous corner radius |
| Sheet sizing | `width = min(stageWidth - 20, 430)`, `height = min(max(stageHeight * 0.575, 440), 530)` |
| Photo grid | `3` fixed columns, `1:1` square cells, `1.5 pt` spacing, `84 pt` bottom scroll inset |
| Composer thumbs | `72 x 72 pt`, `8 pt` spacing, `16 pt` continuous corner radius |

## Non-Negotiable iOS 26 Liquid Glass Rules

1. **One continuous morphing surface**: Never dismiss a menu and present a modal `.sheet`. Drive `.closed` (`34 pt` circle) -> `.menu` (`256 x 184 pt`) -> `.photos` / `.camera` (`10 pt`-inset floating card) from one `RoundedRectangle(cornerRadius:style: .continuous)`.
2. **Never animate `.opacity` on `.glassEffect(_:in:)`**: Animating opacity on a glass view breaks iOS 26 backdrop refraction. Transition `.regular` <-> `.identity` instead.
3. **Unclipped glass, clipped sibling overlay**: Never apply `.clipped()` directly to the `.glassEffect` layer (it clips the specular rim). Keep glass unclipped on the background shape and clip inner content in a sibling `.overlay` with `.clipShape(shape)`.
4. **Natural-size transform scaling**: Render inner views (menu, grid, camera) at their full natural size and scale by `currentWidth / naturalWidth` anchored to `.bottomLeading` so text never re-wraps and grid cells never reflow mid-spring.

## Image Picker Architecture (PhotoKit + `PhotosPicker`)

Use `PhotoKit` (`PHCachingImageManager` + `PHAsset`) for the inline grid—Apple's `PhotosPicker` cannot render inside a custom morphing glass card with ordered badges or report cell frames for shared-element flight—and hand off to `PhotosPicker` for browsing the full library without requiring full-library permission.

### 1. Authorization & Asset Fetching
- Request `PHPhotoLibrary.requestAuthorization(for: .readWrite)` lazily when the user taps **Photo or video**, never at app launch.
- Treat both `.authorized` and `.limited` as readable; on `.denied`/`.restricted`, show a clean fallback message prompting the user to tap **All Photos** (`PhotosPicker` works with zero PhotoKit permission).
- Fetch recents sorted newest-first (`NSSortDescriptor(key: "creationDate", ascending: false)`, `fetchLimit = 90`).
- Load grid thumbnails in `.task(id: asset.localIdentifier)` with `targetSize = CGSize(width: side * displayScale, height: side * displayScale)` using `@Environment(\.displayScale)` (never deprecated `UIScreen.main`), `.aspectFill`, `deliveryMode = .opportunistic`, `resizeMode = .fast`, and `isNetworkAccessAllowed = true`.

### 2. Grid Cells, Video Badges & Ordered Multi-Select
- Compute `cellSide = (sheetSize.width - 1.5 * 2) / 3` and lay out a flush 3-column `LazyVGrid` (`spacing: 1.5`) inside `ScrollView(showsIndicators: false)` with `.padding(.bottom, 84)` so the last row scrolls cleanly above the floating controls.
- Placeholder fill: `Color(UIColor.secondarySystemFill)`.
- **Video cells** (`asset.mediaType == .video`): `36 pt`-tall bottom scrim (`LinearGradient` `.clear` -> `.black.opacity(0.42)`) + bottom-right `m:ss` duration in `13.5 pt` semibold `.monospacedDigit()` white (`shadow(color: .black.opacity(0.45), radius: 2, y: 1)`, trailing `7 pt`, bottom `6 pt`).
- **Ordered selection** (`selectedAssetIDs: [String]`): Tapping triggers `UIImpactFeedbackGenerator(style: .light)` and animates with `.spring(duration: 0.25, bounce: 0.25)`. Render:
  - `Color.blue.opacity(0.16)` tint wash
  - `Rectangle().strokeBorder(Color.blue, lineWidth: 2.5)`
  - Top-right `24 x 24 pt` blue circle with `1.8 pt` white stroke and `13 pt` bold `.monospacedDigit()` 1-based index (`1`, `2`, `3`...), automatically renumbering when an earlier pick is deselected.

### 3. Floating Glass Controls (`GlassEffectContainer`)
Wrap the bottom overlay bar (`padding(.horizontal, 18)`, `padding(.bottom, 18)`) in `GlassEffectContainer(spacing: 16)` with `.animation(.spring(duration: 0.34, bounce: 0.2), value: selectedAssetIDs.count)`:
- **Back (`<`)**: `44 x 44 pt` circle (`.glassEffect(.regular.interactive(), in: .circle)`, `.glassEffectID("back", in: ns)`). Clears selection and morphs back to `.menu` (`.spring(duration: 0.42, bounce: 0.16)`).
- **Empty selection -> `All Photos`**: `44 pt`-tall capsule (`.glassEffect(.regular.interactive(), in: .capsule)`, `.glassEffectID("actionPill", in: ns)`). Closes the morphing panel, waits `0.18 s`, then presents `.photosPicker(...)`.
- **Non-empty selection -> `Add N Photos`**: Same `.glassEffectID("actionPill", in: ns)` morphs into `.glassEffect(.regular.tint(.blue).interactive(), in: .capsule)` with white semibold text (`count == 1 ? "Add 1 Photo" : "Add \(count) Photos"`) and `.contentTransition(.numericText())`. Trigger `UIImpactFeedbackGenerator(style: .medium)` on confirm.

### 4. High-Res Export & `PhotosPicker` Transfer
- **Inline confirm**: Resolve full images in exact selection order via `PHImageRequestOptions` (`deliveryMode = .highQualityFormat`, `isNetworkAccessAllowed = true`, `targetSize: CGSize(width: 1600, height: 1600)`, `.aspectFit`). Guard `withCheckedContinuation` with `!isDegraded && !resumed` so PhotoKit never double-resumes.
- **`PhotosPicker` confirm**: Load each `PhotosPickerItem` in order via `loadTransferable(type: Data.self)` -> `UIImage(data:)`, then reset `systemPickerItems = []`.

## Shared-Element Flight, Camera & File Picker

- **Photo flight**: Wrap composer, picker, and flight overlay in `.coordinateSpace(name: "stage")`. Report grid cell rects and composer slot rects via `PreferenceKey`s. On confirm, keep newly added `72 x 72 pt` composer thumbnails hidden (`opacity(0)`) while flying a transient overlay (`6 pt` -> `16 pt` radius, `.spring(duration: 0.44, bounce: 0.14)`) as the sheet collapses into `+` (`.spring(duration: 0.34, bounce: 0.0)`).
- **No presentation collisions**: Attach `.photosPicker`, `.sheet` (files), and `.fullScreenCover` (camera) to distinct view nodes—never stack multiple presentation modifiers on one view.
- **Camera & Files**:
  - Mirror front-camera preview horizontally only: `.scaleEffect(x: isFrontCamera ? -1.06 : 1.06, y: 1.06)` (never scalar negative scale).
  - Bridge `UIImagePickerController` and `UIDocumentPickerViewController` using `nonisolated` delegate methods + `MainActor.assumeIsolated` for Swift 6 strict concurrency.
  - Add `NSPhotoLibraryUsageDescription` and `NSCameraUsageDescription` to `Info.plist`.
  - Hide inactive state layers with `.accessibilityHidden(state != .target)` and set unique `.accessibilityIdentifier`s (`"photos-back"`, `"camera-back"`).

## Additional Resources

- Complete copy-paste SwiftUI code for `RecentPhotosModel`, `AssetGridCell`, `photoGridContent`, unclipped glass morphing, `GlassEffectContainer`, shared-element flight, and Swift 6 UIKit bridges: [references/liquid-glass-morphing.md](references/liquid-glass-morphing.md)
- Reference repo (single-file drop-in, Swift Package, and demo app): [Alhwyn/morphing-attachment-picker](https://github.com/Alhwyn/morphing-attachment-picker)
