# Pricing

Pricing is where the page either closes or loses. The 21st.dev convention is: one highlighted tier, generous padding, clear feature checks, monthly/annual toggle, no "contact us" unless there's a real enterprise tier.

## 1. Three-tier layout with featured middle

```tsx
<section className="mx-auto max-w-6xl px-6 py-24">
  <div className="text-center">
    <h2 className="text-4xl font-semibold tracking-tight text-zinc-50">Simple pricing</h2>
    <p className="mt-3 text-zinc-400">Start free. Upgrade when you need the book.</p>
    <BillingToggle /* monthly / annual */ />
  </div>
  <div className="mt-12 grid gap-6 md:grid-cols-3">
    <PricingCard tier="Free"     price="$0"    features={free}     cta="Get started" />
    <PricingCard tier="Premium"  price="$3.99" features={premium}  cta="Start Premium" featured />
    <PricingCard tier="Keepsake" price="$89"   features={keepsake} cta="Order book" />
  </div>
</section>
```

## 2. The featured card (gradient border)

The highlighted tier uses a gradient border as its "most popular" marker. Don't add a ribbon; the glow is the badge.

```tsx
// components/pricing-card.tsx
import { cn } from "@/lib/utils";
import { CheckIcon } from "lucide-react";

export function PricingCard({
  tier, price, features, cta, featured,
}: {
  tier: string; price: string; features: string[]; cta: string; featured?: boolean;
}) {
  return (
    <div className={cn("relative rounded-2xl p-[1px]",
                       featured
                         ? "bg-gradient-to-b from-violet-500/60 via-fuchsia-500/30 to-transparent"
                         : "bg-white/10")}>
      <div className={cn(
        "relative h-full rounded-2xl bg-zinc-950 p-8",
        featured && "shadow-[0_24px_48px_-12px_rgba(139,92,246,0.35)]"
      )}>
        {featured && (
          <span className="absolute -top-3 left-1/2 -translate-x-1/2 rounded-full
                           bg-violet-500/20 px-3 py-1 text-xs font-medium text-violet-200
                           ring-1 ring-violet-400/30">
            Most popular
          </span>
        )}
        <h3 className="text-sm font-medium uppercase tracking-wide text-zinc-400">{tier}</h3>
        <p className="mt-3 text-5xl font-semibold tracking-tight text-zinc-50">{price}</p>
        <ul className="mt-6 space-y-3">
          {features.map((f) => (
            <li key={f} className="flex items-start gap-2 text-zinc-300">
              <CheckIcon className="mt-0.5 h-4 w-4 flex-none text-violet-400" />
              <span>{f}</span>
            </li>
          ))}
        </ul>
        <button className={cn(
          "mt-8 w-full rounded-full py-2.5 font-medium transition",
          featured
            ? "bg-violet-500 text-white hover:bg-violet-400 shadow-[0_12px_32px_-8px_rgba(139,92,246,0.6)]"
            : "bg-white/5 text-zinc-100 hover:bg-white/10 border border-white/10"
        )}>
          {cta}
        </button>
      </div>
    </div>
  );
}
```

## 3. Billing toggle

Small but important — the toggle animates and flashes the "save 20%" pill.

```tsx
"use client";
import { useState } from "react";
import { cn } from "@/lib/utils";

export function BillingToggle({ onChange }: { onChange?: (annual: boolean) => void }) {
  const [annual, setAnnual] = useState(false);
  const handle = (v: boolean) => { setAnnual(v); onChange?.(v); };
  return (
    <div className="mt-6 inline-flex items-center gap-3 rounded-full border border-white/10 bg-white/[0.03] p-1">
      <button
        onClick={() => handle(false)}
        className={cn("rounded-full px-4 py-1.5 text-sm transition",
                      !annual ? "bg-white/10 text-zinc-50" : "text-zinc-400")}>
        Monthly
      </button>
      <button
        onClick={() => handle(true)}
        className={cn("rounded-full px-4 py-1.5 text-sm transition inline-flex items-center gap-2",
                      annual ? "bg-white/10 text-zinc-50" : "text-zinc-400")}>
        Annual
        <span className="rounded-full bg-emerald-500/20 px-2 py-0.5 text-xs text-emerald-300">
          save 20%
        </span>
      </button>
    </div>
  );
}
```

## 4. Copy rules for pricing

- Prices are shown with the currency up front: "$3.99", not "3.99 USD".
- The CTA is a verb, not the tier name. "Start Premium" beats "Choose Premium".
- Features are value sentences, not feature lists. "Weekly writing prompts" beats "Prompts system".
- Never more than 6 features per tier. If there are more, link to a comparison table below.
