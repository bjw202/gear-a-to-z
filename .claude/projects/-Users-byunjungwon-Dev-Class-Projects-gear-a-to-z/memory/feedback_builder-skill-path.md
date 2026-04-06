---
name: builder-skill file structure bug
description: builder-skill agent creates flat skill files instead of subdirectory/SKILL.md structure
type: feedback
---

builder-skill agent must create `.claude/skills/{name}/SKILL.md`, NOT `.claude/skills/{name}.md`.

**Why:** When invoked to create the gear-theory skill, it created `gear-theory.md` (flat file). The HARD rule existed in the agent definition but was buried too deep to be effective. Fix applied: added prominent "Output File Structure [HARD]" section near top of agent definition + Pre-Flight Checklist before write phase.

**How to apply:** When delegating to builder-skill, remind it in the prompt: "Output path must be `.claude/skills/{name}/SKILL.md`". If the skill ends up as a flat `.md` file, move it with `mkdir + Write + rm`.
