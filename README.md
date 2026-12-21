# Market Analysis Skills

Portable, task-focused skills for AI agents doing market research and analysis.
Each skill is self-contained in `skills/<name>/SKILL.md` and can be loaded by
any agent platform that supports the Agent Skills `SKILL.md` convention.

## Skills

| Skill | Use it for |
| --- | --- |
| [Scanning](skills/scanning/SKILL.md) | Discovering markets, customer needs, trends, competitors, and evidence |
| [Execution](skills/execution/SKILL.md) | Turning an approved market direction into a measurable operating plan |
| [Brain](skills/brain/SKILL.md) | Synthesizing evidence, comparing hypotheses, and resolving uncertainty |
| [Strategy](skills/strategy/SKILL.md) | Choosing positioning, segments, differentiation, and strategic moves |

## How agents should use these skills

Load the narrowest skill that matches the task. For broader work, use them in
sequence: **scanning** gathers evidence, **brain** synthesizes it, **strategy**
chooses a direction, and **execution** turns that direction into an accountable
plan. Revisit scanning when a key assumption needs fresh evidence.

These are analytical guides, not substitutes for primary research or qualified
professional advice. Cite sources, state dates and assumptions, distinguish
facts from estimates, and do not claim certainty the evidence does not support.
