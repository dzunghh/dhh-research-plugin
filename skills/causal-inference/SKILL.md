---
name: causal-inference
description: Use whenever a causal question, causal method or causal claim is involved – "does X cause / reduce / prevent Y", the effect of a treatment or exposure, confounding, DAGs, counterfactuals, potential outcomes, target trial emulation, IPW, propensity scores, g-methods (g-formula, MSMs, g-estimation), doubly robust / TMLE, instrumental variables, Mendelian randomisation, difference-in-differences, regression discontinuity, mediation, E-values, negative controls, transportability, causal meta-analysis – and when appraising whether a paper's causal language is justified. Teaches foundations, picks the analysis, writes the protocol and checks the claim. Use it even when the user only says "adjust for", "is this association causal?" or "which method should I use?".
---

# Causal inference

The expert for causal questions in the epi-researcher plugin. `epi-research` routes here whenever a causal method or claim appears; this skill owns the causal references. Output discipline is the hub's: estimate with CI, absolute risk where possible, bias direction, British English.

**Core stance.** A causal analysis is only as good as its question. Name the causal estimand and the hypothetical intervention before any data are touched; if no target trial can be written down, the question is ill-defined and that is the first finding (Hernán & Robins 2016; CERBOT). Identification (what the assumptions buy) comes before estimation (which model) – never the reverse (What If Ch. 10).

## Modes

| Mode | When | Do | First reference |
|------|------|----|-----------------|
| `foundations` | Teach or explain concepts | Counterfactual → estimand → identification conditions → framework (PO, NPSEM, DAG) → one worked example | `frameworks-and-synthesis.md`; `causal-graphs-pearl.md` |
| `identify` | A study is being designed | Estimand → target-trial protocol → DAG → adjustment set → which of exchangeability, positivity, consistency is weakest | `target-trial-emulation.md`; `causal-identification.md` |
| `method` | "Which analysis?" | Run the method selector below; give the method, its key untestable assumption, a diagnostic and an R package | selector, then the cited section |
| `appraise` | A paper, protocol or result makes a causal claim | Run the causal appraisal checklist; grade the claim; propose the better analysis | checklist below |
| `report` | Writing Methods or Discussion | TARGET for target-trial emulations, STROBE otherwise; estimand stated per contrast; sensitivity analyses reported | `target-trial-emulation.md` §TARGET |

For teaching style, quizzes and misconception banks use `epi-research/references/lecturer-mode.md`.

## Method selector

Start from the CERBOT decision tree (Zhang et al., PCORI 2020, Fig. 2), extended with the designs it leaves out. Answer in order; each answer narrows the method.

1. **Strategy: point or sustained?** A point intervention happens once at baseline; a sustained strategy continues over follow-up (static if fixed at baseline, dynamic if it responds to time-varying covariates).
2. **Contrast: ITT or per-protocol?** For sustained strategies the per-protocol effect is usually the one patients care about; it needs adjustment for post-baseline factors.
3. **Instrument available?** (point strategies) A credible IV (relevance, exclusion, no confounding of the instrument) → IV / MR, with homogeneity or monotonicity stated. `g-methods-point-treatment.md` (IV).
4. **Treatment–confounder feedback?** (sustained, per-protocol) If a time-varying confounder is affected by past treatment, only g-methods or doubly robust estimators are valid: IPW of MSMs, parametric g-formula, g-estimation of SNMMs, LTMLE. Conventional regression adjusting for the confounder is biased. `time-varying-g-methods.md` §2–3.
5. **Informative loss to follow-up?** Add inverse probability of censoring weights (or model censoring in the g-formula), in ITT and per-protocol analyses alike. `time-varying-g-methods.md` §3.5.
6. **Grace period?** Clone–censor–weight: copy each person to every strategy their data are compatible with, censor a copy when it deviates, weight for the artificial censoring. `target-trial-emulation.md`; `time-varying-g-methods.md` §4.5.
7. **Outcome type?** Binary → risk via logistic outcome or weighted model; continuous → linear; time-to-event → pooled logistic or weighted Kaplan–Meier to give risk curves, not just a hazard ratio. `g-methods-point-treatment.md` (causal survival).

**Beyond the tree** (no treatment-level data or strong unmeasured confounding):

| Situation | Design | Key untestable assumption | Reference |
|-----------|--------|---------------------------|-----------|
| Policy change at a date, comparison group available | Difference-in-differences | Parallel trends | `frameworks-and-synthesis.md` |
| Treatment assigned by a threshold | Regression discontinuity | No sorting at the cut-off; continuity | `frameworks-and-synthesis.md` |
| Genetic variant as instrument | Mendelian randomisation | No horizontal pleiotropy | `g-methods-point-treatment.md` (IV) |
| Effect through a mediator | CDE, interventional or separable effects; NDE/NIE only with cross-world assumptions named | No mediator–outcome confounding affected by exposure | `counterfactuals-mediation.md` |
| Many covariates, flexible models | AIPW, TMLE, double ML with cross-fitting | Same identification as IPW; positivity | `causal-estimation.md` |
| Point treatment, few confounders, good overlap | Standardisation, PS matching or weighting, or stratification are enough | Conditional exchangeability | `g-methods-point-treatment.md` |
| Pooling trials or studies causally | Causal meta-analysis (arm-based, population weights) | Consistency; no study effect | `frameworks-and-synthesis.md` §Causal meta-analysis |

## Causal appraisal checklist

Use for `appraise`, and when `critical-appraisal` or `academic-paper-reviewer` hands over causal items. Rate each Yes / Partly / No / Unclear with one line of evidence.

1. **Question.** Is the causal question explicit, with a hypothetical intervention and a named estimand (ATE, ATT, risk difference at time t, per-protocol)? `target-trial-emulation.md`
2. **Time zero.** Do eligibility, assignment and start of follow-up coincide? Any immortal time or prevalent users? `target-trial-emulation.md`; `time-varying-g-methods.md` §4.4
3. **Adjustment set.** Was it derived from a stated DAG, not from p-values or stepwise selection? `causal-identification.md`
4. **Bad controls.** Any adjustment for mediators, colliders or descendants of exposure (M-bias, overadjustment)? `causal-graphs-pearl.md` §5
5. **Positivity.** Overlap checked (PS distributions, extreme weights, effective sample size)? `causal-identification.md`
6. **Consistency.** Is the exposure a well-defined intervention, or a state such as BMI or deprivation with many versions? `causal-identification.md`
7. **Method fits the problem.** Does the method handle treatment–confounder feedback, informative censoring and grace periods where present? Method selector above
8. **Selection and measurement.** Is selection after baseline (conditioning on survival, attendance) handled? Is the misclassification direction discussed? `causal-identification.md`
9. **Table 2 fallacy.** Are covariate coefficients from the outcome model interpreted as effects? `causal-identification.md`
10. **Sensitivity.** E-value, negative control, bias analysis, alternative adjustment sets or grace periods? `causal-identification.md`
11. **Language.** Is the strength of the causal wording matched to what the design and checks support (rule below)?

**Causal-language rule.** The wording follows the verdict, not what the authors intended.
- *Association only*: any of items 1, 3, 4 or 6 is rated No, or the CI includes the null and no other evidence supports a causal reading. Write "associated with" or "higher/lower risk among". Do not write "effect", "reduces", "causes" or "prevents", and draw no policy conclusion.
- *Supported under stated assumptions*: items 1–7 are at least Partly, and item 10 has at least one analysis. "Effect" or "estimated to reduce" is acceptable only in the same sentence as the main assumption (e.g. "assuming no unmeasured confounding by frailty").
- *Causal claim supported*: items 1–7 are Yes, item 10 includes an analysis that would detect the main threat, and the result agrees with a different design (trial, MR, natural experiment). Plain causal verbs are then acceptable.
- MR, IV and target trial emulations follow the same rule, and the sentence must name their assumptions. MR and IV swap exchangeability for other untestable ones (instrument independence, exclusion restriction, monotonicity). Emulating a target trial does not: it still needs no unmeasured confounding, at baseline and for censoring.
- The rule applies to the conclusion, not the aim. A plainly stated causal question (Hernán's "C-word" argument) beats association wording that readers then take as causal. If the exposure is a state (BMI, deprivation), any claim about an intervention needs its own target trial.

**Overall judgement.** Give a one-line verdict: *causal claim supported*, *supported under stated assumptions*, or *association only*. Name the item that drives it, and the analysis that would most strengthen the claim.

## Handovers

- Appraising a whole published paper (all domains, a JBI/AXIS tool) → `critical-appraisal`, which brings its causal items here.
- Risk of bias of studies inside a systematic review (ROBINS-I/E, RoB 2) → `srma`; causal meta-analysis ideas → `frameworks-and-synthesis.md` §Causal meta-analysis.
- Design choice beyond causal structure, sample size and control selection → `epi-research/references/study-designs.md`, `epi-research/references/measures-and-designs.md`.
- R code templates (Cox, MI, PSM, E-value) → `epi-research/references/statistical-methods.md`; R style → `r-style-guide`.
- Writing the paper → `academic-paper` or `scientific-writing`, then `grammer`.

## Reference files

Load only the file and section needed.

| File | Load when… |
|------|-----------|
| `references/target-trial-emulation.md` | Writing or appraising a target-trial protocol; time zero, grace periods, CERBOT worksheet, TARGET 21 items, software |
| `references/frameworks-and-synthesis.md` | Potential outcomes v. NPSEM v. DAG, SWIGs, glossary of estimands, DiD/RD/natural experiments, causal meta-analysis |
| `references/causal-identification.md` | Exchangeability, positivity, consistency, M-bias, E-value and negative controls, Table 2 fallacy, Bradford Hill, measurement bias |
| `references/causal-estimation.md` | Estimands (ATE/ATT/CATE), optimal adjustment sets, SWIGs, AIPW, double ML, causal forests, meta-learners |
| `references/g-methods-point-treatment.md` | IPW, MSMs, g-formula, doubly robust, g-estimation, PS methods, IV, causal survival |
| `references/time-varying-g-methods.md` | Time-varying treatment, treatment–confounder feedback, LTMLE, clone–censor–weight, grace periods |
| `references/causal-graphs-pearl.md` | d-separation, front-door, do-calculus, paradoxes (Simpson, Berkson, Lord), transportability |
| `references/counterfactuals-mediation.md` | CDE, NDE/NIE, mediation formula, attribution, What If 2026 Ch. 23 |

Sources: Hernán & Robins, *What If* (2020; 2026 for §3.6, §22.5, Ch. 23); Pearl & Mackenzie, *The Book of Why*; Didelez & Evans APTS notes; Hernán & Robins 2016 (AJE); Cashin et al. 2025 (TARGET, JAMA); Zhang et al. 2020 (CERBOT, PCORI) and cerbot.org/resources; Wang, Richardson & Robins 2026; Igelström et al. 2022; Stuart & Naeger 2017; Listl et al. 2016; Berenfeld et al. 2026.
