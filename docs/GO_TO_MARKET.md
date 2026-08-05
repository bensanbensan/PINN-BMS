# PINN-BMS — realistic go-to-market

## The end goal (Tesla or similar) is still valid. The direct path isn't.

A multi-million-euro enterprise contract with a manufacturer like Tesla
almost always arrives through one of these routes — not a cold email
with a notebook attached:

1. **Verifiable track record**: paid pilots with smaller clients, with
   measured, publishable results.
2. **Acquisition or technology partnership**: the large company buys or
   integrates already-proven technology, not an idea.
3. **A referral from someone already inside**: the entry point is almost
   never the front door.

None of the three is reachable by skipping step 1.

## Who actually pays for this TODAY, given the product's current state

| Segment | Why this hurts them | Typical contract size |
|---|---|---|
| Second-life storage operators | Getting the "reuse vs. recycle" decision wrong costs money directly; they don't have an in-house battery data science team | Pilots: €20-80K; annual contracts: €100-500K |
| EV fleet leasing/financing companies | Need to value a battery's residual risk to set buy-back price/warranty terms | Similar, sometimes with revenue share |
| Recyclers | Triage: which batteries go straight to recycling vs. second life vs. resale | Cheaper pilots, but higher volume |
| Mid-size pack manufacturers / integrators | Can't afford their own PINN team but still need life-warranty guarantees | License + support |
| Utilities (stationary storage) | Buy second-life batteries — need residual-life due diligence before purchasing | Consulting/DD contracts, scalable to SaaS |

None of these is as glamorous as "Tesla," but landing and delivering
results with any one of them is what makes a conversation with a large
OEM credible afterward.

## What's needed BEFORE the first sales call

Not conversations — evidence:

1. The technical report (`docs/TECHNICAL_REPORT.md`) with real, honest
   numbers, including limitations. A serious technical buyer trusts a
   document that admits its limits more than one that doesn't.
2. A reproducible demo: `pinn-bms train` (or the web demo) running in
   front of them, not a screenshot.
3. A very concrete, low-risk pilot proposal (see template below).

## Low-risk pilot template (what's offered in the first meeting)

> "Give us early-cycle data (first 20-30 cycles) from 15 to 30 of your
> batteries whose real-world life you already know (so we can validate).
> In 2-3 weeks we deliver: (a) the measured prediction error on your own
> data via leave-one-battery-out validation, compared against your
> current method if you have one, and (b) a data-quality report just as
> honest as this one (what's solid, what's broken, what's missing). If
> the error isn't useful for your use case, you owe nothing beyond the
> pilot."

This is exactly what this pipeline already knows how to do today — it's
not a promise for later, it's tested, working functionality.

## What NOT to do

- Don't promise a concrete "%X savings" figure before measuring it on
  the client's own data. It's the fastest way to lose technical
  credibility.
- Don't send the full enterprise pitch (Battery Passport + Fleet Brain +
  marketplace) to a technical contact — they want to see that you
  understand their specific problem, not an 18-month product roadmap.
- Don't talk about "PINN" as if there's already real physics in the
  model — any battery engineer on the other side will catch it in the
  first technical question, and that's worse than not mentioning it at
  all.

