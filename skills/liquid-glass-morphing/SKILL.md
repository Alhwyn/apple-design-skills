---
name: liquid-glass-morphing
description: Build native iOS 26 Liquid Glass morphing surfaces in SwiftUI without breaking backdrop refraction, specular rims, or inner text layout. Use when implementing iOS 26 .glassEffect transitions, continuous button-to-popover-to-sheet morphs, GlassEffectContainer controls, or concentric floating cards.
---

# iOS 26 Liquid Glass Morphing

Build continuous Liquid Glass surfaces in SwiftUI that morph smoothly across states (circle trigger -> popover menu -> concentric floating sheet) while keeping backdrop refraction intact.

## Non-Negotiable Rules

1. **Never animate `.opacity` on `.glassEffect(_:in:)`**: Fading opacity directly on a glass view corrupts backdrop refraction on iOS 26. Switch between `.regular` and `.identity` instead.
2. **Never apply `.clipped()` directly to the glass layer**: Clipping cuts off the glass specular rim and backdrop halo. Keep `.glassEffect` unclipped on the background shape, and clip inner content in a sibling `.overlay` layer with `.clipShape(shape)`.
3. **Morph one continuous surface**: Do not dismiss a popover and present a modal `.sheet`. Drive every state from one `RoundedRectangle(cornerRadius:style: .continuous)` whose frame and corner radius animate together.
4. **Render inner views at natural size with transform scaling**: Lay out each state's content at its full target size and scale by `currentWidth / naturalWidth` anchored to the morph origin (`.bottomLeading`). This prevents labels from re-wrapping and grid cells from reflowing mid-spring.
5. **Group dynamic pills in `GlassEffectContainer`**: Wrap morphing floating buttons and pills in `GlassEffectContainer` with `.glassEffectID(_:in:)` so shapes blend and resize fluidly as selection state changes.

## Core Pattern: Unclipped Glass + Clipped Sibling Overlay

```swift
let shape = RoundedRectangle(cornerRadius: geom.cornerRadius, style: .continuous)
let isOpen = state != .closed

ZStack {
    // Background glass: never apply .opacity or .clipped() here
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

## Morphing Floating Controls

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

## Concentric Bezel Geometry & Springs

- **Bezel inset**: `10 pt` from left, right, and physical bottom (`stageSize.height + bottomSafeArea`).
- **Concentric corner radius**: `45 pt` `.continuous` to match modern iPhone display corners.
- **Spring presets**:
  - Open (`closed -> menu`): `.spring(duration: 0.40, bounce: 0.20)`
  - Expand (`menu <-> sheet`): `.spring(duration: 0.42, bounce: 0.16)`
  - Close (`open -> closed`): `.spring(duration: 0.34, bounce: 0.00)`
