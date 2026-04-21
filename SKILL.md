---
name: 21st-frontend-design
description: Make React/Next.js interfaces feel alive with the 21st.dev aesthetic — shimmering buttons, aurora/mesh-gradient backgrounds, grid-beam heroes, marquee social proof, magnetic hover, spotlight cards, and motion-rich CTAs. Use PROACTIVELY whenever the user says "make it livelier", "more modern", "feels flat", "21st.dev", "aceternity / magicui style", or asks for heroes, gradients, glows, animated buttons, testimonial marquees, pricing cards, or premium landing-page polish. Also trigger for open-ended design asks on Bloom, Krew, Lista AI, or any Next.js 15 + shadcn/ui + Tailwind project where the user wants distinctive motion and depth rather than generic shadcn defaults.
---

# 21st Frontend Design

A pattern library distilled from 21st.dev's community components (aceternity-ui, magicui, shadcn extensions) for the Next.js 15 + shadcn/ui + Tailwind stack. The goal is to take a flat, default-shadcn page and make it feel produced, confident, and alive without dragging in a design system or a new dependency stack.

## When to reach for this skill

Use it whenever the user signals that the visual bar is "premium landing page", not "admin CRUD":

- "make this livelier / more polished / less flat"
- "give it that 21st.dev / aceternity / magicui vibe"
- "the hero needs more energy"
- "animated gradient background"
- "shimmery button / glowing CTA"
- "marquee of logos / testimonials"
- "bento grid features"
- any CTA, hero, pricing, testimonial, or features section on a marketing page

## Core aesthetic

Before reaching for specific patterns, internalize the look so every choice reinforces it.

1. **Dark-first, but calibrated.** Backgrounds sit at `bg-neutral-950` or `bg-zinc-950` with 1-2 soft color washes, not pure black. Pure black reads cheap; near-black with a violet or emerald tint reads produced.
2. **One accent, used everywhere.** Pick a single vivid accent per surface — violet, cyan, emerald, fuchsia, or amber — and reuse it across the gradient, the CTA glow, the focus ring, and the hover border. Multi-accent pages look like a dashboard.
3. **Depth via light, not borders.** Lift elements with radial glows, soft shadows, and inner highlights. Only use borders when they're subtle (`border-white/10`) or when a glowing border IS the effect.
4. **Motion is quiet but constant.** Something is always breathing: a shimmer sweep, a slow marquee, a floating orb, a gradient that drifts. Nothing loud; everything suggests "this is maintained."
5. **Typography is tight and confident.** Display text is large and tracks tight (`tracking-tight` or `tracking-tighter`), body is `text-zinc-400` over dark, and gradients on text are reserved for 1-2 words max — never the whole headline.
6. **Spacing is generous.** Hero sections run `min-h-[80vh]`, section padding is `py-24 md:py-32`, max-widths stay `max-w-5xl` or tighter so lines don't sprawl.

## Pattern map

When the user asks for a specific surface, follow the map to the right reference file. Read the reference only when that surface is in play — don't preload all of them.

| User wants…                                | Reach for                         | Reference                              |
| ------------------------------------------ | --------------------------------- | -------------------------------------- |
| Hero, landing top, above-the-fold          | grid-beams, aurora, spotlight     | `references/backgrounds.md`            |
| Button that pops, primary CTA              | shimmer, glow-border, magnetic    | `references/buttons.md`                |
| Testimonials, logo cloud, "trusted by"     | marquee, avatar stack, logo row   | `references/social-proof.md`           |
| Pricing section                            | highlighted tier, gradient border | `references/pricing.md`                |
| Features grid, "what you get"              | bento, hover-lift, icon cards     | `references/features.md`               |
| Section divider, ambient background        | noise, radial glow, grid fade     | `references/backgrounds.md`            |
| Animated entrance (fade up, stagger, etc.) | framer-motion or CSS keyframes    | `references/motion.md`                 |
| Color tokens, typography scale, spacing    | base tokens                       | `references/tokens.md`                 |

## Default stack assumptions

These hold in every Santino project unless the file layout proves otherwise:

- **Next.js 15 App Router**, React 19, Server Components by default — only add `'use client'` when the pattern needs DOM refs, framer-motion, or interactive state.
- **shadcn/ui** at `components/ui/*`. Edit those files directly; they're copy-paste, not a package.
- **Tailwind v3.4+** with `darkMode: 'class'` and CSS variables in `globals.css`.
- **`cn()`** from `lib/utils.ts` for conditional classes.
- **framer-motion** is acceptable for motion, but CSS keyframes are preferred when they can express the effect (lighter bundle, no client boundary needed).
- **No new dependencies without asking.** If a pattern needs a library beyond framer-motion, flag it and let the user approve before running `npm install`.

## How to apply a pattern

When the user asks for a surface (say, a hero):

1. **Preview before you code.** See "Preview-first workflow" below. Never touch real project files on the first pass — produce a mockup and get sign-off.
2. **Clarify the accent and tone in one short question if it's unclear.** "Violet-forward dark, or something warmer like amber on near-black?" — then commit.
3. **Read only the reference you need.** If they asked for a hero, read `references/backgrounds.md` and optionally `references/motion.md`; skip the others.
4. **Build on top of shadcn primitives.** Don't re-invent Button, Card, or Badge — extend them with variants via CVA or wrap them.
5. **Keep the component in one file first.** Inline everything, prove it looks right in the browser, then extract helpers only if reused.
6. **Verify in the browser before declaring done.** For any UI work, the CLAUDE.md rule is absolute: start the dev server and actually look. `preview_screenshot` or a reload is the proof, not a passing type-check.
7. **Respect the no-em-dash rule in copy.** Any headline, sub-headline, button label, or feature description must use commas, semicolons, periods, or parentheses in place of em dashes. Em dashes remain fine inside code comments.

## Preview-first workflow

Writing real code into the repo is step 4, not step 1. The skill should produce a preview the user can approve before any files in `app/` or `components/` change. This is cheap (one file in `/tmp`), catches misalignment early, and lets the user redirect without burning a commit.

### Step 1 — Brainstorm the concept

For any new surface (hero, pricing, testimonials, bento), invoke the `superpowers:brainstorming` skill first. Use it to lock three decisions before touching design patterns:

- **Tone** — calm / technical / playful / editorial
- **Accent + neutral pair** — e.g., violet-on-zinc-950
- **The single "hero move"** — the one effect the viewer remembers (grid-beams + spotlight, aurora + shimmer CTA, bento with hover lift, etc.)

If the user gives all three in the prompt, skip brainstorming and go to step 2. If even one is missing, run it.

### Step 2 — ASCII mockup

Sketch the layout in plain text before rendering pixels. One block per section, labels in brackets, copy in quotes. This takes 30 seconds and exposes bad layout choices instantly.

```
┌──────────────────────────────────────────────┐
│  [grid-beams bg + violet orb glow]           │
│                                              │
│     BADGE  "Now in beta"                     │
│                                              │
│     H1  "Write the story of your pregnancy." │
│     H1  (gradient word: "story")             │
│     SUB "Weekly prompts. One keepsake book." │
│                                              │
│     [ShimmerBtn "Start writing"]  [GhostBtn] │
│                                              │
│     [avatar stack 5]  ★★★★★ 4.9 · 1,284 moms │
└──────────────────────────────────────────────┘
```

Show the user this first. If they say "looks good", proceed. If they redirect ("move the social proof up", "no badge"), iterate on ASCII — still cheap.

### Step 3 — Standalone HTML preview (recommended)

For anything non-trivial, write a single self-contained HTML file to `/tmp/21st-preview-<surface>.html` with:

- Tailwind via the Play CDN (`<script src="https://cdn.tailwindcss.com"></script>`) so no build step is needed
- The actual markup, classes, keyframes, and motion the final component will use
- Inline `<style>` for any custom keyframes (aurora, marquee, fade-up)
- A dark `<body class="bg-zinc-950">` wrapper and the component centered

Then open it: `open /tmp/21st-preview-<surface>.html`. The user sees the real visual — identical fonts, colors, and motion — without a single file changing inside their project. They can reload, screenshot, scroll, hover, and say yes or no. The `preview_*` tools also work against this file if you want to take a screenshot and iterate without asking them to switch windows.

Preserve the HTML file across iterations so the user can diff successive versions.

### Step 4 — Plan the real integration

Once the mockup is approved, invoke `superpowers:writing-plans` for any surface that touches more than one file (hero + new shadcn variant + new keyframe + new component, for example). The plan lists exactly which files change, which keyframes move into `globals.css`, whether a Client Component boundary is needed, and what props the component exposes. This is the last place to catch "we're about to add framer-motion just for this one fade" before you actually add it.

For single-file additions (one new component, no shared keyframes), skip the plan and implement directly.

### Step 5 — Implement, then verify

Write the code, run the dev server, and take a `preview_screenshot` to confirm the finished page matches the approved HTML preview. If they diverge, trust the approved preview — that's what the user signed off on.

### When to skip previews

- Tiny tweaks ("change the CTA from violet to emerald"): go straight to code.
- Copy-only changes: go straight to code.
- Second iteration of a surface the user already approved in this session: go straight to code.
- Everything else: preview first.

## Writing style for copy

If the user asks for the copy as well as the layout, favor this cadence:

- Headlines are 5-9 words, sentence case or heavy-weight title case, no em dashes.
- Sub-headlines are one sentence, under 20 words, explain the value, avoid hype adjectives ("revolutionary", "game-changing").
- Primary CTA is a verb phrase, 2-4 words ("Start writing", "Get early access"), never "Click here".
- Feature-card titles are 2-4 words, body is a single sentence.

## Anti-patterns to avoid

These are the easy ways to make a 21st.dev-style page look wrong:

- **Rainbow gradients on every surface.** One gradient per viewport, max.
- **Text with a rainbow gradient.** One or two words at most, one color family.
- **Heavy borders on every card.** If everything is outlined, nothing stands out. Use `border-white/10` or skip the border and rely on `bg-white/[0.02]` + shadow.
- **Animating everything at once.** If three things are moving in the fold, it reads like a screensaver. Pick one ambient motion and one triggered motion.
- **Copying a component without the spacing around it.** Most 21st.dev components look great because they sit in generous padding with a quiet background. Drop them into a tight grid and the magic evaporates.
- **`text-gray-*` over dark.** Use `text-zinc-400` for body, `text-zinc-500` for muted, `text-zinc-50` for headings — warmer and more consistent with shadcn zinc base.
- **Em dashes in generated copy.** Santino strips them globally; produce copy he can ship without editing.

## Performance guardrails

The visual patterns here rely on pointer-move listeners, CSS animations, and occasionally framer-motion. Three rules keep them cheap:

- **Transient values live on refs, not state.** Spotlight mouse position, magnetic-button offsets, and marquee scroll progress should update the DOM directly (CSS variables or `el.style.transform`). State updates for 60fps pointer input will stutter on mid-tier laptops. See `references/backgrounds.md#3-spotlight` and `references/buttons.md#3-magnetic-button` for the pattern.
- **Respect `prefers-reduced-motion`.** The global CSS override in `references/motion.md#6-reduced-motion` handles it once for every animation in the skill. Ship it on every project.
- **Defer heavy effects off the critical path.** If a hero uses WebGL shaders or a large SVG, wrap it in `next/dynamic` with `ssr: false`. Aurora, grid-beams, dot-pattern, and noise are all pure CSS and safe in Server Components.

When reviewing a larger surface built with these patterns, invoke the `vercel:react-best-practices` skill for the full 64-rule pass (bundle size, waterfalls, re-render optimization).

## Optional: the 21st.dev MCP

If the user has the `@21st-dev/magic` MCP installed, you can fetch live component code from the registry instead of hand-rolling. Check for it with `ListMcpResourcesTool` or in their `.mcp.json`. When unavailable, the reference files in this skill are self-sufficient.

## Delivering work

When you ship a pattern:

- Name the variant you used ("hero with grid-beams + spotlight, violet accent").
- Point at the reference file the user can read to understand it.
- Call out any follow-ups ("I added `framer-motion`; if you want to drop it, the CSS-only version is in `references/motion.md#css-only`").
- End with a screenshot or a `preview_screenshot` as proof it renders.
