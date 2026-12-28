# Target Trial Emulation – Protocol, Reporting (TARGET) and Method Choice (CERBOT)

Distilled from Hernán & Robins 2016, *Am J Epidemiol* 183:758–64 (Hernán 2016); Hernán & Robins, *What If*, 2026 edition
§3.6 and §22.4–22.5 (H&R 2026); Cashin et al. 2025, *JAMA* 334:1084–93, the TARGET statement (TARGET); Zhang et al. 2020,
PCORI report NBK609111 and cerbot.org/resources (CERBOT). Own words; cited per claim; *[inferred]* = synthesis.
The official TARGET checklist (CC BY-ND) is at https://www.target-guideline.org – use it for submission; the table below
paraphrases it as appraisal questions. Time-varying g-methods, time zero and clone–censor–weight in depth:
`time-varying-g-methods.md` §3–4. Identification conditions: `causal-identification.md`.

**Contents**: 1 Hernán 2016 · 2 What If §3.6 (ill-defined questions) · 3 What If §22.5 (unified approach) ·
4 TARGET 21 items · 5 quick appraisal screen · 6 CERBOT worksheet, method tree and software · 7 practical design rules

---

## 1. Hernán 2016 – using big data to emulate a target trial

### 1.1 The two-step logic
- Step 1 – write the protocol of the randomised trial you would like to run but cannot (the *target trial*). Step 2 – explain how the observational data will be used to emulate each protocol component (Hernán 2016).
- A successful emulation would reproduce the target trial's estimates apart from random error (Hernán 2016).
- Observational analyses meant to inform decisions should be judged by how well they emulate a named target trial (Hernán 2016).
- The approach channels counterfactual theory without its notation, organises analytic methods, gives a structure for criticising studies, and prevents common self-inflicted pitfalls (Hernán 2016).
- Specifying the protocol is iterative: one learns which target trials the data can support, then picks the one closest to the ideal trial and states how it differs from it (Hernán 2016).

### 1.2 Protocol components: specify vs emulate
Running example: oestrogen plus progestin and 5-year breast-cancer risk in postmenopausal women (Hernán 2016, Table 1).

| Component | Specify for the target trial | Emulate with observational data |
|---|---|---|
| Eligibility criteria | Who could be recruited at baseline (e.g. within 5 years of menopause, no cancer, no hormone use in prior 2 years) | Apply the same criteria at time zero; require enough look-back to apply exclusions and enough look-forward to be followed; never restrict on post-baseline events (e.g. "ever used therapy"); treat people who leave the database as censored, not excluded. Unmeasurable criteria (e.g. mammogram findings) force a different target trial (Hernán 2016) |
| Treatment strategies | Full strategies with start, end and allowed deviations (e.g. stop for DVT, PE, MI, cancer) | Usually a *pragmatic* trial – placebo control and enforced adherence cannot be emulated. Classify eligible people by the strategy their baseline data are consistent with; those matching no strategy of interest are not eligible (Hernán 2016) |
| Assignment procedures | Random, unblinded assignment at baseline | Only open-label assignment can be emulated. Emulate randomisation by adjusting for baseline confounders (matching/PS, stratification, regression, standardisation, IPW, g-estimation, doubly robust) (Hernán 2016) |
| Follow-up period | Starts at randomisation; ends at outcome, death, loss to follow-up or administrative end | Starts when an eligible person is classified into a strategy (see time zero below) (Hernán 2016) |
| Outcome | e.g. breast cancer diagnosed by an oncologist within 5 years | Validate codes; blind, systematic ascertainment usually cannot be emulated unless ascertainment is independent of treatment (e.g. registry death) (Hernán 2016) |
| Causal contrasts | Intention-to-treat and per-protocol effects | Observational *analogues* of both (Hernán 2016) |
| Analysis plan | ITT: compare risks by arm; PP: adjust for pre- and post-baseline factors linked to adherence; all analyses adjust for factors linked to loss to follow-up | Same plan plus baseline confounding adjustment; g-methods whenever adjustment factors are affected by earlier treatment (Hernán 2016) |

### 1.3 Self-inflicted design errors and how the target trial prevents them
- **Time zero misalignment.** In a trial three things coincide at time zero: eligibility is met, a strategy is assigned, and follow-up begins. Eligibility must be met at time zero and not later; outcomes count from time zero and not earlier (Hernán 2016). Starting follow-up after assignment drops early events and creates selection bias (Hernán 2016).
- **Immortal time.** Hernán 2016 cites Suissa on immortal time bias as one of the "common biases" the framework prevents but does not work through it. TARGET's glossary names the mechanism: misaligning time zero with eligibility and classification creates periods in which an outcome cannot occur – selection bias when eligibility follows assignment, misclassification bias when assignment follows eligibility (TARGET, Table 1).
- **Prevalent users.** Comparing current users with never users selects survivors of early treatment effects; the oestrogen–progestin early CHD harm may have been missed because prevalent users were depleted of susceptible women. Such a comparison maps to no contrast any trial could make. New-user (initiator) comparisons avoid it (Hernán 2016).
- **Selection on post-baseline events.** Eligibility cannot depend on anything that happens after baseline, because a trial could never apply such a rule at randomisation (Hernán 2016).
- **Grace periods and cloning.** Real strategies need a grace period (e.g. "start within 3 months"). During it, a person's data fit more than one strategy. Options: assign at random, or clone each person into every compatible arm, censor each clone when its data deviate, and correct the resulting informative censoring with time-varying IPW. Events during the grace period count in both arms, which prevents systematic misallocation (Hernán 2016).
- **Multiple eligible times.** Valid choices are a single eligible time (first or random) or every eligible time, i.e. a sequence of nested trials (at each scheduled visit, or each short time unit in EHR data). Nested trials are more efficient but need a variance correction because people recur (Hernán 2016).

### 1.4 ITT and per-protocol analogues
- An ITT analysis is rarely possible with existing data; the closest analogue compares *initiators* of each strategy with baseline adjustment. Prescription data are a closer analogue than dispensing data (Hernán 2016).
- Per-protocol effects of sustained strategies need adjustment for baseline and post-baseline confounding; because post-baseline adherence predictors can be affected by prior adherence, g-methods are generally needed (Hernán 2016).
- Loss to follow-up may require post-baseline adjustment for both ITT and PP effects, in trials and emulations alike (Hernán 2016).
- With cloning, no ITT analogue exists: each person sits in every arm at baseline, so a baseline contrast compares near-identical groups. Grace-period analyses target a per-protocol effect (Hernán 2016).

### 1.5 Detecting residual confounding
- Active-vs-no-treatment emulations are especially prone to confounding compared with active comparators (Hernán 2016).
- "Reversed" target trial: emulate continue vs stop among users; contradictory results (benefit from both starting and stopping) signal that one emulation failed (Hernán 2016).
- Negative outcome controls (e.g. brain cancer, pneumonia for hormone therapy), outcomes with a roughly known effect, and treatment controls with similar indications (Hernán 2016).
- New sources (NLP, image processing, machine learning for confounder selection) may improve adjustment (Hernán 2016).

### 1.6 Worked examples (brief)
- Hormone therapy and breast cancer – the main protocol table (Hernán 2016).
- Single eligibility time: epoetin dose after 3 months of haemodialysis; immediate ART when CD4 first < 500 cells/µL; lifestyle interventions and 20-year diabetes risk from June 1982 (Hernán 2016).
- Multiple eligibility times: a woman eligible for hormone therapy continuously from age 51 to 65 – when is time zero? (Hernán 2016).

### 1.7 Scope and extensions
- Easier gains with dynamic, sustained strategies; extends to case-control sampling by first defining the underlying cohort and then its target trial (Hernán 2016).
- Not covered: interference, crossover, effects of scaling up (Hernán 2016).
- Explicit target trials can also guide what data items registries and common data models should record (Hernán 2016).

---

## 2. What If 2026 §3.6 – the target trial

### 2.1 Core idea
- When exchangeability, positivity and consistency are assumed, an observational analysis can be read as emulating a hypothetical randomised experiment – the target trial (H&R 2026 §3.6).
- For each effect: (i) specify the protocol of the trial you would like to conduct, (ii) describe how the data emulate it (H&R 2026 §3.6).
- Key components: eligibility, interventions/strategies, assignment, outcomes, start and end of follow-up, causal contrasts (H&R 2026 §3.6). Eligibility must be such that every eligible person could receive every strategy, otherwise individual effects are undefined (H&R 2026 §3.6).
- Specifying the target trial *defines* the counterfactual outcomes and thus the effect; in an observational study, characterising the effect precisely is equivalent to writing that protocol (H&R 2026 §3.6).
- Parts I–II assume one eligibility time per person, which becomes time zero (H&R 2026 §3.6).

### 2.2 Interventions vs non-interventions (when a question is ill-defined)
- If A is an intervention (e.g. aspirin prescription among people without absolute indications or contraindications), the target trial randomises A directly (H&R 2026 §3.6).
- If A is not an intervention (genotype, blood pressure, socioeconomic status), the effect is well defined only if there exist interventions X that would set A to a without affecting Y other than through A – the book's "ENDE" interventions. The target trial then randomises X, not A (H&R 2026 §3.6).
- The interventions X need not be known: genotype was once considered well defined because future technology (later, gene editing) could change it (H&R 2026 §3.6).
- Blood pressure: plausible for modest changes in some populations via drugs. Socioeconomic status: most experts doubt such X exist (and may disagree on what SES means), so no target trial can be specified and the effect is not well defined (H&R 2026 §3.6).
- Whether A is an intervention is often a gradient on which experts disagree; other authors (Pearl; Schwartz et al.; Glymour & Spiegelman) regard such effects as well defined anyway (H&R 2026 §3.6, margin).
- **Fine Point 3.6:** in a trial with imperfect adherence, assignment Z is an intervention but received treatment A is not; "the effect of A" implicitly assumes undiscussed ENDE interventions. Among compliers, Z acts as one, so the complier effect of A is well defined (Ch. 16) (H&R 2026 §3.6).
- Emulation also needs data to map every protocol element and enough adjustment variables L for conditional exchangeability (e.g. diet and exercise for a blood pressure–stroke question) (H&R 2026 §3.6).

### 2.3 Impossible interventions and limits
- An analysis comparing BMI 25 vs 30 at baseline implicitly emulates a trial of instantaneous large weight change – an impossible intervention. Better: a modified trial of realistic strategies (e.g. lose 5% of BMI yearly from age 40 while BMI > 25), accepting that results may not be causally interpretable but can still inform (H&R 2026 §3.6).
- At minimum, specifying a target trial aligns questions with feasible interventions, which makes the framework the natural start for decision makers (H&R 2026 §3.6).
- **Fine Point 3.7:** "the effect of heart transplant" can mean everyone transplanted at once (a health-system redesign, ill defined and not emulable from data generated under the current system) or one person transplanted while others keep their treatment (the clinically relevant reading the book uses). Some protocol components cannot be mapped to observational data at all (H&R 2026 §3.6).
- **Technical Point 3.2:** all well-defined counterfactuals are built from one-step-ahead counterfactuals by recursive substitution; this explains why transporting the effect of a loosely specified strategy is harder than that of a fully specified one, and it applies equally to trials and observational studies (H&R 2026 §3.6).

---

## 3. What If 2026 §22.5 – a unified approach (and tail of §22.4)

### 3.1 From the end of §22.4 (pp. 316–317)
- Multiple eligibility times: choose the first, a random, or every eligible time; the last means sequential target trials, needing bootstrap variance (H&R 2026 §22.4).
- New detail versus Hernán 2016: the time unit for sequential trials must match how often treatment and confounders change; a monthly unit when they change weekly introduces bias, removable only with finer data (H&R 2026 §22.4, margin).
- Clone–censor–weight, illustrated with ART start at CD4 < 500 vs < 350 vs < 200; combinable with sequential emulation; needs bootstrap variance (H&R 2026 §22.4).
- **Fine Point 22.5 (grace periods):** with cloning, ITT cannot be estimated; analyses target a per-protocol effect. A well-defined strategy with a grace period must also specify the *timing* of initiation within it (Cain et al. 2010 appendix) (H&R 2026 §22.4).

### 3.2 §22.5 key ideas
- Unification: target trial emulation restates both counterfactual and causal-diagram frameworks and grounds them in actionable inference; organised around the familiar experiment, it lets subject-matter knowledge produce well-defined questions, after which design and analysis follow (H&R 2026 §22.5).
- Cross-disciplinary: economists' "omitted variable bias" and "selection on observables" are confounding and conditional exchangeability; disciplinary differences are superficial next to the shared need to state questions as contrasts of well-defined counterfactuals (H&R 2026 §22.5).
- Common language for trials and observational studies: apart from baseline randomisation, there are no necessary differences between their analyses. A trial is a follow-up study with baseline randomisation; observational longitudinal data are a follow-up study without it (H&R 2026 §22.5).
- **Fine Point 22.6:** only three things distinguish trial data – no baseline confounding expected, known randomisation probabilities, and known assignment. An emulation can reproduce the first two (sufficient adjustment set; correct treatment model). The third is not needed for per-protocol estimation: efficient estimators do not use it, so one could delete the assignment variable from a trial and still estimate the PP effect given sufficient confounders (H&R 2026 §22.5).
- Long pragmatic trials of sustained strategies suffer the same confounding and selection bias as observational studies; time-varying confounding is structurally the same as non-random non-compliance (H&R 2026 §22.5).
- Critique of conventional trial analyses:
  - Unadjusted ITT ("pseudo-ITT") can be biased by post-randomisation loss to follow-up; valid ITT may need g-method adjustment for time-varying prognostic factors (e.g. symptoms driving drop-out in HIV trials) (H&R 2026 §22.5).
  - Naïve per-protocol analysis (censor at first deviation, no adjustment) fails for three reasons: (1) selection bias from differential loss; (2) the on-protocol subsets are not exchangeable, so it is in effect observational and needs g-methods; IV methods are an alternative under strong assumptions; (3) it ignores that sustained strategies are dynamic – stopping for toxicity or contraindication is *not* a deviation and should not be censored ("on-treatment" error) (H&R 2026 §22.5).
  - For failure-time outcomes with a causal treatment effect, g-methods are always needed (H&R 2026 §22.5, margin).
- Conclusion: for per-protocol effects, analyses of trials and of emulations should be identical; if we adjust for time-varying confounding in one, we should in the other (H&R 2026 §22.5).
- **Fine Points 22.7–22.8 (new):** a confounded observational study can reveal a better policy than an unconfounded trial. Worked example: a trial shows harm (55% vs 45% mortality) yet the observational study shows 0% mortality in both groups, because people chose treatment based on private knowledge of whether it would help them. The optimal policy (treat only the group it helps) is invisible to a trial that ignores the modifier. Generalisation: combining trial and observational data, both random samples of eligible people, can beat trial data alone and motivate measuring modifiers to learn a dynamic strategy (H&R 2026 §22.5).

---

## 4. TARGET (Cashin et al. 2025)

### 4.1 Scope and development
- Covers observational studies of interventions that *explicitly* emulate a parallel-group, individually randomised target trial with adjustment for baseline confounders (TARGET).
- Not specifically for emulations using instrumental variables or other confounder-control methods needing extra information; designs such as case-control, policy, cluster or crossover emulations are not its focus *[inferred: the paper says it targets the commonest application and anticipates extensions]* (TARGET).
- Stand-alone reporting guideline, built because STROBE and RECORD miss target-trial nuances. EQUATOR process: systematic review (44 candidate items), 2-round survey (18 experts, 6 countries), 3-day consensus meeting (18 panellists), pilot with 108 users (TARGET).
- Not a risk-of-bias or quality tool, but better reporting helps reviewers apply ROBINS-I (TARGET).
- Simultaneously published in *The BMJ*; checklist and templates at target-guideline.org; checklist licensed CC BY-ND 4.0 (TARGET).

### 4.2 Six sections
Abstract (item 1), Introduction (2–4), Methods (5–7), Results (8–14), Discussion (15–16), Other information (17–21) (TARGET).

### 4.3 The 21 items as appraisal/reporting questions (paraphrased)

| No. | Section | Paraphrased question |
|---|---|---|
| 1a | Abstract | Does the abstract say this is an observational emulation of a target trial, give the aims and sketch the trial? |
| 1b | Abstract | Are the emulation's data sources named, and is non-random allocation made clear? |
| 1c | Abstract | Are key assumptions, methods, results and conclusions summarised? |
| 2 | Introduction | Is the background and knowledge gap set out? |
| 3 | Introduction | Is the causal question stated (population, strategies, follow-up end, outcomes)? |
| 4 | Introduction | Is it justified why these data can address the question by emulation, with any informing trials cited? |
| 5 | Methods | For each data source: original purpose, type, places, setting, period, and any linkage or pooling? |
| 6a / 7a | Methods | What are the eligibility criteria, and how were they coded in the data? |
| 6b / 7b | Methods | What strategies are compared (dose, timing, grace period, stopping rules, what "usual care" means), and how were they identified and adherence assessed? |
| 6c / 7c | Methods | Is assignment stated as random and open-label in the trial, and how were people classified into strategies in the data (incl. cloning)? |
| 6d / 7d | Methods | Does follow-up start at assignment in both, and how is its end defined and ascertained? |
| 6e / 7e | Methods | What are the outcomes, and what codes/algorithms and validation identify them? |
| 6f / 7f | Methods | Which causal contrasts and effect measures (ITT, PP; competing events) and what are their observational analogues? |
| 6g / 7g | Methods | What identifying assumptions does each estimand need (incl. baseline confounding, loss to follow-up, adherence) and how were the related variables defined? |
| 6h / 7h | Methods | For each estimand, what analysis, models and missing-data methods were planned, how were they modified for emulation, and what sensitivity analyses were run? |
| 8 | Results | How many were assessed, eligible and assigned per strategy – is there a flow diagram (with person-trials/clones)? |
| 9 | Results | Are baseline characteristics shown by strategy (and after weighting/matching where used)? |
| 10 | Results | Are follow-up length and reasons for end of follow-up (incl. censoring) reported by strategy and contrast? |
| 11 | Results | Is missingness reported for every variable, by strategy? |
| 12 | Results | Is each outcome's frequency or distribution given by strategy? |
| 13 | Results | Is every causal contrast estimated with precision, on absolute and relative scales? |
| 14 | Results | Are all sensitivity and additional analyses reported? |
| 15 | Discussion | Are key findings interpreted under the stated identifying assumptions? |
| 16 | Discussion | Are gaps between target trial and emulation, and the plausibility of assumptions (especially no unmeasured confounding), discussed? |
| 17 | Other | Is ethical approval reported? |
| 18 | Other | Was the protocol registered – when and where? |
| 19 | Other | Are data, code and materials available, and how? |
| 20 | Other | Are funders and their role stated? |
| 21 | Other | Are conflicts of interest declared for all authors? |

Note: items 6 and 7 are presented side by side (specification vs emulation), giving 21 numbered items (TARGET).

### 4.4 Key recommendations
1. Label the study as an observational emulation of a target trial (TARGET item 1a).
2. State the causal question and why emulation is warranted (TARGET items 3–4).
3. Specify the full protocol – estimand, identifying assumptions, analysis plan – and its mapping to the data (TARGET items 6–7).
4. Report each estimand's estimate, precision and sensitivity analyses (TARGET items 13–14).

### 4.5 Elaboration points that change practice
- Avoid the terms "emulated trial" or "emulated randomised trial", which readers may mistake for a real RCT (TARGET item 1a).
- Report specification and emulation side by side; a protocol-mapping table is suggested (templates online) but not required (TARGET items 6–7; Discussion).
- Define the estimand separately for each causal contrast, with its own assumptions, analysis plan and sensitivity analyses (TARGET items 6g–h, 7g–h).
- Describe what "usual care" or "non-initiation" means, and give the grace period and allowable discontinuation reasons (TARGET item 6b).
- Report how competing events enter each contrast (TARGET items 6f, 7f).
- For treatment vs no action, state how time zero was chosen in each group (all, first, or random eligible time) (TARGET item 7d).
- With sequential trials or cloning, give unique individuals and total person-trials/clones in the flow diagram; report baseline data pooled at time zero and by strategy when arms become distinguishable (TARGET items 8–9).
- Report censoring counts by reason and strategy (TARGET item 10).
- Sensitivity analyses may include negative outcome or population controls and quantitative bias analysis, with a rationale for each bias probed (TARGET item 7h(ii)).
- Give software name, version and packages (TARGET item 7h(i)).
- Report both absolute and relative effects with precision; for time-to-event outcomes give absolute risks over time (TARGET items 12–13).
- Following the framework correctly should remove design-related biases (immortal time, selection after treatment start), leaving confounding, measurement error and missing data as the main concerns (TARGET, Introduction).

---

## 5. Quick appraisal screen for a claimed target trial emulation *[inferred synthesis of sections 1–4]*
1. Is a protocol table given for both specification and emulation? If not, the question may be undefined (TARGET items 6–7; Hernán 2016).
2. Do eligibility, assignment and start of follow-up coincide at time zero? Misalignment means immortal time or selection bias (Hernán 2016; TARGET item 7d).
3. Are initiators compared, not prevalent users? (Hernán 2016).
4. Is the exposure an intervention, or is a plausible intervention X named? If not, the effect is ill defined (H&R 2026 §3.6).
5. For per-protocol claims: are time-varying confounders handled with g-methods, and are protocol-allowed stops left uncensored? (H&R 2026 §22.5).
6. With grace periods or cloning: is an ITT claimed anyway? (It should not be) (Hernán 2016; H&R 2026 §22.4).
7. Is residual confounding probed with negative controls, reversed trials or bias analysis? (Hernán 2016; TARGET item 7h(ii)).

## 6. CERBOT – a worked route from question to analysis plan

Source: Zhang Y, Thamer M, Kshirsagar O, Hernán MA. *Developing an Interactive Online Guide to Support the Use of Causal Inference Methods in Comparative Effectiveness Research.* PCORI; 2020 (NCBI Bookshelf NBK609111), and the CERBOT tool's Resources page (http://cerbot.org/resources). Own words; the site states "no reproduction", so methods notes are paraphrased and links given instead. The site's module pages need an account and were not read.

### 6.1 Idea
- Causal inference from observational data takes two steps: write the protocol of the trial you would run (the target trial), then emulate it with the data you have (CERBOT, Background).
- Any comparative-effectiveness question can be written as a target trial; if one cannot be written, the question is ill-defined (CERBOT, Content development). This matches What If §3.6 (above).
- CERBOT is a design and method-choice aid, not analysis software: it produces a downloadable protocol and analysis plan (CERBOT, Results).

### 6.2 The five modules as a worksheet
Each module asks for three things side by side: **specification** (the ideal trial), **emulation** (how the data approximate it) and **concerns** (feasibility gaps). The loop repeats until the concerns are resolved or the question is revised – e.g. a criterion the data cannot measure is dropped and the target population redefined (CERBOT, Results).

| Module | Specify (target trial) | Emulate (data) | Typical concern |
|--------|------------------------|----------------|-----------------|
| 1 Eligibility | Who could enrol at time zero | Codes, labs and look-back windows that identify them | A criterion not recorded (e.g. a lab value missing) |
| 2 Outcomes | Outcome, how and when ascertained | Codes, registry linkage, validation | Misclassification, ascertainment differing by arm |
| 3 Follow-up | Start (time zero), end, censoring rules | Same dates in the data | Informative loss to follow-up → triggers a time-varying censoring variable in module 5 |
| 4 Treatment strategies | Point or sustained; static or dynamic; grace period | Dispensing or administration records | Strategies not distinguishable in the data; dose not recorded |
| 5 Causal contrast and adjustment | ITT or per-protocol; baseline and time-varying confounders | Measured confounders and their timing | Unmeasured confounding; confounders affected by past treatment |

Use this worksheet with the user in `identify` mode: fill the three columns per module, list the concerns, then run the method selector in `SKILL.md`.

### 6.3 Method choice (CERBOT Fig. 2, seven questions)
The `SKILL.md` method selector follows this tree. In short: point strategies with an instrument → IV; point strategies without one → standard or advanced methods both acceptable. Sustained strategies, ITT → any valid method. Sustained strategies, per-protocol, with treatment–confounder feedback → g-methods or doubly robust only; without feedback → any method. Then, for every path: informative loss to follow-up → add IPW for censoring; grace period → cloning with artificial censoring and weighting (no ITT analogue then); outcome type sets the model (logistic, linear, survival) (CERBOT, Fig. 2 and Results).

### 6.4 The research circle
CERBOT builds the protocol with a team – clinicians, patients, payers, methodologists – each module carrying a discussion thread; patients' priorities shape eligibility, strategies and outcomes (CERBOT, Results). For a thesis or grant this maps to PPI input on the target-trial table *[inferred]*.

### 6.5 Limits the authors name
Few worked case studies, especially for complex dynamic strategies; no real-world evaluation of the tool; users still need deeper reading for each method (CERBOT, Discussion). DAGs were planned but not built in – draw them separately (`causal-identification.md`).

### 6.6 Methods and software (CERBOT Resources, updated)
CERBOT's notes, paraphrased; packages checked against current CRAN practice. Dead links on the site (UCLA ATS regression pages, old HSPH software paths) are replaced by the current home where known *[updated]*.

| Method | When CERBOT suggests it | R (current) | Key reading |
|--------|------------------------|-------------|-------------|
| Stratification, matching, regression | Point interventions with measured confounding; often enough | `stats::glm`, `MatchIt`, `optmatch`, `Matching` | Stuart 2010, *Stat Sci* (matching review) |
| Propensity scores | Balance many baseline covariates: (1) model treatment, (2) match, stratify or weight, (3) check balance, (4) estimate | `MatchIt`, `WeightIt`, `cobalt` (balance), `twang`, `CBPS` | Austin 2011, *Multivariate Behav Res* |
| Instrumental variables | Large or unknown unmeasured confounding; point treatment; 2SLS most common | `ivreg`, `AER::ivreg`; MR: `TwoSampleMR`, `MendelianRandomization` | Baiocchi, Cheng & Small 2014, *Stat Med* |
| IPW of marginal structural models | Sustained strategies, per-protocol, treatment–confounder feedback | `ipw`, `WeightIt` (longitudinal), `survey` for robust SEs | Hernán, Brumback & Robins 2000; Cole & Hernán 2008 |
| Parametric g-formula | Dynamic strategies, continuous treatments (dose), per-protocol effects | `gfoRmula` (R port of the HSPH GFORMULA SAS macro) | Naimi, Cole & Kennedy 2017, *IJE* |
| Doubly robust estimation | Protect against misspecifying one of two models | `drgee`, `AIPW`, `WeightIt` + outcome model | Funk et al. 2011, *AJE* |
| TMLE and machine learning | Efficient semi-parametric estimation; point (`tmle`) or longitudinal (`ltmle`) | `tmle`, `ltmle`, `lmtp`, `SuperLearner` | Petersen et al. 2014, *J Causal Inference* |

Stata and SAS equivalents are listed on the CERBOT Resources page; the HSPH CAUSALab software page (https://causalab.sph.harvard.edu/software/) now hosts the GFORMULA macros *[updated]*.

## 7. Practical design rules (kept from the former `epi-research/references/study-designs.md` section)
- **New-user design**: enrol at treatment initiation, not prevalent users – avoids depletion of susceptibles and lets confounders be measured before exposure.
- **Active comparator**: compare with a clinically similar alternative rather than "no treatment" to reduce healthy-user bias and confounding by indication.
- **Grace period**: pre-specify it; too wide mixes strategies, too narrow creates immortal time. With a grace period use clone–censor–weight, not exclusion of non-adherers.
- **Sustained v. point**: a sustained strategy needs time-varying weights or the g-formula; a point treatment at baseline does not.
- **Sensitivity**: vary the grace period and adjustment set; report covariate balance, weight distribution and an E-value or negative control.
- **R**: `TrialEmulation` (sequential trials with IPW; see its vignette); manual route with `survival` + `WeightIt`/`ipw`.
