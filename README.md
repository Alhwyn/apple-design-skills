# Apple Design Skills

> A curated collection of [Agent Skills](https://agentskills.io) for building authentic Apple & iOS 26 Liquid Glass interfaces in SwiftUI — for [Cursor](https://cursor.com), Claude Code, Codex, and any skills-compatible coding agent.

Skills are reusable `SKILL.md` instruction files that teach AI coding agents exact iOS 26 Liquid Glass rules, concentric display geometry, spring choreography, shared-element transitions, and frame-accurate reverse-engineering workflows.

## Quick Install

Install all skills in one command with the [Skills CLI](https://github.com/vercel-labs/skills):

```bash
npx skills add Alhwyn/apple-design-skills
```

Install a single skill into Cursor (add `-g` for all projects):

```bash
npx skills add Alhwyn/apple-design-skills --skill morphing-attachment-picker -a cursor
```

Or copy any folder from `skills/` directly into `.cursor/skills/` (project) or `~/.cursor/skills/` (personal).

## Contents

- [Skills](#skills)
  - [Liquid Glass & Materials](#liquid-glass--materials)
  - [Components & Interactions](#components--interactions)
  - [Motion & Transitions](#motion--transitions)
  - [Design Reverse-Engineering & QA](#design-reverse-engineering--qa)
- [Reference Implementations](#reference-implementations)
- [Resources](#resources)
- [Contributing](#contributing)

---

## Skills

Ready-to-use `SKILL.md` files under [`skills/`](skills/). Each skill teaches the agent a specific Apple UI engineering pattern.

### Liquid Glass & Materials

- [`liquid-glass-morphing`](skills/liquid-glass-morphing/SKILL.md) - Core iOS 26 Liquid Glass rules: transitioning `.regular` <-> `.identity` without `.opacity`, unclipped glass background + clipped sibling overlay, natural-size transform scaling, `GlassEffectContainer` + `glassEffectID`, and concentric `10 pt` / `45 pt` bezel geometry.

### Components & Interactions

- [`morphing-attachment-picker`](skills/morphing-attachment-picker/SKILL.md) - Step-by-step recipe for the ChatGPT / Grok Bot iOS 26 morphing attachment picker (`34 pt` `+` circle -> `256x184 pt` 3-row menu -> floating 3-column PhotoKit grid, inline camera, `PhotosPicker`, and `UIDocumentPickerViewController`) with Swift 6 UIKit delegate bridging and presentation-collision hygiene.

### Motion & Transitions

- [`shared-element-flight`](skills/shared-element-flight/SKILL.md) - Fly selected items across SwiftUI container boundaries (such as photo grid cells flying straight into a rising composer strip while the picker sheet collapses) using a shared `CoordinateSpace` and `PreferenceKey` rect handoff.

### Design Reverse-Engineering & QA

- [`reverse-engineering-ios-ui`](skills/reverse-engineering-ios-ui/SKILL.md) - Frame-by-frame workflow for reverse-engineering iOS screen recordings with `ffmpeg` and CoreGraphics Swift scripts to extract exact point bounds, corner radii, sRGB colors, and spring timings before writing SwiftUI.
- [`ios-simulator-demo-capture`](skills/ios-simulator-demo-capture/SKILL.md) - Build, automate, and record 30fps iOS Simulator demos with `xcodebuild`, `simctl`, `axe` (avoiding `simctl io recordVideo` locks), accessibility isolation, and `ffmpeg` multi-panel preview strips.

---

## Reference Implementations

- [Alhwyn/morphing-attachment-picker](https://github.com/Alhwyn/morphing-attachment-picker) - Native SwiftUI single-file drop-in, Swift Package, and iOS 26 simulator demo of the ChatGPT / Grok Bot Liquid Glass morphing attachment picker built with these skills.

## Resources

- [Apple Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines) - Apple's official design language, layout, typography, and motion principles.
- [Cursor Skills Documentation](https://docs.cursor.com/agent/skills) - Official docs on creating and using Agent Skills in Cursor.
- [Agent Skills Specification](https://agentskills.io) - The open standard for portable `SKILL.md` files across coding agents.
- [npx skills](https://github.com/vercel-labs/skills) - CLI to discover and install skills from GitHub repositories.

---

## Contributing

Contributions are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) first.

If you have a battle-tested Apple / SwiftUI / iOS 26 interaction skill, open a PR with:
- A new folder under `skills/<skill-name>/SKILL.md`
- Measured geometry, concrete SwiftUI patterns, and real pitfalls (no generic prompt wrappers)
- A matching one-line entry in this `README.md`
