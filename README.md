# Apple Design Skills

> A curated collection of [Agent Skills](https://agentskills.io) for building authentic Apple & iOS 26 Liquid Glass interfaces in SwiftUI — for [Cursor](https://cursor.com), Claude Code, Codex, and any skills-compatible coding agent.

Skills are reusable `SKILL.md` instruction files that teach AI coding agents exact iOS 26 Liquid Glass rules, concentric display geometry, spring choreography, and shared-element transitions.

## Quick Install

Install with the [Skills CLI](https://github.com/vercel-labs/skills):

```bash
npx skills add Alhwyn/apple-design-skills
```

Or target Cursor specifically (add `-g` for all projects):

```bash
npx skills add Alhwyn/apple-design-skills -a cursor
```

Or copy `skills/morphing-attachment-picker/` directly into `.cursor/skills/` (project) or `~/.cursor/skills/` (personal).

## Skills

- [`morphing-attachment-picker`](skills/morphing-attachment-picker/SKILL.md) - Build the ChatGPT / Grok Bot iOS 26 Liquid Glass morphing attachment picker in SwiftUI: one continuous glass surface morphing from a `34 pt` `+` trigger -> `256x184 pt` 3-row menu -> `10 pt`-inset floating 3-column PhotoKit grid or inline camera, with shared-element photo flight back into the composer and Swift 6 system picker bridges.

## Reference Implementations

- [Alhwyn/morphing-attachment-picker](https://github.com/Alhwyn/morphing-attachment-picker) - Native SwiftUI single-file drop-in, Swift Package, and iOS 26 simulator demo built with `morphing-attachment-picker`.

## Resources

- [Apple Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines) - Apple's official design language, layout, typography, and motion principles.
- [Cursor Skills Documentation](https://docs.cursor.com/agent/skills) - Official docs on creating and using Agent Skills in Cursor.
- [Agent Skills Specification](https://agentskills.io) - The open standard for portable `SKILL.md` files across coding agents.
- [npx skills](https://github.com/vercel-labs/skills) - CLI to discover and install skills from GitHub repositories.

## Contributing

Contributions are welcome — see [CONTRIBUTING.md](CONTRIBUTING.md).
