# PINN-BMS — Realistic Go-To-Market

## The ultimate goal (Tesla or similar) remains valid. The direct path does not.

A multi-million-euro enterprise contract with a manufacturer like Tesla
almost always comes through one of these channels—not via a cold email with a
notebook:

1. **Verifiable track record**: paid pilots with smaller clients,
featuring measured and publishable results.
2. **Acquisition or technological partnership**: the enterprise acquires or
integrates market-proven technology, not just an idea.
3. **Internal referral**: the front door is almost never the main entrance.

None of the three can be achieved by skipping Step 1.

---

## Who pays for this TODAY, given the current state of the product

| Segment | Pain Point | Typical Contract Size |
| --- | --- | --- |
| Second-life storage operators | Misjudging "reuse vs. recycle" directly costs money; they lack an in-house battery data science team | 20–80k€ pilots, 100–500k€ annual contracts |
| EV leasing/financing companies | Need to assess battery residual risk to price buybacks/warranties | Similar, occasionally with revenue share |
| Recyclers | Triage: determining which batteries go to direct recycling vs. second life vs. resale | Lower-cost pilots, but high volume |
| Pack manufacturers / mid-tier integrators | Cannot afford an in-house PINN team, but require service-life warranties | License + support |
| Utilities (stationary storage) | Purchasing second-life batteries—require residual-life due diligence prior to acquisition | Consulting/DD contracts, scalable to SaaS |

None of these are as glamorous as "Tesla," but any of them
signed with measured results is what makes a conversation credible
with a large OEM afterward.

---

## What is needed BEFORE the first sales call

Not conversations—evidence:

1. The technical report (`TECHNICAL_REPORT.md`) containing real and
honest metrics, including limitations. A serious technical buyer trusts
a document that acknowledges its boundaries more than one that claims none.
2. A reproducible demo: `pinn-bms train` running live in front of them, not
a screenshot.
3. A highly specific, low-risk pilot proposal for the client
(see template below).

---

## Low-Risk Pilot Template (offered in the first meeting)

> "Provide early-cycle data (first 20–30 cycles) from 15 to 30
> of your batteries whose actual lifespan is already known (for validation purposes).
> Within 2–3 weeks, we deliver: (a) the measured prediction error on
> your own data using leave-one-battery-out cross-validation, benchmarked against
> your current method if applicable, and (b) a data quality report as
> honest as this one (what is correct, what is corrupted, what is missing).
> If the error rate does not prove useful for your use case, you pay
> nothing beyond the pilot fee."

This is precisely what this pipeline can already execute today—it is not a
future promise; it is existing, tested functionality.

---

## What NOT to do

* Do not promise a specific "%X savings" prior to measuring it on client
data. This is the fastest way to forfeit technical credibility.
* Do not send the full enterprise pitch (Battery Passport + Fleet Brain +
marketplace) to a technical stakeholder—they want to see that you understand their
specific pain point, not an 18-month product roadmap.
* Do not market "PINNs" as if the model already incorporates true physics—
any battery engineer on the receiving end will spot this during the first
technical question, which is worse than omitting the mention entirely.

---
