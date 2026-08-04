# IFRS 9 ECL Toolkit — Model Documentation

**Version 1.0 · Reporting date June 2026**

This document explains how the three modules of the ECL Toolkit were built, why each assumption was chosen, and what the known limitations are. It follows the structure a model validation function would expect, because the ability to explain a model is part of the model.

All portfolio figures are illustrative. No institution's data was used.

---

## 1. What the toolkit is

| Module | Question it answers | Core technique |
|---|---|---|
| **Deck** | Do I know the vocabulary well enough to be challenged on it? | 30 concept cards across staging, parameters, macro, portfolio metrics, governance |
| **Simulator** | If assumptions move, what happens to the provision and the P&L? | Live probability-weighted ECL engine with staging, macro conditioning and overlay |
| **Diagnostics** | Is the portfolio deteriorating, and where is it coming from? | Vintage triangles, roll-rate matrices, cure and recovery analytics with automated signal reading |

The three are deliberately sequential: the Deck defines the terms, the Simulator applies them to a measurement, the Diagnostics show where the inputs to that measurement come from.

**Technical note.** Everything is a single self-contained HTML file with no framework, no build step, and no chart library — all SVG is generated directly. This was a deliberate choice: it means the files run from any static host or straight off a hard drive, and it means every number on screen can be traced to a line of code rather than to a library's internal behaviour.

---

## 2. Module 2 — the ECL Simulator

This is the module most likely to be challenged in detail, so it is documented most fully.

### 2.1 The portfolio

A retail-led lender with THB 110,000m gross exposure across five segments:

| Segment | EAD (THB m) | LGD | 12m PD | Lifetime multiple | Stage 3 share | Macro β | σ | Base Stage 2 |
|---|---|---|---|---|---|---|---|---|
| Mortgage | 42,000 | 25% | 0.90% | 6.0× | 2.1% | 0.12 | 0.55 | 8.5% |
| Auto hire-purchase | 28,000 | 45% | 2.40% | 3.0× | 3.2% | 0.15 | 0.50 | 9.8% |
| SME lending | 19,000 | 40% | 3.80% | 2.6× | 5.5% | 0.20 | 0.62 | 13.5% |
| Personal loan | 12,000 | 75% | 5.50% | 2.4× | 4.8% | 0.17 | 0.58 | 12.0% |
| Credit card | 9,000 | 80% | 6.20% | 2.6× | 4.5% | 0.16 | 0.60 | 12.8% |

**Why these values.** They were chosen so that the *aggregate* outputs land inside the range a mixed retail book actually reports, not so that any individual input looks impressive. The ordering matters more than the absolute levels: secured lending has low PD and low LGD but a long lifetime multiple (20-year tenor means many years of default exposure); unsecured lending has high PD and high LGD but a short lifetime multiple.

The resulting base case:

- **Total ECL 4,385 THB m = 399 bps coverage on gross exposure**
- **Stage 2 at 12.6% of the book; Stage 3 (≈ NPL) at 3.7%**
- **Stage coverage of 1.66% / 6.26% / 49.1%**

These are the numbers to sanity-check against, and they are all within observed ranges for a Thai retail lender.

### 2.2 The measurement

Applied per segment, per stage, per scenario:

```
Stage 1:  ECL = EAD₁ × PD₁₂ × LGD          (12-month ECL)
Stage 2:  ECL = EAD₂ × PD_lifetime × LGD   (lifetime ECL)
Stage 3:  ECL = EAD₃ × LGD₃                (PD = 100%)

where PD_lifetime = PD₁₂ × lifetime multiple
```

Stage 3 has no PD term because default has already occurred — the loss is severity only. This is why Stage 3 coverage sits near 49% while Stage 1 sits near 1.7%: they are not the same calculation scaled differently, they are different calculations.

### 2.3 Macro conditioning — and why the function is convex

Each segment's PD is multiplied by:

```
m = exp(β × −ΔGDP)
```

where ΔGDP is the scenario's deviation from base-case GDP growth in percentage points.

**Why exponential rather than linear.** Credit losses respond convexly to the economy — a downturn raises losses by more than an equivalent upturn reduces them. Using an exponential form builds that asymmetry into the mechanism rather than adding it afterwards as a correction. The consequence appears automatically in the non-linearity panel, which is the point.

**Calibration.** β values were set so that a −3.5 ppt GDP shock produces PD multipliers of 1.5×–2.0× depending on segment:

| Segment | β | PD multiplier at −3.5 ppt |
|---|---|---|
| Mortgage | 0.12 | 1.52× |
| Auto hire-purchase | 0.15 | 1.69× |
| Credit card | 0.16 | 1.75× |
| Personal loan | 0.17 | 1.81× |
| SME lending | 0.20 | 2.01× |

SME is the most cyclical and mortgage the least, which reflects both collateral protection and the fact that mortgage borrowers prioritise housing payments under stress. A downside scenario roughly doubling SME PD is consistent with observed stress episodes.

> **This was calibrated after an error.** The first build used β values around 0.42–0.72, which produced PD multipliers above 12× and a total coverage of 1,122 bps — roughly three times what any real portfolio carries. The error was caught by comparing aggregate output against market observation, not by reviewing the code, which is exactly why output-level sanity checks belong in a validation process.

### 2.4 Staging — how SICR responds to the economy

This is the least obvious part of the model and worth understanding well, because it is the part most likely to be probed.

SICR is defined as a **relative** measure: current lifetime PD divided by the lifetime PD expected at origination. If macro conditions multiply every PD by *m*, then every deterioration ratio is also multiplied by *m* — so on a log scale, the entire distribution of deterioration ratios **shifts by ln(m)**.

That means staging migration responds to the economy through the same mechanism as PD, with no separate assumption required. It falls out of the definition.

**The distribution.** Deterioration ratios across the performing book are assumed lognormal with segment-specific σ. Each segment's μ is calibrated so that a 2.0× trigger reproduces the stated base-case Stage 2 share:

```
μ = ln(2.0) − σ × Φ⁻¹(1 − Stage2_base)
```

**The pass-through factor.** The shift applied is 0.5 × ln(m), not the full ln(m). The reasoning: the origination benchmark itself embeds cycle expectations, so the current-versus-origination ratio does not move one-for-one with the current PD. Without this damping the model sent Stage 2 above 27% of the book in a moderate downside — roughly triple the base level — which is more migration than banks reported even through COVID. The 0.5 factor brings downside Stage 2 to about double base level, which matches observed behaviour.

*This is the assumption in the model with the weakest empirical anchor, and it should be named as such rather than defended.* With real data it would be estimated directly from observed staging transitions.

**The backstop.** A floor equal to the 30 DPD plus watchlist share applies to Stage 2. Under base settings the quantitative trigger already exceeds this floor in every segment, so the floor is non-binding — it only starts to matter when the trigger is loosened past roughly 2.6×. That is itself the argument for keeping the backstop: it is a safety net for a loose policy, not a driver of the base number.

### 2.5 Secondary macro effects

Two further channels, both scaled off the same PD multiplier:

```
Stage 3 share:  s₃ × (1 + 0.35 × (m − 1))     capped at 35%
Stage 3 LGD:    LGD × (1 + 0.15 × (m − 1))    capped at 95%
```

NPL formation accelerates in a downturn, and collateral values fall so severity rises. The coefficients (0.35 and 0.15) are judgemental. They are deliberately smaller than 1.0 because these effects lag PD deterioration — an account must first migrate, then default, before it appears in Stage 3.

### 2.6 Probability weighting and the non-linearity result

```
ECL = Σ wᵢ × ECL(scenarioᵢ)
```

Default scenario set: base 50%, downside 30% at −3.5 ppt, upside 20% at +1.5 ppt.

The panel compares this against ECL computed on a **single scenario at the weighted-average GDP path**. Under base settings:

| Approach | ECL (THB m) |
|---|---|
| Probability-weighted (the IFRS 9 answer) | 4,385 |
| Single weighted-average scenario | 4,108 |
| **Understatement from the shortcut** | **277 (6.7%)** |

This gap is not an input. It is produced entirely by the convexity of the PD function, and it grows as downside weight or severity increases. It is the cleanest available demonstration of why the standard requires multiple scenarios rather than a single best estimate.

### 2.7 The overlay

Applied as a straight percentage uplift to modelled ECL. Deliberately simple, because the modelling of an overlay is not the interesting part — the governance of it is. The narrative engine flags any overlay above 12% with a comment on documentation and release triggers, reflecting the standard supervisory position that a large persistent overlay is evidence the model needs recalibration rather than adjustment.

### 2.8 The narrative engine

The executive note is rule-based, not generative. Its one genuinely useful feature is **driver attribution by counterfactual**: it re-runs the full model twice — once changing only the staging policy, once changing only the macro settings — and attributes the movement to whichever produces the larger isolated effect. The attribution is therefore measured, not inferred from which slider was touched last.

Recommendation logic is a priority ladder: overlay size, then trigger looseness, then Stage 2 concentration, then movement magnitude, then a monitoring default.

### 2.9 Sensitivity results

| Assumption shifted | ECL (THB m) | Change |
|---|---|---|
| Base case | 4,385 | — |
| SICR trigger tightened to 1.5× | 4,875 | +11.2% |
| LGD +5 ppt across the book | 4,820 | +9.9% |
| Downside GDP shock +1 ppt | 4,777 | +8.9% |
| Downside weight +10 ppt | 4,667 | +6.4% |
| SICR trigger loosened to 3.0× | 4,010 | −8.6% |

**What this tells you.** The staging policy is the single most powerful lever — a judgemental threshold moves the provision more than a full percentage point of GDP does. That is worth stating plainly to management, because a policy parameter carrying more weight than an economic forecast is a governance fact, not a technical one.

### 2.10 Validation performed

The JavaScript engine was reimplemented independently in Python and the outputs compared. Both produce 4,385 THB m, 399 bps, Stage 2 at 12.6% and a 6.7% non-linearity gap — agreement to the last displayed digit across all sensitivity variants. This is a limited form of validation (it tests implementation, not conceptual soundness) but it is the form available without real data.

### 2.11 Limitations

1. **Single macro factor.** GDP only. A real framework would use unemployment for unsecured lending and property prices for mortgage LGD, since these drive different segments through different channels.
2. **No explicit EIR discounting.** ECL is not discounted to present value. This understates the difference between short-tenor and long-tenor exposures.
3. **Lifetime PD as a fixed multiple.** A real model needs a full PD term structure, since the *shape* of the default curve materially affects lifetime ECL even at an identical 1-year PD.
4. **No behavioural life modelling** for revolving products, where expected life extends beyond the contractual period.
5. **The 0.5 SICR pass-through factor is judgemental** and is the assumption most in need of empirical support.
6. **No segment correlation.** All segments respond to the same GDP path independently; real portfolios have correlated tail behaviour that raises the loss distribution's upper quantiles.

---

## 3. Module 3 — Portfolio Diagnostics

### 3.1 Vintage analysis

Cumulative 90+ DPD by origination cohort, aligned on months on book, generated as:

```
cumulative default(m) = ultimate × (1 − e^(−m/τ))
```

with `ultimate` drifting upward across cohorts and τ controlling how front-loaded the curve is (7 months for cards, 11 for mortgage — unsecured risk emerges much faster).

**The triangle is deliberately ragged.** Each cohort is only drawn up to its actual observable age: the 2024 Q1 cohort reaches MOB 18, the 2025 Q4 cohort stops at MOB 8. Extrapolating immature cohorts to a common horizon is the single most common way vintage analysis misleads, so the chart refuses to do it.

**Why it matters.** Because the comparison holds loan age constant, a cohort sitting above its predecessors at the same MOB cannot be explained by the economic cycle. It is an underwriting signal.

### 3.2 Roll rates

Balance-weighted monthly transitions between delinquency buckets, latest month against trailing six-month average. Balance-weighted rather than account-weighted because that is what feeds provisioning; the two diverge when deterioration concentrates in larger tickets.

Each transition is engineered with its own drift so the diagnostic logic has something real to detect: `Current → 1–29` drifts only slightly while `30–59 → 60–89` drifts substantially in the unsecured segments.

### 3.3 The signal logic — the part worth explaining

The readout does not simply report direction. It **compares transitions against each other** to diagnose cause:

- If `30–59 → 60–89` is rising materially faster than `Current → 1–29`, accounts are entering delinquency at a normal rate but not being worked out of it → **collections capacity**, not underwriting. The recommended action is operational.
- If `Current → 1–29` leads, deterioration is entering at the front of the book → **origination quality or customer affordability**. The recommended action is policy.

Selecting Mortgage versus Credit card produces different conclusions because the underlying patterns differ. That is the intended behaviour: a dashboard reports numbers, but the question management actually asks is *what should we do about it*, and that requires reading the relationship between metrics rather than each metric alone.

### 3.4 Cure and recovery

Cure rates are shown by entry bucket with a year-on-year comparison, all weakening. The point being made: **cure feeds LGD directly through the probability-of-cure component**, so a cure deterioration reaches the provision even when headline PD is flat — a movement easily missed when only PD is monitored.

Recovery curves plot cumulative recovery nominal versus discounted at the segment EIR, with the shaded band between them representing value lost purely to time. Workout timelines were set at τ = 30 months for mortgage and 24 for SME, reflecting realistic foreclosure and legal enforcement periods, versus 8–10 months for unsecured collections.

> **This was also corrected during build.** The first version used τ = 14 months for mortgage, which implies secured recovery completing in little over a year — not consistent with actual enforcement timelines. Under-stating workout duration understates LGD.

The conclusion the chart supports: lengthening a workout timeline raises ECL even when the recovered amount is unchanged. This is the analytical basis for funding faster resolution rather than chasing higher gross recovery.

### 3.5 Limitations

1. Quarterly rather than monthly cohorts, which coarsens the vintage read.
2. No seasonal adjustment on roll rates, which weakens month-on-month comparison around collection-cycle boundaries.
3. Cure measured on a six-month window with no probation requirement, so it reads higher than a definition requiring sustained performance before reclassification.
4. Recovery curves are gross of workout costs.
5. Data is generated from parametric curves with deterministic pseudo-noise, so it is internally consistent but contains none of the messiness of real data — no missing months, no restructuring events, no definitional breaks.

---

## 4. Module 1 — the Deck

Thirty cards across five categories mapped to the responsibilities of an ECL ownership role. Two deliberate design decisions:

**Every card carries a "So what" line.** The definition is the easy part. What separates someone who has run this from someone who has read about it is knowing which nuance actually matters in a meeting — that coverage above 100% is normal under IFRS 9 because Stage 1 and 2 allowances sit in the numerator while only Stage 3 sits in the denominator; that a rising cure rate can offset worsening severity so "LGD improved" needs decomposing before it is reported.

**Progress is labelled "Coverage ratio" and the completion action is "Provisioned."** A small joke, but a functional one: it signals domain familiarity before the reader has read a single card.

---

## 5. Anticipated questions

These are the questions most likely to be asked, with the answers that hold up.

**Why not just use a single downside scenario and be done?**
Because losses respond convexly to the economy, so the ECL of the average scenario is not the average of the scenario ECLs. Under base settings the shortcut understates the allowance by 277 THB m, or 6.7%. That gap is generated by the model's convexity, not asserted.

**How did you calibrate β?**
By targeting an output, not by estimating from data — there is no data here. β values were set so a −3.5 ppt GDP shock produces PD multipliers of 1.5×–2.0×, which is the range observed in real stress episodes, ordered so SME is most cyclical and mortgage least. With real data these would be estimated from a satellite regression of default rates on macro variables.

**Why lognormal for the deterioration distribution?**
Because deterioration is a ratio, bounded below at zero and right-skewed — most of the book barely moves while a minority deteriorates sharply. Lognormal captures that shape with two parameters. The alternative would be an empirical distribution from actual PD histories, which is what a real implementation would use.

**Why 0.5 for the SICR pass-through?**
It is judgemental. The reasoning is that the origination benchmark embeds cycle expectations, so the ratio does not move one-for-one with current PD. It was set by requiring that downside Stage 2 roughly doubles rather than triples, which matches observed bank behaviour. This is the weakest-supported assumption in the model and should be estimated from observed transitions with real data.

**Your Stage 3 coverage is 49%. Isn't that low?**
It is the exposure-weighted result across five segments with very different severities — mortgage at 25% LGD dominates by size while cards at 80% dominate by rate. For a secured-heavy book it is reasonable. A monoline unsecured lender would run far higher.

**Why doesn't the 30 DPD backstop change anything in the sensitivity table?**
Because under base settings the quantitative trigger already captures more exposure than the backstop floor, so the floor is non-binding. It begins to bind once the trigger is loosened past roughly 2.6×. That is the correct behaviour for a backstop — it protects against a loose policy rather than driving the base number.

**How do you know the numbers are right?**
The engine was independently reimplemented in Python and produces identical outputs across all sensitivity variants. Separately, aggregate outputs were checked against observable market ranges — which is how the original β calibration error was caught, since a coverage ratio of 1,122 bps is immediately implausible regardless of what the code says.

**What would you do differently with real data?**
Estimate the macro relationship through a satellite model rather than assumed betas; build a proper PD term structure rather than a lifetime multiple; estimate the SICR pass-through from observed staging transitions; add unemployment and property prices as separate factors; and discount at loan-level EIR.

**Isn't the narrative engine just templated text?**
It is rule-based, and that is stated. Its non-trivial component is the driver attribution, which re-runs the model under counterfactual settings to measure whether staging policy or macro assumptions caused a movement, rather than guessing. The recommendation logic is a priority ladder over model state, not over which control was last touched.

**What is the biggest weakness of the whole thing?**
That it runs on synthetic data. Every relationship in it is one that was put in deliberately, so it can demonstrate reasoning and mechanism but it cannot discover anything. On a real portfolio the interesting findings are the ones nobody designed in.

---

## 6. Change log

| Version | Change | Reason |
|---|---|---|
| 0.1 → 0.2 | Macro β reduced from 0.42–0.72 to 0.12–0.20 | Original values produced 1,122 bps coverage and 30% Stage 2 — implausible against market observation |
| 0.2 → 0.3 | SICR pass-through factor of 0.5 introduced | Full ln(m) shift produced downside Stage 2 migration exceeding observed COVID-era behaviour |
| 0.2 → 0.3 | Lifetime multiples raised, mortgage 3.6× → 6.0× | Original values understated the Stage 1 to Stage 2 measurement cliff |
| 0.3 → 1.0 | Recovery τ raised, mortgage 14 → 30 months, SME 16 → 24 | Original implied secured enforcement completing in ~1 year, inconsistent with actual timelines |
| 0.3 → 1.0 | Recovery horizon extended 36 → 48 months | Long secured tail was still climbing at the chart boundary |
