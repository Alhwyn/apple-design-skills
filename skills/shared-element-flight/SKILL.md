---
name: shared-element-flight
description: Coordinate SwiftUI shared-element flight animations across container boundaries using a shared CoordinateSpace and PreferenceKey frame maps. Use when flying thumbnails from a picker grid into a composer strip while the picker sheet collapses simultaneously.
---

# Shared-Element Flight in SwiftUI

Fly selected items smoothly from a source container (such as a photo grid cell) into a destination container (such as a rising composer attachment strip) while the source sheet collapses simultaneously.

## Architecture

Standard `matchedGeometryEffect` breaks down when the source container is mid-scale/mid-collapse and destination slots appear dynamically at the same moment. Use explicit stage-space rect handoff instead:

1. **Shared coordinate space**: Place `.coordinateSpace(name: "stage")` on the root `ZStack` hosting the composer, morphing picker, and flight overlay.
2. **Capture source rects**: Each grid cell reports its `CGRect` in `"stage"` via `PhotoCellFramesKey: PreferenceKey` (`[String: CGRect]`).
3. **Capture destination rects**: Each composer thumbnail slot reports its `CGRect` in `"stage"` via `AttachmentSlotFramesKey: PreferenceKey` (`[UUID: CGRect]`).
4. **Launch flight on confirm**:
   - Append the picked attachments to the composer model immediately, keeping their real thumbnails hidden (`opacity(0)`) while their IDs are in `inFlightIDs`.
   - Snapshot each item's `sourceRect` (from `cellFrames[assetID]`) into an array of `FlyingItem` overlays rendered on top of the root `ZStack`.
   - Collapse the picker sheet back to `.closed` with `.spring(duration: 0.34, bounce: 0.0)`.
   - On the next layout pass (once destination slot rects populate, or using a deterministic fallback rect above the composer), animate each `FlyingItem` from `sourceRect` -> `targetRect` with `.spring(duration: 0.44, bounce: 0.14)`.
   - On completion, remove the item from `inFlightIDs` and clear the overlay so the real composer thumbnail takes over seamlessly.

## Preference Key Pattern (Swift 6 Safe)

```swift
struct StageRectMapKey: PreferenceKey {
    nonisolated(unsafe) static var defaultValue: [String: CGRect] = [:]
    static func reduce(value: inout [String: CGRect], nextValue: () -> [String: CGRect]) {
        value.merge(nextValue(), uniquingKeysWith: { _, latest in latest })
    }
}
```

## Overlay Interpolation

```swift
struct FlyingThumbnailOverlay: View {
    let items: [FlyingItem]
    let landed: Bool

    var body: some View {
        ZStack(alignment: .topLeading) {
            ForEach(items) { item in
                let rect = landed ? item.targetRect : item.sourceRect
                let radius: CGFloat = landed ? 16 : 6

                Image(uiImage: item.image)
                    .resizable()
                    .scaledToFill()
                    .frame(width: rect.width, height: rect.height)
                    .clipShape(RoundedRectangle(cornerRadius: radius, style: .continuous))
                    .position(x: rect.midX, y: rect.midY)
            }
        }
        .allowsHitTesting(false)
    }
}
```

## Timing Checklist

- Hide real destination thumbnails (`opacity(inFlightIDs.contains(id) ? 0 : 1)`) until the flight settles so you never see double images.
- Keep `.allowsHitTesting(false)` on the flight overlay so the user can immediately type or tap while items finish landing.
- Animate corner radius (`6 pt` -> `16 pt`) alongside position and size so grid squares smoothly round into composer chips.
