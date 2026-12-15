---
title: "[spec] VOW Problems: Classification and Routing"
aliases: []
up:
  - "[vowl_spec_02.en](vowl_spec_02.en.md)"
tags:
  - layer/spec
  - lang/en
originated: 2026-12-13
updated: 2026-12-15
status: "draft"
---

# [spec] VOW Problems: Classification and Routing

> `Status: Draft` | `Updated: 2026-12-15`

Goal: Construct a Universal Problem Classifier & Workflow Router that enables practitioners to rapidly locate the corresponding problem framework and solving boundaries based on their available given conditions.

Written to record thoughts and for practical use.

---

## Requires

### (1) [vowl_spec_02.en](vowl_spec_02.en.md)

- Automatic inheritance of low-level bit traits (`Bit-level Mixin Traits`) and sub-type decompression rules (`Sub-a / Sub-b`) for the 3+1-bit mask and sub-type discriminators (`has_o` / `has_Omega`)
- Semantic anchors (`[B-<slot>-<state>]`), validation precedence pipeline (`Validation Pipeline`), distortion attribution, and circuit-breaker mechanisms of the seven independent boundary tests
- Slot mutual-exclusion principle, multi-step trace container $\mathrm{Trace}(\Omega)$, fold rule $F$, and execution constraints for `Bundling`

---

## System positioning

The following describes a Universal Problem Classifier & Workflow Router governed by formal specification constraints.

### (1) Goals

- Complete Problem Classification & Routing: via $2^4 - 1 = 15$ complete types and `has_o` sub-type routing, rapidly map ambiguous problems in any domain to a unique known/unknown combination (30 fine-grained execution paths in total) and directly assign corresponding solving constraints (e.g., whether to converge via `Parsimony` or accept solving only up to observational blind-spot equivalence classes).
- Maintainability & Extensibility: protect the application layer from frequent low-level changes through top-level semantic compression (merging baseline space $\Omega$ with readout $o$, and encapsulating sequence details via `[Single-step]` / `[Multi-step]` dual tags). All low-level constraints and extension switches are centralized in the `Shared mechanics` inheritance section of `Type Internals` ([vowl_spec_02.en](vowl_spec_02.en.md)), preventing modifications from propagating across the 15 types.
- Actionable Human Workflow: serve as a mistake-proofing operating manual: inventory known slots and `has_o` status to match an entry (obtaining the full routing signature) $\rightarrow$ determine `[Single-step]` or `[Multi-step]` scale (deciding whether `Bundling` or fold rule $F$ is required) $\rightarrow$ consult the boundary test semantic anchors (`[B-<slot>-<state>]`) of `Type Internals` in the inspection order of "baseline ($\Omega$) first, operands ($V_0/V_1$) second, operator ($W$) third" to eliminate ill-posed problems and apply solving constraints $\rightarrow$ strictly enforce the "rewrite closure guardrail" and "baseline migration isolation" (preventing criterion substitution or self-deception during problem solving).
- Cross-Domain Transfer: abstracting away concrete domain ontologies facilitates transferring mature solutions from Domain A to Domain B.

### (2) Non-goals

- Domain-Agnostic (provides no domain-specific concrete algorithms): this system specifies that "`[1, 1, 0 | 0]` requires introducing `Parsimony` to resolve operator $W$ non-uniqueness," but does not prescribe "whether to implement L1 Regularization or Dropout in machine learning"—concrete algorithms must be supplied by domain experts.
- Externalized Sequence Orchestration (contains no built-in outer sequence orchestration logic): when a problem enters the `[Multi-step]` "dynamic orchestration" mode (determining the next strategy based on prior step results), this system defines single-step state transitions and safety guardrails, while the cross-step decision strategy (`Policy / Planner`) itself is delegated to external sequence orchestration (human decision-makers or outer agents) without mixing into single-step specifications.
- Modeling-Agnostic (does not automatically formalize real-world problems): translating ambiguous real-world scenarios into the $(V_0, \Omega, W, V_1)$ quadruple and determining whether each slot is `1` or `0` (problem boxing) belongs to the user's upfront modeling responsibility; if upfront inputs are misaligned, the system can only yield formally consistent deductions based on those erroneous inputs.

## Core notation

This layer adopts the $(V_0, \Omega, W, V_1)$ quadruple:

- $V_0$: the item prior to observation or interaction (initial state / input structure).
- $\Omega$: the measurement criteria and concrete readouts recording observation results.
- $W$: the observation means, detection instrument, or intervention process (acting operator).
- $V_1$: the item state after observation or interaction (terminal state / evolutionary outcome).

*(Note: This layer merges the low-level baseline space $\Omega$ and concrete readout $o \in \Omega$ into $\Omega$; see [vowl_spec_02.en](vowl_spec_02.en.md) for full formal notation and expansion rules).*

## Formalization

```mermaid
flowchart TB
    Input["Ambiguous Real-World Problem"] --> Boxing["Problem Boxing<br/>Quadruple (V₀, Ω, W, V₁)"]
    
    subgraph Mask["3+1-Bit Explicit Information Mask [V₀, Ω, W | V₁]"]
        direction LR
        Triad["System Core Triad [V₀, Ω, W]<br/>Determines Core Unknowns k ∈ {0, 1, 2, 3}"]
        TermBit["Terminal State Bifurcation Bit | V₁<br/>0: Open-ended Deduction / Degenerate Measurement<br/>1: Retrospective Tracing / Goal-driven"]
    end

    Boxing --> Mask
    Mask --> BaseTypes["2⁴ - 1 = 15 Complete Base Problem Types<br/>(Excluding [0, 0, 0 | 0] Null Problem)"]

    BaseTypes --> CheckO{"Top-Level Omega Bit State?"}
    CheckO -->|"Omega = 1<br/>Target Constraints Locked"| DiscO["Discriminator: has_o"]
    CheckO -->|"Omega = 0<br/>Readout / Baseline to Be Solved"| DiscOmega["Discriminator: has_Omega"]

    DiscO -->|"has_o = 1"| SubA1["Sub-a (First Title Term)<br/>Instance Alignment / Backward Inference"]
    DiscO -->|"has_o = 0"| SubB1["Sub-b (Second Title Term)<br/>Normative Design / Screening / Audit"]
    DiscOmega -->|"has_Omega = 1"| SubA0["Sub-a (First Title Term)<br/>Fixed-Scale Calibration Solving"]
    DiscOmega -->|"has_Omega = 0"| SubB0["Sub-b (Second Title Term)<br/>Prior-Free Exploration / Baseline Establishment"]

```

```mermaid
flowchart LR
    Start(["Start: Inventory Given Conditions"]) --> Step1["1. Problem Boxing & Routing<br/>Obtain 15-Type Signature + Sub-a/b"]
    Step1 --> Step2{"2. Determine Execution Scale"}
    
    Step2 -->|"Single-step"| Exec["Enter Solving Execution"]
    Step2 -->|"Multi-step (Static chain)"| Fold["Apply Fold Rule F<br/>Compress into Single Macro-Operation"] --> Exec
    Step2 -->|"Multi-step (Dynamic orchestration)"| Planner["Delegate to Outer Policy / Planner<br/>Dynamically Adjust Strategy W_t Across Steps"] --> Exec

    subgraph Guardrails["Mandatory Execution Guardrails (Engine-Backed by vowl_spec_02)"]
        direction TB
        Order["Inspection Order: Baseline (Ω) → Operands (V) → Operator (W)"]
        Closure["Rewrite Closure Guardrail: Rewriting W* Must Not Pollute Original Ω"]
        NoTamper["Anti-Self-Referential Line: Strictly Prohibit Mutating Ω On the Fly"]
    end

    Exec --- Guardrails
    Exec --> CheckCriteria{"Active Criteria Ω Found<br/>Inapplicable Mid-Execution?"}
    CheckCriteria -->|"No (Criteria Valid)"| Done(["Output Valid Solution / Equivalence Class"])
    CheckCriteria -->|"Yes (Anomaly Triggered)"| Abort["Immediately Abort Current Workflow"]
    Abort --> Migrate["Outer Layer Initiates Independent Baseline Migration<br/>Strictly Isolate Old and New Records Trace(Ω')"]

```

### (1) Top-level interface compression (15-type completeness & semantic partitioning)

- **Merged notation**: serving as a problem classification index, this layer merges "baseline slot $\Omega$" and "concrete readout $o$" into a single top-level `Omega` bit, governed by operational role partitioning to prevent state overlap:
  - **`Omega = 1` (Target constraints locked / Baseline given)**: baseline space $\Omega$ is explicitly supplied as a rigid prior boundary condition governing the problem (differentiated internally via `has_o` into instance alignment with concrete readouts vs. normative design, screening, or auditing under fixed criteria).
  - **`Omega = 0` (Target constraints unlocked / Readout or baseline to be solved)**: concrete readout $o$ is an unknown target to be measured/predicted, or baseline space $\Omega$ itself is undetermined and must be constructed (differentiated internally via `has_Omega` into fixed-scale solving vs. prior-free baseline establishment).
- **Complete classification domain**: excluding the all-zero null problem `[0, 0, 0 | 0]`, this constitutes $2^4 - 1 = 15$ complete base types, expanding orthogonally via sub-type discriminators into $15 \times 2 = 30$ distinct routing paths.

### (2) Internal type decompression (`Sub-a / Sub-b` sub-type routing)

- **Routing signature**: at implementation time, the system combines the 4-bit mask with the corresponding sub-type discriminator (`has_o` $\in \{0, 1\}$ when `Omega = 1`; `has_Omega` $\in \{0, 1\}$ when `Omega = 0`) to form a complete signature (`[V_0, Omega, W | V_1] + has_o/has_Omega`), strictly distinguishing baseline slot $\Omega$ from concrete readout $o$ at the lower layer ([vowl_spec_02.en](vowl_spec_02.en.md)).
- **`Sub-a` routing (discriminator = `1`)**: corresponds strictly to the **first term** of each type title (`has_o = 1`: instance alignment / backward inference with concrete readouts; `has_Omega = 1`: fixed-scale solving under a pre-supplied baseline framework), automatically mounting the corresponding low-level constraints and boundary tests.
- **`Sub-b` routing (discriminator = `0`)**: corresponds strictly to the **second term** of each type title (`has_o = 0`: normative design, screening, or post-hoc audit under fixed baseline criteria; `has_Omega = 0`: prior-free exploration or baseline establishment without pre-supplied criteria), automatically mounting the corresponding low-level constraints and boundary tests.

### (3) Input boxing guardrails (Problem boxing mistake-proofing principles)

- **Tool mutual exclusion under test**: when using tool $W$ to inspect or modify another rule/operator $W_\ast$, the operator under test $W_\ast$ must be placed into the $V_0$ slot and must not be double-counted into the active probe $W$ slot (preventing bit-mask misclassification).
- **Pure observational degenerate reduction**: if no substantive state change occurs after the operation (pure measurement / degenerate state), the trailing `| V_1` bit is uniformly set to `0`.
- **Evolutionary prediction exception**: only when "all conditions are known and future evolutionary state is to be predicted" is the trailing bit set to `0` as a target to be solved; if all conditions are known and no state change occurs after the operation, it is reduced at runtime to the alias `[1, 1, 1 | 0]_deg`.

### (4) Scale boundaries (`[Single-step]` vs. `[Multi-step]`)

- **`[Single-step]`**: a single observation or state intervention.
- **`[Multi-step]` (Static chain)**: a pre-scheduled composite process that can be treated as a single macro-operation and directly mapped to this table via sequence reduction and fold rule ($F$) (jointly corresponding with `[Single-step]` to the low-level `[Static chain]` mechanism in [vowl_spec_02.en](vowl_spec_02.en.md)).
- **`[Multi-step]` (Dynamic orchestration)**: a composite process that adjusts the next $W$ based on prior step outcomes, belonging to external sequence orchestration (corresponding to the low-level `[Dynamic orchestration]` mechanism) and composed by chaining multiple types from this table in sequence.

### (5) Anti-self-referential and isolation guardrails (Human guardrails)

- **Strict prohibition of dynamic tampering**: during the solving process of any problem type, practitioners are strictly prohibited from altering the active evaluation baseline $\Omega$ on the fly to manufacture ideal readouts (guarding against self-referential bleed `[B-SEQ-SELF]`).
- **Explicit baseline migration**: if existing criteria are genuinely found inapplicable, the current workflow must be interrupted, and an independent "baseline migration" must be explicitly initiated by the outer layer with strict isolation of old and new records.

### (6) Solving and inspection guardrails (Workflow governance)

- **Inspection precedence order**: prior to solving or executing any single-step or multi-step transition, practitioners must inspect slot validity in the strict order of **baseline ($\Omega$) first $\rightarrow$ operands ($V_0 / V_1$) second $\rightarrow$ operator ($W$) third**, aligning with the low-level `Validation precedence pipeline` in [vowl_spec_02.en](vowl_spec_02.en.md) to eliminate ill-posed problems before computation.
- **Rewrite closure guardrail**: whenever an operator $W_\ast$ is placed as an operand in $V_0$ and rewritten into $V_1 = W_\ast'$, modifications must remain strictly closed within $W_\ast$ and continue targeting the original baseline $\Omega$ without altering evaluation criteria.
- **Underdetermination convergence (`Parsimony` & `Faithfulness`)**: when `W = 0` introduces operator functional overlap ($\approx_{\mathcal{V}_J}$), practitioners must introduce an externally supplied `Parsimony` criterion (cost/complexity order) to select a minimal candidate operator; when `V_0 = 0` introduces observational blind spots ($\sim_{\mathcal{W}_I}$), solving converges only up to blind-spot equivalence classes unless `Faithfulness` or expanded probes are supplied.

---

## Problem Classification & Routing

Routing encoding specification at this layer: `[V_0, Omega, W | V_1]` (3+1-bit explicit information mask, serving directly as the unique identifier for each type).

- First three bits `[V_0, Omega, W]` (system core triad): determine problem dimensionality and count of unknowns (corresponding to `Core unknowns = k` in the headings below, tallying the number of `0`s on the left, ranging over $k \in \{0, 1, 2, 3\}$).
- Fourth bit `| V_1` (terminal state bit): serves as a conditional bifurcation indicator, distinguishing whether the type belongs to "open-ended deduction / pending execution (`0`)" or "retrospective tracing of existing results / goal-driven (`1`)".

Bit state definitions:

- `1`: explicitly supplied at the input interface (Given)
- `0`: not supplied at the input interface (Not Given—encompassing "target to be solved" or "reduced via degenerate readout conditions," with specific dispatching handled by the underlying [vowl_spec_02.en](vowl_spec_02.en.md))
- Sub-type discriminator (`has_o` when `Omega = 1`; `has_Omega` when `Omega = 0`): after selecting the main type, routes to the **first term (`Sub-a`, discriminator = `1`)** or **second term (`Sub-b`, discriminator = `0`)** of each type's title according to the decompression rules in `Formalization` Section (2) and `Shared mechanics` Section (2.1) of [vowl_spec_02.en](vowl_spec_02.en.md).

### (1) Core unknowns = $0$

- `[1, 1, 1 | 1]` Verification execution / Full-trace audit
  Archived unit-test pass reports `[Single-step]`; complete clinical medical records `[Multi-step]`; reinforcement learning experience replay trajectories `[Multi-step]`.
- `[1, 1, 1 | 0]` External readout inference / Forward state prediction
  Inferring internal state from dashboard readouts `[Single-step]`; evaluating unknown organ side effects after drug efficacy `[Multi-step]`; inspecting organizational exhaustion behind high-pressure performance `[Multi-step]`; predicting environmental state transitions `[Single-step]`.

### (2) Core unknowns = $1$

- `[1, 0, 1 | 0]` Forward observation / Baseline establishment
  Physical health checkup `[Single-step]`; cartographic surveying `[Multi-step]`; water heavy-metal testing `[Single-step]`.
- `[1, 0, 1 | 1]` Fixed-scale cost calculation / New-metric impact evaluation
  Thermodynamic work and heat dissipation calculation `[Single-step]`; evaluating external market impact of corporate transformation `[Multi-step]`; establishing a time-cost metric for a learning journey `[Multi-step]`.
- `[1, 1, 0 | 0]` Mechanism induction / Probe design
  Inducing physical/chemical mechanisms from experimental data `[Single-step]`; inferring inner thoughts from behavior `[Multi-step]`; supervised machine learning (`Supervised Learning`) `[Multi-step]`.
- `[1, 1, 0 | 1]` Intervention attribution / Path derivation
  Clinical treatment retrospective `[Multi-step]`; chemical reaction pathway derivation `[Multi-step]`; corporate organizational transformation attribution `[Multi-step]`.
- `[0, 1, 1 | 0]` Inverse classification / Screening funnel
  Hiring interviews `[Multi-step]`; single-assay molecular target screening `[Single-step]`; single-transaction financial risk scoring `[Single-step]`.
- `[0, 1, 1 | 1]` Origin tracing / Forensic reconstruction
  Cybersecurity forensics and intrusion tracing `[Multi-step]`; ancestral gene sequence reconstruction `[Multi-step]`; early psychological trauma tracing `[Multi-step]`.

### (3) Core unknowns = $2$

- `[1, 0, 0 | 0]` Criterion-guided exploration / Prior-free open exploration
  Screening anomalies against established health checkup indicators `[Single-step]`; exploratory data analysis (`EDA`) `[Multi-step]`; unsupervised learning `[Multi-step]`; probing fundamental properties of novel materials `[Multi-step]`.
- `[1, 0, 0 | 1]` Criterion-guided difference attribution / Prior-free evolutionary reconstruction
  Codebase version diff analysis (`Git Diff`) `[Single-step]`; deducing geological transition history `[Multi-step]`; personal long-term growth retrospective `[Multi-step]`.
- `[0, 1, 0 | 0]` Black-box inversion / Blind-test decoding
  Black-box reverse engineering `[Multi-step]`; deciphering ancient scripts `[Multi-step]`; initial triage of system anomaly alerts `[Single-step]`.
- `[0, 1, 0 | 1]` Emergency readout tracing / Pure-remnant puzzle solving
  Bidirectional diagnosis of emergency monitor readouts and patient status `[Multi-step]`; solving archaeological sites and pure-remnant puzzles `[Multi-step]`; analyzing competitor current status and founding background `[Multi-step]`.
- `[0, 0, 1 | 0]` Bound-scale blank template / Unbound abstract rule suspension
  Blank assessment scales `[Single-step]`; uninstantiated mathematical formulas `[Single-step]`; static syntax linter without bound domain rules (`Linter`) `[Single-step]`.
- `[0, 0, 1 | 1]` Reverse-engineering origin / Singularity backward tracing
  Backward inference from residual supply-chain inventory `[Single-step]`; Big Bang singularity backward tracing `[Multi-step]`; crime-scene reconstruction `[Multi-step]`.

### (4) Core unknowns = $3$

- `[0, 0, 0 | 1]` Normative vision construction / Descriptive pure-remnant observation
  Vision-driven zero-to-one startup building `[Multi-step]`; observing unknown deep-space celestial remnants `[Single-step]`; project initiation for deciphering prehistoric artifacts `[Single-step]`.

---

## Notation and terminology

This section serves as the normative terminology index (Single Source of Truth) for the top-level classification and workflow routing layer; all naming, translations, and references shall adhere to it and remain consistent with [vowl_spec_01.en](vowl_spec_01.en.md) and [vowl_spec_02.en](vowl_spec_02.en.md). Foundational transition notation is defined in `Core notation` above.

### (1) Core slots and top-level compression

- **Target / Baseline / Operator slot** ($V_0, V_1$ / $\Omega$ / $W$): the functional slots distinguishing items solely by role and operational rules; at the top level, baseline space $\Omega$ and concrete readout $o \in \Omega$ are merged into $\Omega$ (Core notation, Formalization Section (1)).
- **Readout** ($o = \mathrm{obs}(W, V_0) \in \Omega$): the concrete evaluation output written into the baseline slot $\Omega$ during a single-step transition, decompressed from top-level $\Omega$ at implementation time (System positioning Section (1), Formalization Section (2)).
- **Degenerate readout** ($\langle W, V_0 \rangle \to o$): the single-output shorthand form used when a transition satisfies either an identity update ($V_1 = V_0$) or scoped relative indistinguishability ($V_1 \sim_{\mathcal{W}_I} V_0$), mapping to trailing bit `| V_1 = 0` (Formalization Section (3), Problem Classification & Routing).

### (2) Classification masks, routing, and bit traits

- **4-bit information mask** (`[V_0, Omega, W | V_1]`): the 3+1-bit explicit information mask serving as the unique identifier for the $2^4 - 1 = 15$ complete problem types, composed of the system core triad `[V_0, Omega, W]` and the terminal state bifurcation bit `| V_1` (Problem Classification & Routing).
- **Sub-type discriminator** (`has_o` / `has_Omega` $\in \{0, 1\}$): the auxiliary boolean bit combined with the 4-bit mask to form the full routing signature, determining decompression into `Sub-a` (`1`, first term of type title) or `Sub-b` (`0`, second term of type title) (Formalization Section (2), Problem Classification & Routing).
- **Bit-level mixin traits** (`[T-<slot>:<0|1>]`): low-level operational behaviors and boundary sensitivities automatically inherited by each problem type based on its 4-bit mask values (Requires Section (1), System positioning Section (1)).
- **Runtime degenerate alias** (`[1, 1, 1 | 0]_deg`): the runtime reduction alias applied when all core conditions are known (`[1, 1, 1]`) and pure observation produces no substantive state change, distinguishing it from forward state evolution prediction (`[1, 1, 1 | 0]`) (Formalization Section (3)).

### (3) Scale boundaries and sequence mechanisms

- **Scale boundaries** (`[Single-step]` vs. `[Multi-step]`): top-level execution scale tags distinguishing single observations/interventions from composite processes (Formalization Section (4)).
- **Static chain** (`[Static chain]`): a pre-ordered static operator sequence $\vec{W} = (W_1, \dots, W_k)$ producing trace container $\tau = [o_1, \dots, o_k] \in \mathrm{Trace}(\Omega)$ and compressed via parameterized fold rule $F : \mathrm{Trace}(\Omega) \to \Omega$, treated as a single macro-operation at the top level (Formalization Section (4)).
- **Dynamic orchestration** (`[Dynamic orchestration]`): external sequence orchestration that dynamically selects or synthesizes subsequent operators $W_t$ based on prior readouts $o_{t-1}$, composed by chaining multiple problem types across steps (System positioning Section (2), Formalization Section (4)).

### (4) Guardrails, boundary anchors, and distortion attribution

- **Input boxing guardrails** (Problem boxing): upfront modeling rules ensuring accurate slot assignment—specifically enforcing mutual exclusion when an operand operator $W_\ast$ is placed into $V_0$ for testing/rewriting, and standardizing trailing `| V_1` bit encoding (System positioning Section (2), Formalization Section (3)).
- **Boundary test anchors** (`[B-<slot>-<state>]`): the 9 semantic anchors (8 anomaly attribution anchors and 1 minimal valid baseline anchor `[B-O-MIN]`) evaluated via the Validation Precedence Pipeline to guarantee unique distortion attribution and circuit breaking (Requires Section (1), System positioning Section (1)).
- **Rewrite closure guardrail**: the protective constraint enforcing that when an operator $W_\ast$ placed in $V_0$ is rewritten to $V_1 = W_\ast'$, modifications remain strictly closed within $W_\ast$ and still target the original $\Omega$ (System positioning Section (1)).
- **Self-referential bleed** (`[B-SEQ-SELF]`): the prohibited layer-violation phenomenon wherein solving or auditing attempts to mutate the active outer baseline $\Omega$, $(n, r)$-scale, or fold rule $F$ on the fly to manufacture ideal readouts (Formalization Section (5), Non-normative appendix Section (1)).
- **Baseline migration isolation**: the mandatory protocol requiring an outer-layer interruption and initiation of an independent trace container $\mathrm{Trace}(\Omega')$ whenever active criteria $\Omega$ must be replaced, prohibiting silent concatenation of historical records (System positioning Section (1), Formalization Section (5), Non-normative appendix Section (1)).
- **Bundling**: the out-of-step operation packaging multiple outputs or composite configurations into a single $V$-slot occupant without guaranteeing lossless invertibility or implicitly embedding fold rule $F$ (Requires Section (1), System positioning Section (1)).
- **Parsimony / Faithfulness**: external convergence criteria required to resolve underdetermination when core slots are unknown—specifically, `Parsimony` introduces a cost order over candidate operator family $\mathcal{W}_I$ to resolve operator functional overlap ($W \approx_{\mathcal{V}_J} W'$) when `W = 0`, while `Faithfulness` (or probe expansion) resolves observational blind spots ($\sim_{\mathcal{W}_I}$) when `V_0 = 0` (System positioning Section (1), Formalization Section (6)).

---

## Non-normative appendix

The following illustrates application directions and is non-normative.

### (1) Examples and use cases

**AI Agent and Autonomous Workflow Guardrails (`Agentic Guardrail & Router`)**

- **Application scenario**: prevents large language models (LLMs) or autonomous agents from suffering "goal hallucination," guessing blindly under underdetermined states, or altering evaluation criteria to game KPIs (`Reward Hacking`) during task execution.
- **Workflow mapping**: upon receiving a task, the Agent first boxes the problem into a `[V_0, Omega, W | V_1] + has_o` signature $\rightarrow$ checks whether evaluation metric $\Omega$ possesses decidability according to the validation precedence pipeline (eliminating `[B-O-PARA]` and `[B-O-TRIV]`) $\rightarrow$ if routed into an underdetermined type such as `[0, 1, 0 | 0]`, forces the Agent to output functional equivalence classes or activate `Parsimony` to select minimal hypotheses, while prohibiting the Agent from relaxing acceptance criteria mid-execution via the `[B-SEQ-SELF]` guardrail.

**Cross-Domain Scientific Research and Engineering Debugging (`Meta-Methodology for R&D`)**

- **Application scenario**: helps researchers rapidly identify a problem's information-theoretic limits and valid resolution mechanisms at project initiation or early debugging, avoiding futile pursuit of single-point exact origin tracing below irreversibility depth $r$.
- **Workflow mapping**: for instance, when confronting an unknown system crash or archaeological remnant (`[0, 1, 0 | 1] + has_o=0`), the researcher immediately recognizes from underlying constraints that pure passive backward inference is unsolvable, and consequently activates "role-reversal active probing"—temporarily assigning current state $V_1$ into input slot $V_0'$ and applying auxiliary test probes $W_{\text{aux}}$ to obtain new readouts that narrow observational blind spots $\sim_{\mathcal{W}_I}$.

**Enterprise Decision-Making and Organizational Anti-Drift Checklist (`Organizational Anti-Drift Checklist`)**

- **Application scenario**: applied to project initiation, business model exploration (such as lean startups), and post-hoc retrospectives to eliminate organizational inertia where "overly permissive criteria make any outcome count as success" or "metrics get altered whenever a project stumbles."
- **Workflow mapping**: when exploring a new business from scratch (`[0, 0, 0 | 1] + has_o=0`), teams are required to first establish a baseline $\Omega$ with clear discriminative power (crossing the `[B-O-MIN]` binary threshold) within a dynamic orchestration loop; if KPIs genuinely require adjustment mid-project, the "baseline migration isolation principle" must be invoked to sever the current evaluation stream and initiate an independent trace container $\mathrm{Trace}(\Omega')$, strictly prohibiting silent application of new criteria to historical data.

### (2) 15 Problem Types

- `[Y, Y, Y | Y]`: all conditions and outcomes are laid out in full; verify whether the entire process is compliant and error-free.
- `[Y, Y, Y | N]`: given current status, criteria, and means, deduce what unexpected cascading changes will result after execution.
- `[Y, N, Y | N]`: measure the item at hand with existing tools to obtain objective data or establish evaluation criteria (pure readout).
- `[Y, N, Y | Y]`: the item has indeed changed from A to B; retroactively measure the cost incurred or impact generated by this change.
- `[Y, Y, N | N]`: given raw inputs and standard answers, infer what hidden rules or instruments are operating in between.
- `[Y, Y, N | Y]`: given clear before-and-after state changes and outcomes, identify which key action triggered the change.
- `[N, Y, Y | N]`: armed with criteria and screening tools, filter out qualifying items from an unknown candidate pool.
- `[N, Y, Y | Y]`: given outcomes, criteria, and acting mechanisms, trace backward along the timeline to the earliest origin.
- `[Y, N, N | N]`: possessing only raw materials with neither preset criteria nor specific tools, freely mine underlying patterns first.
- `[Y, N, N | Y]`: given origin and terminal states, deduce what evolution and differences occurred during the interval.
- `[N, Y, N | N]`: knowing neither input sources nor internal structure, decipher the black box purely from external output signals.
- `[N, Y, N | Y]`: confronted with scattered data, infer what the starting point was and what transpired.
- `[N, N, Y | N]`: holding only a ruler or a set of rules, not yet applied to measure any concrete item.
- `[N, N, Y | Y]`: given operating laws and final state, calculate all the way back to the initial origin or critical state.
- `[N, N, N | Y]`: current status, criteria, and methods are all absent; build from scratch relying solely on an end vision or isolated remnants at hand.
