# Risk of bias – tool selection, judgement rules, synthesis use

Operational reference for choosing a risk-of-bias (RoB) / critical-appraisal tool, applying it, rolling domain judgements up to an overall judgement, and using the results in synthesis and plots. Summaries are paraphrased; consult the official tool templates for the full signalling questions.

## Contents
1. Tool selector
2. Universal rules (all tools)
3. RoB 2 – randomised trials
4. ROBINS-I V2 – non-randomised studies of interventions (with 2016 differences)
5. ROBINS-E – observational studies of exposures
6. Newcastle-Ottawa Scale – cohort / case-control quality
7. JBI Checklist for Prevalence Studies
8. QUADAS-2 – diagnostic test accuracy (general knowledge)
9. Qualitative evidence – JBI / CASP
10. Assessment process
11. Using RoB in synthesis
12. Missing-results bias (synthesis level)
13. Visualising with robvis (`scripts/rob_plot.R`)
14. Pitfalls checklist

---

## 1. Tool selector

| Design / question | Tool (current version on riskofbias.info) | Judgement levels |
|---|---|---|
| Individually randomised parallel-group RCT | **RoB 2** (22 Aug 2019) | Low / Some concerns / High |
| Cluster-randomised RCT (incl. stepped-wedge) | **RoB 2 CRT** (18 Mar 2021) – adds domain 1b, identification/recruitment bias | as RoB 2 |
| Randomised crossover trial (AB/BA) | **RoB 2 crossover** (18 Mar 2021) – adds domain S, period and carryover effects | as RoB 2 |
| Non-randomised follow-up (cohort) study of an **intervention** | **ROBINS-I V2** (20 Nov 2025 draft) – default for new protocols; ROBINS-I 2016 only if the registered protocol names it | Low (D1: "Low except for concerns about uncontrolled confounding") / Moderate / Serious / Critical |
| Observational study of an **exposure** (environmental, occupational, behavioural, nutritional) | **ROBINS-E** (24 Mar 2024) | Low (except for concerns about uncontrolled confounding) / Some concerns / High / Very high |
| Missing evidence in a **meta-analysis** (synthesis level, not per study) | **ROB-ME** (1 Oct 2023) | Low / Some concerns / High |
| Cohort or case-control, when a quality score is required or for comparability with prior reviews | **Newcastle-Ottawa Scale** (NOS) | Stars: 0–9 |
| Prevalence / incidence (cross-sectional, surveys, registries) | **JBI Checklist for Prevalence Studies** (9 items) | Yes / No / Unclear / Not applicable per item; Include / Exclude / Seek info overall |
| Diagnostic test accuracy | **QUADAS-2** | RoB: Low / High / Unclear; Applicability: Low / High / Unclear concern |
| Qualitative studies | JBI qualitative checklist or CASP qualitative | Item-level; no validated overall score |

Hard rules:
- **Never apply RoB 2 to non-randomised designs** – it assumes randomisation; use ROBINS-I (intervention) or ROBINS-E (exposure).
- Intervention vs exposure decides ROBINS-I vs ROBINS-E: could the factor in principle be assigned in a trial (drug, surgery, programme)? → ROBINS-I. Otherwise (pollutant, diet pattern, occupation) → ROBINS-E.
- Prefer domain-based RoB tools over quality scales (Cochrane 7.1.2). Use NOS only with justification (section 6).
- In Cochrane-style reviews, RoB 2 takes precedence if trials were also assessed with another tool (Cochrane 7.6, MECIR C59).
- ROBINS-I V2 vs 2016: use V2 for new protocols and say in the protocol that the V2 text is a draft ("subject to change", 20 Nov 2025). Keep 2016 only when a registered protocol already names it; never mix versions in one review. V2 covers follow-up (cohort) studies; for other NRSI designs (e.g. controlled before-after, interrupted time series), state the tool and its limits explicitly.
- Version check before every review: riskofbias.info states the team no longer supports robvis or any Excel implementation, so use the PDF/Word templates as the authoritative text.

## 2. Universal rules (all domain-based tools)

- **Unit of assessment = a specific numerical result** (outcome × time point × analysis), not the study. Different results from one study can differ in RoB (RoB 2 guidance §1.2; ROBINS-E prelim. A1).
- **Outcome-specific**: assess at least the outcomes in the Summary of Findings table (Cochrane 7.3.2, MECIR C56).
- Record the exact result assessed (e.g. "adjusted HR 1.31, Table 3").
- Signalling-question responses: Yes / Probably yes / Probably no / No / No information. Y and PY carry the same implication, as do N and PN (RoB 2 guidance §1.1). ROBINS-I V2 and ROBINS-E add graded options on some questions – **SY/WY** (strong/weak yes) and **SN/WN** (strong/weak no) – which separate a bias that is *substantial* from one that is *probably not substantial*; the algorithms depend on that distinction, so never collapse WN into N (ROBINS-I V2 p 3).
- Use **"No information" sparingly** – only if details are missing *and* it would be unreasonable to infer PY/PN (e.g. a large trials-unit RCT with a terse paper → PY for sequence generation) (RoB 2 guidance §1.1).
- Algorithms propose judgements; reviewers may override but must **justify every override** in free text (RoB 2 guidance §1.2.4; ROBINS-E README).
- "Risk of bias" means **risk of material bias** – flag only issues likely to change conclusions (RoB 2 guidance §1.2.1).
- Direction of bias is optional; do not guess it without a clear rationale (RoB 2 guidance §1.2.2).
- Do not stop at the first "High" domain in a full review; complete all domains (RoB 2 guidance §2.4). A stopping rule is acceptable only if the protocol says high-RoB results are excluded from synthesis entirely.

## 3. RoB 2 – randomised trials

Source: RoB 2 guidance (parallel trial, Aug 2019); Cochrane ch 8; ch 23 for variants.

**Preliminary step**: define experimental/comparator, outcome, numeric result, sources consulted (paper, protocol, SAP, registry), and the **effect of interest**:
- **Effect of assignment** (ITT effect): what happens when people are allocated to the intervention, regardless of adherence. Usual choice for pragmatic/policy questions. Requires an ITT-type analysis of all randomised participants.
- **Effect of adhering** (per-protocol effect): what happens if participants follow the protocol. If chosen, specify which deviations matter (non-protocol interventions, implementation failures, non-adherence). Valid estimation needs strong assumptions (e.g. IV or IPW methods); naive per-protocol or as-treated analyses are usually biased (RoB 2 guidance §1.3).
- The choice only changes Domain 2; state it per outcome in the protocol.

| Domain | What it probes |
|---|---|
| D1 Randomisation process | Random sequence; allocation concealment until enrolment; baseline imbalances suggesting a problem with randomisation |
| D2 Deviations from intended interventions | *Assignment*: awareness of allocation by participants/carers/deliverers, deviations arising because of the trial context, appropriateness of the analysis (ITT/mITT) and impact of excluding participants. *Adherence*: balance of non-protocol interventions, implementation failures, non-adherence, and whether an appropriate analysis was used |
| D3 Missing outcome data | Completeness of outcome data; evidence the result is robust to missingness; whether missingness could depend on the true outcome value |
| D4 Measurement of the outcome | Appropriateness of the measure; differential ascertainment between arms; assessor awareness of allocation and whether that could influence the result (subjective outcomes most affected) |
| D5 Selection of the reported result | Pre-specified analysis plan finalised before unblinded data; selection among multiple outcome measurements or multiple analyses based on results |

**Overall algorithm** (RoB 2 guidance §1.2.3, Table 1; Cochrane 8.2.4):
- **Low**: low in all domains.
- **Some concerns**: some concerns in ≥1 domain, no domain high.
- **High**: high in ≥1 domain, **or** some concerns in multiple domains that together substantially lower confidence (reviewer judgement – document the reasoning and apply consistently; pre-specify a rule, e.g. "≥3 domains with some concerns → High", if possible).
- Overall can never be better than the worst domain.

### Variants

**Cluster-randomised – RoB 2 CRT (18 Mar 2021; Eldridge et al)**
- *Participants* = those on whom investigators seek to measure the outcome (not the wider Ottawa-statement definition). Applies to stepped-wedge trials too.
- D1 is split: **1a** randomisation process (of clusters) and **1b** bias from the timing of identification/recruitment of individuals.
  - 1b.1 Were all individuals identified and recruited (if appropriate) **before** clusters were randomised? Answer N if any were identified/recruited after randomisation, or if any cluster ended up **empty**.
  - 1b.2 If N/PN/NI: was selection of individuals likely affected by knowledge of the cluster's allocation (recruiters, identifiers or the potential participants themselves aware of it)?
  - 1b.3 Baseline imbalances suggesting differential identification/recruitment (in numbers or characteristics)? Chance-compatible imbalance is not evidence. Such imbalance is more common in CRTs than randomisation failure.
  - Only orderings where randomisation precedes identification or recruitment carry this risk (CRT guidance Table 1).
- D2: the effect of **assignment** is the usual target (Box 7), but an **adherence** version exists (Box 8) for simple interventions such as a drug or attending screening. In a stepped-wedge trial, a naïve comparison of periods is confounded by **secular trends**; judge this at 2.6 (appropriate analysis).
- D3: 3.1a asks about data for **all clusters** – with few clusters, even one missing cluster can bias; 3.1b asks about participants within clusters (merging/splitting clusters).
- Unit-of-analysis errors (ignoring clustering) are a precision issue, handled at extraction (design effect / ICC), not a RoB domain.

**Crossover – RoB 2 crossover (18 Mar 2021 = 8 Dec 2020 version with a corrected D5 algorithm; AB/BA two-period designs only)**
- **Which tool?** Paired analysis of both periods → crossover tool. Only first-period data used in the synthesis → the parallel-group RoB 2 may be used, but consider at 5.3 whether the first-period result was selected because carryover was found.
- D1 is judged on the groups at the start of the **first period**.
- **Domain S – period and carryover effects**:
  - S.1 Equal or nearly equal numbers in each sequence? If yes, period effects cancel.
  - S.2 If not, were period effects accounted for in the analysis?
  - S.3 Was there enough time for carryover to disappear before second-period outcome assessment? A washout helps but is not essential. Irreversible outcomes such as death make the design inappropriate.
  - Answer Y to S.2/S.3 when only first-period data contribute.
- D3: dropout concentrates in period 2 and may depend on how participants compared the two treatments (missing not at random → bias towards null); LOCF before carryover has worn off is especially problematic.
- **D5 adds 5.4**: a both-period result was sought but is unavailable because carryover was "identified" – the discredited **two-stage** analysis. Treat first-period-only results as at risk of bias, especially when investigators used it explicitly. 5.3 also covers choosing paired vs unpaired, or with vs without a period term, on the results.

## 4. ROBINS-I V2 – non-randomised studies of interventions

Source: ROBINS-I V2 for follow-up studies, **20 Nov 2025 draft** (local: `ROBINS-I_V2_Nov2025.pdf`; page numbers below refer to it); Cochrane ch 25 for context. The per-domain algorithms are flowcharts in the PDF (pp 20, 24, 28, 32, 38, 41, 47) – open them when an answer pattern is borderline; the rules below summarise their logic.

Unit: a **specific result** from a follow-up study comparing an *intervention strategy* with a *comparator strategy*. Risk means risk of **material** bias – enough to change the estimated effect importantly (p 3). V2 does not address effect modification (p 6).

### Planning stage (protocol)
**P1** – list the important confounding factors for the review question (content expertise + literature), noting any specific to particular intervention–outcome pairs. "Important" = could introduce material bias; drop factors with only very weak links to intervention or outcome (Guidance note 1). V2 **no longer asks for pre-specified co-interventions**.

### Preliminary considerations, per result (agree these across assessors *before* independent assessment)
- **A. Result**: A1 numerical result (e.g. "adjusted HR 0.82, 95% CI 0.70–0.96, Table 3"), A2 location/reason chosen, A3 outcome.
- **B. Triage – decide whether to proceed** (answers Y/PY/PN/N):
  - B1 Any attempt to control for confounding?
  - B2 If N/PN to B1: is the potential for confounding enough that this result should not be considered further?
  - B3 Was the method of measuring the outcome inappropriate (values outside the detectable range; very poor validity/reliability; measurement differing substantially between groups)?
  - **Y/PY to B2 or B3 → Critical risk of bias; stop.** Record the reason.
- **C. Target trial** – the hypothetical pragmatic RCT (need not be ethical or feasible, usually unblinded) whose result the study would reproduce without bias:
  - C1 participants/eligibility, C2 intervention strategy, C3 comparator strategy (reverse-engineered from the analysis).
  - **C4** Did the analysis account for switches between strategies or other protocol deviations during follow-up? **No → intention-to-treat effect → D1 Variant A. Yes → per-protocol effect → D1 Variant B.** Partitioning follow-up by treatment received, or censoring at deviation, means "Yes". Changes consistent with the strategy (stopping for toxicity, second-line on progression) are not deviations (Guidance note 8). For point interventions the ITT/PP distinction rarely matters.
  - Mismatch between the study's target trial and the review question is heterogeneity/applicability, **not** risk of bias.
- **D. Information sources** – tick all used (article, protocol, SAP, registry, CSR, IPD, correspondence…).

### Confounder evaluation table (feeds Domain 1)
For each pre-listed confounder (i) and each study-specific or author-identified one (ii): variable(s) measured; controlled for (Y/N); measured validly and reliably (NA/Y/PY/PN/N/NI); if not controlled, evidence that control was unnecessary (NA/Y/PY/PN/N); optional direction of bias if omitted. Control is unnecessary if the variable is unrelated to outcome or to intervention (non-significance is not evidence), adjustment changes nothing, design dealt with it (restriction), a negative control shows no confounding, or external evidence says so (Guidance note 10). Do not credit a study for throwing in a large set of covariates – focus on the important ones.

### Six domains (V2 numbering – do not reuse 2016 numbers)

| Domain | Key signalling questions (paraphrased) | Notes |
|---|---|---|
| **D1 Confounding – Variant A** (ITT; baseline confounding only) | 1.1 all important confounders controlled? (Y/PY / **WN** = not all, but uncontrolled confounding probably not substantial / **SN** = probably substantial / NI); 1.2 controlled confounders measured validly and reliably? (Y/PY/WN/SN/NI); 1.3 adjustment for post-intervention variables (mediators, colliders – over-adjustment)?; 1.4 negative controls, quantitative bias analysis or other considerations suggest serious uncontrolled confounding? | Appropriate methods: stratification, regression, matching, standardisation, IPW/propensity scores. Best attainable judgement: **"Low (except for concerns about uncontrolled confounding)"** |
| **D1 Confounding – Variant B** (per-protocol; baseline + time-varying) | 1.1 appropriate method for time-varying confounding (**g-methods**, e.g. inverse-probability-of-censoring weights)?; 1.2 all important baseline and time-varying confounders controlled? (WN/SN); 1.3 measured validly/reliably?; 1.4 if inappropriate method: adjusted for post-baseline variables (treatment–confounder feedback)?; 1.5 negative controls etc. suggest serious uncontrolled confounding? | Standard regression with time-varying covariates is usually inappropriate. This variant replaces the 2016 "deviations from intended interventions" domain |
| **D2 Classification of interventions** | 2.1 strategies distinguishable when target-trial follow-up would start?; 2.2 if not, did nearly all events occur after they became distinguishable?; 2.3 if not, did the analysis avoid the problem (SY: clone-censor-weight, g-formula with appropriate weights, or landmark analysis / WY: partially)?; 2.4 classification influenced by knowledge of the outcome or its risk (SY substantial / WY not substantial)?; 2.5 other non-differential misclassification likely? | 2.1–2.3 = the **first immortal-time question set** (e.g. "surgery within 6 months" vs "delay"). Records made at or before baseline lower the risk of differential misclassification; ~95% correctly classified is often enough |
| **D3 Selection of participants into the study (or analysis)** | A: 3.1 did follow-up start at the start of the strategies? (Y/PY / WN / SN / NI); 3.2 events in a post-start period excluded? B: 3.3 selection based on characteristics observed after intervention start?; 3.4 related to intervention?; 3.5 related to outcome or its cause? C: 3.6 did the analysis correct for it (e.g. IPW, modelling prevalent users)?; 3.7 sensitivity analyses show minimal impact?; 3.8 bias so severe the result should be excluded from synthesis? | Second immortal-time / **prevalent-user** set. Landmark analyses fix D2 but create D3 risk. 3.8 separates Serious from Critical. Exclusion for *missing data* belongs in D4 |
| **D4 Missing data** | 4.1–4.3 complete data on intervention, outcome, confounders for nearly all?; 4.4 complete-case analysis? → 4.5 exclusion related to the true outcome? → 4.6 relationship explained by variables in the model? (WN/SN); 4.7 imputation? → 4.8 MAR/MCAR plausible? → 4.9 imputation done appropriately (MI with all predictors of missingness and all analysis-model variables = Y; LOCF/mean = WN/SN)?; 4.10 other appropriate method (IPW, FIML)?; 4.11 evidence the result was not biased (robust methods, sensitivity analyses)? | Substantially reworked in V2: three analysis routes (complete case / imputation / other). No universal % threshold; NI on extent of missingness usually → high risk. MI using only outcome, intervention and confounders is not reassurance by itself |
| **D5 Measurement of the outcome** | 5.1 could measurement/ascertainment differ between groups (incl. diagnostic detection bias from extra visits)?; 5.2 assessors aware of intervention? (self-report → usually Y); 5.3 could knowledge have influenced assessment (SY large extent / WY small extent)? | Mortality and lab values are rarely influenced; self-reported symptoms often are |
| **D6 Selection of the reported result** | 6.1 **result reported according to an available, pre-determined analysis plan?** (new in V2); 6.2 selected from multiple outcome measurements?; 6.3 from multiple analyses (adjusted vs unadjusted, covariate sets, cut-points, missing-data methods)?; 6.4 from multiple subgroups? | Public, date-stamped plans are rare for NRSI, so Low is unusual here |

Domain judgements: Low / Moderate / Serious / Critical (D1's Low is "Low except for concerns about uncontrolled confounding"). There is **no "No information" judgement level in V2** – NI answers feed the algorithms instead. Optional direction: for D1 upward/downward/unpredictable; for D2–D6 favours intervention/favours comparator/towards null/away from null/unpredictable. Overrides of an algorithm's proposal are allowed but must be justified (p 4).

### Overall judgement (p 49)
| Overall | How reached |
|---|---|
| **Low except for concerns about uncontrolled confounding** | D1 at that level and all other domains Low |
| **Moderate** | ≥1 domain Moderate, none Serious or Critical |
| **Serious** | ≥1 domain Serious, none Critical, **or** several Moderate domains adding up to Serious |
| **Critical** | ≥1 domain Critical, **or** several Serious domains compounding to Critical; also any result stopped at triage (B2/B3) |

Critical results "should generally be excluded from evidence syntheses" (p 4).

### What changed from ROBINS-I 2016 (use when reading older reviews or a 2016-locked protocol)
| 2016 (7 domains) | V2 (6 domains) |
|---|---|
| D1 Confounding | D1 Confounding, Variant A (ITT) or Variant B (PP – absorbs deviations) |
| D2 Selection of participants | **D3** Selection into study/analysis (+ immortal time, prevalent users) |
| D3 Classification of interventions | **D2** Classification (+ immortal time when strategies are indistinguishable at start) |
| D4 Deviations from intended interventions | **Dropped** – handled by D1 Variant B |
| D5 Missing data | D4 Missing data (reworked into three analysis routes) |
| D6 Measurement of outcomes | D5 Measurement of the outcome |
| D7 Selection of the reported result | D6 Selection of the reported result (+ pre-specified plan question) |

Other changes: Part B triage; strong/weak responses; algorithms for every domain; co-intervention pre-specification dropped; "No information" removed as a judgement level. The 2016 template (local: `ROBINS-I tool template 1aug2016.pdf`) used Low / Moderate / Serious / Critical / No information, overall = worst domain.

Practical points:
- Low-level D1 is plausible only when confounding is genuinely absent (e.g. some unexpected harms) or very well controlled; an ordinary adjusted cohort is **Moderate at best overall** (Cochrane 25.3).
- Unadjusted estimates with important confounding → stop at B2 (Critical).
- New-user, active-comparator designs with time zero aligned to treatment start avoid most D2/D3 problems – reward them explicitly.
- ROBINS-I results enter GRADE starting at **high** certainty, then usually rate down for risk of bias (Cochrane 25.3; GRADE guidance).

## 5. ROBINS-E – observational studies of exposures

Source: ROBINS-E launch version workbook (file dated Mar 2024; README states launch version 1 June 2022).

**Planning stage**: list important confounders per exposure–outcome pair; decide whether to use the optional *appropriateness* appendix (design, exposure window, exposure range, follow-up length, dose-response model vs the review question) to screen studies before full assessment.

**Preliminary considerations (per result)**:
- A. Specify the numerical result.
- B. **Fast-track to "Very high"** – if no confounding control and confounding potential is substantial, or exposure or outcome measurement is clearly inappropriate, rate Very high and stop.
- C. Describe the analysis: outcome, participants, exposure measure, quantitative vs categorical, whether repeated exposure measurements were used, and whether follow-up time was split by changing exposure (signals time-varying confounding).
- D. Specify the causal effect of interest: population, exposure, **exposure window**, summary metric (ever/never, cumulative, peak).
- E. Tabulate each confounder: measured, controlled, validity/reliability, evidence that omission matters.

**Domain structure and variants** (answers in C determine variant):

| Domain | Variants | What it probes |
|---|---|---|
| D1 Confounding | **vA** baseline confounding only; **vB** baseline + time-varying (follow-up split by changing exposure related to prognostic factors) | Control of all important confounders; their measurement quality; over-adjustment for post-exposure variables (mediators); negative-control evidence; vB adds appropriate methods (e.g. IPW, g-methods) |
| D2 Measurement of exposure | vA single measurement; vB single summary from repeated measures; vC repeated measures over time | Mismeasurement/misclassification relative to the true exposure in the window; whether it is differential (related to outcome) |
| D3 Selection of participants | – | Selection related to exposure and outcome; start of follow-up vs start of exposure; correction for selection |
| D4 Post-exposure interventions | – | Interventions after exposure, influenced by exposure, that affect the outcome |
| D5 Missing data | – | Missing exposure, outcome or confounder data; robustness |
| D6 Measurement of the outcome | – | Measurement error related to exposure status; assessor awareness |
| D7 Selection of the reported result | – | Selection among exposure metrics, outcome measurements, analyses or subgroups |

Some D1/D2 questions use graded responses (strong/weak yes, strong/weak no) to capture *how much* confounding or mismeasurement remains.

Three judgements per domain and overall: (1) risk of bias, (2) predicted direction, (3) **whether bias threatens conclusions** about an important effect, given direction and effect size.

**Overall algorithm** (Summary sheet):
- **Low (except for concerns about uncontrolled confounding)**: D1 at that level and all others Low. ROBINS-E never allows a plain "Low" – residual confounding cannot be excluded in observational studies.
- **Some concerns**: ≥1 domain some concerns, none High/Very high.
- **High**: ≥1 domain High and none Very high, **or** several Some concerns that add up to High.
- **Very high**: ≥1 domain Very high, **or** several High domains that add up to Very high.
- "Threatens conclusions": Yes if Yes in any domain; Can't tell if any Can't tell and no Yes; otherwise No.

Note the scale differs from ROBINS-I (Some concerns/High/Very high, not Moderate/Serious/Critical) – do not mix them in one table.

## 6. Newcastle-Ottawa Scale – cohort / case-control quality

Source: NOS scale (nosgen.pdf), coding manual (nos_manual.pdf), Wells et al slides (oxford_web.ppt).

Three categories; max 1 star per numbered item except Comparability (max 2); total max 9.

| Design | Selection (max 4) | Comparability (max 2) | Outcome / Exposure (max 3) |
|---|---|---|---|
| Cohort | Representativeness of exposed cohort; non-exposed drawn from same community; secure exposure ascertainment; outcome absent at start | 1 star for controlling the most important factor (pre-specify, e.g. age), 1 for any additional pre-specified factor – via matching or adjustment | Outcome assessment (blind/independent or record linkage); follow-up long enough (reviewer pre-sets duration); adequacy of follow-up (reviewer pre-sets acceptable % retained) |
| Case-control | Adequate case definition (independent validation); representative cases; community controls; controls without history of the outcome | as cohort | Secure or blinded exposure ascertainment; same method for cases and controls; similar non-response |

Coding rules worth applying literally (NOS manual):
- "No significant difference between groups" statements do **not** earn comparability stars; matching or adjustment is required.
- Comparability can be rated separately per exposure category.
- Review team must pre-specify the key confounder(s), adequate follow-up duration and the acceptable loss-to-follow-up threshold.

Thresholds: the NOS developers never validated a scoring cut-off (scoring listed as "future development" in Wells et al slides). Commonly used, **non-validated** conventions: 7–9 = good/high, 4–6 = fair/moderate, 0–3 = poor/low; or the AHRQ conversion (good/fair/poor by stars within each category). Always state which convention and cite it as a convention.

Caveats and when still used:
- It is a **quality scale**, mixing bias, reporting and applicability items; summary scores have poor validity and inter-rater reliability, and Cochrane discourages scales (Cochrane 7.1.2).
- Reviewers still use it when: journals or reviewers expect it; comparability with earlier reviews is needed; aetiology reviews where ROBINS-E is too resource-intensive. If so, report per-category stars (not only the total), and consider ROBINS-E for key outcomes or as a sensitivity check.
- Do not use NOS scores as meta-analysis weights.

## 7. JBI Checklist for Prevalence Studies

Source: JBI Checklist for Prevalence Studies (2020); Munn et al 2015; JBI Manual 2024.

Nine items, each Yes / No / Unclear / Not applicable. Themes covered:
- **Sampling**: appropriate sample frame for the target population; appropriate (ideally probabilistic or census) sampling; adequate sample size (the checklist gives the standard n = Z²P(1–P)/d² check).
- **Description**: participants and setting described in enough detail to judge comparability.
- **Coverage / response**: analysis covers all identified subgroups (coverage bias); adequate response rate, or low response handled appropriately.
- **Measurement**: valid (standard criteria, validated instruments) and reliable/consistent identification of the condition across all participants.
- **Analysis**: appropriate statistics (e.g. accounting for clustering or weighting).

Judgement rules:
- No official overall score. JBI requires the scoring system and any **cut-off for inclusion to be pre-specified and agreed** by all reviewers before appraisal (JBI Manual 2024).
- Overall decision per study: include / exclude / seek further information.
- Report item-level results in a table; prefer using appraisal to stratify or run sensitivity analyses rather than excluding.
- Two independent appraisers, as for other tools.

## 8. QUADAS-2 – diagnostic test accuracy

*Not in the local source folder – summarised from general knowledge (Whiting et al 2011); verify against the official QUADAS-2 materials before use.*

Four domains; each judged for **risk of bias** (all four) and **applicability concerns** (first three):

| Domain | RoB probes | Applicability probes |
|---|---|---|
| D1 Patient selection | Consecutive/random sampling; avoidance of case-control design; inappropriate exclusions | Do patients match the review question? |
| D2 Index test | Interpreted blind to reference standard; threshold pre-specified | Does test conduct/interpretation match the question? |
| D3 Reference standard | Likely to classify the target condition correctly; interpreted blind to index test | Does the target condition definition match? |
| D4 Flow and timing | Appropriate interval; all patients receive (the same) reference standard; all patients analysed | – |

Levels: Low / High / Unclear. No formal overall algorithm; convention is "low overall" only if low in all domains, and any high domain → at risk. Tailor signalling questions to the review at protocol stage. QUADAS-C exists for comparative accuracy studies.

## 9. Qualitative evidence

Use the JBI Checklist for Qualitative Research or CASP qualitative checklist (item-level appraisal of congruity between philosophy, methods and interpretation, researcher reflexivity, participant voice, ethics). Feed into GRADE-CERQual (methodological limitations component), not into quantitative RoB plots.

## 10. Assessment process

- **Two assessors, independently**, for every result in every study; pre-define how disagreements are resolved (discussion, then third reviewer) (Cochrane 7.3.2, MECIR C53).
- Assessors need content or methods expertise (ideally both) and tool training.
- **Pilot** on 3–6 studies, compare, refine decision rules (e.g. what counts as adequate follow-up, the "multiple some concerns → High" rule) and record them in a decision log (Cochrane 7.3.2).
- Cochrane does not recommend kappa as the main agreement metric – resolve and document reasons for disagreement instead. If kappa is reported, collapse Y/PY and N/PN (RoB 2 guidance §1.1).
- **Support for judgement**: for each signalling answer and judgement record a brief direct quote from the report (with location: page/table/section) or a note of the source (protocol, registry, author correspondence); state when judgements rely on assumptions or non-public information (Cochrane 7.3.2, MECIR C54–C55).
- Use all available sources: protocol, registry entry, SAP, supplementary files, CSRs, author contact.
- Store full assessments (signalling answers, judgements, quotes) as supplementary material; show summaries in the main text (Cochrane 7.4).
- Consider funding and conflicts of interest separately (Cochrane 7.8), not as an RoB domain.

## 11. Using RoB in synthesis

Pre-specify the strategy in the protocol – it determines the headline result (Cochrane 7.6.2). Four strategies:

1. **Restrict primary analysis to low-RoB results**, with sensitivity analysis adding higher-RoB results. Best when enough low-RoB studies exist.
2. **Stratify** by overall RoB (all / low / high); optionally by a key domain. Formal subgroup tests or meta-regression have low power – a non-significant difference does not mean no bias (Cochrane 7.6.2).
3. **Pool all + narrative + GRADE**. Only appropriate when all studies share similar RoB; **discouraged when RoB varies** because caveats get lost in abstracts/SoF tables and the pooled CI is too precise (Cochrane 7.6.2).
4. **Bias-adjusted estimates** (Bayesian priors on bias from expert opinion or meta-epidemiology) – expert-only; at most a sensitivity analysis (Cochrane 7.6.2).

Decision guide: choose between 1 and 2 by trading bias against loss of precision. Results at ROBINS-I Critical are excluded from synthesis (ROBINS-I template; Cochrane ch 25). For ROBINS-E Very high, no equivalent rule is published: by analogy exclude them, and pre-specify that in the protocol. Do not weight by quality scores. Whatever the strategy, carry RoB into GRADE (rate down for risk of bias when high-RoB results dominate the weight) (Cochrane 7.5).

Presentation: forest plots with RoB traffic-light columns; summary bar plots weighted by meta-analysis weight rather than study count (Cochrane 7.4).

## 12. Missing-results bias (synthesis level)

- RoB 2 / ROBINS-I D5/D7 only cover selection of a reported result. **Selective non-reporting and under-reporting** (result absent) and publication bias are assessed **per synthesis**, not per study (Cochrane 7.7).
- Use **ROB-ME** (Risk Of Bias due to Missing Evidence) or the Cochrane ch 13 framework: compare protocols/registries with reports to tabulate studies with missing results; consider qualitative signals (non-comprehensive search, small industry-sponsored trials); funnel plots (contour-enhanced) and asymmetry tests only when ≥10 studies; sensitivity analyses (Cochrane 13.3).
- Overall judgement weighs all approaches: an inception-cohort review with fully reported studies can be low risk even with funnel asymmetry (which then needs another explanation, e.g. small-study effects) (Cochrane 13.3.6).
- Feeds GRADE's publication-bias domain.

### ROB-ME (1 Oct 2023; Page et al, BMJ 2023;383:e076754; local: `ROB-ME_crib_sheet_Oct2023.pdf`)
Assessed **once per meta-analysis** (each PICO + outcome + time point), not per study.
1. **Define each meta-analysis** – PICO and the eligible designs, outcome definitions (measures, metrics, time points) and analysis methods (ITT, adjusted vs crude).
2. **Results matrix** – list every study meeting the inclusion criteria, even those with no usable data. Gather the register entry, protocol, SAP, reports and correspondence; compare planned outcomes with reported results; record n analysed. Code each cell:
   - ✓ available
   - **~** missing for a reason unrelated to the result (outcome not measured, instrument failure, skewed data reported as medians)
   - **?** unclear whether an eligible result was generated
   - **X** missing *likely because of* its P value, magnitude or direction (measured but not reported; reported only as "not significant"; composite reported instead of components; events given only across all groups; serious conflicts of interest – see TACIT)
3. **Missing whole studies** (once per review):
   - 3.1 Were only prospectively registered / prospective-MA studies eligible (an inception cohort)?
   - 3.2 If not, would every eligible study be identifiable regardless of its results?
   - 3.3 Were you likely to have found them all (registers searched, outcome-agnostic search)?
   - 3.1 = N and 3.2 or 3.3 = N/PN → potential for missing studies.
4. **Per meta-analysis signalling questions**:
   - *Within-study ("known unknowns")*: 4.1 any X? → 4.2 would including them notably change the summary estimate (weight vs available studies; direction if known; with a random-effects model and low heterogeneity, one study can shift it)? 4.3 any ? → 4.4 same question.
   - *Across-study ("unknown unknowns")*: 4.5 does step 3 flag potential? → 4.6 would missing studies have had eligible results (core outcome sets, regulator-required outcomes)? 4.7 does the pattern of results suggest systematically different missing results (contour-enhanced funnel, asymmetry test, fixed vs random comparison; separate non-reporting from other small-study effects)? 4.8 did sensitivity analyses (largest studies, selection models, regression adjustment) suggest the estimate is biased?
5. **Judgement** (crib-sheet Table 1, simplified):
   - **Low**: no notable within-study missingness, and no across-study signal (no potential for missing studies, or no eligible results expected, *and* no suspicious pattern).
   - **Some concerns**: within-study fine, but an across-study signal that sensitivity analyses do not confirm; **or** within-study impact unclear (or potentially missing results with notable/unclear impact), with no suspicious pattern and reassuring sensitivity analyses.
   - **High**: missing results that would notably change the estimate (any across-study answer); **or** an across-study signal (eligible missing studies likely, plus a suspicious pattern or adverse sensitivity analysis); **or** a suspicious pattern confirmed by sensitivity analyses.
   - Optional direction. Append known-missing studies (n, P, direction) to the forest plot (crib sheet Fig 1).

## 13. Visualising with robvis (`scripts/rob_plot.R`)

Input CSV layout:
1. `Study` – label (e.g. "Smith 2019"); one row per assessed result (add outcome to the label if several).
2. `D1` … `Dn` – one column per domain, in the tool's order.
3. `Overall`.
4. `Weight` (optional) – meta-analysis weight, used to weight summary bar plots.

`tool` argument ∈ `ROB2`, `ROBINS-I` (2016, 7 domains), `ROBINS-I-V2` (6 domains), `ROBINS-E`, `QUADAS-2`, `ROB1`. Installed CRAN robvis 0.3.1 offers only ROB2, ROBINS-I, QUADAS-2, ROB1 (and "ROBINS-I Online"), so `rob_plot.R` draws ROBINS-I-V2 and ROBINS-E with its own ggplot2 branch. The GitHub development version of robvis has `ROB2-Cluster` and `Generic`, but riskofbias.info states robvis is **no longer supported** by the tool team – check output by eye. For RoB 2 CRT (D1b) or crossover (DS), add the extra domain as a column only in a custom plot; otherwise tabulate it. NOS and JBI checklists have no plot template – report them as a table (one row per study, one column per item/category).

| Tool | Domain columns | Allowed values |
|---|---|---|
| ROB2 | D1 randomisation; D2 deviations from intended interventions; D3 missing outcome data; D4 outcome measurement; D5 selection of reported result | Low, Some concerns, High |
| ROBINS-I (2016) | D1 confounding; D2 selection of participants; D3 classification of interventions; D4 deviations from intended interventions; D5 missing data; D6 outcome measurement; D7 selection of reported result | Low, Moderate, Serious, Critical, No information |
| ROBINS-I-V2 | D1 confounding; D2 classification of interventions; D3 selection into study/analysis; D4 missing data; D5 outcome measurement; D6 selection of reported result | Low (code "Low except for concerns about uncontrolled confounding" as Low), Moderate, Serious, Critical. No "No information" level |
| ROBINS-E | D1 confounding; D2 exposure measurement; D3 selection of participants; D4 post-exposure interventions; D5 missing data; D6 outcome measurement; D7 selection of reported result | Low (code "Low except for concerns about uncontrolled confounding" as Low), Some concerns, High, Very high, No information. `rob_plot.R` draws its own ggplot2 figure for this tool (CRAN robvis 0.3.1 has no ROBINS-E template) |
| QUADAS-2 | D1 patient selection; D2 index test; D3 reference standard; D4 flow and timing | Low, High, Unclear (RoB only; report applicability concerns as a table) |

Rules: exact spelling and capitalisation; no blank cells (use "No information" only for ROBINS-I 2016/ROBINS-E; RoB 2 and ROBINS-I V2 have no such level – pick Low / Some concerns / High, because robvis greys out every "Some concerns" cell if "No information" appears); one tool per file; keep cluster/crossover extra domains (e.g. RoB 2 D1b) as an extra column only if the robvis tool variant supports it, otherwise tabulate it. Produce both the traffic-light plot (per study) and the weighted summary bar plot; append RoB columns to forest plots where possible.

## 14. Pitfalls checklist

- RoB 2 used on cohort/before-after studies → switch to ROBINS-I.
- One judgement per study across all outcomes → redo per result.
- Effect of interest (assignment vs adherence) not stated → D2 uninterpretable.
- "Some concerns" in several domains silently left as Some concerns → apply and document the escalation rule.
- ROBINS-I "Low" overall for an adjusted cohort → almost always Moderate at best.
- NOS total score used as weight or sole inclusion filter without a pre-specified, cited cut-off.
- Blinding absent automatically equated to High in D4 for objective outcomes (e.g. all-cause mortality) – assessor awareness rarely matters there.
- Missing outcomes (not reported at all) rated within D5 → belongs to the synthesis-level missing-results assessment.
- Pooling all studies with a narrative caveat when RoB varies → use restriction or stratification.
- No quotes/locations recorded → judgements unverifiable.
- ROBINS-I 2016 and V2 domain numbers mixed in one table (2016 D2 = selection, V2 D2 = classification) → pick one version per review and label columns by name.
- A "deviations from intended interventions" domain in a V2 assessment → V2 dropped it; per-protocol analyses go to D1 Variant B.
- Full V2 assessment of an unadjusted result with obvious confounding → triage (B2) gives Critical; stop.
- C4 skipped → the wrong D1 variant is used. Censoring at switching or partitioning follow-up by treatment received = per-protocol = Variant B.
- Immortal time (treatment defined after time zero) left unscored → D2 2.1–2.3 / D3 3.1–3.2.
- "No information" used as a V2 domain or overall judgement → not a V2 level; resolve via the algorithm.
- Cluster RCT assessed with parallel RoB 2 → domain 1b (post-randomisation recruitment, empty clusters) missed.
- Crossover first-period-only result accepted at face value → check D5 5.4 (two-stage carryover test).
- ROB-ME done per study, or a funnel plot used as the whole assessment → ROB-ME is per meta-analysis and starts from the results matrix.

## Sources used

- Higgins JPT, Savović J, Page MJ, Sterne JAC (eds). *Revised Cochrane risk-of-bias tool for randomized trials (RoB 2) – full guidance document*, 22 Aug 2019 (local: 20190822_RoB_2.0_guidance_parallel_trial.pdf).
- Sterne JAC et al. *ROBINS-I assessment tool (version for cohort-type studies)*, 1 Aug 2016 (local: ROBINS-I tool template 1aug2016.pdf).
- ROBINS-I V2 development group (Sterne JAC, Higgins JPT et al). *ROBINS-I V2 assessment tool (for follow-up studies)*, draft 20 Nov 2025 (local: ROBINS-I_V2_Nov2025.pdf). https://www.riskofbias.info/welcome/robins-i-v2
- Eldridge S, Campbell MK, Campbell MJ et al. *RoB 2 – additional considerations for cluster-randomized trials (RoB 2 CRT)*, 18 Mar 2021 (local: RoB2_cluster_guidance_18Mar2021.pdf).
- Higgins JPT, Li T, Altman DG, Curtin F, Senn S. *RoB 2 – additional considerations for crossover trials*, 18 Mar 2021 (local: RoB2_crossover_guidance_18Mar2021.pdf).
- Page MJ, Sterne JAC, Boutron I et al. *ROB-ME cribsheet*, 1 Oct 2023 (local: ROB-ME_crib_sheet_Oct2023.pdf); ROB-ME paper BMJ 2023;383:e076754.
- riskofbias.info (accessed 28 Dec 2026) – current versions; notice that robvis and Excel tools are no longer supported.
- ROBINS-E Development Group. *ROBINS-E tool, launch version* (workbook README dated 1 June 2022; local file ROBINS-E_Tool_LaunchVersion_mar2024.xlsx).
- Wells GA, Shea B, O'Connell D et al. *Newcastle-Ottawa Scale* – scale, coding manual and presentation (local: nosgen.pdf, nos_manual.pdf, oxford_web.ppt).
- JBI. *Critical Appraisal Checklist for Prevalence Studies* (2020); Munn Z et al. Int J Evid Based Healthc 2015;13:147–53 (local: Checklist_for_Prevalence_Studies.pdf).
- Aromataris E et al (eds). *JBI Manual for Evidence Synthesis*, 2024 (critical appraisal sections).
- Higgins JPT et al (eds). *Cochrane Handbook for Systematic Reviews of Interventions*, 2nd ed – ch 7 (7.1.2, 7.3.2, 7.4–7.8), ch 8 (8.2–8.7), ch 13 (13.3), ch 23 (23.1.2, 23.2.3), ch 25 (25.3).
- General knowledge (not in local folder; verify): QUADAS-2 (Whiting et al, Ann Intern Med 2011); robvis R package value sets; NOS conversion conventions (AHRQ).

Local sources live in two mirrors: `D:\Dropbox\Medical Research\Materials\Systematic-review-Meta-analysis\` and `D:\Proton Drive\My files\Medical Research\Materials\Systematic-review-Meta-analysis\`. The four 2021–2025 PDFs above are in the Proton Drive copy.
