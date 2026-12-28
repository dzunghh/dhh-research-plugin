# Causal Frameworks, Glossary, Designs for Unmeasured Confounding and Causal Meta-analysis

Distilled from Wang, Richardson & Robins 2026; Igelström et al. 2022; Stuart & Naeger 2017; Listl, Jürges & Watt 2016;
Berenfeld et al. 2026. Own words; cited per claim; *[inferred]* = synthesis not stated by the source.
Identification conditions in depth: `causal-identification.md`. SWIGs and estimators: `causal-estimation.md`.
Mediation estimands: `counterfactuals-mediation.md`.

**Contents**: 1 three frameworks (Wang) · 2 glossary (Igelström) · 3 design-first framing (Stuart) ·
4 designs for unmeasured confounding (Listl) · 5 method-choice crosswalk · 6 causal meta-analysis (Berenfeld)


---

## 1. Wang 2026 – three frameworks

**Scope.** Interventional questions (what happens if we set treatment for the whole population), not counterfactual questions conditioned on what actually happened; the latter need stronger, often untestable assumptions (Wang 2026 §1, Remark 3). Decision-theoretic (Dawid) and sufficient-component-cause models are deliberately left out; single-stage treatments only, with g-methods noted as the longitudinal extension (Wang 2026 §1).

**Ladder of questions.** Association → intervention → counterfactual (Pearl's ladder). Counterfactual estimands such as probability of necessity/sufficiency, or persuasion rate, depend on the joint distribution of Y(1) and Y(0), which even an RCT cannot reveal (Wang 2026 Remark 3).

### 1.1 Potential outcomes (Neyman–Rubin–Robins)
- Units have Y(1), Y(0); only one is seen – the fundamental problem, so causal inference is a missing-data problem (Wang 2026 §2.1).
- Individual effect unidentifiable without strong extras (determinism, monotonicity); the ACE E[Y(1) − Y(0)] is the usual target (Wang 2026 §2.1).
- Other estimands: CATE (by covariate subset), ETT/ATT, quantile treatment effect – QTE is a shift in distributions, not an individual-level effect (Wang 2026 Remark 1).
- SUTVA = (i) no hidden versions of treatment (≈ consistency, Y = Y(A)) + (ii) no interference. Obesity as BMI > 30 is the stock ill-defined treatment; vaccines/herd immunity the stock interference case (Wang 2026 §2.1).
- Identification: conditional (weak) ignorability A ⊥ Y(a) | L for each a, plus positivity → ACE = E_L{E(Y|A=1,L) − E(Y|A=0,L)}, i.e. direct standardisation, a special case of Robins' g-formula (Wang 2026 eqn 2.1–2.2). Estimable by regression, stratification, matching, IPW or doubly robust methods (Wang 2026 §2.1).
- The crude contrast instead averages over L|A=1 and L|A=0 separately – the gap between the two is confounding (Wang 2026 Remark 5).
- "Consistency" here is not the estimator-convergence sense (Wang 2026 Remark 4).

### 1.2 Nonparametric structural equation models (NPSEMs)
- Each variable V_j = f_j(parents, ε_j); no functional form assumed; cycles allowed in principle (Wang 2026 §2.2).
- **Autonomy/modularity/invariance**: an intervention replaces only the equation for A, leaving others unchanged – do(A = a), Robins' g = a (Wang 2026 §2.2). Can fail if giving treatment changes behaviour or how outcomes are recorded (Wang 2026 §2.2).
- **NPSEM** (no error assumption) is mathematically equivalent to Robins' 1986 CISTG; **NPSEM-IE** adds jointly independent errors (Wang 2026 Remark 6–7). "SCM" is used ambiguously for both (Wang 2026 Remark 7).
- NPSEM-IE implies the principle of independent mechanisms (Wang 2026 Remark 8).
- NPSEMs typically assume every variable has a well-defined intervention (Wang 2026 Table 1 note).

### 1.3 Causal DAGs
- Three readings: purely graphical (parents, paths, backdoor paths, d-separation); probabilistic (Markov factorisation; global/local Markov properties); causal (Markov + modularity under intervention) (Wang 2026 §2.3).
- Truncated factorisation = g-formula = manipulation theorem – same result discovered three times (Wang 2026 Remark 11).
- Backdoor criterion: adjustment set has no descendants of A and blocks all backdoor paths (Wang 2026 §2.3). Adjusting for a descendant Z of a mediator can open a collider path through the mediator's error term (Wang 2026 Fig 2).
- Beyond backdoor: do-calculus and the ID algorithm are complete for the causal DAG model alone; extra assumptions (e.g. effect homogeneity in IV) can identify what the ID algorithm cannot (Wang 2026 §2.3).
- Causal sufficiency (no unmeasured common causes) can be relaxed to interventional sufficiency; latent confounders shown as bidirected edges in ADMGs (Wang 2026 §2.3).
- Markov-equivalent DAGs cannot be told apart from conditional independences alone; faithfulness holds "almost surely" yet near-unfaithful distributions are common – λ-strong faithfulness is the more robust notion (Wang 2026 Remark 9, §2.3).

### 1.4 Comparison table

| Dimension | Potential outcomes | NPSEM / NPSEM-IE | Causal DAG |
|---|---|---|---|
| Language | Y(a), counterfactual variables | Deterministic functions + exogenous errors | Nodes, arrows, d-separation |
| Link observed → interventional | Consistency Y = Y(A) | Autonomy (replace A's equation) | Modularity (delete arrows into A) |
| No-confounding encoding | Ignorability A ⊥ Y(a) \| L, effect-specific | Independent errors (IE) – for all effects in the system | Causal sufficiency → backdoor sets |
| Philosophy | Minimalist, design-based | Mechanistic, Laplacian determinism | Stochastic bridge between the two |
| Identifies | ACE, ATT/ETT, CATE, LATE etc. | Everything above plus cross-world quantities (NDE, PNS) | Interventional distributions only (no ETT in do-notation) |
| Strengths | Simple, fits RCTs/quasi-experiments | Intuitive mechanism story; functional-form constraints; structure discovery | Visual, transparent adjustment sets, testable implications |
| Limits | Independence assumptions often posited without justification | IE imposes many untestable cross-world constraints | Cannot express counterfactuals conditioned on observed A |

(Wang 2026 Table 1, §4.1, §4.2, §5)

### 1.5 Translations between frameworks
- NPSEM-IE → potential outcomes: Y(l, a) = f_Y(l, a, ε_Y); nested counterfactuals Y(a, M(a′)) follow directly (Wang 2026 §3.1).
- Omitted inputs in an equation = exclusion restrictions, e.g. IV exclusion Y(z, a) = Y(a) (Wang 2026 eqn 3.5).
- Potential outcomes → NPSEM-IE via one-step-ahead counterfactuals: each error term is the vector of a variable's potential outcomes under all parent settings (canonical representation) (Wang 2026 §3.1).
- Every NPSEM-IE implies a unique causal DAG model (Proposition 1); every causal DAG can be generated by some (non-unique) NPSEM-IE via the functional representation lemma (Proposition 2, Remark 16).

### 1.6 Where they agree and disagree
- **Agree**: for single-world interventional effects such as the ACE, all three yield the same g-formula under their respective no-confounding assumptions (Wang 2026 §2.3, §3.2).
- **Cross-world assumptions**: NPSEM-IE implies strong ignorability A ⊥ (Y(1), Y(0)) | L, strictly stronger than the weak version needed for the ACE (Wang 2026 eqn 4.2). With binary L, A, Y the model drops from 123 to 19 dimensions – 104 extra constraints, none needed for the ACE, many untestable even with randomisation (e.g. A(l=1) ⊥ Y(l=0, a)) (Wang 2026 §4.2). These clash with "no causation without manipulation" (Wang 2026 §4.2).
- **Statisticians' blind spot**: independent errors look mild but are stronger than no unmeasured confounding (Wang 2026 §4.2).
- **Mediation**: the natural direct effect is identified by the mediation formula only under NPSEM-IE, because it needs M(0) ⊥ Y(1, m) – a cross-world assumption that the causal DAG/SWIG model does not make (Wang 2026 Example 1).
- **Monotonicity** (Y(0) ≤ Y(1)) cannot be stated in a stochastic DAG; it delivers PNS, LATE, tighter mediation bounds and survivor average effects (Wang 2026 Example 2).
- **Structure learning**: additive-noise restrictions (LiNGAM; nonlinear ANMs) can identify DAG direction, but are not closed under marginalisation, so treat as approximations (Wang 2026 Example 3).
- **Testability**: DAGs/SWIGs keep assumptions closer to what experiments could check; NPSEM-IE adds assumptions no experiment can check (Wang 2026 §4.2, §5).

### 1.7 SWIGs – the bridge
- Split each intervened node into a random part (keeps incoming arrows) and a fixed part (keeps outgoing arrows); relabel descendants as potential outcomes (Wang 2026 §3.3, Fig 3).
- Read independences with d-separation, ignoring paths through fixed nodes; e.g. weak ignorability A ⊥ Y(a) | L is read straight off (Wang 2026 §3.3).
- "Single world": outcomes under different values of the same intervention never co-appear, so SWIGs do not imply strong ignorability (Wang 2026 §3.3).
- po-calculus reproduces do-calculus using only conditional independence, recursive substitution and descendant-only causation (Wang 2026 §3.3).
- The SWIG model is the FFRCISTG model; it implies the causal DAG model and is strictly weaker than NPSEM-IE (Wang 2026 §3.3, Remark 14).
- The extended g-formula from SWIGs identifies the ETT, which do-notation cannot express (Wang 2026 Remark 15).
- SWIGs can show implications Pearl's DAG analysis missed (Wang 2026 Fig 4, eqn 3.9).

### 1.8 Practical advice – combined workflow
1. Define the estimand in potential-outcome notation (needs SUTVA only) (Wang 2026 §5).
2. Encode structural knowledge in a DAG, SWIG or NPSEM to judge plausibility and pick adjustment sets (Wang 2026 §5).
3. Identify with graphical criteria plus g-formula, do-calculus, po-calculus or ID algorithm (Wang 2026 §5).
4. Estimate with regression, weighting or machine learning suited to the structure (Wang 2026 §5).
- Target trial emulation is cited as an implementation of this roadmap (Wang 2026 §5). Prefer single-world (SWIG/FFRCISTG) assumptions unless a cross-world estimand is genuinely needed and defensible *[inferred from §4.2, §5]*.

---

## 2. Igelström 2022 – glossary

Glossary aimed at public-health readers new to counterfactual methods; principles also apply to RCTs with attrition or non-adherence when estimating anything beyond ITT (Igelström 2022).

| Term | Crisp definition (Igelström 2022 unless noted) |
|---|---|
| Counterfactual theory | Causal claims restated as "what if" statements; the probabilistic reading is the one used in epidemiology |
| Potential outcomes Y^a | All outcomes a person could have under each exposure value – one factual, the rest counterfactual |
| Causal types (binary A, Y) | Doomed (outcome either way); causative (outcome only if exposed); preventive (outcome only if unexposed); immune (never) |
| DAG | Nodes = variables at a time point; arrow = causal effect; box = conditioned on; feedback drawn by repeating nodes over time |
| Structural equations | Equations for causal (not associational) relations; can collapse to a reduced form |
| Effect scale | Additive (mean/risk difference) or multiplicative (mean/risk ratio) |
| ATE | E(Y^1 − Y^0) in the whole population |
| ATT | ATE among the actually exposed |
| ATU/ATUT | ATE among the actually unexposed |
| ITT | Effect of assignment Z, not receipt |
| CACE/LATE | Effect among compliers, whose exposure follows assignment |
| CATE | Effect within covariate strata (Wang 2026 Remark 1) – not tabled by Igelström |
| Marginal v. conditional | Marginal = population-averaged over confounder distribution (what g-methods target); conditional = within fixed covariate levels |
| Target trial | Hypothetical RCT the observational study emulates, to pin down the estimand |
| Effect measure modification | Effect of one exposure differs across levels of another variable; scale-dependent; if both are causes of Y, EMM exists on at least one scale; the modifier's own effect is not of interest |
| Interaction | Joint effect of two exposures differs from the sum of their separate effects; scale-dependent; both exposures are of interest |
| Mediator | On the pathway A → M → Y |
| Controlled direct effect | Effect of A with M fixed at m; subtracting from total gives indirect effect only without A–M interaction and M–Y confounding |
| Natural (pure) direct effect | Change A, hold M at its value under no exposure – needs cross-world independence |
| Natural (total) indirect effect | Shift M from its unexposed to exposed value, A fixed at exposed – cross-world |
| Pure indirect / total direct | Mirror versions with A fixed at unexposed / M at exposed value – cross-world |
| Identifiability | Estimable from observed data under stated, largely untestable assumptions |
| Exchangeability | Exposed and unexposed share potential outcomes on average; conditional version = no unmeasured confounding |
| Positivity | Non-zero chance of each exposure level in every covariate stratum; structural (impossible) v. random (chance-empty) violations; common-support region |
| Consistency | Exposure well defined enough that each level gives one potential outcome ("treatment-variation irrelevance"); unrelated to Hill's consistency |
| Non-interference | One person's potential outcomes do not depend on others' exposure (spillover, e.g. vaccination); consistency + non-interference = SUTVA |
| Confounding | Open back-door path via an uncontrolled common cause; a.k.a. omitted-variable bias, endogeneity, selection into treatment |
| Residual confounding | Bias left after adjustment – unmeasured confounders or poorly measured/modelled ones |
| Time-varying v. time-invariant confounder | Changes within person over time v. fixed (or deterministic, e.g. age) |
| Collider bias | Conditioning on a common effect opens a spurious path |
| Selection bias (causal sense) | Collider bias from sample inclusion depending on exposure and outcome; Berkson's bias is a classic case |
| Measurement bias | Measured ≠ true value; differential if error depends on another variable; drawn as separate true/measured nodes |
| Intermediate confounding | Confounder affected by earlier exposure; conditioning blocks part of the effect and can open collider paths |

**Methods list (Igelström 2022).**
- Conventional adjustment: restriction, stratification, matching, multivariable regression, IPTW/propensity score.
- G-methods (handle intermediate confounding, estimate marginal effects): parametric g-formula (g-computation); marginal structural models fitted by IPTW; g-estimation of structural nested mean models.
- Unmeasured-confounding designs exploiting an as-if-random assignment mechanism: IV (incl. Mendelian randomisation; estimates LATE); regression discontinuity (local effect near cut-off); interrupted time series (a special case of IV/RD with time as instrument; vulnerable to co-occurring events); difference-in-differences (parallel trends).
- Closing message: no perfect method; state the estimand, match method to estimand, probe bias with sensitivity and quantitative bias analysis.

---

## 3. Stuart & Naeger 2017 – design-first framing

**Framing.**
- Three ingredients: treatment v. explicit comparison condition, units at the level the treatment is delivered, and potential outcomes (Stuart 2017).
- Causal inference as missing data; the estimand is defined before and independent of design (Stuart 2017).
- ATE v. ATT choice is substantive: ATT for harmful exposures nobody would impose on all (adolescent drug use); ATE for population-wide policies (water fluoridation) (Stuart 2017).
- "No causation without manipulation" (Holland) keeps the treatment concrete; focus is effects of causes, not causes of effects (Stuart 2017).
- SUTVA (one version, no interference) and the assignment mechanism are the two load-bearing concepts; in observational data the assignment process must be modelled (Stuart 2017).

**Design before analysis / replicate the experiment.**
- Randomisation gives three properties: unconfounded assignment, positive probability of each arm, and design blind to outcomes (Stuart 2017).
- Non-experimental designs try to copy these – "choice as an alternative to control" (Rosenbaum); internal validity via a well-chosen comparison group outranks representativeness (Stuart 2017).
- RCTs have their own problems: non-compliance, missing outcomes, unrepresentative volunteers, ethics (Stuart 2017).

**Approaches and when each applies (Stuart 2017).**
- *IV*: a naturally random encouragement; two-stage least squares; needs monotonicity (no defiers) and exclusion restriction (often questionable); estimates CACE/LATE; weak instruments cut power and bias estimates.
- *RD*: treatment assigned by a cut-off on an assignment variable; sharp v. fuzzy; needs adherence to cut-off, correct functional form, enough data near cut-off (≈ 2.75× RCT sample size); threatened by manipulation of the assignment variable; effect local to the cut-off; only valid where the rule was actually used.
- *ITS / DiD*: discrete policy changes with enough pre-period data; comparison series strengthens ITS; model autocorrelation (Durbin test, AR-1).
- *Propensity scores*: estimated probability of treatment (logistic, boosted CART, random forests); matching (usually ATT), subclassification, or IPTW (ATE); outcome not used during design; key assumption strong ignorability/"no hidden bias"; best with rich covariates and baseline outcome measures.

**Practical recommendations (Stuart 2017).**
- Choose by asking whose assumptions are more plausible: is there a credible instrument, and is unconfoundedness believable? Unconfoundedness is more plausible when an external decision-maker (clinician) assigns on recorded data than when people self-select.
- Treat observed-covariate balance ("overt bias") first, then run sensitivity analysis for hidden bias – how strong would an unmeasured confounder need to be to erase the effect?
- RD: placebo "zero checks" at fake cut-offs and sensitivity to model specification.
- Avoid conditioning on post-treatment variables, a real risk in cross-sectional claims data.
- Where two designs are plausible, run both to gauge robustness; probe IV exclusion restrictions.
- Note: Stuart does not detail balance metrics (e.g. standardised mean differences) in this chapter; it points to Stuart (2010) *[inferred: SMD-type diagnostics are the implied tool]*.

---

## 4. Listl 2016 – designs for unmeasured confounding

**Why look beyond RCTs.** External validity limits, cost and delay, ethics of assigning harm or running redundant trials (Listl 2016). Econometric designs go beyond conventional epidemiological adjustment for observables by also handling unobservable confounding, reverse causation and self-selection (Listl 2016). Synthetic control is **not covered**.

| Design | Key assumption | Falsification / support check | Health example in source |
|---|---|---|---|
| IV / Mendelian randomisation | Instrument strongly affects exposure, is independent of unmeasured confounders, affects outcome only via exposure (Listl 2016) | Instrument strength; detailed argument for exclusion (Listl 2016); covariate balance across instrument levels, negative-control outcomes *[inferred]* | BMI genetic risk score → periodontitis; no causal role of adiposity found (Listl 2016) |
| Difference-in-differences | Common trends in treated and control groups; no other differential shock (Listl 2016) | Control for pre-intervention trends with repeated observations (Listl 2016); event-study/pre-trend plots, placebo dates *[inferred]* | Free dental check-ups, Scotland 2006 v. rest of UK: ~3–4% rise in check-ups (Listl 2016) |
| Panel fixed effects | Unobserved confounders are time-invariant; identification from units that switch exposure (Listl 2016) | Prefer FE over random effects, whose no-correlation assumption is often unrealistic (Listl 2016); Hausman-type comparison *[inferred]* | Dentist pay (fee-for-service v. salary) → check-ups in Scottish admin data: FFS raised use; co-payment level mattered little (Listl 2016) |
| Regression discontinuity | Units just either side of the threshold are alike on observed and unobserved factors (Listl 2016) | Correct functional form and window width are central (Listl 2016); density test at cut-off, fake cut-offs *[inferred; cf. Stuart 2017]* | Medicare at age 65 → more procedures, longer stays, lower mortality after ER admission (Listl 2016) |

- Sharp RD: treatment fully set by the rule; fuzzy RD: rule shifts probability and becomes an IV (Listl 2016).
- FE limits: selection, time-varying confounding, lost power from units that never switch (Listl 2016).
- DiD limits: unequal baseline trends (floor/ceiling effects), group-specific shocks (Listl 2016).

**Decision guidance (Listl 2016).**
- What can be studied depends on whether a usable quasi-experiment exists.
- Results are local (e.g. IV → compliers only, people obese because of genes, not diet).
- Weak first stages make huge datasets underpowered.
- Identifying assumptions cannot be tested directly – credibility comes from detailed policy background and alternative model specifications.
- RCTs remain indispensable; pluralism, not replacement.

---

## 5. Method-choice crosswalk

| Situation | Design / method | Key untestable assumption | Diagnostic / sensitivity check | Source |
|---|---|---|---|---|
| Well-defined point treatment, rich baseline confounders | Regression, stratification, PS matching/weighting, doubly robust | Conditional exchangeability + positivity + consistency | Covariate balance, overlap/common support, hidden-bias sensitivity analysis (E-value *[inferred]*) | Stuart 2017; Igelström 2022; Wang 2026 §2.1 |
| Need population-wide effect v. effect in treated | Choose ATE (IPTW, g-computation) v. ATT (matching) | As above | State estimand before analysis; target trial | Stuart 2017; Igelström 2022 |
| Time-varying treatment with confounders affected by past treatment | G-methods: parametric g-formula, MSM-IPTW, g-estimation | Sequential exchangeability, positivity, correct models | Weight distribution, model checks *[inferred]* | Igelström 2022 |
| Choosing an adjustment set | DAG backdoor criterion; SWIG for potential-outcome independences | Correct causal graph; causal sufficiency | d-separation implications testable in data; avoid descendants of A | Wang 2026 §2.3, §3.3 |
| Mediation, direct/indirect effects | CDE (single-world) or NDE/NIE via mediation formula | NDE/NIE need cross-world M(0) ⊥ Y(1,m); no M–Y confounding | Sensitivity analysis; prefer CDE or interventional analogues when policy-relevant *[inferred]* | Wang 2026 Ex 1; Igelström 2022 |
| Plausible as-if-random encouragement or genetic variant | IV / Mendelian randomisation | Exclusion restriction, independence, monotonicity | First-stage strength; argue exclusion; bounds | Listl 2016; Stuart 2017; Igelström 2022; Wang 2026 §3.1 |
| Treatment assigned by a threshold rule | Sharp or fuzzy RD | Continuity of potential outcomes at cut-off; no manipulation | Fake cut-off "zero checks", functional-form and bandwidth sensitivity | Stuart 2017; Listl 2016; Igelström 2022 |
| Abrupt policy change, long pre-period series | ITS (ideally with comparison series) | Pre-trend would have continued; no co-interventions | Autocorrelation tests, comparison series | Stuart 2017; Igelström 2022 |
| Policy in some groups, not others, with before/after data | DiD | Parallel trends; no differential shocks | Pre-trend checks, regression-adjusted DiD | Listl 2016; Igelström 2022; Stuart 2017 |
| Repeated measures, stable unmeasured traits | Fixed-effects panel | Unmeasured confounders time-invariant | FE v. RE comparison; rely on switchers | Listl 2016 |
| Interference/spillover suspected (vaccines, networks) | Interference-aware potential-outcome models | Specified interference structure | Redefine units (e.g. clusters) *[inferred]* | Wang 2026 §2.1; Igelström 2022 |
| Counterfactual question about individuals (PN, PNS) | NPSEM-IE or monotonicity-based bounds | Cross-world independence or monotonicity | Report bounds; flag untestability | Wang 2026 Remark 3, Ex 2 |
| Any observational causal claim | Combined workflow: estimand → graph → identification → estimation | Whatever the chosen identification rests on | Sensitivity and quantitative bias analysis | Wang 2026 §5; Igelström 2022 |

---

## 6. Causal meta-analysis (Berenfeld 2026)

**Source:** Berenfeld C, Boughdiri A, Colnet B, van Amsterdam W, Bellet A, Khellaf R, Scornet E, Josse J. Causal meta-analysis: rethinking the foundations of evidence-based medicine. *Harvard Data Science Review* 2026;8(4). doi:10.1162/99608f92.d005a2e2 (CC-BY 4.0). Software: R package `CaMeA` (CRAN); code on GitHub (Boughdiri 2026).

**Scope:** meta-analysis of K RCTs with a binary outcome, using **aggregate 2×2 counts only** (no IPD, no individual covariates). The paper does not cover hazard ratios, continuous outcomes, observational studies or network MA, apart from noting links to related work.

### 6.1 The problem with classical meta-analysis (§2, §4.1)
- Fixed-effect (FE) and random-effects (RE) estimates are inverse-variance-weighted averages of per-study contrasts (log RR, log OR, RD). The authors argue these are statistical objects, not tied to any stated population or intervention (Berenfeld 2026 §3).
- **Effect heterogeneity is treated as a question of population.** Under their assumptions, trials differ only because their covariate mixes (case-mix) P_k differ. A pooled estimate is causal only if it equals the effect in some identifiable target population P* (Berenfeld 2026 §3.2).
- **RE model, viewed causally:** if trial populations are draws from a common distribution, the RE estimand averages the per-trial effects. For the RD (linear in P) this equals the effect in the average population, so it is causal. For log RR or log OR it is in general not (Berenfeld 2026 §4.1.1).
- **Counterexample:** with two trials and a binary covariate, the "implied" target population under the RE log RR changes with the outcome model itself (p* ≈ 0.36 vs 0.64 for the same estimand). An RE log RR is causally interpretable only when the trials share the same covariate mix (Berenfeld 2026 §4.1.1, App. B.1).
- **Large-sample view:** FE/RE converge to a weighted sum of per-trial effects. For nonlinear measures this generally maps to no single P* (Berenfeld 2026 §4.1.2).
- **Collapsibility:** RD is directly collapsible (the marginal effect is a population-weighted average of stratum effects). RR is collapsible, but the weights depend on baseline risk. OR is non-collapsible, so no weighted average of trial ORs recovers a marginal OR (Berenfeld 2026 §3.3, citing Greenland 1999; Huitfeldt 2019; Colnet 2023). HR is not analysed; it is also non-collapsible *[inferred – general literature, not this paper]*.
- **Measure-dependent conclusions:** in the same RE analysis, the RD can show harm while the RR shows benefit. The causal estimator gives answers that agree across RD, RR and OR (Berenfeld 2026 §4.3 Remark).

### 6.2 Proposed framework (§3)
**Causal assumptions** (Berenfeld 2026 §3.1):
1. *SUTVA/consistency:* the observed outcome equals the potential outcome under the treatment received. This means no interference and one version of treatment across trials.
2. *Collection of RCTs:* treatment is independent of potential outcomes within each trial (randomisation).
3. *No study-effect* (also called exchangeability in mean, no centre effect, or weak response consistency): E[Y(a) | X, trial] does not depend on the trial. Similar patients respond alike in every trial, so all between-trial heterogeneity comes from differences in covariate distributions. The authors call this strong but unavoidable with aggregate data. They note Sobel 2017 found no evidence against it in one case study. DAG: H → X → Y, H → A → Y, with X unobserved.
- Positivity/overlap of covariates is not stated as a separate assumption. It is implicit because P* is restricted to mixtures of the trial populations, so P* never leaves their support *[inferred]*.

**Estimand:** θ(P*) = Φ(ψ(1), ψ(0)), where ψ(a) is the mean potential outcome under arm a in the target population P*. Φ is the contrast (difference, ratio or odds ratio). An estimand is *causally interpretable* if such a P* exists for every outcome function μ (Berenfeld 2026 §3.2, Def. 1; formal Def. 2 in App. A.1).

**Target population with aggregate data:** P* = Σ α_k P_k, a mixture of the trial populations (Berenfeld 2026 §3.3). Weight choices:
- α_k = n_k/n: the **pooled population of all enrolled participants** (the recommended default; it needs no external data). Big trials count for more because they represent more people, not because they are more precise.
- α_k = 1/K: every trial population counts equally, whatever its size.
- α_k chosen so the mixture matches a target covariate profile, using each trial's baseline Table 1.
- If the target is unclear, report sensitivity analyses across weighting schemes.

**Estimator – arm-based aggregation** (Berenfeld 2026 §3.3, Eq. 3.3):
- Per trial, estimate each arm's risk: ψ̂_k(a) = events/n in arm a.
- Pool **each arm separately**: ψ̂(a) = Σ α̂_k ψ̂_k(a).
- Apply the contrast last: θ̂ = Φ(ψ̂(1), ψ̂(0)). This reverses the classical order, where the contrast is computed per study and then pooled.
- Theorem 1: consistent if the weights are consistent and Φ is continuous. Theorem 2: asymptotically normal under pooling weights, with a closed-form delta-method variance (Berenfeld 2026 §3.3; proofs App. A.2).
- Equivalent collapsibility forms: RD_causal = Σ (n_k/n) RD_k. RR_causal = Σ (n_k/n)(ψ̂_k(0)/ψ̂(0)) RR_k, which weights each trial by its share of baseline risk. No such form exists for the OR, but the arm-based route still gives a marginal OR.
- This links to the arm-based versus contrast-based debate in network meta-analysis (Dias & Ades 2015; White 2019).

**IPD versus aggregate data:** with IPD and individual-level covariates, related work transports trials to an external target population, using outcome models or weighting, doubly robust estimators, or effect-modifier modelling (Dahabreh 2023; Hong 2025; Rott 2024; Robertson 2021). With aggregate data only, you cannot model individual-level effect modifiers or transport to an outside population. Targets are limited to mixtures of the trial populations, and the no study-effect assumption has to stand in for richer modelling (Berenfeld 2026 §1, §3.1 Remark, §3.3). Hybrid aggregate-plus-IPD methods (Vo 2025) and federated methods are pointed to as next steps (Berenfeld 2026 §6).

### 6.3 When classical and causal results agree (§4.2)
- **No heterogeneity** (same effect in every trial): FE, RE and causal estimators all target the same quantity, and FE has the smallest variance.
- **Linear contrast (RD):** FE and RE are both causal. RE corresponds to a target population with equal trial weights (1/K) when τ² dominates the within-study variances. FE corresponds to pooling weights n_k/n in large samples, even when heterogeneity is present.
- For RR, OR and log measures under heterogeneity, the classical and causal estimands diverge.

### 6.4 Empirical findings
- **Simulation** (§4.3, App. B.2): two trials of 1,000 patients each, a logistic outcome model, 100 repetitions. The true causal effect is harmful. For the RD, RE recovers the causal value but FE does not. For the RR, RE suggests roughly a **three-fold benefit**, and the OR is also misleading. The causal estimator is close to the truth on all three measures. The RE RR is the geometric mean of the trial RRs, which makes it highly sensitive to small control-arm risks.
- **Worked example** (§5): Cochrane review of drug-eluting versus bare-metal stents in ACS (Feinberg 2017, Analysis 1.45; target vessel revascularisation, about 20 trials). RE gives a significant RD of −0.03 (−0.06 to 0.00) and log RR of −0.27 (−0.54 to −0.01). The causal analysis gives RD −0.00 (−0.01 to 0.01) and log RR −0.01 (−0.10 to 0.08), which is inconclusive.
- **Large-scale comparison** (§5, Table 2): 597 Cochrane meta-analyses (the abstract says 500). The two methods mostly agree, scattering symmetrically around the identity line. Mean absolute discrepancy was 0.01 for RD, 0.07 for RR and 0.08 for OR. CI overlap averaged 76–81%. Causal CIs were slightly narrower. Outlying disagreements, which were rare, involved nonlinear measures.

### 6.5 Checklist – planning or appraising a MA with a causal reading
1. **Name the target population** for the pooled estimate: all enrolled participants, trial populations weighted equally, or a population matching a stated covariate profile. Then pick the weights to match.
2. **State the causal estimand** in full: contrast (RD, RR or OR), the outcome and its time horizon, the treatment strategies compared, and the population.
3. **Check treatment-version consistency** across trials (dose, co-interventions, comparator). SUTVA needs one well-defined intervention.
4. **Judge whether the no study-effect assumption is plausible:** would similar patients respond the same way in every trial setting (era, care standards, outcome definitions)? Say why.
5. **Collect baseline covariate tables** (Table 1) for each trial. Compare case-mix across trials and against the intended target. The target must sit inside the range of the trial populations *[inferred – positivity]*.
6. **Prefer collapsible measures (RD, RR)** when the effect is to be read as a population effect. Treat a pooled OR (or HR *[inferred]*) as conditional and not marginal unless it was built arm by arm.
7. **Run an arm-based causal aggregation** (e.g. `CaMeA`) alongside FE/RE. Report both, and investigate any change in direction or significance.
8. **Check whether conclusions hold across RD, RR and OR.** If RE gives different directions on different scales, that points to population heterogeneity, not a real effect.
9. **Run sensitivity analyses over weighting schemes** (n_k/n, 1/K, covariate-matched) when no single target is clearly preferred.
10. **Look for small control-arm risks** in some trials. They can dominate a pooled log RR.
11. **Use IPD methods if IPD is available** (transport to an external population; model effect modifiers) instead of relying on the no study-effect assumption (Dahabreh 2023; Hong 2025).
12. **Be careful with wording:** a pooled FE/RE RR or OR under heterogeneity should not be described as the effect in a specific population.

### 6.6 Limitations stated or implied by the authors
- The no study-effect assumption is strong. Aggregate data cannot separate response inconsistency, treatment non-equivalence or selection effects (Berenfeld 2026 §3.1 Remark).
- Targets are limited to mixtures of the trial populations. There is no transport to an external population without IPD or external covariate data (Berenfeld 2026 §1, §3.3).
- The framework covers RCTs only, with randomisation within each trial. Combining with observational studies is left to other work (Colnet 2024) (Berenfeld 2026 §1, §6).
- Only first-order population-level contrasts of binary outcomes are developed. Hazard ratios and time-to-event outcomes are not covered *[inferred from scope]*.
- The theory is asymptotic (Theorems 1–2). Small-trial or zero-cell behaviour is not studied *[inferred]*.
- The empirical comparison has no ground truth: disagreement shows sensitivity to method, not which answer is correct (Berenfeld 2026 §5).
- The choice of weights, and so of target population, is a substantive decision that changes the answer. Sensitivity analysis is advised (Berenfeld 2026 §3.3).
