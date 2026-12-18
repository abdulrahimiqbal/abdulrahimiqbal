# Rahim Iqbal

Background in product management; now building products for recursive
self-improvement (RSI) to solve AI research problems. I also
[advise labs and R&D teams](https://rahimiqbal.com/advising) on RSI loops,
verification harnesses, and research products.

- Website: [rahimiqbal.com](https://rahimiqbal.com)
- X: [@ariqbalkhan](https://x.com/ariqbalkhan)
- Substack: [rahimiqbal.substack.com](https://rahimiqbal.substack.com)
- LinkedIn: [in/rahiim-iqbal](https://www.linkedin.com/in/rahiim-iqbal/)
- Email: [ariqbal@mun.ca](mailto:ariqbal@mun.ca)

## Products and work

- **[`OpenAtoms`](https://github.com/abdulrahimiqbal/OpenAtoms)**:
  reproducibility layer for inspectable experiment traces in AI-driven science
  ([verification record](https://github.com/abdulrahimiqbal/OpenAtoms/blob/main/docs/VERIFICATION-2026-09-08.md),
  [pytest workflow](https://github.com/abdulrahimiqbal/OpenAtoms/actions/workflows/pytest.yml),
  [first-five-minutes trace](https://github.com/abdulrahimiqbal/OpenAtoms/blob/main/examples/first_five_minutes.py)).
- **[`aristotle_new_orchestrator`](https://github.com/abdulrahimiqbal/aristotle_new_orchestrator)**:
  LLM-driven Lean/Aristotle campaign orchestrator with per-campaign workspaces
  and Mathlib templates
  ([sample Erdős #44 campaign](https://github.com/abdulrahimiqbal/aristotle_new_orchestrator/blob/main/docs/sample_campaign_erdos_44.md)).
- **[`claim-checking-trace-lab`](https://github.com/abdulrahimiqbal/claim-checking-trace-lab)**:
  small public traces mapping generated scientific claims to deterministic
  checks, failed assumptions, repairs, and proof boundaries.
- **[Self-Evolving ARC Model](https://rahimiqbal.com/projects/self-evolving-arc-model)**:
  Darwinian exploration with a Feynman knowledge layer; went from under 5% to
  21.43% on an ARC-AGI subset
  ([thread](https://x.com/ariqbalkhan/status/1967396291060891719)).
- **[`arab-rlvr`](https://github.com/abdulrahimiqbal/arab-rlvr)**: procedural
  Arabic RLVR environment (Z3, Lean 4.36, Ar-IFEval) with a 6-way
  RFT/GRPO/model-soup post-training ablation.
- **[Rolu Labs](https://rolulabs.xyz/)** (Oct 2024–present): 0-to-1 product
  building and forward-deployed engineering —
  [Mechanical Evidence Engine](https://rolulabs.xyz/case-studies/mechanical-evidence-engine)
  ([Hacker Cottage demo](https://www.hackercottage.com/builders#rahim-iqbal))
  and a
  [World ID rewards marketplace](https://rolulabs.xyz/case-studies/rolu-rewards-marketplace)
  that reached 250,000+ users and 201,637 peak daily token transactions
  ([Dune chart and demo](https://rolulabs.xyz/case-studies/rolu-rewards-marketplace#results)).
- **Amazon** (Jun 2021–Oct 2024): Product Manager (Web3, Aug 2022–Oct 2024) and
  Operations Manager I, running launch operations for Amazon Robotics facilities
  (`YOW3`, `YHM1`, `DET3`).
- **Voyager Labs** (Sep 2020–Feb 2021): Startup Program Manager; assembled
  engineers, physicists, and postdoctoral fellows for a quantum-computing
  project.
- **Tesla** (Feb–Dec 2020): Core Automation Vision PM in Fremont; shipped
  supply-chain vision automation (estimated $3M annual savings) and
  production-line inspection for the Model Y launch
  ([case study](https://rahimiqbal.com/case-studies/tesla-vision-automation)).

## Research and verified results

- **[`teorth/optimizationproblems`](https://github.com/teorth/optimizationproblems)**:
  [21 merged PRs](https://github.com/teorth/optimizationproblems/pulls?q=is%3Apr+author%3Aabdulrahimiqbal+is%3Amerged)
  (Dec 5–13, 2026) — 20 bound improvements across 18 constants plus
  [#734](https://github.com/teorth/optimizationproblems/pull/734) (moving proof
  links into the public artifact repo
  [`verified-world-records`](https://github.com/abdulrahimiqbal/verified-world-records),
  with standalone Lean 4 / zero-float verifiers and `SHA256SUMS.txt`). Catalog
  entries carry `*` pending independent peer review; four (`10c`, `13b`, `73a`,
  `101a`) were subsequently tightened further by other contributors.
  - **PFR / Marton (`18a`)**: lower bound `1.46601 -> 2*` in zero-Mathlib Lean 4
    ([#616](https://github.com/teorth/optimizationproblems/pull/616), audit by
    [`willk30`](https://github.com/teorth/optimizationproblems/pull/616#issuecomment-7607987739));
    upper bound `<= 4.986800651*`
    ([#676](https://github.com/teorth/optimizationproblems/pull/676),
    superseding self-closed
    [#674](https://github.com/teorth/optimizationproblems/pull/674)).
  - **Erdős K₄ Ramsey multiplicity (`89a`)**: `<= 0.0301388356*`
    ([#558](https://github.com/teorth/optimizationproblems/pull/558), exact
    replays by
    [`willk30`](https://github.com/teorth/optimizationproblems/pull/558#issuecomment-7450871003)
    and
    [`JeetuSK0808`](https://github.com/teorth/optimizationproblems/pull/558#issuecomment-7452734703)).
  - **Diagonal Ramsey / Erdős #77 (`17a`)**: `<= 3.7589*`
    ([#749](https://github.com/teorth/optimizationproblems/pull/749), replay and
    scope note by
    [`fortunto2`](https://github.com/teorth/optimizationproblems/pull/749#issuecomment-7674076752)).
  - **Random 3-SAT (`52a`)**: `>= 711/200 = 3.555*`
    ([#748](https://github.com/teorth/optimizationproblems/pull/748)).
  - **KLS (`20c`)**: `< 5.8989*`
    ([#750](https://github.com/teorth/optimizationproblems/pull/750), replay
    [#894](https://github.com/teorth/optimizationproblems/pull/894)).
  - **Stanley–Wilf `Av(1324)` (`30a`)**: `10.4561* <= C_30 < 13.12447*`
    ([#752](https://github.com/teorth/optimizationproblems/pull/752)).
  - **Martinet (`87a`) & real sum-product (`84b`)**: `C_87 <= 770.643156*`
    ([#683](https://github.com/teorth/optimizationproblems/pull/683), replay
    [#896](https://github.com/teorth/optimizationproblems/pull/896)) feeding
    `C_84b <= 1.94573*`
    ([#684](https://github.com/teorth/optimizationproblems/pull/684), tightening
    [#619](https://github.com/teorth/optimizationproblems/pull/619); replay
    [#897](https://github.com/teorth/optimizationproblems/pull/897)).
  - **Other merged bounds**: Ihara `A(2)` `33a`
    ([#699](https://github.com/teorth/optimizationproblems/pull/699), replay
    [#900](https://github.com/teorth/optimizationproblems/pull/900)), Erdős #757
    `5b` ([#706](https://github.com/teorth/optimizationproblems/pull/706)),
    Levine's hat game `99a`
    ([#675](https://github.com/teorth/optimizationproblems/pull/675)), distinct
    covering systems `90a`
    ([#679](https://github.com/teorth/optimizationproblems/pull/679)), Katz–Tao
    `3b` ([#663](https://github.com/teorth/optimizationproblems/pull/663)),
    binary edit distance `91a`
    ([#617](https://github.com/teorth/optimizationproblems/pull/617)), plus
    since-tightened bounds on `10c`
    ([#640](https://github.com/teorth/optimizationproblems/pull/640)), `13b`
    ([#751](https://github.com/teorth/optimizationproblems/pull/751)), `73a`
    ([#707](https://github.com/teorth/optimizationproblems/pull/707)), and
    `101a` ([#673](https://github.com/teorth/optimizationproblems/pull/673)).
- **[`erdos338-bounded-by-order`](https://github.com/abdulrahimiqbal/erdos338-bounded-by-order)**:
  Lean 4 + Mathlib proof of Erdős #338 (`bounded_by_order`) and HHP (2007)
  Conjecture 1 (7,175 lines, zero `sorry`, standard axioms only; open PR
  [`formal-conjectures#10456`](https://github.com/google-deepmind/formal-conjectures/pull/10456)).
- **[`jsp-000755-erdos910`](https://github.com/abdulrahimiqbal/jsp-000755-erdos910)**:
  Lean 4 + Mathlib formalization of Erdős #910 / M. E. Rudin (1958)
  (`JSP-000755`; open PRs
  [`formal-conjectures#10475`](https://github.com/google-deepmind/formal-conjectures/pull/10475)
  and
  [`TheJustinSunPrize/awards#5812`](https://github.com/TheJustinSunPrize/awards/pull/5812)).
- **Other open Lean contributions**: [`teorth/IEANTN`](https://github.com/teorth/IEANTN)
  PRs [#383](https://github.com/teorth/IEANTN/pull/383),
  [#385](https://github.com/teorth/IEANTN/pull/385),
  [#386](https://github.com/teorth/IEANTN/pull/386);
  [`teorth/equational_theories`](https://github.com/teorth/equational_theories)
  issues [#1542](https://github.com/teorth/equational_theories/issues/1542) and
  [#1546](https://github.com/teorth/equational_theories/issues/1546) (countably
  infinite magma models in standalone zero-Mathlib Lean 4).
- **[`geometry-of-adaptation`](https://abdulrahimiqbal.github.io/geometry-of-adaptation/)**:
  empirical study across 124M–1.54B LLMs with 93/93 SHA-256 verified artifacts
  and 21 logged dead ends
  ([repo](https://github.com/abdulrahimiqbal/geometry-of-adaptation)).
- **[`KerrFormalization`](https://github.com/abdulrahimiqbal/KerrFormalization)**:
  Schwarzschild and Kerr geometry in Lean 4 with an explicit proof-status
  boundary
  ([`PROOF_STATUS.md`](https://github.com/abdulrahimiqbal/KerrFormalization/blob/main/PROOF_STATUS.md),
  [Kerr Problems contribution record](https://kerrproblems.com/contributors/rahim-iqbal)).

## Writing and community

- [Stop Fumbling Conjectures](https://rahimiqbal.substack.com/p/stop-fumbling-conjectures) (March 2026)
- [Finding What's Missing: Why LLMs are actually useful for Hardware Security](https://rahimiqbal.substack.com/p/finding-whats-missing-why-llms-are) (February 2026)
- [The Verification Bottleneck: Why Better LLMs Will Give Us Better Brain-Computer Interfaces](https://rahimiqbal.substack.com/p/the-verification-bottleneck-why-better) (February 2026)
- Co-host of Ottawa's AGIV Builders Shipyard sessions ([Luma](https://luma.com/user/usr-I8E2CSJm0NNj5D4), [community](https://rahimiqbal.com/community))
