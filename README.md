# 21st Frontend Design

A [Claude Code skill](https://docs.claude.com/en/docs/claude-code/skills) for making React/Next.js interfaces feel alive with the 21st.dev aesthetic: shimmering buttons, aurora and mesh-gradient backgrounds, grid-beam heroes, marquee social proof, magnetic hover, spotlight cards, and motion-rich CTAs.

Distilled from 21st.dev's community components (aceternity-ui, magicui, and shadcn extensions) into a concise, pattern-first reference for the Next.js 15 + shadcn/ui + Tailwind stack.

## What it does

When the user signals that the visual bar is "premium landing page" (not "admin CRUD"), Claude reaches for this skill to apply the right surface pattern: heroes, buttons, pricing, features, social proof, motion, or background ambience. The skill keeps the core aesthetic consistent: dark-first but calibrated, one accent color per surface, depth via light rather than borders, quiet but constant motion, tight confident typography, generous spacing.

Typical triggers:

- "make this livelier", "more modern", "less flat"
- "give it that 21st.dev / aceternity / magicui vibe"
- "the hero needs more energy"
- "animated gradient background", "shimmery button", "glowing CTA"
- "marquee of logos", "bento grid features", "pricing cards"

## Structure

```
SKILL.md                    # Core aesthetic, pattern map, trigger rules
references/
├── backgrounds.md          # Aurora, grid beams, spotlight, mesh gradients
├── buttons.md              # Shimmer, glow border, magnetic hover
├── features.md             # Bento grids, hover lift, icon cards
├── motion.md               # Framer Motion and CSS keyframe patterns
├── pricing.md              # Highlighted tiers, gradient borders
├── social-proof.md         # Logo marquees, avatar stacks, testimonials
└── tokens.md               # Color, typography, spacing tokens
```

`SKILL.md` is the always-loaded entry point. Reference files are loaded on demand when the relevant surface comes up, which keeps context lean.

## Installation

Clone into your Claude Code skills directory:

```bash
git clone https://github.com/sants2001/21st-frontend-design.git \
  ~/.claude/skills/21st-frontend-design
```

Claude Code will auto-discover the skill on next session start. Invoke via `Skill` tool with `skill: "21st-frontend-design"`, or let it trigger proactively on the phrases above.

## Stack assumptions

- Next.js 15 (App Router, React 19, Server Components by default)
- shadcn/ui (new-york style, zinc base)
- Tailwind CSS v3.4+
- `framer-motion` for richer animation (optional, CSS-only variants provided)

## License

MIT, see [LICENSE](LICENSE).
