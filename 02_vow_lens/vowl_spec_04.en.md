---
title: "[spec] VOW Problems: Type Transition Graph"
aliases: []
up:
  - "[vowl_spec_02.en](vowl_spec_02.en.md)"
  - "[vowl_spec_03.en](vowl_spec_03.en.md)"
tags:
  - layer/spec
  - lang/en
originated: 2026-12-15
updated: 2026-12-15
status: "draft"
---

# [spec] VOW Problems: Type Transition Graph

> `Status: Draft` | `Updated: 2026-12-15`

Goal: Define the valid state transition rules, terminal boundaries, and closed-loop guardrails across the 15 mask types (30 fine-grained execution paths) during multi-step solving, dynamic role reassignment, or anomaly-driven recomputation, serving as the state-machine blueprint for the external Sequence Orchestrator (Control Plane).

Written to record thoughts and for practical use.

---

## Requires

### (1) [vowl_spec_02.en](vowl_spec_02.en.md)

- 3+1-bit mask `[V_0, Omega, W | V_1]` and sub-type discriminator truth rules (`has_o` when `Omega = 1`; `has_Omega` when `Omega = 0`, `Shared mechanics` Section (2.1))
- Anomaly attribution anchors (`[B-*-*]`) of the seven independent boundary tests and the `Validation precedence pipeline` (`Boundary tests` Section (1))
- Slot mutual-exclusion principle, trace container $\mathrm{Trace}(\Omega)$, and baseline migration isolation principles (`Shared mechanics` Sections (2.2)–(2.4))

### (2) [vowl_spec_03.en](vowl_spec_03.en.md)

- Top-level problem boxing rules, execution scale boundaries (`[Single-step]` vs. `[Multi-step]`), and external sequence orchestration (`Dynamic orchestration`) interface boundaries

---

## System positioning

Positioned directly above [vowl_spec_03.en](vowl_spec_03.en.md) and interfacing with the external decision-maker (`Policy / Planner`), this specification serves as the **Control Plane**, governing valid transitions and closed-loop recovery across the 15 mask types (30 fine-grained paths) during multi-step solving or fallback recomputation.

### (1) Goals

- **Bidirectional Transitions & Self-Loop Modeling**: formalize valid jump conditions for forward information accumulation (`0` $\to$ `1` resolving underdetermination), intra-type iterative refinement (`self` sub-type promotion and convergence), and falsification-driven reverse transitions (`1` $\to$ `0` fallback recomputation).
- **Anomaly-Driven Closed Loops (`[B-*-*]` Triggered)**: map boundary failures, rewrite out-of-bounds violations, or structural collapse to deterministic reduction, detour, or baseline migration paths, preventing blind brute-force retries.
- **Explicit Terminal & Parallel Branching Boundaries**: define legal absorbing states of the state machine (complete convergence, bounded equivalence-class convergence, and abort states) as well as isolation rules for parallel hypothesis branching.
- **Engineering-Ready Orchestration Blueprint**: provide a verifiable finite-state-machine skeleton for external sequence orchestrators, supporting multi-step planning and failure recovery.

### (2) Non-goals

- **Policy-Agnostic**: defines solely *which* transitions between types are legally permissible and their trigger conditions, without prescribing *which* path is optimal (delegated to the outer `Planner` or domain strategy).
- **Kernel-Preserving**: all single-step slot semantics and boundary evaluations remain strictly governed by [vowl_spec_02.en](vowl_spec_02.en.md); this layer handles only cross-step state transitions.
- **Framing-Agnostic**: acknowledges that carving chaotic reality into the $(V_0, \Omega, W, V_1)$ quadruple belongs to external semantic framing; this layer provides an explicit `Re-boxing` escape hatch rather than automating real-world modeling.

---

## Core notation

```mermaid
flowchart TB
    Start(["Framing & Boxing (vowl_spec_03)<br/>Initialize State S = ⟨M, d, Trace(Ω)⟩"]) --> K3

    subgraph Lattice["15-Type / 30-Path State Space (Stratified by Core Unknowns k)"]
        direction TB
        K3["<b>k = 3 (All-Core-Unknown)</b><br/>[0, 0, 0 | 1] (Sub-b / Sub-a)"]
        K2["<b>k = 2 (Dual-Core-Unknown)</b><br/>6 Base Types / 12 Paths"]
        K1["<b>k = 1 (Single-Core-Unknown)</b><br/>6 Base Types / 12 Paths"]
        K0["<b>k = 0 (All-Core-Given)</b><br/>[1, 1, 1 | 0] (Evolution) / [1, 1, 1 | 0]_deg / [1, 1, 1 | 1]"]

        K3 -->|"+ (0 → 1)<br/>Baseline / Probe Established"| K2
        K2 -->|"+ (0 → 1)<br/>Uncertainty Reduced"| K1
        K1 -->|"+ (0 → 1)<br/>Core Triad Locked"| K0

        K0 -.->|"- (1 → 0)<br/>Falsification / Invalidated"| K1
        K1 -.->|"- (1 → 0)<br/>Falsification / Invalidated"| K2
        K2 -.->|"- (1 → 0)<br/>Falsification / Invalidated"| K3

        K1 <-->|"detour<br/>Role-Reversal Probing / Rewrite"| K0
        K2 <-->|"detour<br/>Active Experimentation"| K1
    end

    Lattice -->|"self (d: 0 → 1 or Parsimony Loop)<br/>Intra-Type Refinement"| Lattice

    subgraph Absorbing["Legal Terminal / Absorbing States"]
        direction LR
        TermComp(["<b>Converged: Complete</b><br/>[1, 1, 1 | 1] or [1, 1, 1 | 0]_deg"])
        TermBound(["<b>Converged: Bounded</b><br/>Irreversible Limit r / Blind-Spot Class ~W_I"])
        TermAbort(["<b>Aborted</b><br/>Chaos Collapse / Oscillation Limit"])
    end

    K0 -->|"Empirical Verification Closed"| TermComp
    Lattice -->|"Theoretical Resolution Limit Reached"| TermBound
    Lattice -->|"Severe Anomaly / Retry > N_max"| TermAbort
    TermAbort ==>|"rebox (S_current → S_new)<br/>Re-frame Quadruple & Instantiate Fresh Graph"| Start

```

- **State Node** $S = \langle M, d, \mathrm{Trace}(\Omega) \rangle$: represents the complete execution state of the orchestrator at a given time slice, where $M = [V_0, \Omega, W \mid V_1]$ is the active 4-bit mask and $d \in \{\mathrm{has\_o}, \mathrm{has\_Omega}\}$ is the sub-type discriminator determined by the top-level `Omega` bit (`has_o` when `Omega = 1`; `has_Omega` when `Omega = 0`).
- $\xrightarrow{\text{self}}$ (**Intra-Type Self-Loop Edge**): preserves the active 4-bit mask $M$ while executing internal sub-type promotion (`Sub-b` $\to$ `Sub-a`, i.e., discriminator $d: 0 \to 1$), static-chain step progression, or `Parsimony`-guided candidate operator filtering under `[B-W-REDUND]`.
- $\xrightarrow{+}$ (**Forward Information Accumulation Edge**): decrements core unknown count $k$ (flipping a core bit from `0` $\to$ `1`) or closes forward state prediction into empirical verification (`[1, 1, 1 | 0]` $\to$ `[1, 1, 1 | 1]`), signifying information gain toward convergence.
- $\xrightarrow{-}$ (**Anomaly-Driven Reverse Transition Edge**): triggered by `[B-*-*]` anomaly anchors, flipping a core bit from `1` $\to$ `0` (invalidating prior assumptions, baselines, or operators) to force upstream reconstruction (strictly prohibited from degenerating into the null problem `[0, 0, 0 | 0]`).
- $\xrightarrow{\text{detour}}$ (**Role-Reversal Detour Edge**): temporarily reassigns functional slots (e.g., $V_1 \mapsto V_0'$ or $W_\ast \mapsto V_0$), detouring through another type to execute active probing or rewrite verification before returning to the primary problem.
- $\xrightarrow{\text{rebox}}$ (**Meta-Transition / Re-boxing Edge**): acknowledges upfront real-world framing error or irreversible physical chaos, permanently terminating the active state-machine instance to redefine $(V_0, \Omega, W, V_1)$ from scratch and instantiate a fresh transition graph.
- **Legal Terminal / Absorbing States**:
  - `Converged: Complete`: evolving problems converge to `[1, 1, 1 | 1]`; pure observational degenerate problems converge to runtime alias `[1, 1, 1 | 0]_deg`.
  - `Converged: Bounded`: constrained by irreversible depth $r$ or observational blind spots $\sim_{\mathcal{W}_I}$, the system confirms it has reached the theoretical resolution limit under available probes and legally terminates at an equivalence-class solution.
  - `Aborted`: triggered by `[B-V0-CHAOS]`, unrecoverable `[B-V1-CHAOS]`, or oscillation limits, forcing immediate termination toward `Re-boxing` or human intervention.

---

## Transition Taxonomy

### (1) Intra-Type Self-Loop Transitions ($\xrightarrow{\text{self}}$)

Preserves the active 4-bit mask $M$ while advancing internal resolution or convergence state within the same problem type:

#### (1.1) Sub-Type Promotion (`Sub-b` $\to$ `Sub-a`, $d: 0 \to 1$)

- **Trigger condition**: within `[*, 0, * | *] + has_Omega=0`, a valid baseline framework $\Omega$ satisfying `Decidability` and `Completeness` is constructed; or within `[*, 1, * | *] + has_o=0`, an initial concrete readout $o$ is acquired to anchor normative design/auditing.
- **Transition action**: promotes the internal discriminator from `0` to `1` (`Sub-b` $\to$ `Sub-a`) under the same mask $M$ to execute fixed-scale solving or instance alignment before graduating to core-bit upgrades.

#### (1.2) Operator Redundancy Convergence (`[B-W-REDUND]` Loop)

- **Trigger condition**: when `W = 0` triggers `[B-W-REDUND]` ($W \approx_{\mathcal{V}_J} W'$), direct promotion to `W = 1` is strictly blocked.
- **Transition action**: loops within the current node while expanding test operand family $\mathcal{V}_J$ or applying externally supplied `Parsimony` cost orders until candidate operator family $\mathcal{W}_I$ converges to a minimal sub-index $I' \subseteq I$.

---

### (2) Forward Information Accumulation Transitions ($\xrightarrow{+}$, `0` $\to$ `1`)

Represents progressive uncertainty elimination via observation, experimentation, or computation along core unknown count $k = 3 \to 2 \to 1 \to 0$ until reaching a legal terminal state (`Converged: Complete` or `Converged: Bounded`):

#### (2.1) Baseline Establishment Upgrade (`Omega: 0` $\to$ `1`)

- **Trigger condition**: after promoting to `[*, 0, * | *] + has_Omega=1` (`Sub-a`) and acquiring validated baseline $\Omega$ alongside reference readouts $o$, the baseline is locked as a rigid constraint for subsequent steps.
- **Transition action**: flips the `Omega` bit from `0` to `1` (e.g., `[0, 0, 0 | 1]` $\xrightarrow{+}$ `[0, 1, 0 | 1]`, or `[1, 0, 0 | 0]` $\xrightarrow{+}$ `[1, 1, 0 | 0]`).

#### (2.2) Operator Locking Upgrade (`W: 0` $\to$ `1`)

- **Trigger condition**: within `[*, *, 0 | *]`, a valid and converged operator $W$ is isolated via rule induction, path planning, or `Parsimony` filtering.
- **Transition action**: flips the `W` bit from `0` to `1` (e.g., `[1, 1, 0 | 0]` $\xrightarrow{+}$ `[1, 1, 1 | 0]_deg` for standard degenerate measurement, or `[1, 1, 0 | 1]` $\xrightarrow{+}$ `[1, 1, 1 | 0]` for forward state prediction).

#### (2.3) Origin Recovery Upgrade (`V_0: 0` $\to$ `1`)

- **Trigger condition**: within `[0, *, * | *]`, unique initial state $V_0$ is recovered via preimage solving, forensic tracing, or probe expansion $\mathcal{W}_I$ (breaking through blind spots $\sim_{\mathcal{W}_I}$).
- **Transition action**: flips the `V_0` bit from `0` to `1` (e.g., `[0, 1, 1 | 1]` $\xrightarrow{+}$ `[1, 1, 1 | 1]`, completing full-trace reconstruction).

#### (2.4) Evolutionary Terminal Verification Closure (`[1, 1, 1 | 0]` $\xrightarrow{+}$ `[1, 1, 1 | 1]`)

- **Trigger condition**: after forward-predicting terminal state $V_1$, the intervention is executed empirically and verified against expected readouts ($o_{\text{actual}} \simeq_n o_{\text{expected}}$), closing the evolutionary trajectory.

---

### (3) Role-Reversal Detour Transitions ($\xrightarrow{\text{detour}}$)

When dual underdetermination or irreversibility depth $r$ renders passive backward inference unsolvable, the orchestrator invokes dynamic role assignment ([vowl_spec_02.en](vowl_spec_02.en.md) `Shared mechanics` Section (2.2)) to temporarily reassign slots for active probing or rewrite verification:

#### (3.1) Active Probing Loop (Targeting `[0, 1, 0 | 1]` and `[0, 1, 1 | 1]`)

- **Outbound detour**: `[0, 1, 0 | 1]` $\xrightarrow{\text{detour}}$ `[1, 0, 1 | 0]` (or `[1, 1, 1 | 0]`). Temporarily assigns the observed terminal remnant $V_1$ into the input slot ($V_0' := V_1$) and applies auxiliary probe $W_{\text{aux}}$ to obtain new readouts $o_{\text{aux}}$.
- **Return edge**: upon acquiring $o_{\text{aux}}$ and narrowing observational blind spots $\sim_{\mathcal{W}_I}$, returns to `[0, 1, 0 | 1]` with tightened constraints (or directly promotes to `[0, 1, 1 | 1]` if $W$ is resolved).

#### (3.2) Reflexive Operator Inspection & Rewrite Detour

- **Pure evaluation detour**: when inspecting an existing operator $W_\ast$ without modifying its structure, assigns $V_0 := W_\ast$ (enforcing slot mutual exclusion) and detours through runtime degenerate alias `[1, 1, 1 | 0]_deg` (or `[1, 1, 1 | 1]` if expected test benchmarks are given).
- **Rewrite modification detour**: when modifying $W_\ast$ into $W_\ast'$, detours through `[1, 1, 1 | 0]` (or `[1, 1, 1 | 1]`), enforces the rewrite closure guardrail (`[B-W-CLOSURE]`), and reinstates $W_\ast'$ into the active $W$ slot upon passing validation.

---

### (4) Anomaly-Driven Reverse Transitions ($\xrightarrow{-}$, `1` $\to$ `0`)

Whenever runtime execution triggers an anomaly attribution anchor (`[B-*-*]`) in [vowl_spec_02.en](vowl_spec_02.en.md), brute-force solving in place is strictly prohibited; the orchestrator must execute a deterministic reverse transition or circuit break (any `1` $\to$ `0` transition that would yield the null problem `[0, 0, 0 | 0]` is strictly forbidden and automatically escalates to `Re-boxing`):

#### (4.1) Baseline Invalidation Reverse Transition (Triggered by `[B-O-TRIV]` or `[B-O-PARA]`)

- **Transition action**: forces the `Omega` bit from `1` down to `0` with `has_Omega = 0` (e.g., `[1, 1, 0 | 1]` $\xrightarrow{-}$ `[1, 0, 0 | 1] + has_Omega=0`).
- **Isolation constraint**: initiates outer baseline migration ($\Omega \to \Omega'$), severing $\mathrm{Trace}(\Omega)$ and instantiating an isolated $\mathrm{Trace}(\Omega')$ (`Shared mechanics` Section (2.4)).

#### (4.2) Operator Falsification / Missing Reverse Transition (Triggered by `[B-W-CLOSURE]` or `[B-W-MISS]`)

- **Transition action**: forces the `W` bit from `1` down to `0` (e.g., `[1, 1, 1 | 1]` $\xrightarrow{-}$ `[1, 1, 0 | 1]`), falling back to legal path synthesis or introducing an auxiliary intermediary via `Bundling`.

#### (4.3) System Collapse Reset Transition (Triggered by `[B-V1-CHAOS]`)

- **Transition action**: when intervention destroys terminal structure beyond irreversibility bound $r$, all backward-inference paths (`V_0 = 0` with `V_1 = 1`) abort immediately. If physical remnants remain structurally recognizable despite failing the original goal, the orchestrator discards the prior objective and reassigns the post-collapse state as a new origin ($V_0' := V_{1,\text{chaos}}$), resetting to `[1, 0, 0 | 0] + has_Omega=0` for post-mortem exploratory assessment; if physical structure itself degenerates into pure noise, escalates directly to `Re-boxing`.

#### (4.4) Sequence Limit Compression (Triggered by `[B-SEQ-INF]`)

- **Transition action**: preserves the active 4-bit mask $M$ while mounting parameterized fold rule $F : \mathrm{Trace}(\Omega) \to \Omega$ onto the trace container, compressing unbounded history into a single macro-readout (attributing all subsequent distortion strictly to $F$).

#### (4.5) Self-Referential Bleed Circuit Break (Triggered by `[B-SEQ-SELF]`)

- **Transition action**: immediately aborts and discards the illegal branch attempting on-the-fly baseline mutation, rolling back to the last valid state node. Any legitimate criterion change must follow Section (4.1) (`Omega: 1` $\to$ `0`) with strict trace isolation.

#### (4.6) Source Chaos Mandatory Escape (Triggered by `[B-V0-CHAOS]`)

- **Transition action**: because initial operand $V_0$ lacks recognizable structure, internal `1` $\to$ `0` reverse transitions are futile; forces an immediate jump to meta-transition `Re-boxing` to recalibrate sampling resolution $(n, r)$ or entity boundaries.

---

### (5) Meta-Transition: Re-boxing ($\xrightarrow{\text{rebox}}$)

Triggered when repeated graph failures indicate that upfront translation of real-world phenomena into the $(V_0, \Omega, W, V_1)$ quadruple was structurally misaligned:

#### (5.1) Trigger Conditions

- Two or more consecutive anomaly-driven reverse transitions (`1` $\to$ `0`) fail to stabilize a valid $\Omega$ or $W$.
- Discovery of inseparable strong coupling between items assigned to $W$ and $V_0$, violating functional slot independence.
- External orchestrator detects complete mismatch between configured scale bounds $(n, r)$ and actual domain dynamics.

#### (5.2) Execution Actions ($S_{\text{current}} \xrightarrow{\text{rebox}} S_{\text{new}}$)

- Permanently terminates and archives the current state-machine instance (tagged `Aborted: Framing Mismatch`).
- Returns to upfront modeling in [vowl_spec_03.en](vowl_spec_03.en.md) to redefine $(V_0, \Omega, W, V_1)$ boundaries and discriminator $d$, instantiating an independent transition graph.

---

## Orchestration Guardrails

```mermaid
flowchart TD
    Exec["Execute Active State Node S = ⟨M, d, Trace(Ω)⟩<br/>via Engine (vowl_spec_02)"] --> Check{"Runtime Execution Outcome?"}

    Check -->|"Valid Readout / Progress"| Update["Update Trace(Ω) & Advance<br/>(self / + / Terminal Convergence)"]
    
    Check -->|"[B-W-REDUND]<br/>Operator Overlap"| LoopRed["<b>Self Loop</b>: Retain Mask M<br/>Apply Parsimony / Expand V_J to Converge W"]
    
    Check -->|"[B-SEQ-INF]<br/>Step Limit k → ∞"| FoldSeq["<b>Compression</b>: Retain Mask M<br/>Mount Fold Rule F: Trace(Ω) → Ω"]

    Check -->|"[B-SEQ-SELF]<br/>Self-Referential Bleed"| Rollback["<b>Circuit Break</b>: Discard Illegal Branch<br/>Rollback to Last Valid State Node"]

    Check -->|"[B-O-TRIV] / [B-O-PARA]<br/>Baseline Invalid"| RevO["<b>Reverse (-)</b>: Flip Omega: 1 → 0 (has_Omega=0)<br/>Sever Trace(Ω) & Isolate New Trace(Ω')"]

    Check -->|"[B-W-CLOSURE] / [B-W-MISS]<br/>Operator Invalid / Missing"| RevW["<b>Reverse (-)</b>: Flip W: 1 → 0<br/>Fallback to Path Synthesis / Bundling"]

    Check -->|"[B-V0-CHAOS] / Unrecoverable [B-V1-CHAOS]<br/>or Null State [0,0,0|0]"| ForceRebox["<b>Escalate to Re-boxing</b><br/>Terminate Instance (Framing Mismatch)"]

    subgraph Guard["Orchestration Anti-Oscillation & Null Guard"]
        OscCheck{"Oscillation Count > N_max<br/>or Null Mask [0,0,0|0]?"}
        OscCheck -->|"No"| NextStep["Dispatch Next Valid State Node"]
        OscCheck -->|"Yes"| ForceRebox
    end

    LoopRed --> NextStep
    FoldSeq --> NextStep
    Rollback --> NextStep
    RevO --> OscCheck
    RevW --> OscCheck
    ForceRebox --> ReStart(["Return to vowl_spec_03<br/>Re-define (V₀, Ω, W, V₁)"])

```

1. **Anti-Oscillation Circuit Breaker**: the external orchestrator must maintain a state-transition ledger. If execution oscillates between the same pair of states (e.g., `[1, 1, 0 | 1]` $\xrightarrow{+}$ `[1, 1, 1 | 0]` $\xrightarrow{-}$ `[1, 1, 0 | 1]`) exceeding retry threshold $N_{\max}$, further retries are blocked and `Re-boxing` or human intervention is mandatory.
2. **Reverse-Transition History Isolation**: any reverse transition flipping `Omega: 1` $\to$ `0` constitutes a formal baseline migration governed by [vowl_spec_02.en](vowl_spec_02.en.md) `Shared mechanics` Section (2.4); conclusions derived under the invalidated baseline $\Omega$ must never be silently carried into $\mathrm{Trace}(\Omega')$.
3. **Parallel Hypothesis Branch Isolation**: when exploring competing hypotheses concurrently (e.g., branching multiple candidate baselines $\Omega_a, \Omega_b$ under $k \ge 2$), the orchestrator must spawn isolated state-node instances $S_a, S_b$ with independent trace containers; winning branches merge via explicit selection while rejected branches are archived without cross-contaminating traces.
4. **Bounded Convergence Termination (`Converged: Bounded`)**: when `V_0 = 0` or `W = 0` encounters irreducible blind spots ($\sim_{\mathcal{W}_I}$) or functional overlap ($\approx_{\mathcal{V}_J}$) where external `Faithfulness` / `Parsimony` priors or probe expansions are unavailable, the orchestrator must legally terminate at `Converged: Bounded` rather than triggering false anomaly retries.
