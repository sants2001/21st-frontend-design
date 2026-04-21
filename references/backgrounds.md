# Backgrounds & Ambient Effects

Ambient backdrops are the single biggest lever for the "21st.dev feel". Pick ONE per section, never stack two full-viewport effects.

## Table of contents

1. Aurora wash
2. Grid beams (animated radial grid)
3. Spotlight
4. Mesh gradient orbs
5. Dot pattern with radial fade
6. Noise overlay
7. Stacking rules

---

## 1. Aurora wash

Best for: hero section, pricing header, "above the fold" on any marketing page.
Feel: soft, drifting ribbons of color — premium, calm, not flashy.

```tsx
// components/ui/aurora-background.tsx
import { cn } from "@/lib/utils";

export function AuroraBackground({
  className,
  children,
}: {
  className?: string;
  children?: React.ReactNode;
}) {
  return (
    <div
      className={cn(
        "relative isolate overflow-hidden bg-zinc-950",
        className
      )}
    >
      <div
        aria-hidden
        className="absolute inset-0 -z-10 opacity-60 blur-3xl
                   [background-image:radial-gradient(at_20%_20%,theme(colors.violet.500)_0px,transparent_50%),radial-gradient(at_80%_0%,theme(colors.fuchsia.500)_0px,transparent_50%),radial-gradient(at_0%_50%,theme(colors.sky.500)_0px,transparent_50%)]
                   animate-[aurora_18s_ease_infinite]"
      />
      {children}
    </div>
  );
}
```

Add to `tailwind.config.ts`:

```ts
theme: {
  extend: {
    keyframes: {
      aurora: {
        "0%, 100%": { transform: "translate3d(0,0,0) scale(1)" },
        "50%":      { transform: "translate3d(-2%,2%,0) scale(1.05)" },
      },
    },
  },
}
```

Swap accent: change `violet.500` / `fuchsia.500` / `sky.500` to your accent family (e.g., `emerald.500 / cyan.500 / teal.500` for Lista AI's green).

---

## 2. Grid beams (animated radial grid)

Best for: hero, section dividers, "build faster" style dev tool sites.
Feel: technical, confident, data-infra energy.

```tsx
// components/ui/grid-beams.tsx
import { cn } from "@/lib/utils";

export function GridBeams({
  className,
  fade = "bottom",
}: {
  className?: string;
  fade?: "top" | "bottom" | "center";
}) {
  const mask =
    fade === "center"
      ? "[mask-image:radial-gradient(ellipse_at_center,black_30%,transparent_70%)]"
      : fade === "top"
      ? "[mask-image:linear-gradient(to_bottom,black,transparent)]"
      : "[mask-image:linear-gradient(to_top,black,transparent)]";

  return (
    <div
      aria-hidden
      className={cn(
        "pointer-events-none absolute inset-0 -z-10",
        "[background-size:40px_40px]",
        "[background-image:linear-gradient(to_right,theme(colors.white/0.06)_1px,transparent_1px),linear-gradient(to_bottom,theme(colors.white/0.06)_1px,transparent_1px)]",
        mask,
        className
      )}
    />
  );
}
```

Pair with a single glowing beam for a 21st.dev hero:

```tsx
<div className="absolute left-1/2 top-0 h-[40rem] w-[40rem] -translate-x-1/2 rounded-full bg-violet-500/20 blur-3xl" />
```

---

## 3. Spotlight

Best for: the primary headline on a hero. Pulls the eye to one word or the CTA.

```tsx
// components/ui/spotlight.tsx
"use client";
import { useEffect, useRef } from "react";

export function Spotlight({ className = "" }: { className?: string }) {
  const ref = useRef<HTMLDivElement>(null);
  useEffect(() => {
    const el = ref.current;
    if (!el) return;
    const onMove = (e: PointerEvent) => {
      const r = el.getBoundingClientRect();
      el.style.setProperty("--mx", `${e.clientX - r.left}px`);
      el.style.setProperty("--my", `${e.clientY - r.top}px`);
    };
    el.addEventListener("pointermove", onMove);
    return () => el.removeEventListener("pointermove", onMove);
  }, []);
  return (
    <div
      ref={ref}
      aria-hidden
      className={`pointer-events-none absolute inset-0 transition-opacity ${className}`}
      style={{
        background:
          "radial-gradient(600px circle at var(--mx,50%) var(--my,50%), rgba(139,92,246,0.18), transparent 40%)",
      }}
    />
  );
}
```

Wrap the parent with `className="group relative"` and set `onPointerMove` to update CSS variables for zero-layout-thrash tracking.

---

## 4. Mesh gradient orbs

Best for: SaaS hero, pricing, any section that needs a "soft dream" background without looking like a CRM.

```tsx
<div className="absolute inset-0 -z-10 overflow-hidden">
  <div className="absolute -left-24 top-0 h-96 w-96 rounded-full bg-violet-600/30 blur-3xl" />
  <div className="absolute right-0 top-24 h-80 w-80 rounded-full bg-fuchsia-500/20 blur-3xl" />
  <div className="absolute bottom-0 left-1/3 h-96 w-96 rounded-full bg-cyan-500/20 blur-3xl" />
</div>
```

Keep orbs at `/20` to `/30` alpha. Anything higher and it looks like a 2017 Stripe homepage parody.

---

## 5. Dot pattern with radial fade

Best for: subtle "there's something here" on longer sections (features, FAQ, footer lead-in).

```tsx
<div
  aria-hidden
  className="pointer-events-none absolute inset-0 -z-10
             [background-image:radial-gradient(theme(colors.white/0.08)_1px,transparent_1px)]
             [background-size:16px_16px]
             [mask-image:radial-gradient(ellipse_at_center,black,transparent_70%)]"
/>
```

---

## 6. Noise overlay

The final 5% that pushes a design from "nice" to "produced". Always apply at very low opacity.

```tsx
<div
  aria-hidden
  className="pointer-events-none absolute inset-0 -z-10 opacity-[0.04] mix-blend-overlay"
  style={{
    backgroundImage:
      "url(\"data:image/svg+xml;utf8,<svg xmlns='http://www.w3.org/2000/svg' width='160' height='160'><filter id='n'><feTurbulence type='fractalNoise' baseFrequency='0.9' stitchTiles='stitch'/></filter><rect width='100%' height='100%' filter='url(%23n)' opacity='0.8'/></svg>\")",
  }}
/>
```

Layer this ABOVE aurora/grid, BELOW content.

---

## 7. Stacking rules

Within a single section, the legal stacks are:

- Aurora + noise
- Grid beams + single orb + noise
- Mesh orbs + noise
- Dot pattern + spotlight (for interactive sections)

Illegal: aurora + grid beams, mesh orbs + dot pattern, two spotlights. Two textured backgrounds fight for attention and flatten the depth.
