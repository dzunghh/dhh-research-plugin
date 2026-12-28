# Study Design Reference

## Cohort Studies

**Best for**: Rare exposure, multiple outcomes from one exposure, need incidence rates.

**Key pitfalls:**
- *Immortal time bias*: Pre-treatment window must be handled as time-varying exposure (see statistical-methods.md)
- *Loss to follow-up*: >20% is concerning; sensitivity analysis with worst/best-case assumptions
- *Healthy worker effect*: Occupational cohorts are healthier than general population at baseline
- *Competing risks*: Death from other causes precludes outcome — use Fine-Gray or cause-specific HR

**Analysis**: Cox proportional hazards (verify PH assumption via cox.zph). Kaplan-Meier for visualization.

---

## Case-Control Studies

**Best for**: Rare outcome, multiple exposures, efficient when outcome is expensive to measure.

**Key pitfalls:**
- *Berkson's bias*: Hospital controls may not represent the source population — exclude controls with HBV-related diagnoses in a liver cancer study; draw from unrelated departments (orthopedics, trauma)
- *Recall bias*: Cases recall exposures more vividly — prefer objective records (medical records, biomarkers) over self-report where possible
- *Overmatching*: Matching on a variable associated only with exposure removes information

**Control selection**: Apply the "would-have-been-a-case" test — control should have been a case if they had developed the outcome.

**OR vs RR**: depends on how controls were sampled. Density sampling → OR estimates the rate ratio exactly; case-cohort → the risk ratio exactly; only cumulative (end-of-follow-up) sampling needs the rare-outcome assumption, and there a common outcome makes the OR overstate the RR. Detail: `measures-and-designs.md`.

---

## Cross-Sectional Studies

**Best for**: Disease burden (prevalence), stable exposures (e.g., genetics), quick hypothesis-generation.

**Limitations**: Cannot establish temporality → reverse causation is always a threat. Prevalent cases have survived with disease → survivorship bias.

**Analysis**: Poisson or log-binomial regression for prevalence ratios (preferred over logistic for common outcomes, where OR overestimates PR).

---

## Systematic Reviews & Meta-Analysis

**PRISMA workflow**: Register on PROSPERO → search (MEDLINE, Embase, Cochrane, trial registries) → screen (2 reviewers) → extract → assess risk of bias → pool if justified → GRADE

**Heterogeneity decisions:**
- I² <25%: low — pooling reasonable
- I² 25–75%: moderate — investigate sources (subgroup analysis, meta-regression)
- I² >75%: high — do not pool blindly; subgroup analyses, report prediction interval

**Publication bias**: Funnel plot + Egger's test (only meaningful with ≥10 studies). Trim-and-fill for adjustment. Contour-enhanced funnel plots distinguish publication bias from heterogeneity.

**When I² is high**: Subgroup by study design, population, exposure definition, outcome ascertainment, adjustment set. Meta-regression for continuous moderators (maximum 1 per 10 studies to avoid overfitting).

**GRADE evidence quality** — always assess for meta-analysis conclusions:

| Domain | Downgrade trigger |
|--------|-----------------|
| Risk of bias | Most studies high risk (NOS ≤5, Cochrane high) |
| Inconsistency | I² >75%, non-overlapping CIs |
| Indirectness | Surrogate outcomes, different population/exposure |
| Imprecision | Wide CI crossing 1.0, n<300 |
| Publication bias | Funnel plot asymmetry, Egger p<0.10 |

Starting point: RCTs = high; observational = low. Each domain can downgrade one level. Final rating: **High / Moderate / Low / Very low**.

---

## Survival Analysis

**Key concepts:**
- *Event*: Outcome of interest
- *Censoring*: Left observation without event (end of follow-up, lost, withdrew, competing event)
- *Proportional hazards assumption*: Hazard ratio is constant over time — test with Schoenfeld residuals (`cox.zph()`) and log-log plot

**Competing risks — which model?**
| Question | Model | Interpretation |
|---------|-------|---------------|
| What causes the event? (etiology) | Cause-specific Cox | Hazard among those still at risk |
| What is the patient's probability? (prognosis) | Fine-Gray sub-distribution | Effect on cumulative incidence |

When competing risks are substantial, report both.

**Time-varying covariates**: When exposure changes over follow-up, use counting process format `Surv(tstart, tstop, event)`. This also corrects immortal time bias (see statistical-methods.md for code).

---

## Mendelian Randomization

**Core logic**: Use genetic variants (SNPs) as instrumental variables (IVs) for the exposure to estimate causal effect, bypassing confounding.

**Three IV assumptions (all must hold):**
1. **Relevance**: SNP strongly associated with exposure — check F-statistic >10 (ideally >50); weak instruments bias toward null in two-sample MR
2. **Independence**: SNP not associated with confounders — LD clump to r²<0.001; screen in PhenoScanner
3. **Exclusion restriction**: SNP affects outcome only through the exposure — *cannot be directly tested*; horizontal pleiotropy is the main threat

**Sensitivity analyses — always run all five:**

| Method | What it shows | Key assumption |
|--------|--------------|---------------|
| IVW | Primary estimate | No directional pleiotropy |
| MR-Egger | Allows directional pleiotropy; intercept tests it | InSIDE assumption |
| Weighted median | Valid if ≥50% weight from valid SNPs | — |
| Weighted mode | Valid if modal SNP cluster is valid | — |
| MR-PRESSO | Detects and removes outlier pleiotropic SNPs | — |

Also run: leave-one-out (check no single SNP drives result), Steiger filtering (confirm causal direction), funnel plot (check asymmetry).

**Critical practical issue**: Check whether exposure and outcome GWAS overlap in sample composition (e.g., both used UK Biobank). Overlapping samples inflate F-statistics and can bias estimates — use a GWAS that explicitly excludes the outcome dataset participants.

**Reporting**: Follow STROBE-MR (Skrivankova et al., JAMA 2021). Report F-statistics, all sensitivity analysis results, heterogeneity (Cochran Q), and pleiotropy tests.

---

## Target Trial Emulation

Specify the protocol of the trial you would run, then emulate it with observational data (Hernán & Robins, AJE 2016). Protocol components, time zero, grace periods, clone–censor–weight, the TARGET reporting checklist (Cashin et al. 2025, 21 items) and the CERBOT method tree all live in the `causal-inference` skill: `causal-inference/references/target-trial-emulation.md`.

## DAG Examples

### Coffee → Liver Cancer

```
     Age        SES
      ↓           ↓  ↘
Alcohol ──→ Coffee ──→ Liver Cancer
    ↓                      ↑
  HBV/HCV ────────────────
```

**Backdoor paths**: Coffee ← SES, Age, Alcohol → Liver Cancer (adjust for all three)
**Minimal adjustment set**: {Age, SES, Alcohol} — blocks all backdoor paths
**Do NOT adjust for**: Cirrhosis (mediator on HBV → Cirrhosis → HCC pathway)

### Common DAG Mistakes

```
❌ Adjusting for mediator (removes causal effect)
Smoking → Lung damage → Lung cancer
          ↑ [adjusting here blocks part of smoking's effect]

❌ Adjusting for collider (opens spurious path)
Exercise → Fitness ← Genetics
           [adjusting on Fitness creates spurious Exercise ↔ Genetics association]
```

### Time-Varying Confounding

When a confounder is affected by prior exposure (e.g., CD4 count in antiretroviral treatment studies), standard regression is biased. Use: marginal structural models (MSM) with inverse probability weighting, or g-estimation.

---

## Sample Size Calculation

Specify before calculating: α (typically 0.05), power (0.80–0.90), expected effect from prior literature, baseline rate/proportion, design effect if clustered.

```r
library(epiR)
# Case-control
epi.ccsize(OR = 2.0, p.expose1 = 0.50, p.expose2 = 0.30,
           n = NA, power = 0.80, r = 1, alpha = 0.05)

# Cohort
epi.cohortsize(irr = 1.5, exp.p = 0.30, unexposed.p = 0.20,
               n = NA, power = 0.80, r = 1, alpha = 0.05)
```

**For survival studies**: Power depends on **number of events**, not total sample size. Calculate events needed first, then derive required sample size and follow-up duration.

## See also

- Target trial emulation in depth (time zero, grace periods, clone–censor–weight, sequential nested trials, per-protocol vs ITT analogues): `causal-inference/references/time-varying-g-methods.md` §4
- IV and Mendelian randomisation theory (homogeneity, monotonicity, weak instruments, LATE critique): `causal-inference/references/g-methods-point-treatment.md` Ch.16; MR lifetime-exposure caveat: `causal-inference/references/causal-graphs-pearl.md` §8
- Transportability of trial results to a target population: `causal-inference/references/causal-graphs-pearl.md` §9
