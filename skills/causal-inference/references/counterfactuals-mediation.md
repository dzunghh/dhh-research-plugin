# Counterfactuals, Attribution and Mediation

Synthesises Pearl & Mackenzie, *The Book of Why* (2018) Ch.8–9; Hernán & Robins, *What If* (2020)
TP 22.1–22.2; and Didelez & Evans APTS notes §3.4, 7. Own words; cited per claim. Items marked
*[general knowledge]* are standard practice not stated in these sources.

**Contents**: A cross-source synthesis (estimands, assumptions, practice) · B Pearl on counterfactuals
(SCMs, PN/PS, attribution, ETT) · C Pearl on mediation (CDE/NDE/NIE, mediation formula, case studies) · D What If 2026 Ch. 23 (critique and defence of natural effects, separable effects)

## A. Synthesis – which mediation estimand, under which assumptions

| Estimand | Definition (potential outcomes) | Rung / world | Identifiable by experiment? | Extra assumptions |
|---|---|---|---|---|
| Total effect | E[Y(1)] − E[Y(0)] | Rung 2, single world | Yes | Usual exchangeability, positivity, consistency |
| Controlled direct effect CDE(m) | E[Y(1, m)] − E[Y(0, m)] | Rung 2, single world | Yes – a joint strategy on (A, M) (H&R TP 22.1) | Exchangeability for A *and* for M given (A, L); varies with m (Pearl Ch.9) |
| Natural direct effect NDE | E[Y(1, M(0))] − E[Y(0, M(0))] | Rung 3, cross-world | **No experiment, even in principle** (H&R TP 22.2; APTS Ch.7) | Plus no M–Y confounder affected by A, and cross-world independence Y(a, m) ⫫ M(a*) given L |
| Natural indirect effect NIE | E[Y(1, M(1))] − E[Y(1, M(0))] | Rung 3, cross-world | No | As NDE |
| Principal-stratum direct effect | Effect of A among those whose M is unaffected by A | Cross-stratum | No – strata unidentified | Strata often tiny; coarsening M to enlarge them erodes relevance (H&R TP 22.2) |
| Separable / interventional effects | Effects of separately intervenable components of A, or of a randomised draw of M | Single world | In principle | Need a substantive decomposition of A (APTS §3.4; Stensrud et al.) |

Key points:
- **Decomposition** (APTS §3.4): TE = NDE + NIE when each is defined with the reference levels above;
  in the linear Baron–Kenny case NDE = β (A → Y) and NIE = αγ (A → M × M → Y). Outside linear models
  without interaction, products and differences of coefficients are wrong, and the identity holds only
  with matched reference levels – Pearl writes it as TE = NDE(0→1) − NIE(1→0) (Pearl Ch.9).
- **The Mediation Fallacy** (Pearl Ch.9): *conditioning* on M is not *holding M fixed*. Under M–Y
  confounding it opens a collider path A → M ← U → Y. The tourniquet study is the clinical example.
- **Time-varying view** (H&R TP 22.1): a CDE is just a sustained joint strategy, so it can be estimated
  with g-methods (`time-varying-g-methods.md`), even when L is affected by A – natural effects cannot.
- **Practice** *[general knowledge]*: report the TE first; prefer the CDE or interventional analogues
  when an M–Y confounder is affected by A; run sensitivity analyses for M–Y confounding. R: `CMAverse`,
  `regmedint`, `medflex`, `mediation`; Stata `med4way`, `paramed`.

## B. Counterfactuals (Pearl Ch.8)

- **Roots** (Pearl Ch.8):
  - Thucydides' tsunami at Orobiae is a "but-for" judgement.
  - Abraham's bargaining over Sodom explores a dose–response threshold.
  - Hume (1748) gave two definitions, regularity and counterfactual.
  - Lewis (1973) evaluated counterfactuals in the "closest possible world". In an SCM, closeness means the minimal surgery on a shared model.
- **Potential outcomes** (Pearl Ch.8):
  - Neyman (1923) introduced them; Rubin (1974 onwards) popularised them.
  - Y_x(u) is defined for an individual.
  - Holland's "fundamental problem of causal inference" frames causal inference as missing data. Pearl rejects that framing.
- **Salary example** (Pearl Ch.8):
  - Model: ED → EX → S and ED → S.
  - Matching on experience is wrong because experience is a **mediator** of education; a degree costs years of experience.
  - Regression imputes Alice's college-degree salary as $85,000.
  - The SCM's three steps give $76,000:
    1. **Abduction**: infer Alice's U terms from her observed data.
    2. **Action**: set education to college.
    3. **Prediction**: recompute experience, then salary.
- **First law of causal inference**: Y_x(u) = Y_{M_x}(u). A counterfactual is computed in the surgically modified model (Pearl Ch.8).
- **Rubin's assumptions**: SUTVA, consistency (a theorem in an SCM) and **ignorability**. Ignorability is equivalent to exchangeability and nearly impossible to judge directly. With a diagram, X is ignorable given Z if Z satisfies the back-door criterion and contains no descendant of X; in the salary example, experience fails because it descends from education (Pearl Ch.8).
- Joffe (2010) noted that ignorability is often assumed because it licenses the available methods. A diagram is testable through d-separation; a list of ignorability statements is not. Rubin's view is that diagrams do not aid inference (quoted from Imbens & Rubin 2013 in the notes) (Pearl Ch.8).
- **SCM vs Bayesian network**: an SCM attaches a response function Y = f(parents, U_Y) to each node, which is what makes counterfactuals computable. A causal Bayesian network supports only interventions. Linear SEMs cannot represent thresholds or interactions; SCMs can (Pearl Ch.8).
- **But-for causation and the law** (Pearl Ch.8):
  - **Probability of necessity**: PN = P(Y_{X=0} = 0 | X=1, Y=1). Example: Joe blocks a fire exit and Judy dies – would she have lived otherwise?
  - Hindsight about the actual outcome changes the estimate, for instance by revealing how strong the fire was.
  - The civil standard "preponderance of evidence" suggests PN > 0.5. [v1's "RR > 2" rule is not stated in the main text; it is cited only in the bibliography and has been removed.]
- **Probability of sufficiency**: PS = P(Y_{X=1} = 1 | X=0, Y=0) (Pearl Ch.8).
  - Pearl proposes PS as a formal reading of the law's vague **proximate cause**. In the "falling piano" case, the shooter's PS for the death is tiny.
  - Firing squad: each soldier has PS = 1 and PN = 0.
  - Match and oxygen: both have high PN, but only the match has high PS, which fits our intuition of blame. Kahneman & Tversky found people "undo" rare events and their own actions.
  - The notes credit Tian & Pearl (2000) for the PN/PS/PNS treatment.
- **Climate attribution** (Pearl Ch.8):
  - Allen & Stott (2004) on the 2003 European heat wave: "very likely" that over half the risk was attributable to human influence, meaning a 90% chance that FAR > 50%.
  - **FAR equals PN** when there is no confounding (greenhouse gases are a root node) and **monotonicity** holds (emissions never protect against heat waves).
  - Hannart computed PN ≈ 0.9 but PS ≈ 0.0072 for that year, and PS ≈ 80% for a comparable heat wave within 200 years.
  - The conflicting studies of Russia's 2010 heat wave probably used PN and PS respectively.
  - Climate models supply counterfactuals in silico. They are credible but unvalidated over century timescales.
- **ETT (effect of treatment on the treated)**: a counterfactual quantity that can matter more than the ACE when treatment uptake is selective. Shpitser gave complete conditions for when it can be estimated (Pearl Ch.8). ETT is also the formal core of machine "intent" reasoning (Pearl Ch.10).

## C. Mediation (Pearl Ch.9)

- **Why mechanisms matter: scurvy** (Pearl Ch.9):
  - Lind (1747) showed citrus prevents scurvy, but the assumed mediator was *acidity*.
  - The navy switched to West Indian limes, with about a quarter of the vitamin C, and boiled the juice. Polar expeditions (1875–1912), including Scott's, then suffered scurvy.
  - Fresh meat appeared protective (the notes explain that polar bear liver contains vitamin C), which led doctors to blame tainted tinned meat.
  - The true mediator, vitamin C, was confirmed by Szent-Györgyi around 1930.
- **Barbara Burks (1926)** drew a mediator diagram for nature vs nurture, possibly independently of Wright. She estimated about 35% of IQ variation as inherited. She warned against conditioning on variables caused by the factors under study *or by unmeasured causes* of them. That is an early graphical statement of collider bias and M-bias (Pearl Ch.9).
- **Berkeley admissions (1973)** (Pearl Ch.9):
  - 44% of men vs 35% of women were admitted overall, yet departments favoured women. Women applied to harder departments.
  - Bickel and Hammel stratified by department. Discrimination in law is a counterfactual *direct* effect (Carson v. Bethlehem Steel), so under the simple diagram their analysis was right.
  - **Kruskal's objection**: an unmeasured department–outcome confounder (state of residence) makes department a collider. Conditioning on it opens a spurious path, and his constructed example of blatant discrimination reproduced the same data.
- **The Mediation Fallacy**: *conditioning* on a mediator instead of *holding it constant*. It is harmless only without mediator–outcome confounding. Fisher made this mistake in 1936 (Pearl Ch.9).
- **Corollary**: local fairness everywhere implies global fairness – a sure-thing principle for direct effects (Pearl Ch.9).
- **Controlled direct effect**: CDE(m) = P(Y | do(X=1), do(M=m)) − P(Y | do(X=0), do(M=m)). It is a rung-2 quantity and depends on m. For Berkeley it would mean forcing everyone to apply to history, which is unrealistic (Pearl Ch.9).
- **Natural direct effect (NDE)**: change X while M takes the value it would have *naturally* taken under X=0 – for example, randomise the sex reported on applications while applicants choose their own department. It is cross-world, rung 3 (Pearl Ch.9).
- **Natural indirect effect (NIE)**: hold X=0 but set M to the value it would take under X=1. It has no controlled version (Pearl Ch.9).
  - **Daisy the dog**: co-author Dana Mackenzie's house-training improved while foster kittens were present.
  - Was the cause the "pack" (a direct effect) or the crating and supervision the kittens required (an indirect effect)?
  - The test – supervise as if kittens were present, but with no kittens – is an NIE-style experiment. The result was inconclusive.
- **Additivity fails outside linear models** (Pearl Ch.9):
  - Enzyme catalyst example: the total effect is positive while the direct and indirect effects are both zero.
  - Threshold job-offer example: CDE(0) = 0 but CDE(2) = 1.
  - The general identity is **Total effect = NDE(0→1) − NIE(1→0)**, a *subtraction* involving the reverse-transition NIE. "TE = DE + IE" holds only in "Linear Wonderland".
- **Baron & Kenny (1986)**: product-of-coefficients and difference-of-coefficients methods. They are correct only for linear models without interaction. Kenny later added "causal mediation analysis" (2014) (Pearl Ch.9).
- **Mediation formula**, assuming no confounding as in the simple Berkeley DAG (Pearl Ch.9):
  - NIE = Σ_m [P(M=m | X=1) − P(M=m | X=0)] × P(Y=1 | X=0, M=m). This is the effect of X on M times the effect of M on Y, recast nonparametrically.
  - The NDE formula is analogous.
  - It distinguishes the share of the effect *explained by* mediation from the share *owed to* mediation, which coincide in linear models.
- **History**: Robins & Greenland (1992) described natural effects in words but judged them unestimable because they are cross-world. Pearl (UAI 2001) gave the formula. Publications on mediation analysis took off after 2004 (Pearl Ch.9).
- **Case studies** (Pearl Ch.9):
  - **Algebra for All** (Chicago 1997; Guanglei Hong).
    - Once improving K–8 intake was controlled for, there was no net gain.
    - The direct effect was about +2.7 points, but a mediator – the classroom environment, measured as median peer skill – had an indirect effect of about −2.3.
    - Baron–Kenny missed the indirect effect, probably because of interaction.
    - The 2003 "Double-Dose Algebra" policy restored the environment and worked.
  - **Smoking gene** (rs16969968, "Mr. Big", 2008).
    - Two copies of the risk variant (about 1 in 9 people) carry about 77% higher lung-cancer risk, vs more than 10-fold risk for smoking itself.
    - VanderWeele, using Christiani's case–control data: the indirect effect through cigarettes per day was only 1–3%, about one extra cigarette a day. The gene's effect appeared only in smokers, so CDE(0) ≈ 0 and NDE > 0.
    - This is a textbook **interaction**.
    - Bierut's caveat: inhalation depth was not measured.
    - Fisher was right that such a gene exists, but as a confounder it is far too weak to explain smoking's effect (Cornfield's argument).
  - **Tourniquets** (Kragh 2015, Iraq and Afghanistan). Even after stratifying by injury severity, survival was no better with tourniquets.
    - Only patients who *reached hospital* were sampled, which conditions on the mediator "pre-admission survival", so the study estimated only the direct effect (≈ 0).
    - The likely benefit – getting the casualty to hospital alive – is an indirect effect that the data cannot show.


## D. What If 2026, Ch. 23 – causal mediation (book pp. 323–331)

All pages read. Running example: trial of smoking cessation A, hypertension at 6 months M, myocardial infarction at 1 year Y (H&R 2026 §23.1).

### Framing
- Mediation is treated as a special case of time-varying treatment: two variables (treatment and mediator) at different times. The chapter's framework rests on hypothetical interventions mappable to a target trial, which, unlike pure direct/total indirect effects, allows empirical verification (H&R 2026 Ch. 23 intro).

### 23.1 Mediation under attack
- Pure direct effect (PDE) = E[Y^{a=1,M^{a=0}}] − E[Y^{a=0,M^{a=0}}]; total indirect effect (TIE) = E[Y^{a=1,M^{a=1}}] − E[Y^{a=1,M^{a=0}}]; they sum to the total effect by consistency. Pearl calls them natural direct/indirect effects (H&R 2026 §23.1).
- Both are *cross-world*: E[Y^{a=1,M^{a=0}}] needs an outcome under a=1 with the mediator value from a world where a=0 – never jointly observable in one person (H&R 2026 §23.1).
- With no unmeasured M–Y common causes, the mediation formula Σ_m E[Y | A=1, M=m] Pr[M=m | A=0] identifies it – but only if the DAG is an NPSEM-IE, which assumes cross-world independence of Y^{a=1,m} and M^{a=0} (H&R 2026 §23.1; Technical Point 23.1).
- That independence cannot be verified by any experiment randomising A and M, singly or jointly; under the book's default FFRCISTG model the PDE and TIE are not point identified, only sharply bounded (Robins & Richardson 2010) (H&R 2026 §23.1).
- Hence policy makers may see the PDE as lacking public-health relevance: it corresponds to no intervention (H&R 2026 §23.1). Rare exception: a crossover trial could identify a cross-world quantity (H&R 2026 §23.1, margin).

### 23.2 The defence
- Advocates tell an interventional story: nicotine-free cigarettes. If (i) nicotine affects heart disease only through hypertension and (ii) non-nicotine components do not affect hypertension, then E[Y^{a=1,M^{a=0}}] equals the risk if all smokers switched to nicotine-free cigarettes (H&R 2026 §23.2; Pearl 2001 made a similar argument).
- This decomposes A into separable components N (affects M, not Y) and O (affects Y, not M), each in principle separately intervenable; FFRCISTG DAG with deterministic A→N, A→O (Figure 23.2) (H&R 2026 §23.2).
- Under that story the g-formula for E[Y^{n=0,o=1}] *is* the mediation formula, even though positivity fails in the observed data (no one has N=0, O=1) – positivity is sufficient but not necessary for identification (H&R 2026 Technical Point 23.2).
- For an NPSEM-IE believer the story adds no identification, only meaning; for an FFRCISTG believer it supplies both meaning and identification (H&R 2026 §23.2).
- Separable direct effect of N = E[Y^{n=1,o=1}] − E[Y^{n=0,o=1}], a controlled direct effect for the component, equal to the TIE; the analogous O contrast equals the PDE (H&R 2026 §23.2).

### 23.3 Empirically verifiable mediation
- The story is refutable: a future three-arm trial (quit; standard cigarettes; nicotine-free) checks whether the nicotine-free arm's mean matches the mediation formula from the earlier trial (H&R 2026 §23.3).
- A mismatch means at least one of: N affects Y directly; O affects M; an unmeasured M–Y common cause exists. Within-trial checks localise it: O–M association given N=0 refutes (ii); N–Y association within M and O points to (i) or confounding; an eight-arm trial also intervening on M separates those (H&R 2026 §23.3; Fine Point 23.1).
- After refutation, NPSEM-IE advocates may still equate the PDE with the mediation formula but lose its policy justification; FFRCISTG advocates simply learn the nicotine-free effect from the new trial (H&R 2026 §23.3).
- Not every A can be split into components making the mediation formula hold; otherwise the PDE would always be identified, contradicting the sharp bounds (H&R 2026 §23.3).

### 23.4 Interventionist (separable effects) theory
- Developed by Robins & Richardson (2010), extended by Robins, Richardson & Shpitser (2022); applied to survival, competing risks and interference (H&R 2026 §23.4, margin).
- Reframes mediation as effects of interventions on substantively meaningful separable components of A, checkable in a six-arm future trial; arms sharing a treatment must have equal means (Stensrud et al. 2021) (H&R 2026 §23.4).
- Components: (1) hypothesise separable components with separate contributions; (2) identifying assumptions are testable in future trials; (3) no well-defined intervention on M is needed; (4) better dialogue with subject experts; (5) identifying g-formula equals the mediation formula, but the effect refers to component interventions (H&R 2026 §23.4).
- Fine Point 23.2: if M itself is not intervenable, M may be a surrogate for an unknown true mediator H; PDE and controlled direct effects based on M are then meaningless, but separable effects remain defined (H&R 2026 §23.4).
- Technical Point 23.3: path-specific effects via a front-door structure can be given an interventionist reading (BMI reported to a prescriber vs BMI used for referral), and the front-door formula then follows from the g-formula (H&R 2026 §23.4).
- Caveat: absent trials of the mediator or components, every mediation estimate is observational, needing adjustment for treatment–outcome *and* mediator–outcome confounders – assumptions more heroic than non-mediation analyses (H&R 2026 §23.4). A measured M–Y common cause that is a child of N and O raises further issues (H&R 2026 §23.4, margin).

### Practical guidance for choosing a mediation estimand *[inferred from Ch. 23 and §22.1 cross-references]*
1. Ask first whether the mediator is intervenable. If yes and the decision concerns fixing M, use a controlled direct effect (no cross-world assumption).
2. If the policy question is about modifying the treatment (e.g. a nicotine-free product), state the separable components N and O and target separable effects; write the future multi-arm trial that would test them.
3. Use natural (pure/total) effects only if you accept NPSEM-IE cross-world independence – say so explicitly, and give the interventional story that gives them meaning.
4. Whatever the estimand, list and adjust for A–Y, M–Y and A–M confounders, and treat any M–Y confounder affected by A as a red flag.
5. Report the decomposition's assumptions as falsifiable claims, and prefer sensitivity analysis or bounds when identification is doubtful.
