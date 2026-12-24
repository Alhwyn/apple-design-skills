# Liquid Glass Morphing Reference

Copy-paste SwiftUI patterns and spring presets for `morphing-attachment-picker`.

## Spring Timings

```swift
static let morphOpenSpring   = Animation.spring(duration: 0.40, bounce: 0.20) // closed -> menu
static let morphSwitchSpring = Animation.spring(duration: 0.42, bounce: 0.16) // menu <-> photos/camera
static let morphCloseSpring  = Animation.spring(duration: 0.34, bounce: 0.00) // open -> closed
static let flightSpring      = Animation.spring(duration: 0.44, bounce: 0.14) // photo cell -> composer slot
```

## Unclipped Glass + Clipped Sibling Overlay

```swift
let shape = RoundedRectangle(cornerRadius: geom.cornerRadius, style: .continuous)
let isOpen = state != .closed

ZStack {
    // Background glass: never apply .opacity or .clipped() directly
    shape
        .fill(.clear)
        .glassEffect(isOpen ? .regular : .identity, in: shape)
}
.overlay {
    // Sibling content layer: natural size + corner-anchored scale + clipShape
    ZStack(alignment: .bottomLeading) {
        menuContent
            .frame(width: menuWidth, height: menuHeight)
            .scaleEffect(geom.frame.width / menuWidth, anchor: .bottomLeading)
            .opacity(state == .menu ? 1 : 0)
            .allowsHitTesting(state == .menu)
            .accessibilityHidden(state != .menu)

        sheetContent
            .frame(width: sheetSize.width, height: sheetSize.height)
            .scaleEffect(geom.frame.width / sheetSize.width, anchor: .bottomLeading)
            .opacity(state == .photos ? 1 : 0)
            .allowsHitTesting(state == .photos)
            .accessibilityHidden(state != .photos)
    }
    .frame(width: geom.frame.width, height: geom.frame.height, alignment: .bottomLeading)
    .clipShape(shape)
}
.frame(width: geom.frame.width, height: geom.frame.height)
.position(x: geom.frame.midX, y: geom.frame.midY)
```

## Morphing Floating Controls (`GlassEffectContainer`)

```swift
GlassEffectContainer(spacing: 12) {
    HStack {
        Button(action: onBack) {
            Image(systemName: "chevron.left")
                .font(.system(size: 18, weight: .semibold))
                .frame(width: 44, height: 44)
        }
        .glassEffect(.regular.interactive(), in: Circle())
        .glassEffectID("back-button", in: controlsNamespace)
        .accessibilityIdentifier("photos-back")

        Spacer()

        Button(action: onPrimaryAction) {
            Text(selectedCount == 0 ? "All Photos" : "Add \(selectedCount) Photo\(selectedCount == 1 ? "" : "s")")
                .font(.system(size: 16, weight: .semibold))
                .padding(.horizontal, 18)
                .frame(height: 44)
        }
        .glassEffect(
            selectedCount == 0 ? .regular.interactive() : .regular.tint(.blue).interactive(),
            in: Capsule()
        )
        .glassEffectID("primary-pill", in: controlsNamespace)
    }
}
```

## Shared-Element Photo Flight Overlay

```swift
struct StageRectMapKey: PreferenceKey {
    nonisolated(unsafe) static var defaultValue: [String: CGRect] = [:]
    static func reduce(value: inout [String: CGRect], nextValue: () -> [String: CGRect]) {
        value.merge(nextValue(), uniquingKeysWith: { _, latest in latest })
    }
}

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

## Swift 6 UIKit Delegate Bridge

```swift
final class Coordinator: NSObject, UINavigationControllerDelegate, UIImagePickerControllerDelegate {
    let onCapture: @MainActor (UIImage?) -> Void

    nonisolated func imagePickerController(
        _ picker: UIImagePickerController,
        didFinishPickingMediaWithInfo info: [UIImagePickerController.InfoKey: Any]
    ) {
        let image = info[.originalImage] as? UIImage
        MainActor.assumeIsolated {
            onCapture(image)
            picker.dismiss(animated: true)
        }
    }
}
```
