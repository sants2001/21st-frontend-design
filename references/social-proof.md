# Social Proof

Logos, testimonials, avatar stacks, star ratings. Social proof should feel effortless and "already real", not like a trust-badge parade.

## 1. Logo cloud (marquee)

Pair with `references/motion.md#3-ambient-marquee`. Rules:

- Grayscale the logos: `className="h-8 opacity-60 grayscale hover:grayscale-0 hover:opacity-100 transition"`
- No more than 8-12 unique logos.
- Duplicate the list so the loop seams hide.
- Mask both edges so logos fade instead of snapping.

```tsx
<section className="py-16">
  <p className="text-center text-sm text-zinc-500">Trusted by teams at</p>
  <div className="mt-8 overflow-hidden [mask-image:linear-gradient(to_right,transparent,black_10%,black_90%,transparent)]">
    <div className="marquee flex w-max items-center gap-14">
      {[...logos, ...logos].map((src, i) => (
        <img key={i} src={src} alt="" className="h-7 opacity-60 grayscale" />
      ))}
    </div>
  </div>
</section>
```

---

## 2. Testimonial marquee (columns)

3-column vertical marquee with the middle column moving opposite direction. Feels alive without being distracting.

```tsx
<div className="grid grid-cols-1 md:grid-cols-3 gap-6 [mask-image:linear-gradient(to_bottom,transparent,black_10%,black_90%,transparent)] max-h-[40rem] overflow-hidden">
  <TestimonialColumn testimonials={col1} direction="up" />
  <TestimonialColumn testimonials={col2} direction="down" />
  <TestimonialColumn testimonials={col3} direction="up" />
</div>
```

```tsx
// components/testimonial-column.tsx
"use client";
import { cn } from "@/lib/utils";

export function TestimonialColumn({
  testimonials,
  direction,
}: {
  testimonials: { quote: string; name: string; role: string; avatar: string }[];
  direction: "up" | "down";
}) {
  return (
    <div className="flex flex-col gap-6 [--y:0]"
         style={{ animation: `${direction === "up" ? "scroll-up" : "scroll-down"} 45s linear infinite` }}>
      {[...testimonials, ...testimonials].map((t, i) => (
        <figure key={i} className="rounded-2xl border border-white/10 bg-white/[0.02] p-6">
          <blockquote className="text-zinc-200 leading-relaxed">{t.quote}</blockquote>
          <figcaption className="mt-4 flex items-center gap-3">
            <img src={t.avatar} alt="" className="h-9 w-9 rounded-full" />
            <div className="text-sm">
              <div className="text-zinc-100">{t.name}</div>
              <div className="text-zinc-500">{t.role}</div>
            </div>
          </figcaption>
        </figure>
      ))}
    </div>
  );
}
```

Add keyframes to `globals.css`:

```css
@keyframes scroll-up   { from { transform: translateY(0);    } to { transform: translateY(-50%); } }
@keyframes scroll-down { from { transform: translateY(-50%); } to { transform: translateY(0);    } }
```

---

## 3. Avatar stack ("join 12,000+ writers")

```tsx
<div className="flex items-center gap-3">
  <div className="flex -space-x-2">
    {avatars.slice(0, 5).map((src, i) => (
      <img
        key={i}
        src={src}
        alt=""
        className="h-8 w-8 rounded-full ring-2 ring-zinc-950"
      />
    ))}
  </div>
  <div className="text-sm text-zinc-400">
    <div className="flex items-center gap-1">
      {[...Array(5)].map((_, i) => <StarIcon key={i} className="h-3.5 w-3.5 fill-amber-400 text-amber-400" />)}
      <span className="ml-1 text-zinc-300">4.9</span>
    </div>
    <div>from 1,284 parents</div>
  </div>
</div>
```

Copy tone: specific numbers ("1,284" not "thousands"), one noun that matches the audience ("parents", "founders", "builders"), never "users".

---

## 4. Quote card

The single featured testimonial. Best in the middle of a long page to break rhythm.

```tsx
<figure className="mx-auto max-w-2xl rounded-3xl border border-white/10 bg-white/[0.02] p-10
                   shadow-[0_0_0_1px_rgba(255,255,255,0.04),0_24px_48px_-12px_rgba(139,92,246,0.25)]">
  <svg className="h-8 w-8 text-violet-400/60" /* quote mark */ />
  <blockquote className="mt-4 text-2xl leading-snug tracking-tight text-zinc-100">
    I started Bloom on week 14 and finished the week my son was born. The printed book made my mom cry.
  </blockquote>
  <figcaption className="mt-6 flex items-center gap-3">
    <img src="/avatars/rina.jpg" alt="" className="h-10 w-10 rounded-full" />
    <div>
      <div className="text-zinc-100">Rina T.</div>
      <div className="text-sm text-zinc-500">First-time mom, Manila</div>
    </div>
  </figcaption>
</figure>
```
