# Contributing

Thank you for contributing to Apple Design Skills!

## Guidelines

- Check existing skills in `skills/` before adding a new one.
- Place each skill in `skills/<skill-name>/SKILL.md` with lowercase hyphenated naming (`name` must match the folder name).
- Keep `SKILL.md` concise and under 500 lines; put large reference tables or extra templates in `skills/<skill-name>/references/`.
- Write the YAML `description` in third person and include both **what** the skill does and **when** an agent should use it.
- Add a one-line entry to `README.md` in the matching category using the format:
  `- [\`skill-name\`](skills/skill-name/SKILL.md) - Short description ending with a period.`
- Verify discovery locally before opening a PR:
  ```bash
  npx -y skills add . --list
  ```

## Quality Standards

Skills should:
- Encode real, verified Apple / SwiftUI / UIKit / iOS 26 implementation knowledge (measured metrics, concrete Swift 6 code, known platform pitfalls).
- Avoid generic design platitudes or single-prompt wrappers.
- Work cleanly in Cursor and any Agent Skills-compatible coding agent.
