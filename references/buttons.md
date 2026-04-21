# Buttons & CTAs

The shadcn `<Button>` primitive is the base for everything here. Don't replace it; add variants.

## Table of contents

1. Shimmer button (primary CTA)
2. Glow-border button (secondary hero CTA)
3. Magnetic button (interactive)
4. Rainbow border (premium / upgrade)
5. Bento lift on hover
6. When to use which

---

## 1. Shimmer button

Use: primary CTA in the hero, "Start writing", "Get early access". The shimmer sweeps once every 3-4 seconds, suggesting life without being pushy.

```tsx
// components/ui/shimmer-button.tsx
import { cn } from "@/lib/utils";
import { forwardRef, type ButtonHTMLAttributes } from "react";

export const ShimmerButton = forwardRef<
  HTMLButtonElement,
  ButtonHTMLAttributes<HTMLButtonElement>
>(({ className, children, ...props }, ref) => (
  <button
    ref={ref}
    className={cn(
      "group relative inline-flex h-11 items-center justify-center overflow-hidden rounded-full",
      "bg-zinc-950 px-6 font-medium text-zinc-50",
      "shadow-[0_0_0_1px_rgba(255,255,255,0.1),0_8px_24px_-8px_rgba(139,92,246,0.5)]",
      "transition-[transform,box-shadow] duration-200 hover:-translate-y-0.5",
      "hover:shadow-[0_0_0_1px_rgba(255,255,255,0.18),0_12px_32px_-8px_rgba(139,92,246,0.7)]",
      className
    )}
    {...props}
  >
    <span
      aria-hidden
      className="absolute inset-0 -translate-x-full bg-gradient-to-r from-transparent via-white/20 to-transparent
                 group-hover:translate-x-full transition-transform duration-700 ease-out"
    />
    <span className="relative z-10">{children}</span>
  </button>
));
ShimmerButton.displayName = "ShimmerButton";
```

For an ambient shimmer (no hover), change `group-hover:translate-x-full` to `animate-[shimmer_3s_ease-in-out_infinite]` with a matching keyframe.

---

## 2. Glow-border button

Use: the "watch demo" or secondary CTA next to the shimmer button. Softer, ghostly.

```tsx
<button className="relative inline-flex h-11 items-center justify-center rounded-full px-6 font-medium text-zinc-50
                   bg-zinc-950/50 backdrop-blur
                   border border-white/10 hover:border-white/30
                   transition-colors
                   before:absolute before:inset-0 before:-z-10 before:rounded-full
                   before:bg-[conic-gradient(from_180deg_at_50%_50%,#8b5cf6,#22d3ee,#ec4899,#8b5cf6)]
                   before:opacity-0 hover:before:opacity-40
                   before:blur-md before:transition-opacity">
  Watch demo
</button>
```

---

## 3. Magnetic button

Use: singular hero CTA where the button is the focal point. The button drifts slightly toward the cursor.

```tsx
// components/ui/magnetic-button.tsx
"use client";
import { useRef, type PropsWithChildren } from "react";

export function MagneticButton({ children }: PropsWithChildren) {
  const ref = useRef<HTMLButtonElement>(null);
  const onMove = (e: React.MouseEvent) => {
    const el = ref.current;
    if (!el) return;
    const r = el.getBoundingClientRect();
    const x = e.clientX - (r.left + r.width / 2);
    const y = e.clientY - (r.top + r.height / 2);
    el.style.transform = `translate(${x * 0.25}px, ${y * 0.25}px)`;
  };
  const reset = () => {
    if (ref.current) ref.current.style.transform = "";
  };
  return (
    <button
      ref={ref}
      onMouseMove={onMove}
      onMouseLeave={reset}
      className="rounded-full bg-violet-500 px-7 py-3 font-medium text-white
                 shadow-[0_12px_32px_-8px_rgba(139,92,246,0.7)]
                 transition-[transform] duration-200 ease-out will-change-transform"
    >
      {children}
    </button>
  );
}
```

Keep the multiplier at 0.2-0.3. Higher feels jittery.

---

## 4. Rainbow border (premium / upgrade)

Use sparingly — upgrade to premium, "Pro" plan card accent, account-tier badge. Never on generic CTAs.

```tsx
<button className="relative rounded-full p-[1px] overflow-hidden">
  <span
    aria-hidden
    className="absolute inset-0 -z-0
               bg-[conic-gradient(from_0deg,#8b5cf6,#22d3ee,#f59e0b,#ec4899,#8b5cf6)]
               animate-[spin_6s_linear_infinite]"
  />
  <span className="relative z-10 block rounded-full bg-zinc-950 px-6 py-2.5 text-sm font-medium text-zinc-50">
    Upgrade to Pro
  </span>
</button>
```

---

## 5. Bento lift on hover

Not a button per se — the hover behavior used on feature cards. Include here because it pairs with the buttons inside those cards.

```tsx
<div className="group relative rounded-2xl border border-white/10 bg-white/[0.02] p-6
                transition-all duration-300
                hover:-translate-y-1 hover:border-white/20
                hover:shadow-[0_24px_48px_-12px_rgba(0,0,0,0.6),0_0_0_1px_rgba(139,92,246,0.2)]">
  {/* card content */}
</div>
```

---

## 6. When to use which

| Context                              | Button           |
| ------------------------------------ | ---------------- |
| Primary hero CTA                     | Shimmer          |
| Secondary hero CTA                   | Glow-border      |
| Single star CTA (no sibling)         | Magnetic         |
| Pricing card "most popular" / Pro    | Rainbow border   |
| In-app primary action                | shadcn default   |
| Destructive                          | shadcn `destructive` variant, no glow |

Never put a shimmer button and a rainbow-border button in the same viewport. They compete and both lose.
