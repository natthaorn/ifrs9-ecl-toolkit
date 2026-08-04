# IFRS 9 ECL Toolkit

An interactive toolkit covering the Expected Credit Loss lifecycle under IFRS 9 — from staging definitions through parameter calibration, macro scenario weighting, and the portfolio diagnostics that feed the whole thing.

**[Open the toolkit →](https://natthaorn.github.io/ifrs9-ecl-toolkit/)**

> All portfolio figures are illustrative and synthetic. No institution's data was used. See [Limitations](#limitations).

---

## The three modules

| | Question it answers | What it does |
|---|---|---|
| **[Simulator](https://natthaorn.github.io/ifrs9-ecl-toolkit/simulator.html)** | If assumptions move, what happens to the provision and the P&L? | Live probability-weighted ECL engine. Move the macro shock, scenario weights, SICR trigger or overlay and watch staging, coverage and the P&L charge respond. Writes its own executive note. |
| **[Diagnostics](https://natthaorn.github.io/ifrs9-ecl-toolkit/diagnostics.html)** | Is the portfolio deteriorating, and where is it coming from? | Vintage triangles, roll-rate matrices, cure rates and recovery curves across five segments, with an early-warning readout that diagnoses cause rather than just reporting direction. |
| **[Deck](https://natthaorn.github.io/ifrs9-ecl-toolkit/)** | Do I know the vocabulary well enough to be challenged on it? | 30 concept cards across staging, parameters, macro, portfolio metrics and governance. Each card carries a "So what" line — the nuance that matters in a meeting, not just the definition. |

If you only open one, open the **Simulator**.

---

## Three things worth looking at

**The non-linearity panel.** Losses respond convexly to the economy, so the ECL of the average scenario is not the average of the scenario ECLs. The panel shows both numbers side by side — under default settings the single-scenario shortcut understates the allowance by 277 THB m, or 6.7%. That gap isn't an input; it falls out of the model's own convexity, and it widens as you raise downside weight or severity.

**SICR responds to macro with no extra assumption.** Because SICR is defined as a *relative* PD deterioration (current versus origination), a uniform PD multiplier shifts the whole deterioration distribution by `ln(m)`. Staging migration therefore moves through the same mechanism as PD. It falls out of the definition rather than being bolted on.

**The diagnostics readout diagnoses cause, not direction.** It compares transitions against each other: if `30–59 → 60–89` is rising materially faster than `Current → 1–29`, accounts are entering delinquency at a normal rate but not being worked out of it — a collections capacity problem, not an underwriting one, and the recommended action is operational rather than policy. Switch between Mortgage and Credit card and the conclusion changes, because the underlying patterns differ.

---

## Base case output

| | |
|---|---|
| Gross exposure | THB 110,000m across 5 segments |
| Total ECL | **4,385 THB m — 399 bps coverage** |
| Stage 2 | 12.6% of gross exposure |
| Stage 3 (≈ NPL) | 3.7% |
| Stage coverage | 1.66% / 6.26% / 49.1% |

The Stage 1 → Stage 2 jump of roughly 3.8× is the lifetime-measurement cliff, and it is the reason the SICR threshold is the single most powerful lever in the model — a judgemental policy parameter moves the provision more than a full percentage point of GDP does.

---

## Methodology

Full model documentation is in **[METHODOLOGY.md](METHODOLOGY.md)**, written in the form a model validation function would expect. It covers every parameter and why it was chosen, the macro conditioning and staging mechanics, validation performed, a change log of errors caught during development, and an anticipated-questions section.

Two calibration errors were caught and are documented rather than quietly fixed:

- Initial macro betas produced PD multipliers above 12× and a total coverage of 1,122 bps — roughly three times any real portfolio. Caught by checking aggregate output against market observation, not by reviewing code.
- Initial recovery timelines implied secured enforcement completing in about a year, which understates LGD. Mortgage workout was extended from 14 to 30 months.

---

## Limitations

This is a demonstration of method on synthetic data. Read it as such.

**Data**
- All figures are generated from parametric curves with deterministic pseudo-noise. Internally consistent, but with none of the messiness of real data — no missing months, no restructuring events, no definitional breaks.
- Because every relationship was put in deliberately, the toolkit can demonstrate reasoning and mechanism but it cannot discover anything. On a real portfolio, the interesting findings are the ones nobody designed in.

**ECL engine**
- Single macro factor (GDP only). A real framework would use unemployment for unsecured lending and property prices for mortgage LGD, since those drive different segments through different channels.
- No explicit discounting at EIR, which understates the difference between short- and long-tenor exposures.
- Lifetime PD is applied as a fixed multiple of the 12-month PD rather than a full term structure. The *shape* of a default curve materially affects lifetime ECL even at an identical 1-year PD.
- No behavioural life modelling for revolving products, where expected life extends beyond the contractual period.
- No segment correlation — all segments respond independently to the same GDP path. Real portfolios have correlated tail behaviour.
- The SICR pass-through factor of 0.5 is judgemental and is the weakest-supported assumption in the model. With real data it would be estimated directly from observed staging transitions.

**Diagnostics**
- Quarterly rather than monthly cohorts, which coarsens the vintage read.
- No seasonal adjustment on roll rates, weakening month-on-month comparison around collection-cycle boundaries.
- Cure measured on a six-month window with no probation requirement, so it reads higher than a definition requiring sustained performance before reclassification.
- Recovery curves are gross of workout costs.

**Narrative engine**
- Rule-based, not generative. Its one non-trivial component is driver attribution, which re-runs the model under counterfactual settings to measure whether staging policy or macro assumptions caused a movement rather than inferring it from which control was touched last.

---

## Running it

No build step, no dependencies, no framework, no chart library — every SVG is generated directly. Three self-contained HTML files.

```bash
git clone https://github.com/natthaorn/ifrs9-ecl-toolkit.git
cd ifrs9-ecl-toolkit
python3 -m http.server 8000
```

Then open `http://localhost:8000`. Opening the files directly with `file://` also works, as long as all three stay in the same folder so the navigation links resolve.

---

## Background

Built from six years in credit risk policy and four years in credit portfolio management. The intent was to work through the full ECL lifecycle end to end — definitions, measurement, macro conditioning, portfolio monitoring, and the translation of all of it into something an executive committee can act on.

Licensed under [MIT](LICENSE).
