---
title: "[spec] VOW Problems: Type Internals"
aliases: []
up:
  - "[vowl_spec_01.en](vowl_spec_01.en.md)"
tags:
  - layer/spec
  - lang/en
originated: 2026-12-13
updated: 2026-12-15
status: "draft"
---

# [spec] VOW Problems: Type Internals

> `Status: Draft` | `Updated: 2026-12-15`

Goal: Define the internal expansion semantics, boundary distortion attribution, bit-level trait inheritance, and solving constraints of the 15 problem types at the implementation layer, serving as the computation and guardrail engine for [vowl_spec_03.en](vowl_spec_03.en.md).

Written to record thoughts and for practical use.

---

## Requires

### (1) [vowl_spec_01.en](vowl_spec_01.en.md)

- Core transition operator $\langle W, V_0 \rangle \to \langle o \in \Omega, V_1 \rangle$ and `Degenerate readout notation` (Section (3.1) Degenerate readout notation)
- Observational blind spots $\sim_{\mathcal{W}_I}$ / `Faithfulness` (Section (4) Relative duality, Section (6.2) Information compression) and operator overlap $\approx_{\mathcal{V}_J}$ / `Parsimony` (Section (4) Relative duality, Section (6.2) Information compression)
- Structure-preserving switches (`Homomorphism`, `Equivariance`, `Continuity`, `Naturality`, Section (6.1) Structure preservation) and $\Omega$ properties (`Decidability`, `Completeness / Covering`, `Aggregatability`, Section (6.3) Additional structural properties of $\Omega$)
- Dynamic role assignment (Section (1) Functional slots), rewrite closure guardrail (Section (3.2) Rewrite closure guardrail), `Bundling` (prohibiting silent compression, Section (7.1) Bundling boundaries), and baseline migration isolation principles (Section (7.2) Baseline migration boundaries)

---

## System positioning

```mermaid
flowchart TB
    subgraph Upper["Upper-Layer Interface Input (vowl_spec_03)"]
        Sig["Full Routing Signature: [V₀, Ω, W | V₁] + has_o / has_Omega"]
    end

    subgraph Engine["Computation & Guardrail Engine (vowl_spec_02)"]
        direction TB
        Decomp["Sub-type Decompressor<br/>Restores Baseline Space Ω & Concrete Readout o"]
        
        subgraph Shared["Shared Mechanics (Global Inheritance & Extension Hub)"]
            Traits["Bit-level Mixin Traits Auto-Inheritance<br/>[T-V0] + [T-O] + [T-W] + [T-V1]"]
            SeqMech["Multi-Step Sequence Mechanisms<br/>Trace(Ω) Container / Fold Rule F / Bundling"]
            ExtPoint["Specification Extension Mounting Points<br/>Structure-Preserving Switches / Lambda Cube Degrees of Freedom"]
        end

        TypeSpec["15-Type Internal Expansion Engine<br/>Locks Coupling Constraints & Multi-Step Specializations"]
    end

    subgraph Lower["Lower-Layer Axiomatic Foundation (vowl_spec_01)"]
        Axioms["Transition Operator Axioms / Degenerate Shorthand / Relative Duality (~W_I, ≈V_J) / Dynamic Role Assignment"]
    end

    Sig --> Decomp
    Decomp --> TypeSpec
    Shared ==>|"Automatically Injects Constraints"| TypeSpec
    Axioms ==>|"Provides Mathematical Axiom Support"| Shared

```

This document serves as the underlying computation engine and formal constraint core (Engine & Guardrail Core) for [vowl_spec_03.en](vowl_spec_03.en.md), receiving the 4-bit mask passed from the upper layer and executing state expansion.

### (1) Goals

- Decompress the top-level compressed $\Omega$ back into the baseline slot $\Omega$ and concrete readout $o$ (`Sub-a / Sub-b` routing).
- Centralize bit-level trait inheritance and extension switches through `Shared mechanics`.
- Ensure every extreme degeneration has a unique and unambiguous distortion attribution via `[B-*-*]` semantic anchors and the Validation Precedence Pipeline (Validation Pipeline).

### (2) Non-goals

- Not intended for direct practitioner consumption. Initial problem routing, domain case mapping, and cross-step outer scheduling strategies are handled by the upper-layer [vowl_spec_03.en](vowl_spec_03.en.md) and external sequence orchestration.
- Does not redefine the underlying transition operators and categorical axioms of [vowl_spec_01.en](vowl_spec_01.en.md).

---

## Core notation

### (1) Foundational quadruple (strict low-level semantics)

- $V_0$: initial item/state structure prior to observation or interaction (Section (1) Functional slots).
- $\Omega$: baseline slot / measurement framework (strictly distinguished from the top-level merged notation; here it refers exclusively to scale and equivalence structures, excluding the concrete readout value $o$).
- $W$: observation probe, detection instrument, or intervention operator; denoted as $W_\ast$ when placed as an operand under rewrite, and $W_\ast'$ as the post-rewrite output (Section (3.2) Rewrite closure guardrail).
- $V_1$: terminal item/state after observation or interaction (Section (1) Functional slots, Section (3.1) Degenerate readout notation).

### (2) Internal expansion and constraint notation

- $o \in \Omega$: concrete readout produced by a single-step observation or intervention; $\mathrm{obs}(W, V_0)$ denotes the readout mapping, and $\mathrm{upd}(W, V_0)$ denotes the state-update mapping.
- $\simeq_n$: readout equivalence relation at resolution $n$ (Section (2) Scale markers); above order $n$, only the binary baseline ("path exists / no path exists") is retained.
- $r$: upper bound on irreversible depth / order (Section (2) Scale markers); evolution at or below this scale exhibits unidirectional information dissipation or irreversibility.
- $\sim_{\mathcal{W}_I}$: observational blind-spot equivalence class $[V_0]_{\sim_{\mathcal{W}_I}}$ under test operator family $\mathcal{W}_I$; $\approx_{\mathcal{V}_J}$: operator functional overlap equivalence class across test operand family $\mathcal{V}_J$ (Section (4) Relative duality).
- $\mathrm{Trace}(\Omega)$: multi-step trace container $\tau = [o_1, \dots, o_k]$ (Section (5) Static sequence reduction and trace encapsulation); $F : \mathrm{Trace}(\Omega) \to \Omega$: parameterized fold rule (Section (5) Static sequence reduction and trace encapsulation, Section (7.1) Bundling boundaries).

### (3) 4-bit information mask (input interface contract)

- `[V_0, Omega, W | V_1]`: 3+1-bit explicit information mask serving as the unique identifier for the 15 problem types. The first three bits `[V_0, Omega, W]` form the system core triad, and the fourth bit `| V_1` serves as the terminal state bifurcation bit.
- Bit value semantics: `1` indicates that the slot is explicitly supplied by external input (Given); `0` indicates that the slot is not supplied (Not Given—encompassing either "target to be solved" or "degenerated via Section (3.1) Degenerate readout notation"; note: the trailing `0` in `[1, 1, 1 | 0]` represents an evolving state whose terminal state is to be solved, whereas pure observational degenerate reduction is denoted at runtime by the alias `[1, 1, 1 | 0]_deg`).
- $k \in \{0, 1, 2, 3\}$: count of core unknowns, tallying the number of `0`s in the first three core triad bits; excluding the all-zero null problem `[0, 0, 0 | 0]`, this expands into $2^4 - 1 = 15$ complete types.

### (4) Sub-type discriminator

- `has_o` / `has_Omega` $\in \{0, 1\}$: auxiliary boolean discriminator bit at the input interface, combined with the 4-bit mask to form the complete routing signature `[V_0, Omega, W | V_1] + has_o/has_Omega`, which determines routing to `Sub-a` (`discriminator = 1`) or `Sub-b` (`discriminator = 0`) upon entering the 15 main categories.
- Semantic rules: when `Omega = 1`, discriminator `has_o` indicates whether concrete readout $o \in \Omega$ is explicitly supplied (`1`) alongside baseline $\Omega$, or only baseline $\Omega$ is supplied for normative design/audit (`0`); when `Omega = 0` (target constraints unlocked / readout to be solved), discriminator `has_Omega` indicates whether a pre-defined measurement framework $\Omega$ is supplied to solve for readout $o$ (`1`), or both $\Omega$ and $o$ are undetermined and require baseline establishment (`0`) (see the routing truth table in `Shared mechanics` Section (2.1)).

---

## Boundary tests

```mermaid
flowchart TD
    In(["Receive Single-Step or Multi-Step Expansion Request"]) --> L1

    subgraph L1["Stage 1: Baseline Validity Checks (Baseline Ω)"]
        B_PARA{"[B-O-PARA]<br/>Baseline Contradictory / Undecidable?"}
        B_TRIV{"[B-O-TRIV]<br/>Baseline Degenerates to Single-Point Triviality?"}
        B_MIN["[B-O-MIN]<br/>Meets Minimal Binary Validity Threshold {0, 1}"]
        B_PARA -->|"Yes"| Abort1["Abort Immediately<br/>Attribution: Undecidable Ω → Require Outer Baseline Migration"]
        B_PARA -->|"No"| B_TRIV
        B_TRIV -->|"Yes"| Warn1["Zero Information Gain Warning<br/>Attribution: Over-Coarse Ω → Require Outer Baseline Migration"]
        B_TRIV -->|"No"| B_MIN
    end

    B_MIN --> L2

    subgraph L2["Stage 2: Operand Structural Checks (Operands V₀ / V₁)"]
        B_V0{"[B-V0-CHAOS]<br/>Source V₀ Lacks Structure / Pure Noise?"}
        B_V1{"[B-V1-CHAOS]<br/>Terminal State V₁ Collapses Structurally?"}
        B_V0 -->|"Yes"| Abort2["Invalidate Immediately<br/>Attribution: V₀ Structural Chaos"]
        B_V0 -->|"No"| B_V1
        B_V1 -->|"Yes"| Block2["Block All Backward Inference<br/>Attribution: V₁ Irreversible Collapse"]
        B_V1 -->|"No"| Pass2["Operand Structures Valid"]
    end

    Pass2 --> L3

    subgraph L3["Stage 3: Operator & Closure Checks (Operator W)"]
        B_CLOS{"[B-W-CLOSURE]<br/>Operator Out-of-Bounds or Rewrite Pollutes Original Ω?"}
        B_MISS{"[B-W-MISS]<br/>Operator Missing or Unmapped Scale Region?"}
        B_RED{"[B-W-REDUND]<br/>Candidate Operators Redundant (W ≈ W')?"}
        B_CLOS -->|"Yes"| Abort3["Trip Circuit Breaker (Prohibit Execution)<br/>Attribution: Operator Out-of-Bounds / Closure Violation"]
        B_CLOS -->|"No"| B_MISS
        B_MISS -->|"Yes"| Route3["Route to Bundling (Introduce Intermediary)<br/>or Execute Baseline Migration"]
        B_MISS -->|"No"| B_RED
        B_RED -->|"Yes"| Parsi3["Activate Parsimony<br/>Introduce Cost Order to Converge to Minimal Subset"]
        B_RED -->|"No"| Pass3["Operator Valid & Converged"]
    end

    Pass3 --> L4

    subgraph L4["Stage 4: Sequence & Layer Checks (Sequence & Layer)"]
        B_SELF{"[B-SEQ-SELF]<br/>Attempts On-the-Fly Mutation of Outer Ω or F?"}
        B_INF{"[B-SEQ-INF]<br/>Step Count Approaches Infinity (k → ∞)?"}
        B_SELF -->|"Yes"| Abort4["Block Self-Referential Bleed Immediately<br/>Enforce Baseline Migration Isolation"]
        B_SELF -->|"No"| B_INF
        B_INF -->|"Yes"| Fold4["Activate Fold Rule F for Lossy Compression<br/>Attribute Subsequent Distortion Strictly to F"]
        B_INF -->|"No"| Ok(["Pass All Guardrails & Execute Safely"])
    end

```

The following seven independent boundary tests (comprising 9 state anchors in total) decompose extreme degenerate states across slots and sequence mechanisms, ensuring every anomaly has a unique and explicit distortion attribution. Among them, 8 are anomaly attribution anchors (`[B-<slot>-<anomaly_state>]`), and 1 is the minimal valid baseline anchor (`[B-O-MIN]`); specific impacts upon triggering are encapsulated internally within each of the 15 types below.

### (1) Validation precedence pipeline

To guarantee unique attribution and prevent invalid computation when multiple degenerations occur simultaneously, the engine strictly executes guardrail checks in the following order prior to any single-step or multi-step expansion (verifying scale validity first, followed by operands, operators, and sequences):

1. Baseline validity checks: `[B-O-PARA]` (abort immediately if undecidable) $\succ$ `[B-O-TRIV]` (warn of zero information gain if trivial) $\succ$ `[B-O-MIN]` (confirm minimal binary validity threshold is met).
2. Operand structural checks: `[B-V0-CHAOS]` (invalidate immediately if source lacks structure) $\succ$ `[B-V1-CHAOS]` (block backward inference if terminal state collapses).
3. Operator and closure checks: `[B-W-CLOSURE]` (trip circuit breaker if out-of-scope) $\succ$ `[B-W-MISS]` (route to `Bundling` or migration if missing) $\succ$ `[B-W-REDUND]` (activate `Parsimony` if redundant).
4. Sequence and layer checks: `[B-SEQ-SELF]` (block immediately if self-referential bleed occurs) $\succ$ `[B-SEQ-INF]` (activate fold rule $F$ at step-count limit).

### (2) Operand slot extremes: $V_0$ or $V_1$ structural chaos or sampling distortion

#### (2.1) Specification alignment

The item itself lacks recognizable internal structure (pure random noise), or its evolution rate far exceeds the temporal resolution limit of single-step sampling (reconfiguring before observation can complete, Section (1) Functional slots).

#### (2.2) Structural consequences

- `[B-V0-CHAOS]` (Anomaly attribution | $V_0$ structural chaos): probe $W$ cannot establish stable structural alignment, single-step transition loses support, readout degenerates into high-frequency random noise, and all problem types fail.
- `[B-V1-CHAOS]` (Anomaly attribution | $V_1$ structural chaos): intervention $W$ completely destroys $V_0$'s structure (resulting in a unidirectional irreversible system collapse / heat death at or below order $r$, or rendering a higher-order reversible transition unrecoverable due to structural destruction); although a readout $o \in \Omega$ indicating "system dead" may be obtained, all problem types attempting backward inference of $V_0$ or $W$ from $V_1$ become strictly unsolvable.

### (3) Operator missing and closure violation: $W$ non-existent or type out-of-bounds

#### (3.1) Specification alignment

Forward execution lacks a valid $W$ to construct an effective transition, or backward inference finds that target readout $o$ falls into an isolated scale region uncovered by $\mathrm{obs}$ up to $\simeq_n$ (violating completeness/covering, Section (6.3) Additional structural properties of $\Omega$); alternatively, $W$ cannot act on the structural type of $V_0$, or rewritten operand operator $W_\ast$ produces $W_\ast'$ that no longer targets the original baseline $\Omega$ (violating the rewrite closure guardrail, Section (3.2) Rewrite closure guardrail).

#### (3.2) Structural consequences

- `[B-W-MISS]` (Anomaly attribution | Operator missing): observation chain breaks; requires introducing an auxiliary intermediary via `Bundling` (Section (7) Bundling and baseline migration) to establish an indirect probe, or executing baseline migration ($\Omega \to \Omega'$) to cover the isolated scale region.
- `[B-W-CLOSURE]` (Anomaly attribution | Operator out-of-bounds): single-step transition aborts immediately and is flagged as an illegal operation; producing invalid readouts or polluting the original baseline slot $\Omega$ is strictly prohibited.

### (4) Operator functional redundancy: $W$ non-unique

#### (4.1) Specification alignment

Multiple candidate operators $W$ with distinct structures or costs produce $\simeq_n$-equivalent readouts across test operand family $\mathcal{V}_J$, constituting relative dual overlap ($W \approx_{\mathcal{V}_J} W'$, Section (4) Relative duality).

#### (4.2) Structural consequences

- `[B-W-REDUND]` (Anomaly attribution | Operator functional redundancy): the system is underdetermined and cannot isolate a unique operator from readouts alone; candidate operators must be grouped into an indexed operator family $\mathcal{W}_I$ and `Parsimony` (Section (6.2) Information compression) must be activated by introducing a cost order on index domain $I$ to select a minimal sub-index $I' \subseteq I$ preserving the original blind-spot partition up to logical extensionality ($\forall v, v',; v \sim_{\mathcal{W}_{I'}} v' \iff v \sim_{\mathcal{W}_I} v'$); otherwise, only functional equivalence classes can be obtained.

### (5) Single-point baseline and global blind spot: $\Omega$ degenerates to trivial

#### (5.1) Specification alignment

Reaches the lower resolution extreme, forming a degenerate single-point structural baseline (such as instantiating $\Omega = {*}$, or resolution $n$ being so coarse that global trivial equivalence holds, Section (2) Scale markers), causing all input readouts to fall into a single equivalence class where observational blind spots $\sim_{\mathcal{W}_I}$ span the entire domain.

#### (5.2) Structural consequences

- `[B-O-TRIV]` (Anomaly attribution | Single-point baseline degeneration): observation degenerates into pure ritual with zero information gain; distortion is strictly attributed to $\Omega$ being overly permissive, requiring explicit outer execution of baseline migration ($\Omega \to \Omega'$ to raise resolution $n'$, Section (7) Bundling and baseline migration, Section (7.2) Baseline migration boundaries) to restore discriminative power.

### (6) Undecidable baseline: $\Omega$ internal contradiction

#### (6.1) Specification alignment

An empty structural baseline (such as instantiating $\Omega = \emptyset$) or paradoxical criteria prevent determining whether two readouts satisfy $\simeq_n$ (violating `Decidability`, Section (6.3) Additional structural properties of $\Omega$), rendering the construction of a valid readout mapping $\mathrm{obs}(W, -)$ impossible.

#### (6.2) Structural consequences

- `[B-O-PARA]` (Anomaly attribution | Undecidable baseline): any observation triggers invalid errors, infinite loops, or system deadlock; execution must abort immediately, requiring explicit outer execution of baseline migration ($\Omega \to \Omega'$, Section (7.2) Baseline migration boundaries) to substitute a valid baseline satisfying decidability.

### (7) Effective observation lower bound: $\Omega$ reaches minimal "existence" threshold

#### (7.1) Specification alignment

Reaches the lowest non-degenerate state—retaining only binary path existence ("path exists / no path exists") above order $n$ (Section (2) Scale markers)—constituting the minimal valid binary baseline ${0, 1}$.

#### (7.2) Structural consequences

- `[B-O-MIN]` (Baseline anchor | Effective observation lower bound): this state is not an anomaly, but rather the minimal valid threshold for all meaningful observations (such as Pass/Fail, Positive/Negative, Triggered/Untriggered); as long as the baseline possesses this two-point discriminative capacity (neither trivial nor contradictory), the structural definitions of all 15 problem types hold and can serve as a valid starting point for coarse-grained screening.

### (8) Sequence and layer runaway: step count approaches infinity or self-referential bleed occurs

#### (8.1) Specification alignment

Reaches the capacity limit of trace container $\mathrm{Trace}(\Omega)$ and activates parameterized fold rule $F$ (Section (5) Static sequence reduction and trace encapsulation), or violates the rewrite closure guardrail and layer-isolation principles (Section (3.2) Rewrite closure guardrail, Section (7.2) Baseline migration boundaries "Preventing self-referential bleed").

#### (8.2) Structural consequences

- `[B-SEQ-INF]` (Anomaly attribution | Resource and length limit, $k \to \infty$): the raw trace container can no longer be maintained, forcing activation of fold rule $F : \mathrm{Trace}(\Omega) \to \Omega$ for lossy compression; all subsequent information distortion is attributed strictly to $F$, rather than to $W_t$ or $\Omega$.
- `[B-SEQ-SELF]` (Anomaly attribution | Layer and privilege violation, self-referential bleed): if an observation or rewrite action (including bundling $W_\ast$ or a configuration copy into $V_0$ for execution) attempts to mutate the active outer baseline $\Omega$, $(n, r)$, or fold rule $F$, it must be blocked by the rewrite closure guardrail; if criteria genuinely require adjustment, the current observation stream must be severed and baseline migration ($\Omega \to \Omega'$) executed explicitly by the outer layer with strict isolation of the new trace container $\mathrm{Trace}(\Omega')$.

---

## Shared mechanics

At implementation time, all 15 problem types automatically inherit the following low-level traits (Bit Traits) based on the bit values of their mask `[V_0, Omega, W | V_1]`; when underlying specifications are updated in the future, modifications only need to be made in this section to take effect globally.

### (1) Bit-level mixin traits

#### (1.1) `[T-V0:1]` (Source known, aligned with Section (1) Functional slots)

- Default behavior: initial item/state structure is explicitly supplied, serving directly as the origin for transition operators; if an operand operator $W_\ast$ is placed here, slot mutual-exclusion isolation applies.
- Boundary sensitivity: performs pre-execution validation of item structural validity, guarding against `[B-V0-CHAOS]` ($V_0$ structural chaos).

#### (1.2) `[T-V0:0]` (Source unknown, aligned with Section (2) Scale markers, Section (4) Relative duality, Section (6.2) Information compression)

- Default behavior: identifiable only up to the observational blind-spot partition (constrained by $\sim_{\mathcal{W}_I}$) and bounded by irreversibility depth $r$; requires externally supplied `Faithfulness` or expansion of test operator family $\mathcal{W}_I$ (extending index domain $I$) to converge to a unique solution.
- Boundary sensitivity: highly sensitive to `[B-V0-CHAOS]` ($V_0$ chaos prevents establishing structure or backward tracing).

#### (1.3) `[T-O:1]` (Baseline slot known, aligned with Section (1) Functional slots, Section (3) Transition, degenerate cases, and rewrite closure, Section (6.3) Additional structural properties of $\Omega$)

- Default behavior: uniformly decompressed into two sub-types—Sub-a (both baseline $\Omega$ and concrete readout $o$ are known, executing instance alignment $\mathrm{obs}(W, V_0) \simeq_n o$) and Sub-b (only baseline $\Omega$ is known, executing normative design or screening).
- Boundary sensitivity: performs pre-execution validation of baseline validity, guarding against `[B-O-PARA]` ($\Omega$ contradiction) and `[B-O-TRIV]` ($\Omega$ trivial).

#### (1.4) `[T-O:0]` (Readout / baseline undetermined, aligned with Section (1) Functional slots, Section (3) Transition, degenerate cases, and rewrite closure, Section (6.3) Additional structural properties of $\Omega$, Section (7) Bundling and baseline migration)

- Default behavior: uniformly decompressed into two sub-types—Sub-a (baseline framework $\Omega$ is pre-supplied while target readout $o$ is to be solved, executing fixed-scale solving constrained by resolution $n$ and covering) and Sub-b (both baseline framework $\Omega$ and readout $o$ are unknown, requiring initial baseline establishment/migration to define a new $\Omega$ and $(n, r)$ scale, constrained by completeness and decidability).
- Boundary sensitivity: highly sensitive to `[B-O-TRIV]` ($\Omega$ triviality causing zero gain), `[B-O-PARA]` ($\Omega$ contradiction), and `[B-SEQ-SELF]` (self-referential bleed).

#### (1.5) `[T-W:1]` (Operator known, aligned with Section (1) Functional slots, Section (3.2) Rewrite closure guardrail)

- Default behavior: execution probe or intervention operator is explicitly supplied, directly executing $\mathrm{obs}(W, -)$ or $\mathrm{upd}(W, -)$ mappings.
- Boundary sensitivity: performs pre-execution validation of operator scope and closure compliance, guarding against `[B-W-CLOSURE]` (operator out-of-bounds).

#### (1.6) `[T-W:0]` (Operator unknown, aligned with Section (2) Scale markers, Section (4) Relative duality, Section (6.2) Information compression)

- Default behavior: resides in an underdetermined state, constrained by operator functional overlap $W \approx_{\mathcal{V}_J} W'$ (defined over test operand family $\mathcal{V}_J$); candidate operators must be grouped into indexed operator family $\mathcal{W}_I$ with externally supplied `Parsimony` (selecting minimal sub-index $I' \subseteq I$ over index domain $I$) or by expanding test operand family $\mathcal{V}_J$ to converge.
- Boundary sensitivity: highly sensitive to `[B-W-MISS]` ($W$ non-existent / unmapped region) and `[B-W-REDUND]` ($W$ non-unique).

#### (1.7) `[T-V1:0]` (Degenerate state, aligned with Section (3.1) Degenerate readout notation)

- Default behavior: satisfies identity update ($V_1 = V_0$) or relative indistinguishability ($V_1 \sim_{\mathcal{W}_I} V_0$), reducing to single-output observation $\langle W, V_0 \rangle \to o$. (Note: the trailing `0` in `[1, 1, 1 | 0]` indicates a terminal state to be solved and does not inherit this trait; pure observational degenerate reduction is mounted as `[1, 1, 1 | 0]_deg`).

#### (1.8) `[T-V1:1]` (Evolving state, aligned with Section (2) Scale markers, Section (3.2) Rewrite closure guardrail)

- Default behavior: involves substantive state transition $V_1 = \mathrm{upd}(W, V_0)$, constrained by $r$-order directional bounds; if probe $W_\ast$ is placed into $V_0$ and rewritten to $V_1 = W_\ast'$, it must pass the rewrite closure guardrail while still targeting the original $\Omega$ (guarding against `[B-W-CLOSURE]`).

### (2) Global execution and isolation rules

#### (2.1) `Sub-a / Sub-b` routing rules (jointly determined by the primary `Omega` bit and internal discriminators)

When `Omega = 1` (`[T-O:1]`, baseline slot and target constraints known, routed via discriminator `has_o`):

- `has_o = 1` $\to$ routes to `Sub-a` (instance alignment / backward inference): both baseline framework $\Omega$ and concrete readout $o$ are known, executing $\mathrm{obs}(W, V_0) \simeq_n o$ verification or backward inference (corresponding in `[1, 1, 1 | 1]` to verification execution where the expected readout for comparison is supplied).
- `has_o = 0` $\to$ routes to `Sub-b` (normative design / audit): only baseline framework $\Omega$ is known while concrete readout $o$ is not supplied, executing design, screening, or constraint evaluation (corresponding in `[1, 1, 1 | 1]` to pure post-hoc full-trace audit).

When `Omega = 0` (`[T-O:0]`, target constraints unlocked / readout to be solved, routed via discriminator `has_Omega`):

- `has_Omega = 1` $\to$ routes to `Sub-a` (fixed-scale solving): baseline framework $\Omega$ is pre-supplied while concrete readout $o$ is to be solved, directly solving for readout $o$ or executing fixed-scale forward prediction.
- `has_Omega = 0` $\to$ routes to `Sub-b` (prior-free baseline construction): both baseline framework $\Omega$ and readout $o$ are undetermined, requiring initial baseline establishment/migration to define a new $\Omega$.

#### (2.2) Dynamic roles, slot mutual exclusion, and anti-self-referential bleed guardrails (Section (1) Functional slots, Section (3.2) Rewrite closure guardrail, Section (7.2) Baseline migration boundaries)

- Slot mutual-exclusion principle: items are distinguished solely by functional slot rather than ontological isolation. Within the same single-step transition, once an operand operator $W_\ast$ is assigned to the $V_0$ slot ($V_0 := W_\ast$), it is treated strictly as a passive structural operand and must not simultaneously count toward the given status of the active probe $W$ slot (i.e., the `1/0` bit of the $W$ slot depends solely on whether the external controlling operator $W$ executing detection/rewrite is supplied).
- Anti-self-referential bleed: no problem type is permitted to mutate the active outer baseline $\Omega$, $(n, r)$, or fold rule $F$ as a side effect during single-step observation or bundling (guarding against `[B-SEQ-SELF]`).

#### (2.3) Default multi-step execution rules (Section (2) Scale markers, Section (5) Static sequence reduction and trace encapsulation, Section (7.1) Bundling boundaries)

- `[Static chain]`: follows a pre-ordered static sequence $\vec{W} = (W_1, \dots, W_k)$ to produce trace $\tau = [o_1, \dots, o_k] \in \mathrm{Trace}(\Omega)$, reduced on demand by fold rule $F$ (with distortion attributed to $F$, corresponding to `[B-SEQ-INF]`); higher-order inspection requires packaging into a single $V$-slot occupant via `Bundling`, which does not guarantee lossless invertibility and strictly prohibits silent compression.
- `[Dynamic orchestration]`: switches the next operator $W_t$ based on the prior step's readout $o_{t-1}$, chained along the temporal axis by external sequence orchestration.

#### (2.4) Baseline migration isolation principle (Section (7.2) Baseline migration boundaries)

When switching $\Omega$ and the $(n, r)$ scale is triggered, an independent trace container $\mathrm{Trace}(\Omega')$ must be initiated; incorporating prior records requires explicit remapping or re-evaluation, and silent concatenation is strictly prohibited.

#### (2.5) Specification extension mounting points

Lambda cube assembly degrees of freedom $(x, y, z)$ (Section (2) Scale markers) are uniformly mounted at `[Dynamic orchestration]`; newly added general property switches (Section (6) Conditional switches) are uniformly mounted here for on-demand invocation by each problem type.

---

## Core unknowns = $0$ (All-core-given group)

In this group, all three leading core slots `(V_0, Omega, W)` are given ($k=0$), distinguished by the trailing `| V_1` bit into "full-trace audit (`1`)" and "forward state evolution prediction (`0`)".

### (1) `[1, 1, 1 | 1]` | All-known (non-degenerate evolving state)

> **Known / Unknown**: Known $(V_0, \Omega, W \mid V_1)$  
> **Inherited traits**: `[T-V0:1]` + `[T-O:1]` + `[T-W:1]` + `[T-V1:1]`

#### (1.1) Sub-type decompression

- **Sub-a (Verification execution)**: given complete configuration and expected standards (interfacing with execution verification of `[T-O:0]` Sub-a), executes actual observation to obtain readout $o$ and verifies $o_{\text{actual}} \simeq_n o_{\text{expected}}$ (such as unit testing).
- **Sub-b (Full-trace audit)**: all elements and intermediate readouts are recorded on file (such as complete clinical medical records or RL experience replay), used for post-hoc audit and knowledge encapsulation.

#### (1.2) Core coupling and switches

- **Structure and compression verification**: primary battleground for conditional switches (Section (6.1) Structure preservation, Section (6.2) Information compression), enabling verification of `Homomorphism`, `Equivariance`, or `Faithfulness` in Sub-b.
- **Identity degenerate reduction**: if actual execution exhibits an identity update and retaining the terminal slot is unnecessary, it can be reduced via Section (3.1) Degenerate readout notation to align with `[1, 1, 1 | 0]`.
- **Rewrite closure audit**: if $W$ rewrites an operand operator $W_\ast$, compliance audit against the rewrite closure guardrail must be executed (guarding against `[B-W-CLOSURE]`).

#### (1.3) Multi-step specialization and safety boundaries

- **`[Static chain]`**: encapsulates history into $\mathrm{Trace}(\Omega)$ and attaches fold rule $F$ for compression on demand (guarding against `[B-SEQ-INF]`, with distortion attributed to $F$).
- **`[Dynamic orchestration]`**: packages cross-step trial-and-error traces via `Bundling` into higher-order $V$-slots (strictly prohibiting silent compression) for learning by external sequence orchestration.
- **Shared audit constraint**: strictly prevents tampering with criteria during audit that would trigger `[B-SEQ-SELF]` (self-referential bleed).

### (2) `[1, 1, 1 | 0]` | Solve for $V_1$ (evolving state; trailing `0` denotes terminal target to be solved, not Section (3.1) Degenerate readout notation)

> **Known / Unknown**: Known $(V_0, \Omega, W)$ | Solve for $V_1$  
> **Inherited traits**: `[T-V0:1]` + `[T-O:1]` + `[T-W:1]` + `[T-V1:1]`

#### (2.1) Sub-type decompression

- **Sub-a (Inferring internal damage from external readouts)**: given external dashboard readouts $o$, infers the true internal state $V_1$ of the system.
- **Sub-b (Pure forward state prediction)**: within a fixed measurement framework, purely forward-predicts the new state $V_1$ evolved after executing intervention $W$.

#### (2.2) Core coupling and switches

- **Blind-spot-bounded backward inference**: inferring internal $V_1$ from external readout $o$ in Sub-a remains bounded by observational blind spots $\sim_{\mathcal{W}_I}$ (normal external indicators do not guarantee lossless internal $V_1$).
- **Rewrite closure audit**: in Sub-b, if the target item is another probe $W_\ast$ ($V_0 = W_\ast$), the rewrite closure guardrail must be activated to ensure $V_1 = W_\ast'$ still targets the original $\Omega$ (guarding against `[B-W-CLOSURE]`).

#### (2.3) Multi-step specialization and safety boundaries

- **`[Static chain]`**: tracks cumulative effects (such as organ depletion under long-term medication).
- **`[Dynamic orchestration]`**: manifests as intervening to adjust $W_t$ whenever single-step observed $V_1$ deviates from expectations.
- **Chaos termination boundary**: triggering `[B-V1-CHAOS]` ($V_1$ structural chaos) signifies catastrophic system collapse, forcibly terminating subsequent chains.

---

## Core unknowns = $1$ (Single-core-unknown group)

In this group, one of the first three core slots is missing ($k=1$). The trailing `| 0` reduces via Section (3.1) Degenerate readout notation to a degenerate state ($V_1 = V_0$ or $V_1 \sim_{\mathcal{W}_I} V_0$); the trailing `| 1` involves substantive state transition ($V_1 \neq V_0$).

### (3) `[1, 0, 1 | 0]` | Unknown $\Omega$ (degenerate state $V_1 \sim V_0$)

> **Known / Unknown**: Known $(V_0, W)$ | Unknown $\Omega$  
> **Inherited traits**: `[T-V0:1]` + `[T-O:0]` + `[T-W:1]` + `[T-V1:0]`

#### (3.1) Sub-type decompression

- **Sub-a (Standard degenerate measurement)**: baseline $\Omega$ is determined, executing standard measurement $\langle W, V_0 \rangle \to o \in \Omega$.
- **Sub-b (Exploratory observation)**: baseline $\Omega$ is undetermined, requiring initial baseline establishment to define a new baseline $\Omega$ before producing readout $o$.

#### (3.2) Core coupling and switches

- **Baseline property dependency**: depends entirely on `Completeness / Covering` (ensuring results have valid placement) and `Decidability` (ensuring $o \simeq_n$ relations can be decided) of $\Omega$ (Section (6.3) Additional structural properties of $\Omega$).
- **Trivial degeneration zeroing**: if $\Omega$ degenerates into a single-point structural baseline (`[B-O-TRIV]`), information gain for this type drops to zero.

#### (3.3) Multi-step specialization and safety boundaries

- **`[Dynamic orchestration]`**: manifests as deciding whether to switch to a finer-grained operator $W_t$ or trigger baseline migration based on the prior step's readout $o_{t-1}$.

### (4) `[1, 0, 1 | 1]` | Unknown $\Omega$ (evolving state $V_1 \neq V_0$)

> **Known / Unknown**: Known $(V_0, W \mid V_1)$ | Unknown $\Omega$  
> **Inherited traits**: `[T-V0:1]` + `[T-O:0]` + `[T-W:1]` + `[T-V1:1]`

#### (4.1) Sub-type decompression

- **Sub-a (Fixed-scale cost calculation)**: given measurement units (such as joules, time, market value), computes the concrete cost readout $o$ incurred by $V_0 \to V_1$.
- **Sub-b (New-metric impact evaluation)**: given full records of before/after states and operations, constructs a new evaluation metric $\Omega$ to measure the significance of this change.

#### (4.2) Core coupling and switches

- **Order-bound calibration**: when establishing a new $\Omega$ in Sub-b, appropriate $(n, r)$ order bounds must be configured to distinguish "substantive change" from "no change (degenerate state)".
- **Over-coarsening erasure risk**: if $\Omega$ is configured too coarsely (triggering `[B-O-TRIV]` triviality), all transition costs are flattened to zero.

#### (4.3) Multi-step specialization and safety boundaries

- **`[Static chain]`**: collects per-step costs $[o_1, \dots, o_k]$ into $\mathrm{Trace}(\Omega)$ and accumulates total cost via fold rule $F$.
- **`[Dynamic orchestration]`**: manifests as switching evaluation metrics across different dimensions based on external feedback.
- **Shared audit constraint**: strictly prevents mutating criteria to beautify results, which would trigger `[B-SEQ-SELF]` (self-referential bleed).

### (5) `[1, 1, 0 | 0]` | Solve for $W$ (degenerate state $V_1 \sim V_0$)

> **Known / Unknown**: Known $(V_0, \Omega)$ | Solve for $W$  
> **Inherited traits**: `[T-V0:1]` + `[T-O:1]` + `[T-W:0]` + `[T-V1:0]`

#### (5.1) Sub-type decompression

- **Sub-a (Rule induction)**: given inputs and expected readouts $o$, induces rule $W$ satisfying $\mathrm{obs}(W, V_0) \simeq_n o$ (such as supervised learning).
- **Sub-b (Instrument design)**: given only measurement standard $\Omega$, selects or designs a valid detection instrument $W$ for specific item $V_0$.

#### (5.2) Core coupling and switches

- **Structure-preserving restriction**: if structure preservation is required, `Homomorphism` or `Equivariance` (Section (6.1) Structure preservation) must be enabled to narrow the candidate $W$ space.
- **Missing-operator resolution mechanism**: if `[B-W-MISS]` (operator missing / unmapped region) is encountered, resolution $n$ must be lowered or an intermediary introduced via `Bundling` to resolve the bottleneck.

#### (5.3) Multi-step specialization and safety boundaries

- **`[Dynamic orchestration]`**: specializes into adaptive algorithms or hyperparameter search (updating candidate $W$ based on prior validation results).

### (6) `[1, 1, 0 | 1]` | Solve for $W$ (evolving state $V_1 \neq V_0$)

> **Known / Unknown**: Known $(V_0, \Omega \mid V_1)$ | Solve for $W$  
> **Inherited traits**: `[T-V0:1]` + `[T-O:1]` + `[T-W:0]` + `[T-V1:1]`

#### (6.1) Sub-type decompression

- **Sub-a (Post-hoc operational attribution)**: given before/after states and intermediate readouts $o$, infers the concrete operation $W$ that occurred in between.
- **Sub-b (Target path planning)**: given origin $V_0$ and target $V_1$, designs an intervention plan $W$ achieving the transition under $\Omega$ constraints (planning / control).

#### (6.2) Core coupling and switches

- **Directionality and reachability verification**: depends heavily on irreversibility scale bound $r$ (Section (2) Scale markers) and `Completeness / Covering` (Section (6.3) Additional structural properties of $\Omega$) of $\Omega$, verifying whether the $V_0 \to V_1$ evolutionary path is permitted in $r$-order direction and covered by a valid operator (supplemented by `Homomorphism` or `Equivariance` to narrow candidate operators if structural invariants must be preserved).
- **Irreversibility violation trigger**: violating the underlying irreversible directional constraint $r$ directly triggers `[B-W-MISS]` (valid transition path $W$ does not exist).

#### (6.3) Multi-step specialization and safety boundaries

- **`[Static chain]`**: manifests as fixed recipe or Standard Operating Procedure (SOP) derivation.
- **`[Dynamic orchestration]`**: specializes into closed-loop control (dynamically adjusting $W_t$ based on the gap between current state and target $V_1$).

### (7) `[0, 1, 1 | 0]` | Solve for $V_0$ (degenerate state $V_1 \sim V_0$)

> **Known / Unknown**: Known $(\Omega, W)$ | Solve for $V_0$  
> **Inherited traits**: `[T-V0:0]` + `[T-O:1]` + `[T-W:1]` + `[T-V1:0]`

#### (7.1) Sub-type decompression

- **Sub-a (Preimage set solving)**: given concrete observation readout $o$, solves for the preimage set satisfying $\mathrm{obs}(W, V_0) \simeq_n o$.
- **Sub-b (Screening funnel definition)**: given only baseline $\Omega$ and probe $W$, defines the qualification threshold on $V_0$ for entering $\Omega$ (such as interviews or risk control).

#### (7.2) Core coupling and switches

- **Extreme blind-spot expansion**: if $\Omega$ only reaches the minimal "existence (Pass/Fail)" scale of `[B-O-MIN]`, observational blind spots $\sim_{\mathcal{W}_I}$ expand to their maximum extent.
- **Structureless sampling degeneration**: if $V_0$ lacks structure (`[B-V0-CHAOS]`), screening degenerates into random sampling.

#### (7.3) Multi-step specialization and safety boundaries

- **`[Static chain]`**: manifests as fixed multi-stage screening (such as a three-round interview).
- **`[Dynamic orchestration]`**: specializes into Adaptive Testing (dynamically adjusting the next probe $W_t$ based on performance on the previous item).

### (8) `[0, 1, 1 | 1]` | Solve for $V_0$ (evolving state $V_1 \neq V_0$)

> **Known / Unknown**: Known $(\Omega, W \mid V_1)$ | Solve for $V_0$  
> **Inherited traits**: `[T-V0:0]` + `[T-O:1]` + `[T-W:1]` + `[T-V1:1]`

#### (8.1) Sub-type decompression

- **Sub-a (High-precision tracing with intermediate readouts)**: given incident readout $o$, post-incident state $V_1$, and rule $W$, uses $\mathrm{obs}(W, V_0) \simeq_n o$ to narrow the preimage candidate set and trace back $V_0$.
- **Sub-b (Pure present-state origin tracing)**: lacking incident readouts, infers all possible origins $V_0$ solely from present state $V_1$ and rule $W$.

#### (8.2) Core coupling and switches

- **Irreversible scale constraint**: directly constrained by irreversibility scale $r$ of $\Omega$—paths at or below order $r$ are unidirectional and irreversible (information permanently dissipates during $V_0 \to V_1$), allowing recovery only up to the candidate range of $V_0$ bounded by the observational blind-spot partition ($\sim_{\mathcal{W}_I}$).
- **Blind-spot breakthrough condition**: breaking through existing observational blind spots is impossible unless supplementary historical probes are added (extending index domain $I$ to expand $\mathcal{W}_I$).

#### (8.3) Multi-step specialization and safety boundaries

- **`[Static chain]`**: traces backward along a fixed timeline (such as molecular clock inference of ancestral genes).
- **`[Dynamic orchestration]`**: specializes into interactive investigation (such as psychological trauma tracing, adjusting diagnostic probes based on the patient's current response).
- **Chaos unsolvability boundary**: once $V_1$ triggers `[B-V1-CHAOS]` (chaos / heat death), backward tracing becomes strictly unsolvable.

---

## Core unknowns = $2$ (Dual-core-unknown group)

In this group, two of the first three core slots are missing ($k=2$). The trailing `| 0` reduces via Section (3.1) Degenerate readout notation to a degenerate state ($V_1 = V_0$ or $V_1 \sim_{\mathcal{W}_I} V_0$); the trailing `| 1` involves substantive state transition ($V_1 \neq V_0$).

### (9) `[1, 0, 0 | 0]` | Unknown $(\Omega, W)$ (degenerate state $V_1 \sim V_0$)

> **Known / Unknown**: Known $(V_0)$ | Unknown $(\Omega, W)$  
> **Inherited traits**: `[T-V0:1]` + `[T-O:0]` + `[T-W:0]` + `[T-V1:0]`

#### (9.1) Sub-type decompression

- **Sub-a (Exploration under given criteria)**: baseline $\Omega$ is determined, independently selecting testing means $W$ for known item $V_0$ to obtain readout $o$.
- **Sub-b (Prior-free open exploration)**: both baseline $\Omega$ and probe $W$ are undetermined (such as pure EDA or unsupervised clustering), requiring concurrent construction of probe $W$ and definition of a new baseline $\Omega$.

#### (9.2) Core coupling and switches

- **Baseline property dependency**: when constructing $\Omega$ and $W$ concurrently in Sub-b, depends heavily on `Completeness / Covering` (ensuring metric criteria fit the data distribution) and `Aggregatability` (facilitating trace reduction of high-dimensional results) of $\Omega$ (Section (6.3) Additional structural properties of $\Omega$).
- **Parsimony operator selection**: concurrently governed by `Parsimony` (Section (6.2) Information compression, selecting a minimal sub-index $I' \subseteq I$ over index domain $I$), preventing endless accumulation of functionally redundant probes.

#### (9.3) Multi-step specialization and safety boundaries

- **`[Static chain]`**: manifests as fixed exploratory scripts (such as standardized data health checks).
- **`[Dynamic orchestration]`**: manifests as switching to the next round of probes $W_t$ for deeper investigation based on prior-step anomaly patterns $o_{t-1}$.
- **Chaos noise boundary**: if $V_0$ triggers `[B-V0-CHAOS]` (chaos), exploration will entirely overfit random noise.

### (10) `[1, 0, 0 | 1]` | Unknown $(\Omega, W)$ (evolving state $V_1 \neq V_0$)

> **Known / Unknown**: Known $(V_0 \mid V_1)$ | Unknown $(\Omega, W)$  
> **Inherited traits**: `[T-V0:1]` + `[T-O:0]` + `[T-W:0]` + `[T-V1:1]`

#### (10.1) Sub-type decompression

- **Sub-a (Difference attribution under fixed criteria)**: baseline $\Omega$ is determined, contrasting before/after states $V_0$ and $V_1$ to infer the driving process $W$ (such as Git Diff).
- **Sub-b (Prior-free evolutionary history reconstruction)**: given only before/after states, requires concurrently establishing evaluation dimensions $\Omega$ for changes and deducing evolutionary mechanisms $W$ (such as geological transition history).

#### (10.2) Core coupling and switches

- **Irreversible direction and refinement-order verification**: relies on irreversibility scale bound $r$ of $\Omega$ (Section (2) Scale markers) to verify whether the unidirectional evolutionary direction of $V_0 \to V_1$ is valid; if monotonic refinement consistency between evolutionary sequences and readout changes is required, `Continuity` (Section (6.1) Structure preservation) is enabled to constrain candidate mechanisms $W$.
- **Parsimony hypothesis selection**: due to the absence of intermediate readouts $o$, intermediate paths exhibit high overlap; candidate evolutionary sequences must be grouped into operator family $\mathcal{W}_I$ and selected via `Parsimony` (Section (6.2) Information compression) to yield minimal hypotheses (such as shortest edit distance).

#### (10.3) Multi-step specialization and safety boundaries

- **`[Static chain]`**: decomposes $V_0 \to V_1$ into a hypothetical state sequence $V_0 \to V_{t_1} \to \dots \to V_1$ for piecewise approximation.
- **`[Dynamic orchestration]`**: manifests as iteratively adjusting evaluation dimensions $\Omega$ during long-term retrospectives (must strictly obey Section (7.2) Baseline migration boundaries).
- **Dual-end chaos boundary**: triggering `[B-V0-CHAOS]` or `[B-V1-CHAOS]` at either endpoint removes anchors and causes failure.

### (11) `[0, 1, 0 | 0]` | Unknown $(V_0, W)$ (degenerate state $V_1 \sim V_0$)

> **Known / Unknown**: Known $(\Omega)$ | Unknown $(V_0, W)$  
> **Inherited traits**: `[T-V0:0]` + `[T-O:1]` + `[T-W:0]` + `[T-V1:0]`

#### (11.1) Sub-type decompression

- **Sub-a (Blind-test readout decoding)**: given output readout $o$ and scale $\Omega$ (such as initial triage of anomaly alerts or deciphering ancient scripts), concurrently infers both the black-box mechanism $W$ and original input $V_0$.
- **Sub-b (Synthetic test benchmark design)**: given only target baseline $\Omega$, inversely designs a synthetic test benchmark $(W, V_0)$ capable of producing valid signals.

#### (11.2) Core coupling and switches

- **Dual underdetermination dilemma**: concurrently faces the dual underdetermination dilemma of observational blind spots ($\sim_{\mathcal{W}_I}$) and operator functional overlap ($\approx_{\mathcal{V}_J}$).
- **Structural priors and parsimonious locking**: structural priors (such as `Equivariance` or `Naturality`, Section (6.1) Structure preservation) must be forcibly introduced, and candidate operators grouped into $\mathcal{W}_I$ with `Parsimony` activated (solving for minimal sub-index $I' \subseteq I$ over index domain $I$, Section (6.2) Information compression) to lock in an interpretable minimal solution among infinitely many $(W, V_0)$ combinations.

#### (11.3) Multi-step specialization and safety boundaries

- **`[Static chain]`**: relies on offline decoding of historical static log sequences $[o_1, \dots, o_k]$.
- **`[Dynamic orchestration]`**: manifests as injecting probing interventions (actively perturbing external conditions to observe changes in $o$) to peel open the black box step by step.
- **Persistent redundancy characteristic**: `[B-W-REDUND]` (operator functional redundancy) is an inherent norm in this type.

### (12) `[0, 1, 0 | 1]` | Unknown $(V_0, W)$ (evolving state $V_1 \neq V_0$)

> **Known / Unknown**: Known $(\Omega \mid V_1)$ | Unknown $(V_0, W)$  
> **Inherited traits**: `[T-V0:0]` + `[T-O:1]` + `[T-W:0]` + `[T-V1:1]`

#### (12.1) Sub-type decompression

- **Sub-a (Bidirectional tracing with intermediate readouts)**: given monitor readouts $o$ and current patient state $V_1$, concurrently infers original healthy baseline $V_0$ and pathogenic cause $W$.
- **Sub-b (Pure-remnant bidirectional inference)**: given only final remnant $V_1$ and measurement standard $\Omega$ (such as archaeological fragments), concurrently conjectures original artifact $V_0$ and degradation/fabrication process $W$.

#### (12.2) Core coupling and switches

- **Irreversibility and dual coupling**: faces information dissipation at irreversibility scale $r$ coupled with $(V_0, W)$ dual underdetermination; pure passive backward inference is typically unsolvable.
- **Role-reversal active probing**: primary breakthrough mechanism involves temporarily assigning present state $V_1$ as a new input slot $V_0'$ and applying auxiliary probes $W_{\text{aux}}$ to obtain new readouts, thereby narrowing observational blind spots $\sim_{\mathcal{W}_I}$.

#### (12.3) Multi-step specialization and safety boundaries

- **`[Static chain]`**: relies on multi-dimensional scanning of $V_1$ using standardized forensic checklists.
- **`[Dynamic orchestration]`**: specializes into closed-loop forensics of "probing intervention—hypothesis refinement" (such as emergency resuscitation alongside differential diagnosis, or competitor teardown).

### (13) `[0, 0, 1 | 0]` | Unknown $(V_0, \Omega)$ (degenerate state $V_1 \sim V_0$)

> **Known / Unknown**: Known $(W)$ | Unknown $(V_0, \Omega)$  
> **Inherited traits**: `[T-V0:0]` + `[T-O:0]` + `[T-W:1]` + `[T-V1:0]`

#### (13.1) Sub-type decompression

- **Sub-a (Blank template awaiting input)**: both rule $W$ and scale $\Omega$ are ready (such as blank assessment forms or compiled functions), awaiting input $V_0$ to produce readout $o$.
- **Sub-b (Pure abstract rule suspension)**: defines only pure operational structure or rule form (such as uninstantiated formulas or chess rules) without yet binding a concrete measurement baseline $\Omega$.

#### (13.2) Core coupling and switches

- **Topological skeleton establishment**: embodies Section (1) Functional slots ("presupposing no domain ontology"), establishing solely the topological skeleton of role assignment.
- **Abstract interface contract**: `Homomorphism` or `Continuity` (Section (6.1) Structure preservation) may be pre-mounted as an abstract interface contract for $W$, awaiting verification once $V_0$ and $\Omega$ are bound.

#### (13.3) Multi-step specialization and safety boundaries

- **`[Static chain]`**: manifests as an abstract workflow template (Pipeline Template).
- **`[Dynamic orchestration]`**: manifests as a rule engine or state machine definition (such as unstarted chess rules).
- **Post-binding anomaly boundaries**: immune to "missing operator structure" `[B-W-MISS]` (since $W$ is explicitly given), yet upon future binding of $\Omega$, if $W$'s range fails to cover target readouts, unmapped-region `[B-W-MISS]` may still trigger; if rules contain internal contradictions, `[B-O-PARA]` triggers immediately.

### (14) `[0, 0, 1 | 1]` | Unknown $(V_0, \Omega)$ (evolving state $V_1 \neq V_0$)

> **Known / Unknown**: Known $(W \mid V_1)$ | Unknown $(V_0, \Omega)$  
> **Inherited traits**: `[T-V0:0]` + `[T-O:0]` + `[T-W:1]` + `[T-V1:1]`

#### (14.1) Sub-type decompression

- **Sub-a (Inverse-mapping recovery under fixed scale)**: given present state $V_1$, evolution rule $W$, and measurement baseline $\Omega$ (such as backward inference from residual supply-chain inventory), directly solves the inverse mapping to recover $V_0$.
- **Sub-b (Extreme boundary singularity backward tracing)**: given present state $V_1$ and evolutionary law $W$ (such as backward inference toward the Big Bang), existing $\Omega$ breaks down at extreme boundaries, requiring concurrent construction of a new baseline scale alongside backward inference of $V_0$.

#### (14.2) Core coupling and switches

- **Irreversible blind-spot recovery**: strictly bounded by $r$-order irreversibility upper limit—if $W$ exhibits information dissipation at or below order $r$, $V_0$ can only be recovered up to the candidate range constrained by the observational blind-spot partition ($\sim_{\mathcal{W}_I}$).
- **Singularity baseline migration**: approaching singularities in Sub-b requires executing baseline migration (Section (7.2) Baseline migration boundaries) to switch $(n, r)$ scales.

#### (14.3) Multi-step specialization and safety boundaries

- **`[Static chain]`**: integrates backward step-by-step into the past along known evolutionary equation $W^{-1}$.
- **`[Dynamic orchestration]`**: manifests in crime-scene reconstruction as adjusting backward timeline branches based on newly discovered physical evidence.
- **Singularity physical boundary**: reaching chaotic singularities (`[B-V0-CHAOS]` or `[B-V1-CHAOS]`) hits an absolute physical boundary.

---

## Core unknowns = $3$ (All-core-unknown group)

In this group, all three leading core slots are undetermined ($k=3$), with only the terminal state slot `| V_1 = 1` given (`[0, 0, 0 | 0]` is the null problem, excluded by the $2^4 - 1$ rule).

### (15) `[0, 0, 0 | 1]` | Unknown $(V_0, \Omega, W)$ (evolving state $V_1 \neq V_0$)

> **Known / Unknown**: Known $(\mid V_1)$ | Unknown $(V_0, \Omega, W)$  
> **Inherited traits**: `[T-V0:0]` + `[T-O:0]` + `[T-W:0]` + `[T-V1:1]`

#### (15.1) Sub-type decompression

- **Sub-a (Normative vision construction)**: takes $V_1$ as a future vision (such as building a startup from scratch), requiring initial definition of success baseline $\Omega$ (and target readout $o$), followed by evaluating current origin $V_0$ and exploring achievement paths $W$.
- **Sub-b (Descriptive pure-remnant observation)**: takes $V_1$ as an unknown specimen (such as deep-space celestial remnants), requiring initial construction of probe $W$ and classification baseline $\Omega$ to obtain current readout $o$, subsequently deducing precursor $V_0$.

#### (15.2) Core coupling and switches

- **Baseline property establishment**: system degrees of freedom are at their maximum, with all mechanisms awaiting activation; core task is establishing an $\Omega$ possessing `Decidability` and `Completeness / Covering` (Section (6.3) Additional structural properties of $\Omega$).
- **Bundling decomposition**: decomposes complex creation or exploration processes into manageable substructures via `Bundling` (Section (7.1) Bundling boundaries).

#### (15.3) Multi-step specialization and safety boundaries

- **`[Static chain]`**: restricted to an initial single-step static snapshot of $V_1$.
- **`[Dynamic orchestration]`**: overwhelmingly relies on this mode (such as the "Build-Measure-Learn" loop in lean startups) to continuously refine $W$ and $\Omega$.
- **High-freedom runaway risk**: highly prone to triggering `[B-O-TRIV]` (baseline triviality) due to vague goals, or `[B-SEQ-SELF]` (self-referential bleed caused by mutating success criteria).

---

## Notation and terminology

This section serves as the normative terminology index (Single Source of Truth) for the entire project; all naming, translations, and references in upper-level specifications shall adhere to it. Foundational transition notation and bracket syntax are defined in `Core notation` above.

### (1) Terminology

#### (1.1) Slots, transitions, and scales

- **Target / Baseline / Operator slot** ($V$ / $\Omega$ / $W$): the three foundational functional slots in environment $\mathcal{E}$ distinguishing items solely by role and operational rules (Section (1) Functional slots).
- **Readout** ($o = \mathrm{obs}(W, V_0) \in \Omega$): the evaluation output written into the baseline slot $\Omega$ when operator $W$ acts on initial target $V_0$ during a single-step transition (Section (3) Transition, degenerate cases, and rewrite closure).
- **Degenerate readout** ($\langle W, V_0 \rangle \to o$): the single-output shorthand form used when a transition satisfies either an identity update ($V_1 = V_0$) or scoped relative indistinguishability ($V_1 \sim_{\mathcal{W}_I} V_0$) (Section (3.1) Degenerate readout notation).
- **Scale markers** ($(n, r)$): relational resolution coordinates attached to $\Omega$, where $n$ bounds distinguishable equivalence path orders ($\simeq_n$) and $r$ bounds permitted unidirectional irreversible transition orders (Section (2) Scale markers).
- **Lambda cube markers** ($(x, y, z)$): structural coordinates attached to $W$ marking potential assembly degrees of freedom—terms depending on types, types depending on types, and types depending on terms, respectively (Section (2) Scale markers).

#### (1.2) Duality and blind spots

- **Relative duality**: the dual mechanism characterizing indistinguishability partitions via an external indexed operator family $\mathcal{W}_I$ and an indexed operand family $\mathcal{V}_J$ (Section (4) Relative duality).
- **Observational blind spots** ($\sim_{\mathcal{W}_I}$): internal structural differences within the $V$ slot that remain indistinguishable under the joint evaluation of operator family $\mathcal{W}_I$ and baseline $\Omega$ (Section (4) Relative duality).
- **Operator overlap / Functional redundancy** ($\approx_{\mathcal{V}_J}$): distinct operators yielding $\simeq_n$-equivalent readouts across the entire test operand family $\mathcal{V}_J$ (Section (4) Relative duality).

#### (1.3) Conditional switches

- **Homomorphism**: preservation by $\mathrm{obs}(W, -)$ up to $\simeq_n$ of algebraic operations externally supplied on both $V$ and $\Omega$ (Section (6.1) Structure preservation).
- **Continuity**: preservation by $\mathrm{obs}(W, -)$ of direction or refinement orders externally supplied on $V$ and $\Omega$ compatible with irreversibility bound $r$ and $\simeq_n$ (and preservation of limits only if corresponding completion structure is supplied) (Section (6.1) Structure preservation).
- **Equivariance**: commutation up to $\simeq_n$ of $\mathrm{obs}(W, -)$ with compatible transformation actions $G$ supplied on both slots (Section (6.1) Structure preservation).
- **Naturality**: the natural commutation condition satisfied between an operand-indexed operator family $W_{(-)}$ and a transition pair $(f, f_\ast)$ on $V$ and $\Omega$ (Section (6.1) Structure preservation).
- **Faithfulness / Point-separation**: the blind-spot-free guarantee that observational equivalence refines a supplied equivalence relation on the $V$ slot ($v \sim_{\mathcal{W}_I} v' \implies v \simeq_V v'$) (Section (6.2) Information compression).
- **Parsimony**: the principle of selecting a minimal sub-index $I' \subseteq I$ under a cost order on operator index domain $I$ that preserves the blind-spot partition up to logical extensionality ($\forall v, v',\; v \sim_{\mathcal{W}_{I'}} v' \iff v \sim_{\mathcal{W}_I} v'$) (Section (6.2) Information compression).
- **Decidability**: an explicit, well-defined predicate on $\Omega$ determining whether any two readouts satisfy $\simeq_n$ (Section (6.3) Additional structural properties of $\Omega$).
- **Completeness / Covering**: an essential covering condition up to $\simeq_n$ relative to $(\mathcal{W}_I, \mathcal{V}_J)$, ensuring no isolated scale regions within the active baseline scope remain unreachable (Section (6.3) Additional structural properties of $\Omega$).
- **Aggregatability**: a native associative composition structure on $\Omega$ enabling fold rule $F$ to reduce sequences via native algebraic composition rather than arbitrary lossy projection (Section (6.3) Additional structural properties of $\Omega$).

#### (1.4) Sequences, bundling, and boundary guardrails

- **Trace container & Fold rule** ($\mathrm{Trace}(\Omega)$ and $F$): the step-ordered readout sequence $\tau = [o_1, \dots, o_k]$ recording outputs from pre-ordered sequence $\vec{W}$, paired with mapping $F : \mathrm{Trace}(\Omega) \to \Omega$ that reduces traces and bears sequence-compression distortion attribution (Section (5) Static sequence reduction and trace encapsulation).
- **Sequence orchestration**: the external scheduling mechanism that dynamically selects or synthesizes subsequent operators $W_t$ based on prior readouts $o_{t-1}$, strictly separated from single-step transition axioms (System positioning Section (2) Non-goals, Section (2) Scale markers).
- **Bundling**: the out-of-step operation packaging multiple outputs or composite configurations into a single $V$-slot occupant; it is non-invertible and must not implicitly embed fold rule $F$ (Section (7) Bundling and baseline migration, Section (7.1) Bundling boundaries).
- **Baseline / Threshold migration** ($\Omega \to \Omega'$): the external operation switching the environment to a new baseline slot and scale $(n', r')$ when the active $(n, r)$-scale is inadequate; it initiates an independent $\mathrm{Trace}(\Omega')$ and attributes baseline-discontinuity distortion to $\Omega$ (Section (7) Bundling and baseline migration, Section (7.2) Baseline migration boundaries).

### (2) Mutation and attribution semantics

- **Rewrite closure guardrail**: the protective constraint enforcing that when an operator $W_\ast$ placed in $V_0$ is updated to $V_1 = W_\ast'$, modifications remain strictly closed within $W_\ast$, preserve valid $W$-slot status, and still target the original $\Omega$ (Section (3.2) Rewrite closure guardrail).
- **In-band / Out-of-scope mutation**: controlled updates $V_0 \to V_1$ (including compliant rewrites $W_\ast \to W_\ast'$) permitted within single-step transition, contrasted against prohibited out-of-scope mutations that alter the active outer $\Omega$, $(n, r)$, or $F$ as a side effect (System positioning Section (2) Non-goals, Section (3.2) Rewrite closure guardrail).
- **Self-referential bleed**: the layer-violation phenomenon wherein $W_\ast$ or a configuration containing a structural copy of $\Omega$ bundled into $V_0$ attempts to trigger outer baseline migration or mutate ambient rules during execution (Section (7.2) Baseline migration boundaries).
