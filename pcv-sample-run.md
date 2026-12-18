**Sample idea fed into the prompt:**

> An AI agent platform sold to small UK accountancy firms (under 20 staff). The agent handles routine bookkeeping, VAT returns, and Companies House filings on behalf of the firm's SME clients. Sold to the firm at £200/client/year. Firms keep charging their clients market rates (£600–£2,000/year), pocketing the spread. Launches Q2 2026 to ride Making Tax Digital for Income Tax (mandatory April 2026 for sole traders/landlords over £50k).

---

## Idea Classifier

- **Category:** B2B vertical SaaS for professional services (accountancy), with platform-shift potential
- **Business model:** Per-end-client subscription, sold via the firm (B2B2B)
- **Primary risk vector:** Distribution + regulation (tied)
- **Specialists to weight in Layer 3:** GTM Operator, Macro/Timing Forecaster, Feasibility & Risk Engineer

## Layer 1: The Panel

### Customer / JTBD Anthropologist
*Stated bias: I under-weight supply-side innovation that creates new demand.*

1. **One-line verdict:** Real job, real pain, but the "AI files my client's VAT return" trust barrier is severe and specific.
2. **Key findings:**
   - The job firms are hiring for: *expand margin without hiring juniors in a labor-tight market*. Not "save time" — margin.
   - Current alternatives: Xero + Dext + manual review (dominant), offshore bookkeepers in India/Philippines (widely used by 5–20 staff firms), or accept margin compression. "Do nothing" is a strong competitor.
   - Trigger moments: senior staff leaves and can't be replaced; MTD ITSA workload doubles; a client cites AI to demand lower fees.
   - Switching cost is asymmetric: low for bookkeeping, medium for VAT, *high for filings* — partner is personally on the hook with HMRC.
3. **Load-bearing assumption:** Partners will trust an AI on filings if the workflow includes their sign-off. If they have to review every submission line-by-line anyway, the value prop collapses.
4. **Red flags:** No evidence yet that firms will pay £200/client up-front vs. £20/month variable. Accountants are notoriously cashflow-conscious.
5. **Confidence:** Medium. Raised by 10 partner interviews with willingness-to-pay probes.
6. **Score: 6/10** — the job is real, the price point is plausible, the trust ceiling on filings caps the upside.

### Competitive Strategist
*Stated bias: I over-index on defensibility and sometimes kill good wedges that would earn defensibility later.*

1. **One-line verdict:** The wedge is real; the moat is thin; Xero copying this in 18 months is the base case.
2. **Key findings:**
   - Xero, QuickBooks, Sage own the underlying workflow and the customer relationship. Xero's "Just Ask" already exists in beta.
   - 7 Powers check: no scale economies, no network effects, no cornered resource. **Counter-positioning is the only real edge**: incumbents charging per-business can't introduce "AI replaces the accountant" without cannibalizing seat revenue.
   - Process power *could* be earned — practice-specific fine-tuning, accumulated edge cases — but only by year 3.
   - Switching costs from accumulated audit trails and integrations are real but slow-building.
3. **Load-bearing assumption:** Incumbents stay slow for 18+ months. Historically true; not a guarantee.
4. **Red flags:** "Counter-positioning" is doing a lot of work. If Xero spins out an "Agent" sub-brand priced separately, the counter-positioning argument dies.
5. **Confidence:** Medium-low on year-3 outcome, high on year-1 viability.
6. **Score: 5/10** — bias-flagging myself: I might be killing a £30M ARR wedge because it isn't a £1B platform.

### Unit Economics Analyst
*Stated bias: I'm hostile to long-payback and capital-intensive plays.*

1. **One-line verdict:** The economics work if churn stays under control. They're actually quite attractive.
2. **Key findings:**
   - ACV: £200/client × ~150 avg clients per firm = **~£30k per firm per year**.
   - Gross margin: inference (~£30/client/year heavy use) + compliance infra (~£20) ≈ **75% GM**. Healthy.
   - CAC for slow B2B accountancy sales: realistic £8k–£15k per firm via outbound + conferences + content. **Payback ~4–6 months** at £30k ACV. Excellent.
   - Capital to £8M ARR (≈ $10M): ~270 firms × £12k CAC = £3.2M S&M + ~£3–5M product = **£6–8M total**. Series A territory.
3. **Load-bearing assumption:** Firm-level logo retention >90%. If churn hits 15%+ (partner retirements, firm acquisitions, AI scare events), the model breaks.
4. **Red flags:** No room for price compression. If Xero bundles "free," the £200/client price point evaporates.
5. **Confidence:** Medium-high.
6. **Score: 7/10** — checking myself: this is *not* a long-payback story. The bias runs the other way and I see attractive economics.

### Distribution / GTM Operator
*Stated bias: I prefer ideas with obvious channels.*

1. **One-line verdict:** Channels exist but they're slow, expensive, and the TAM has a hard ceiling.
2. **Key findings:**
   - UK universe of <20-staff firms: ~5,000. Domestic TAM is **capped ~£100M ARR**. International (AU, IE, then US) is essential for venture-scale outcome — and US is a different regulatory animal entirely.
   - First 100 firms: founder must be (or hire) someone from a top-20 UK firm. Then Accountex/Digital Accountancy Show, content with influencer-accountants (Stuart Hurst, Aynsley Damery), ICAEW partnerships. **No paid acquisition works** — search intent doesn't exist, accountants don't click ads.
   - Non-obvious channel that may actually work: bottoms-up via **junior accountants**, who do the actual work and will lobby partners. This is the Slack-into-the-enterprise playbook applied to a profession.
   - Product-led free trial is dead on arrival — no firm will let an unvetted agent touch HMRC submissions.
3. **Load-bearing assumption:** A junior-led wedge actually converts to partner-level purchasing. Unproven.
4. **Red flags:** Sales cycle is 6–9 months minimum. Cash burn during proof-of-channel will be high.
5. **Confidence:** Medium.
6. **Score: 5/10** — real distribution exists, but it's the constraint, and the TAM ceiling means international execution is non-optional for a venture outcome.

### Feasibility & Risk Engineer
*Stated bias: I'm conservative on novel tech.*

1. **One-line verdict:** Buildable. The compliance and correctness overhead is the real constraint, not the AI capability.
2. **Key findings:**
   - Technical: document extraction is mature; VAT return generation is largely deterministic; Companies House filing is well-documented XML. **The hard part is correctness** — HMRC penalties are personal to the accountant.
   - Operational: audit trails per AI decision, partner sign-off workflows, explainability — these aren't nice-to-have. ICAEW will eventually require them.
   - Regulatory: ICAEW Code of Ethics already requires partner sign-off on submissions. **GDPR + AML obligations stay with the firm.** A future ICAEW guidance note on AI use could go either way: legitimize the category (good) or mandate disclosures and audit requirements that erode the labor savings (bad).
   - Single points of failure: HMRC gateway API changes (recoverable, but friction), LLM provider rate limits during Jan 31 self-assessment peak (need multi-provider fallback).
3. **Load-bearing assumption:** AI error rate on VAT returns stays below ~0.5% with the firm's review workflow catching the rest. Untested at scale.
4. **Red flags:** First publicized HMRC penalty traceable to an AI-generated submission becomes a category-defining negative event.
5. **Confidence:** Medium.
6. **Score: 6/10** — buildable; ongoing compliance cost is real.

### Macro / Timing Forecaster
*Stated bias: I'm prone to narrative fallacy.*

1. **One-line verdict:** Strongest "why now" of any UK accountancy software idea right now — driven primarily by MTD ITSA timing, secondarily by LLM capability.
2. **Key findings:**
   - **MTD for ITSA goes live April 2026.** Every sole trader and landlord over £50k income must submit quarterly digital updates. This roughly 10x's the filing workload for the average small firm.
   - UK accountancy labor shortage at a 20-year high. ICAEW reports unfilled junior roles up ~40% since 2022.
   - LLM capability for unstructured-to-structured tabular reasoning crossed a usable threshold in late 2024 — earlier attempts at this category failed on capability.
   - Generational handover: partners retiring through 2026–2028 are being replaced by partners more receptive to AI.
3. **Load-bearing assumption:** MTD ITSA doesn't get delayed again. It has been delayed three times already.
4. **Red flags:** "This is the moment for accountancy tech" has been the pitch since 2019. Watch for narrative fatigue at the partner level.
5. **Confidence:** Medium-high — bias-checking: the MTD ITSA story is specific and time-bound enough to feel like real signal, not narrative.
6. **Score: 8/10** — window is approximately 2026–2028 before incumbents fully integrate AI agents.

## Layer 2: The Critique

### Layer 2-A: Anonymized Peer Review

Specialists relabeled A–F (mapping disclosed in Layer 3).

| Output | Strongest point | Weakest point / unjustified leap |
|---|---|---|
| **A** | Names the trust asymmetry between bookkeeping and filings — most analyses would lump them. | Doesn't quantify *how much* demand shifts; "real job" is asserted not evidenced. |
| **B** | Honest about Xero copy risk and self-flags the bias. | Dismisses the wedge too quickly even after the bias flag — the modification doesn't go far enough. |
| **C** | Correctly identifies firm-level retention as the single load-bearing number. | Doesn't model compliance/audit infrastructure growing with scale; £20/client cost is likely low by 2x at 1,000 firms. |
| **D** | The capped-TAM insight (~5,000 UK firms) is the highest-leverage finding in the panel. | Junior-led adoption is suggested but not modeled — no estimate of conversion rate to partner buy-in. |
| **E** | The ICAEW future-guidance risk is the most underrated risk in the panel. | Doesn't address the specific failure mode of an LLM-hallucinated VAT figure — only references error rate abstractly. |
| **F** | MTD ITSA specificity (date, threshold, workload multiplier) is the most concrete finding overall. | Treats MTD-ITSA timing as fixed despite acknowledging three prior delays. |

**Ranking (insight × specificity × falsifiability):**

| Rank | Label | Insight | Specificity | Falsifiability | Total |
|------|-------|---------|-------------|----------------|-------|
| 1 | F | 5 | 5 | 4 | 14 |
| 2 | C | 4 | 5 | 5 | 14 |
| 3 | D | 5 | 4 | 4 | 13 |
| 4 | A | 4 | 3 | 4 | 11 |
| 5 | E | 4 | 4 | 3 | 11 |
| 6 | B | 3 | 3 | 3 | 9 |

Contradictions worth noting: C and D disagree on whether economics or distribution is the binding constraint. D is more likely right — C's numbers only matter if you can sell, and D's analysis of sales cycle length means C's payback math assumes a sales motion that hasn't been proven yet.

### Layer 2-B: Red Team Prosecution

The firm closes its first 50 customers in 2026 — friendly partners persuaded by the founder's credentials and the MTD ITSA panic. Each firm pilots with 10 clients. The agent performs well on clean data, struggles on the messy 30% — precisely the clients accountants make the highest fees on. Partners end up spending nearly as much time reviewing AI outputs as they would have spent doing the work, but they're locked into annual contracts and don't churn yet.

In late 2026, Xero releases "Xero Agent" as a bundled feature for existing customers at no additional charge. It's measurably worse than the council's product, but it's already inside the firm's tech stack and free. Sales cycles for new logos stall through Q1 2027. Existing customers don't leave (sunk cost) but expansion to additional client cohorts within each firm halts. The founder raises a bridge round.

To hit unit economics, the team moves upmarket to 50+ staff firms. Those firms have in-house tech functions that prefer to build, and partners who are even more conservative. Australia expansion stalls on compliance work nobody priced in. By mid-2027 the team is selling sideways, not up.

In Q2 2028, an HMRC penalty case enters the trade press: a partner's firm filed an incorrect VAT return generated by the platform; the client sues the firm; the firm sues the platform. ICAEW responds with guidance requiring full audit trails *plus* explicit partner attestation on every AI-generated submission. The labor-savings value proposition partially collapses — the very review work the platform was eliminating is now formally mandatory. The early adopters are hit hardest because they have the most exposure.

By 2029 the company is doing £4M ARR, employs 25 people, and is acquired by Sage as an acqui-hire. Founders exit with low seven figures each. Not a failure for them — but not the business the Series A deck promised. The compounding failure: a genuine "why now" combined with a real wedge, defeated by incumbent reflexes activating earlier than expected and a regulatory response that *re-locks in* the labor cost the platform was supposed to eliminate.

## Layer 3: The Verdict

**Mapping reveal:** A = JTBD, B = Strategist, C = Unit Econ, D = GTM, E = Feasibility, F = Timing.

### 1. Verdict: **GO WITH MODIFICATIONS**

### 2. Confidence: **Medium**
The "why now" is concrete and time-bound. The unit economics work mechanically. The two large risks (incumbent copy, ICAEW response) are real but unlikely to be fatal inside the 2026–2028 window. The modifications below are not optional.

### 3. Load-bearing argument
Weights:
- **GTM Operator: 35%** — economics work only if you can sell; sales is the binding constraint
- **Timing Forecaster: 30%** — MTD ITSA creates a defined window that closes by ~2028
- **Feasibility & Risk: 20%** — determines the ceiling on outcome size
- **JTBD: 10%** — confirms job is real but doesn't determine outcome
- **Strategist: 3%** — year-3 defensibility matters less than execution in years 1–2
- **Unit Economics: 2%** — economics are attractive *conditional on* GTM working; not separately load-bearing

Total: 100%. I am explicitly down-weighting the Strategist because by the time defensibility matters, the company will have earned process power through execution — or it will have been acquired profitably. Either is acceptable.

### 4. Open questions (each testable inside 30 days)

1. **Will 5 partners at small UK firms sign a paid letter of intent at £200/client based on a Loom demo?** Test: structured outreach to 30 partners via warm intros, paid LOI requirement filters seriousness. *Flips verdict to KILL if <2 sign.*
2. **What does ICAEW's AI working group plan to publish on AI use in 2026?** Test: one-hour call with ICAEW Tech Faculty + review of public consultations. *Flips to PIVOT if mandatory partner attestation is imminent.*
3. **Can the agent achieve <0.5% error rate on 100 anonymized real VAT returns?** Test: 4-week technical prototype with 3 friendly firms providing historical data. *Flips to NEEDS MORE DATA if error rate is >2%.*
4. **What is Xero's publicly stated 2026 AI agent roadmap?** Test: read Xero earnings transcripts (Aug 2025, Feb 2026) + analyst call notes. *Flips to PIVOT if Xero pre-announces an integrated agent for H2 2026.*
5. **Of the 5 LOI partners, do at least 3 say they'd adopt even if Xero shipped a similar free feature — and can they articulate the specific reason?** Test: structured interview probe. *Flips to KILL if the answer is generic ("we like best of breed") rather than specific (e.g. workflow control, customizability).*

### 5. Steel-manned red team

The strongest prosecution case is that **incumbents activate faster than expected and a regulatory event hardens the labor floor the platform was supposed to eliminate.** I'm partially discounting this. Incumbents historically underinvest in features that cannibalize their core revenue (Xero charges per business; AI agents reduce the count of businesses needing Xero seats — Xero has a real disincentive). Counter-positioning is more durable here than in most categories.

The regulatory risk I am *not* discounting. It likely caps the outcome size and may shape the product. The required modification: **design the workflow as if partner sign-off is mandatory from day one.** Sell time savings on *review-not-do*, not *replace-the-doer*. This shifts the value prop from "10x productivity" to "3x productivity" but is defensible to regulators and to partners, and survives the failure mode described in the red team's prosecution.

### 6. Scorecard

| Specialist | Score | Chairman weight |
|---|---|---|
| JTBD Anthropologist | 6 | 10% |
| Competitive Strategist | 5 | 3% |
| Unit Economics Analyst | 7 | 2% |
| GTM Operator | 5 | 35% |
| Feasibility & Risk | 6 | 20% |
| Macro/Timing | 8 | 30% |
| **Composite (weighted, not averaged)** | **6.2** | — |

Arithmetic mean would also be 6.2 — the match is a coincidence. The reasoned weight tells a different story than the mean would: the verdict hinges on three lenses (GTM, Timing, Feasibility), and a STRONG GO would require all three above 7, which only Timing achieves.

---

[Business Idea Council](https://github.com/donalddominko/Business-Idea-Council) © 2026 by [Donald Dominko](https://x.com/DonaldDominko) is licensed under CC BY 4.0.
To view a copy of this license, visit [https://creativecommons.org/licenses/by/4.0/](https://creativecommons.org/licenses/by/4.0/)
