# Tokens: Color, Typography, Spacing

The default shadcn zinc base is the right starting point. These tokens extend it for the "21st.dev lively" aesthetic.

## 1. Accent families

Pick ONE per project. Using two competes and flattens hierarchy.

| Project archetype          | Primary accent | Support accent (sparingly) |
| -------------------------- | -------------- | --------------------------- |
| Calm, editorial (Bloom)    | violet-500     | fuchsia-500                 |
| Dev tool, technical        | cyan-500       | violet-500                  |
| Money, fintech             | emerald-500    | amber-500                   |
| Creator, lifestyle (Krew)  | fuchsia-500    | amber-500                   |
| Data, AI (Lista AI)        | violet-500     | emerald-500                 |

Always use Tailwind color names at -400 (text), -500 (accent surfaces), -600 (hover dark). Reach for -300 only for text on very dark backgrounds.

## 2. Neutral surfaces (dark mode)

| Role                    | Class                                   |
| ----------------------- | --------------------------------------- |
| App/page background     | `bg-zinc-950`                            |
| Section background alt  | `bg-zinc-900/50`                         |
| Card surface            | `bg-white/[0.02]` over zinc-950          |
| Hover card surface      | `bg-white/[0.04]`                        |
| Subtle border           | `border-white/10`                        |
| Stronger border (focus) | `border-white/20`                        |
| Heading text            | `text-zinc-50`                           |
| Body text               | `text-zinc-400`                          |
| Muted text              | `text-zinc-500`                          |
| Inverse (on accent)     | `text-white`                             |

Resist `bg-black` — it kills the layered feel. `zinc-950` is visually indistinguishable but renders shadows and alphas correctly.

## 3. Typography scale

Use the Tailwind defaults plus these conventions:

| Role                   | Classes                                                   |
| ---------------------- | --------------------------------------------------------- |
| Display (hero h1)      | `text-6xl md:text-7xl font-semibold tracking-tighter`     |
| Section heading        | `text-4xl md:text-5xl font-semibold tracking-tight`       |
| Sub-headline           | `text-lg md:text-xl text-zinc-400 leading-relaxed`        |
| Card title             | `text-lg font-medium text-zinc-100`                       |
| Eyebrow / kicker       | `text-sm font-medium uppercase tracking-wide text-zinc-400` |
| Body paragraph         | `text-base text-zinc-400 leading-relaxed`                 |
| Code / mono            | `font-mono text-sm`                                       |

Font stack: `Inter` variable for UI, plus `Instrument Serif` or `Fraunces` for editorial accents (Bloom uses serif for "diary" energy). Load via `next/font` in `app/layout.tsx`, never via CDN `<link>`.

## 4. Gradient text (one accent, tight)

Use on 1-2 words inside a headline. Never the whole line.

```tsx
<h1 className="text-6xl font-semibold tracking-tighter text-zinc-50">
  Write the{" "}
  <span className="bg-gradient-to-r from-violet-400 via-fuchsia-400 to-violet-400 bg-clip-text text-transparent">
    story
  </span>{" "}
  of your pregnancy.
</h1>
```

## 5. Radii

| Element          | Radius        |
| ---------------- | ------------- |
| Buttons, pills   | `rounded-full` |
| Cards            | `rounded-2xl`  |
| Tiles (bento)    | `rounded-2xl`  |
| Inputs           | `rounded-lg`   |
| Images (avatars) | `rounded-full` |
| Images (hero)    | `rounded-3xl`  |

## 6. Shadows

Never use plain `shadow-lg`. Always layer an inner ring with an outer drop:

```css
shadow-[0_0_0_1px_rgba(255,255,255,0.06),0_24px_48px_-12px_rgba(0,0,0,0.6)]
```

When highlighting with an accent, add a colored wash:

```css
shadow-[0_0_0_1px_rgba(255,255,255,0.08),0_24px_48px_-12px_rgba(139,92,246,0.35)]
```

## 7. Spacing

| Context                         | Value                            |
| ------------------------------- | -------------------------------- |
| Section vertical padding        | `py-24 md:py-32`                 |
| Section horizontal              | `px-6` with `max-w-6xl mx-auto`  |
| Hero min height                 | `min-h-[80vh]` (not `h-screen`)  |
| Gap inside card                 | `space-y-4` or `gap-4`           |
| Gap between cards               | `gap-6`                          |
| Grid gap (bento)                | `gap-4`                          |
| CTA pair (hero)                 | `gap-3`                          |

Marketing pages breathe. If the fold feels cramped, increase the vertical padding before anything else.

## 8. Focus rings

Accessibility non-negotiable. Every interactive element:

```css
focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-violet-500/60 focus-visible:ring-offset-2 focus-visible:ring-offset-zinc-950
```

Swap `violet-500` for whichever accent the project uses.
