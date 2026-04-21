# Motion

Motion is the fastest way to turn a static page into a "built by a team that cares" page. Two rules override everything:

1. **Nothing moves until it needs to.** Entrance motion plays once on mount. Ambient motion (marquees, orbs) drifts slowly. Hover motion is quick and tactile (120-200ms).
2. **Prefer CSS over JS** when the effect fits in `transition-*` or a keyframe. Bundle cost and Server Component compatibility both win.

## Table of contents

1. Entrance — fade-up, stagger
2. Scroll reveal
3. Ambient — marquee, float, pulse
4. Hover — lift, shimmer sweep
5. Page transitions
6. Reduced motion

---

## 1. Entrance — fade-up, stagger

CSS-only (preferred for hero headline):

```css
/* globals.css */
@keyframes fade-up {
  from { opacity: 0; transform: translateY(16px); }
  to   { opacity: 1; transform: translateY(0); }
}
.fade-up { animation: fade-up 600ms cubic-bezier(0.22, 1, 0.36, 1) both; }
.fade-up-delay-1 { animation-delay: 100ms; }
.fade-up-delay-2 { animation-delay: 200ms; }
.fade-up-delay-3 { animation-delay: 300ms; }
```

```tsx
<h1 className="fade-up text-6xl font-semibold tracking-tight text-zinc-50">
  Write the story of your pregnancy.
</h1>
<p className="fade-up fade-up-delay-1 text-lg text-zinc-400">
  Weekly prompts, one hardcover keepsake.
</p>
<div className="fade-up fade-up-delay-2">
  <ShimmerButton>Start your diary</ShimmerButton>
</div>
```

Framer-motion version (when you need orchestration, e.g., staggered lists of 10+ items):

```tsx
"use client";
import { motion } from "framer-motion";

const container = {
  hidden: {},
  show: { transition: { staggerChildren: 0.08, delayChildren: 0.1 } },
};
const item = {
  hidden: { opacity: 0, y: 16 },
  show: { opacity: 1, y: 0, transition: { duration: 0.5, ease: [0.22, 1, 0.36, 1] } },
};

<motion.ul variants={container} initial="hidden" animate="show" className="grid grid-cols-3 gap-4">
  {features.map((f) => (
    <motion.li key={f.id} variants={item}>{/* card */}</motion.li>
  ))}
</motion.ul>
```

---

## 2. Scroll reveal

Use IntersectionObserver, not whileInView on everything. Too many observers tank Safari.

```tsx
// hooks/use-in-view.ts
"use client";
import { useEffect, useRef, useState } from "react";
export function useInView<T extends HTMLElement>(threshold = 0.2) {
  const ref = useRef<T>(null);
  const [inView, setInView] = useState(false);
  useEffect(() => {
    const el = ref.current;
    if (!el) return;
    const io = new IntersectionObserver(
      ([e]) => e.isIntersecting && (setInView(true), io.disconnect()),
      { threshold }
    );
    io.observe(el);
    return () => io.disconnect();
  }, [threshold]);
  return { ref, inView };
}
```

```tsx
const { ref, inView } = useInView<HTMLDivElement>(0.25);
<div ref={ref} className={inView ? "fade-up" : "opacity-0"}>...</div>
```

---

## 3. Ambient — marquee, float, pulse

**Marquee** (logo cloud / testimonials):

```css
@keyframes marquee {
  from { transform: translateX(0); }
  to   { transform: translateX(-50%); }
}
.marquee { animation: marquee 40s linear infinite; }
.marquee:hover { animation-play-state: paused; }
```

```tsx
<div className="overflow-hidden [mask-image:linear-gradient(to_right,transparent,black_10%,black_90%,transparent)]">
  <div className="marquee flex w-max gap-12">
    {[...logos, ...logos].map((l, i) => <img key={i} src={l} alt="" className="h-8 opacity-70" />)}
  </div>
</div>
```

Duplicate the list so the seam is invisible. Mask the edges so logos fade in/out instead of popping.

**Float** (hero orbs):

```css
@keyframes float {
  0%, 100% { transform: translateY(0); }
  50%      { transform: translateY(-12px); }
}
.float { animation: float 6s ease-in-out infinite; }
```

**Pulse glow** (status dot, "live" badge):

```tsx
<span className="relative inline-flex h-2 w-2">
  <span className="absolute inline-flex h-full w-full animate-ping rounded-full bg-emerald-500/60" />
  <span className="relative inline-flex h-2 w-2 rounded-full bg-emerald-500" />
</span>
```

---

## 4. Hover — lift, shimmer sweep

Lift is already covered in `buttons.md#5-bento-lift`. Shimmer sweep is a general hover effect applicable to cards, badges, and CTAs:

```tsx
<div className="group relative overflow-hidden rounded-xl border border-white/10 p-6">
  <span
    aria-hidden
    className="absolute inset-0 -translate-x-full bg-gradient-to-r from-transparent via-white/10 to-transparent
               group-hover:translate-x-full transition-transform duration-700 ease-out"
  />
  {/* content */}
</div>
```

---

## 5. Page transitions

Next.js App Router doesn't ship built-in page transitions. For marketing pages, keep it to a fast fade on content only, not the chrome:

```tsx
// app/template.tsx
"use client";
export default function Template({ children }: { children: React.ReactNode }) {
  return <div className="fade-up">{children}</div>;
}
```

`template.tsx` re-runs on every navigation; `layout.tsx` does not.

---

## 6. Reduced motion

Always respect the user preference. Add to `globals.css` once:

```css
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: 0.001ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.001ms !important;
    scroll-behavior: auto !important;
  }
}
```

This keeps the layout honest for anyone with vestibular sensitivity and sidesteps a real accessibility issue without any per-component code.
