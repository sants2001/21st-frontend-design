# Features Grid / Bento

Features sections are where most landing pages die. The 21st.dev move is bento: asymmetric, one hero tile, 3-4 supporting tiles, each one doing ONE thing visually.

## 1. Bento layout (asymmetric)

```tsx
<section className="mx-auto max-w-6xl px-6 py-24">
  <h2 className="text-4xl font-semibold tracking-tight text-zinc-50">Everything you need</h2>
  <p className="mt-3 max-w-xl text-zinc-400">From the first line to the printed book.</p>

  <div className="mt-12 grid auto-rows-[14rem] grid-cols-1 md:grid-cols-3 gap-4">
    {/* Hero tile, spans 2 cols + 2 rows on md */}
    <FeatureTile className="md:col-span-2 md:row-span-2">
      <FeatureVisualPrompts />
      <FeatureBody title="Weekly prompts" body="A new question every week of your pregnancy, written by midwives and therapists." />
    </FeatureTile>

    <FeatureTile>
      <FeatureVisualCalendar />
      <FeatureBody title="40-week arc" body="One page for every week, from test to birth day." />
    </FeatureTile>

    <FeatureTile>
      <FeatureVisualBook />
      <FeatureBody title="Printed keepsake" body="Turn your diary into a hardcover book." />
    </FeatureTile>

    <FeatureTile className="md:col-span-2">
      <FeatureVisualPrivate />
      <FeatureBody title="Truly private" body="End-to-end encrypted. Not even we can read it." />
    </FeatureTile>

    <FeatureTile>
      <FeatureVisualPrint />
      <FeatureBody title="Ships worldwide" body="Printed and bound in Manila, delivered in 2-3 weeks." />
    </FeatureTile>
  </div>
</section>
```

## 2. The tile wrapper

```tsx
import { cn } from "@/lib/utils";

export function FeatureTile({
  className, children,
}: { className?: string; children: React.ReactNode }) {
  return (
    <div className={cn(
      "group relative overflow-hidden rounded-2xl border border-white/10 bg-white/[0.02] p-6",
      "transition-all duration-300 hover:-translate-y-0.5 hover:border-white/20",
      "hover:shadow-[0_24px_48px_-12px_rgba(0,0,0,0.6),0_0_0_1px_rgba(139,92,246,0.2)]",
      className,
    )}>
      {children}
    </div>
  );
}

export function FeatureBody({ title, body }: { title: string; body: string }) {
  return (
    <div className="mt-4">
      <h3 className="text-lg font-medium text-zinc-100">{title}</h3>
      <p className="mt-1 text-sm text-zinc-400 leading-relaxed">{body}</p>
    </div>
  );
}
```

## 3. Per-tile visuals

Each tile should have its OWN visual — not a generic icon. A few archetypes:

- **Stacked cards** — for "weekly prompts", show 3 rotated card stubs with real prompt text.
- **Timeline / arc** — for "40 weeks", show a dotted arc with 5 dots and week numbers.
- **Fanned book** — for "keepsake", SVG of a book cover with a small shadow and the user's name slot.
- **Shield with keyhole** — for "encrypted", subtle lock icon in a gradient ring.
- **World dot map** — for "ships worldwide", a CSS dot grid with a highlighted pin.

Rule: the visual occupies the top 60% of the tile, the body text occupies the bottom 40%. Never reverse it.

## 4. Gradient mask on the visual

A 21st.dev hallmark: the visual fades into the bottom of the tile instead of ending with a hard edge.

```tsx
<div className="relative h-48 [mask-image:linear-gradient(to_bottom,black_40%,transparent)]">
  {/* visual */}
</div>
```

## 5. Anti-patterns

- Don't give every tile the same icon-on-top layout. Variety IS the design.
- Don't make tiles clickable unless each goes somewhere unique. A clickable tile that scrolls to a section is noise.
- Don't use stock icons (Lucide is fine) without a background treatment. Pair the icon with a soft color chip behind it.
