# Morphing Image & Attachment Picker Reference

Copy-paste SwiftUI 6 / iOS 26 building blocks for `morphing-attachment-picker`.

## Spring Timings

```swift
static let morphOpenSpring   = Animation.spring(duration: 0.40, bounce: 0.20) // closed -> menu
static let morphSwitchSpring = Animation.spring(duration: 0.42, bounce: 0.16) // menu <-> photos/camera
static let morphCloseSpring  = Animation.spring(duration: 0.34, bounce: 0.00) // open -> closed
static let selectBadgeSpring = Animation.spring(duration: 0.25, bounce: 0.25) // cell selection badge
static let actionPillSpring  = Animation.spring(duration: 0.34, bounce: 0.20) // All Photos <-> Add N Photos
static let flightSpring      = Animation.spring(duration: 0.44, bounce: 0.14) // photo cell -> composer slot
```

## Unclipped Glass + Clipped Sibling Overlay

```swift
let shape = RoundedRectangle(cornerRadius: geom.cornerRadius, style: .continuous)
let isOpen = state != .closed

ZStack {
    // Background glass: NEVER apply .opacity or .clipped() directly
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

        photoGridContent(sheetSize: sheetSize)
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

## PhotoKit Backing Store (`RecentPhotosModel`)

```swift
@MainActor
final class RecentPhotosModel: ObservableObject {
    @Published var assets: [PHAsset] = []
    @Published var authorizationDenied = false
    let imageManager = PHCachingImageManager()

    func requestAndLoadIfNeeded() {
        guard assets.isEmpty else { return }
        switch PHPhotoLibrary.authorizationStatus(for: .readWrite) {
        case .authorized, .limited:
            fetchAssets()
        case .notDetermined:
            PHPhotoLibrary.requestAuthorization(for: .readWrite) { [weak self] status in
                Task { @MainActor in
                    if status == .authorized || status == .limited {
                        self?.fetchAssets()
                    } else {
                        self?.authorizationDenied = true
                    }
                }
            }
        default:
            authorizationDenied = true
        }
    }

    private func fetchAssets() {
        let options = PHFetchOptions()
        options.sortDescriptors = [NSSortDescriptor(key: "creationDate", ascending: false)]
        options.fetchLimit = 90
        let result = PHAsset.fetchAssets(with: options)
        var fetched: [PHAsset] = []
        fetched.reserveCapacity(result.count)
        result.enumerateObjects { asset, _, _ in fetched.append(asset) }
        assets = fetched
    }

    func loadFullImages(for assets: [PHAsset]) async -> [UIImage] {
        var results: [UIImage] = []
        let options = PHImageRequestOptions()
        options.deliveryMode = .highQualityFormat
        options.isNetworkAccessAllowed = true

        for asset in assets {
            let img: UIImage? = await withCheckedContinuation { continuation in
                var resumed = false
                imageManager.requestImage(
                    for: asset,
                    targetSize: CGSize(width: 1600, height: 1600),
                    contentMode: .aspectFit,
                    options: options
                ) { image, info in
                    let isDegraded = (info?[PHImageResultIsDegradedKey] as? Bool) ?? false
                    if !isDegraded && !resumed {
                        resumed = true
                        continuation.resume(returning: image)
                    }
                }
            }
            if let img { results.append(img) }
        }
        return results
    }
}
```

## Grid Cell (`AssetGridCell`)

```swift
struct AssetGridCell: View {
    let asset: PHAsset
    let side: CGFloat
    let selectionOrder: Int?
    let imageManager: PHCachingImageManager
    let onTap: () -> Void

    @Environment(\.displayScale) private var displayScale
    @State private var thumbnail: UIImage?

    var body: some View {
        Button(action: onTap) {
            ZStack(alignment: .bottomTrailing) {
                Color(UIColor.secondarySystemFill)

                if let thumbnail {
                    Image(uiImage: thumbnail)
                        .resizable()
                        .scaledToFill()
                        .frame(width: side, height: side)
                        .clipped()
                }

                if asset.mediaType == .video {
                    LinearGradient(
                        colors: [.clear, .black.opacity(0.42)],
                        startPoint: .top,
                        endPoint: .bottom
                    )
                    .frame(height: 36)

                    Text(formatDuration(asset.duration))
                        .font(.system(size: 13.5, weight: .semibold).monospacedDigit())
                        .foregroundStyle(.white)
                        .shadow(color: .black.opacity(0.45), radius: 2, y: 1)
                        .padding(.trailing, 7)
                        .padding(.bottom, 6)
                }

                if let order = selectionOrder {
                    Color.blue.opacity(0.16)
                    VStack {
                        HStack {
                            Spacer()
                            Text("\(order)")
                                .font(.system(size: 13, weight: .bold).monospacedDigit())
                                .foregroundStyle(.white)
                                .frame(width: 24, height: 24)
                                .background(Color.blue, in: Circle())
                                .overlay(Circle().stroke(.white, lineWidth: 1.8))
                                .padding(7)
                        }
                        Spacer()
                    }
                    .overlay(Rectangle().strokeBorder(Color.blue, lineWidth: 2.5))
                }
            }
            .frame(width: side, height: side)
            .clipped()
        }
        .buttonStyle(.plain)
        .task(id: asset.localIdentifier) {
            let target = CGSize(width: side * displayScale, height: side * displayScale)
            let options = PHImageRequestOptions()
            options.deliveryMode = .opportunistic
            options.resizeMode = .fast
            options.isNetworkAccessAllowed = true
            imageManager.requestImage(
                for: asset,
                targetSize: target,
                contentMode: .aspectFill,
                options: options
            ) { image, _ in
                if let image { thumbnail = image }
            }
        }
    }

    private func formatDuration(_ seconds: TimeInterval) -> String {
        let total = max(0, Int(seconds.rounded()))
        return String(format: "%d:%02d", total / 60, total % 60)
    }
}
```

## Morphing Floating Controls (`GlassEffectContainer`)

```swift
GlassEffectContainer(spacing: 16) {
    HStack {
        Button(action: onBack) {
            Image(systemName: "chevron.left")
                .font(.system(size: 18, weight: .medium))
                .foregroundStyle(.primary)
                .frame(width: 44, height: 44)
        }
        .buttonStyle(.plain)
        .glassEffect(.regular.interactive(), in: .circle)
        .glassEffectID("back", in: controlsNamespace)
        .accessibilityIdentifier("photos-back")

        Spacer()

        if selectedAssetIDs.isEmpty {
            Button(action: onOpenAllPhotos) {
                Text("All Photos")
                    .font(.system(size: 16.5, weight: .medium))
                    .foregroundStyle(.primary)
                    .padding(.horizontal, 18)
                    .frame(height: 44)
            }
            .buttonStyle(.plain)
            .glassEffect(.regular.interactive(), in: .capsule)
            .glassEffectID("actionPill", in: controlsNamespace)
        } else {
            let count = selectedAssetIDs.count
            Button(action: onConfirmSelected) {
                Text(count == 1 ? "Add 1 Photo" : "Add \(count) Photos")
                    .font(.system(size: 16.5, weight: .semibold))
                    .foregroundStyle(.white)
                    .contentTransition(.numericText())
                    .padding(.horizontal, 20)
                    .frame(height: 44)
            }
            .buttonStyle(.plain)
            .glassEffect(.regular.tint(.blue).interactive(), in: .capsule)
            .glassEffectID("actionPill", in: controlsNamespace)
        }
    }
    .padding(.horizontal, 18)
    .padding(.bottom, 18)
}
.animation(.spring(duration: 0.34, bounce: 0.2), value: selectedAssetIDs.count)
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
