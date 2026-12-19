---
title: "[spec] VOW Lens Framework"
aliases: []
up: []
tags:
  - layer/spec
  - lang/en
originated: 2026-12-11
updated: 2026-12-18
status: "draft"
---

# [spec] VOW Lens Framework

> `Status: Draft` | `Updated: 2026-12-18`

Goal: Formalize role-based observation and slot transitions by referencing borrowed structural concepts without presupposing domain semantics or claiming a formal theory.

Written to record thoughts and for practical use.

---

## System positioning

The VOW lens is a pure relational skeleton built on relative scales. As long as the role assignments of the functional slots $(V, \Omega, W)$ are clearly specified and the operational rules adhere to boundary constraints, the entire transition and distortion-attribution mechanism operates consistently regardless of scale level or concrete domain semantics.

### (1) Goals

- Ontologically neutral operational core: Specify an evaluation and state-transition environment ($\mathcal{E}$) where items are distinguished strictly by functional slot $(V, \Omega, W)$ and operational rules ($\mathrm{obs}$, $\mathrm{upd}$, $F$), without requiring pre-existing domain ontologies or set-theoretic foundations.
- Explicit distortion and boundary attribution: Isolate and attribute structural loss strictly to its originating mechanism—trace compression ($F$), composite packaging (bundling), or reference-space switching (baseline migration)—rather than conflating them with single-step operator behavior.
- Scale-bounded discrimination without full categorical overhead: Parameterize equivalence resolution ($n$) and irreversible transition depth ($r$) on $\Omega$ via lightweight relational axioms, avoiding full higher-categorical coherence machinery.
- Modular structural opt-in: Keep algebraic, topological, or information-theoretic properties (Section (6)) strictly decoupled as external conditional switches rather than implicit core axioms.

### (2) Non-goals

- Foundational set-theoretic or categorical reconstruction: This specification does not construct a universal ambient category, assume universal product objects ($\Omega \times V$), or import set-theoretic axioms beyond syntactic parameter indexing $(I, J)$.
- Dynamic policy generation or closed-loop control: Selecting or synthesizing subsequent operators $W_{t+1}$ dynamically from prior readouts $o_{t}$ belongs to external sequence orchestration; the core specification governs static pre-ordered sequences ($\vec{W}$) and unactivated assembly markers $(x, y, z)$.
- Lossless state recovery or universal serialization: Bundling composite outputs into $V$ is a single-slot packaging operation rather than a lossless invertible pairing, and trace folding ($F$) is not assumed to be information-preserving unless external structure (Section (6.3)) is supplied.
- Self-referential environment mutation: Executing rewritten operators ($W_\ast \rightarrow W_\ast^{\prime}$) or bundled configuration copies inside $V_0$ is strictly bound by rewrite closure guardrails and does not serve as a mechanism for in-band mutation of $\Omega$, $(n, r)$, or $F$.

## Core notation

- $\mathcal{E}$ : slot-bearing environment holding items distinguished solely by functional slot and operational rules ($\mathrm{obs}$, $\mathrm{upd}$, $F$), without domain or ontological commitments.
- $V_0, V_1$ : items occupying the $V$ slot (target slot) before and after a single-step transition, respectively.
- $\Omega$ : baseline slot receiving single-step readouts, fixed within an active scope and carrying relational scale markers $(n, r)$ (inspired by $(n, r)$-categories, bounding distinguishable equivalence path orders at $n$ and irreversible transition orders at $r$) and equivalence $\simeq_{n}$.
- $W$: operator slot (occupied by the evaluation/transition rule governing the dual-output transition $\langle W, V_0 \rangle \to \langle o, V_1 \rangle$ via $\mathrm{obs}$ into $\Omega$ and $\mathrm{upd}$ on $V$).
- $\langle W, V_0 \rangle \to \langle o, V_1 \rangle$ : single-step dual-output transition jointly yielding readout $o = \mathrm{obs}(W, V_0)$ in $\Omega$ and slot update $V_1 = \mathrm{upd}(W, V_0)$.
- $\mathrm{Trace}(\Omega)$ and $F$ : trace space of ordered sequence containers $\tau = [o_1, \dots, o_k]$ preserving step ordering from a pre-ordered static sequence $\vec{W}$, paired with parameterized fold rule $F : \mathrm{Trace}(\Omega) \to \Omega$ that reduces traces and carries sequence-compression distortion attribution.
- Syntax conventions (delimiter roles) : angle brackets $\langle \cdot, \cdot \rangle$ denote active dual-element transition pairs (input coupling $\langle W, V_0 \rangle$ and output pair $\langle o, V_1 \rangle$); parentheses $(\cdot)$ denote static pre-ordered operator sequences $\vec{W}$ or external index families; square brackets $[\cdot]$ denote step-ordered readout trace containers $\tau \in \mathrm{Trace}(\Omega)$ eligible for reduction via $F$.

## Formalization

### (1) Functional slots

Three functional slots exist in $\mathcal{E}$:

- $V$: target slot (occupied by the item undergoing evaluation and state transition).
- $\Omega$: baseline slot (reference space / codomain) fixed within a given operational scope; baseline migration is isolated as an independent external operation (see Section (7)).
- $W$: operator slot (occupied by the evaluation/transition rule mapping from $V$ to $\Omega$).

Occupants are distinguished solely by functional slot and operational rules ($\mathrm{obs}$, $\mathrm{upd}$, $F$), without ontological isolation or domain commitments. Any item with internal structure may occupy the $V$ slot. Indexing notation is used solely for external parameter indexing, test families, and quotient partitioning, without importing set-theoretic axioms.

### (2) Scale markers

The following two sets of coordinates serve as structural scale markers for discriminative resolution and assembly degrees of freedom, without importing theorems or internal constructions from external domains.

○ $(n, r)$-scale attached to $\Omega$:

- $n$: upper bound on distinguishable equivalence path orders; above order $n$, only binary path existence ("path exists / no path exists") is retained, determining the equivalence relation $\simeq_{n}$.
- $r$: upper bound on retained irreversible directions; asymmetric (non-invertible) transitions are permitted at or below order $r$, whereas all transitions above order $r$ must be invertible.

○ Lambda cube markers attached to $W$:

*(Note: Although not utilized in the subsequent sections on static $\vec{W}$ sequences, this scale is explicitly retained here as a structural signpost indicating potential assembly degrees of freedom for dynamic orchestration and cross-type transitions; see [vowl_spec_03.en](vowl_spec_03.en.md).)*

- $x$: whether terms depend on types.
- $y$: whether types depend on types.
- $z$: whether types depend on terms.

In static usage, $x$, $y$, and $z$ mark potential assembly degrees of freedom only; dynamically selecting $W$ based on a prior step's readout belongs to external sequence generation rather than single-step rules.

### (3) Transition, degenerate cases, and rewrite closure

The single-step dual-input, dual-output transition is defined without assuming pre-existing item ontologies:

$$\langle W, V_{0}\rangle \rightarrow \langle o, V_{1}\rangle$$

The first output is the readout $o = \mathrm{obs}(W, V_0)$ (landing in $\Omega$), and the second output is the slot update $V_1 = \mathrm{upd}(W, V_0)$. Placing both outputs together into the $V$ slot requires an explicit bundling operation first (see Section (7)).

#### (3.1) Degenerate readout notation

Two cases abbreviate to the single-output form $\langle W, V_0 \rangle \to o$ (where $o = \mathrm{obs}(W, V_0)$ lands in $\Omega$):

1. Identity update: $V_{1}$ is identical to $V_{0}$ under the baseline rewrite rule (i.e., $\mathrm{upd}(W, V_0)$ introduces no structural change).
2. Relative indistinguishability (scoped): within a fixed operator family $\mathcal{W}_I = (W_i)_{i \in I}$ and fixed $\Omega$, $V_1 \sim_{\mathcal{W}_I} V_0$ (abbreviated strictly within that active scope; any underlying structural divergence remains attributable to $\mathcal{W}_{I}$'s observational blind spot if $I$ or $\Omega$ is later extended).

#### (3.2) Rewrite closure guardrail

When a $W$-slot occupant $W_\ast$ is placed into the $V_{0}$ slot (acting as an operand rather than the active operator) and yields $V_1 = W_\ast'$, modifications are strictly closed within $W_\ast$:

- Validity preservation: $W_\ast^{\prime}$ must remain a valid $W$-slot occupant targeting the original $\Omega$.
- Scope invariance: mutating $\Omega$, its $(n, r)$-scale, or the fold rule $F$ as an out-of-scope mutation of updating $V_{0}$ is prohibited (see Sections (5) and (7.2)).

### (4) Relative duality

Indexing notation is used solely for external index domains $I$ and $J$.

Given an indexed operator family $\mathcal{W}_I = (W_i)_{i \in I}$ and an indexed operand family $\mathcal{V}_J = (V_j)_{j \in J}$:

$$v \sim_{\mathcal{W}_{I}}v^{\prime} \iff \forall i \in I, \; \mathrm{obs}(W_{i}, v)\simeq_{n}\mathrm{obs}(W_{i}, v^{\prime})$$

$$W \approx_{\mathcal{V}_{J}}W^{\prime} \iff \forall j \in J, \; \mathrm{obs}(W, V_{j})\simeq_{n}\mathrm{obs}(W^{\prime}, V_{j})$$

- $\simeq_{n}$ denotes reversible equivalence paths in $\Omega$ up to order $n$; unidirectional irreversible transitions at or below order $r$ do not satisfy $\simeq_{n}$-equivalence.
- $\sim_{\mathcal{W}_{I}}$ characterizes observational blind spots: structural differences in $V$ that remain indistinguishable under the joint evaluation of $\mathcal{W}_{I}$ and $\Omega$.
- $\approx_{\mathcal{V}_{J}}$ characterizes operator overlap (functional redundancy): distinct $W$ items yielding $\simeq_{n}$-equivalent readouts across $\mathcal{V}_J$ (which manifests as functional redundancy when equivalent rules are placed at distinct indices $i \neq i'$ within $\mathcal{W}_I$).
- Blind-spot recovery, adding discriminating operators, and irreversible transitions are governed respectively by refining $\sim_{\mathcal{W}_{I}}$, extending the index domain $I$ with new $W_{i}$, and the irreversibility bound $r$.

### (5) Static sequence reduction and trace encapsulation

Given a pre-ordered static sequence $\vec{W} = (W_1, \dots, W_k)$, each step transitions $V_{t-1}$ to $V_{t}$ and records $o_t = \mathrm{obs}(W_t, V_{t-1})$ into an ordered sequence container $\mathrm{Trace}(\Omega)$:

$$\langle \vec{W}, V_{0}\rangle \rightarrow \langle \tau, V_{k}\rangle ,\quad \tau = [o_{1},\dots ,o_{k}] \in \mathrm{Trace}(\Omega)$$

- Every step's readout $o_{t}$ lands in $\Omega$.
- Single-step transition corresponds to the degenerate case $k = 1$.
- Step-ordering effects are preserved directly by the sequence structure $[o_1, \dots, o_k]$.
- Compressing a trace sequence back into a single baseline element is governed by a parameterized fold rule $F : \mathrm{Trace}(\Omega) \to \Omega$; any information distortion introduced by sequence compression is attributed strictly to $F$, rather than to $W_{t}$ or $\Omega$.

### (6) Conditional switches

Subsections (6.1)–(6.3) require prerequisite structure to be supplied before activation. Without such external supply, none of these properties are assumed by the core environment $\mathcal{E}$.

#### (6.1) Structure preservation

- Homomorphism: requires binary or algebraic operations supplied on both $V$ and $\Omega$ such that $\mathrm{obs}(W, -)$ preserves the operation up to $\simeq_{n}$.
- Continuity: requires a direction or refinement order (compatible with bound $r$ and $\simeq_{n}$) externally supplied on $V$ and $\Omega$ such that $\mathrm{obs}(W, -)$ preserves this directional order (and preserves limits only if corresponding completion structure is supplied).
- Equivariance: requires compatible transformation actions $G$ supplied on both slots such that $\mathrm{obs}(W, g \cdot V) \simeq_n \rho(g) \cdot \mathrm{obs}(W, V)$.
- Naturality: requires an operand-indexed operator family $W_{(-)}$ (indexed by $V$-slot items as an external index domain) and a supplied transition pair $(f, f_\ast)$ on $V$ and $\Omega$ respectively, such that $\mathrm{obs}(W_{V'}, f(V)) \simeq_n f_\ast(\mathrm{obs}(W_V, V))$ (for $f: V \to V'$).

#### (6.2) Information compression

- Faithfulness / point-separation: requires $\sim_{\mathcal{W}_{I}}$ and an explicitly supplied equivalence relation $\simeq_{V}$ on the $V$ slot such that $v \sim_{\mathcal{W}_I} v' \implies v \simeq_V v'$.
- Parsimony: requires a reduction or cost order supplied on the external index domain $I$ and a minimal sub-index $I' \subseteq I$ (corresponding to $\mathcal{W}_{I^{\prime}}$) that preserves the blind-spot partition up to logical extensionality (i.e., $\forall v, v',\; v \sim_{\mathcal{W}_{I'}} v' \iff v \sim_{\mathcal{W}_I} v'$).

#### (6.3) Additional structural properties of $\Omega$

- Decidability of $\simeq_{n}$: requires an explicit, well-defined decision predicate on $\Omega$ determining whether any two readouts satisfy $\simeq_{n}$.
- Completeness / Covering: requires an essential covering condition up to $\simeq_{n}$ relative to a specified operator family $\mathcal{W}_{I}$ and operand family $\mathcal{V}_{J}$ (i.e., for any valid target readout $o$ in scope, there exist $i \in I$ and $j \in J$ such that $\mathrm{obs}(W_i, V_j) \simeq_{n} o$), ensuring no isolated scale regions within the active baseline scope remain unreachable by $(\mathcal{W}_I, \mathcal{V}_J)$.
- Aggregatability: requires an associative composition structure (such as a general monoid or a commutative lattice operation) supplied natively on $\Omega$ so that $F : \mathrm{Trace}(\Omega) \to \Omega$ reduces sequences via native algebraic composition rather than arbitrary lossy projection (note: if a commutative structure is selected, the resulting erasure of step-order effects is explicitly attributed to the choice of that switch structure).

### (7) Bundling and baseline migration

Both bundling and baseline (threshold) migration remain strictly outside single-step transition and are never merged into $\langle W, V_0 \rangle \to \langle o, V_1 \rangle$. Bundling alters what is packaged as a single $V$-slot occupant, whereas baseline migration alters the reference space $\Omega$ and scale $(n, r)$.

○ Bundling

- Condition of application: when multiple outputs (such as $\langle o, V_1 \rangle$) or an entire composite configuration must be placed into the $V$ slot.
- Operational effect: constructs a single composite $V$-slot occupant.
- Scope invariants (prohibited out-of-scope mutations): must not alter $\Omega$, must not alter $F$, and does not assert a lossless invertible pairing (universal product property).
- Distortion attribution: attributed to the relational structures frozen or flattened during packaging.

○ Baseline (threshold) migration

- Condition of application: when the active $(n, r)$-scale is too permissive or too restrictive and cannot be resolved merely by substituting $W$ within the current $\Omega$.
- Operational effect: transitions the environment to a new baseline $\Omega^{\prime}$ and its associated scale $(n', r')$.
- Scope invariants (prohibited out-of-scope mutations): must not disguise itself as multi-step transition under the original $\Omega$, and must not append post-migration readouts into the prior $\mathrm{Trace}(\Omega)$.
- Distortion attribution: attributed to the baseline discontinuity itself; readouts across $\Omega$ and $\Omega^{\prime}$ are not directly comparable under a single $\simeq_{n}$ relation.

#### (7.1) Bundling boundaries

- Single-slot placement only: packages current outputs or configurations into a valid $V$-slot occupant without retroactively promoting dual-input, dual-output transitions into a lossless product structure in $\mathcal{E}$. Once bundled, the composite item is governed by the rewrite closure guardrail (see Section (3.2)) without altering external sequence-indexing semantics.
- Non-invertibility of bundling: subsequent evaluation of a bundled item acts on the packaged whole rather than guaranteeing lossless recovery of its unbundled components.
- No silent compression: fold rule $F$ must not be implicitly embedded inside bundling; any trace reduction prior to bundling must be explicitly recorded as an application of $F$.

#### (7.2) Baseline migration boundaries

- Trace isolation: switching from $\Omega$ to $\Omega^{\prime}$ initiates an independent $\mathrm{Trace}(\Omega')$; incorporating prior records requires an explicitly defined remapping or re-evaluation rather than silent concatenation.
- Tiered diagnostic attribution: if substituting $W$ within the fixed $\Omega$ still fails to separate distinct $V$ items, the discriminative bottleneck resides in either $\mathcal{W}_{I}$ or $\Omega$; baseline-discontinuity distortion is formally accounted to $\Omega$ when an explicit baseline migration is executed to resolve that bottleneck.
- Preventing self-referential bleed: when $W_\ast$ or an entire configuration (even one containing a structural copy of $\Omega$) is bundled into $V_{0}$, the rewrite closure guardrail remains strictly in force—the internal copy acts solely as passive operand data isolated from the active scoped $\Omega$. Updates may yield $W_\ast^{\prime}$ or modify the bundled operand, but must never trigger baseline migration as an out-of-scope mutation.

## Notation and terminology

This section serves as the normative terminology index (Single Source of Truth) for the entire project; all naming, translations, and references in upper-level specifications shall adhere to it. Foundational transition notation and bracket syntax are defined in `Core notation` above.

### (1) Core terminology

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
- **Equivariance**: commutation up to $\simeq_n$ of $\mathrm{obs}(W, -)$ with compatible transformation actions $G$ supplied on $V$ and $\Omega$ (Section (6.1) Structure preservation).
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

## Non-normative appendix

### (1) Examples and use cases

Because the core specification remains ontologically neutral, it can be instantiated across diverse domains without altering its underlying transition rules:

- Scale-agnostic general skeleton: Applicable whether the target occupant in $V$ is micro-level source code or a single experiment, or macro-level business strategy or an entire legacy configuration, provided the functional slot roles $(V, \Omega, W)$ are clearly assigned.
- Modular orchestration and rule swapping: Fold rules ($F$) and conditional switches (Section (6)) act as decoupled components, while stateless execution is natively supported via degenerate identity transitions (Section (3.1)). When an outer scheduler (human or system) determines that a reduction strategy or orchestration topology (such as a DAG feeding static $\vec{W}$ paths) is unsuitable, it can swap the external scheduler or configure a new $F$ between runs without altering underlying single-step observation ($\mathrm{obs}$).
- Clear variation boundaries and distortion attribution: Strictly separates readout evaluation ($\mathrm{obs}$), state perturbation ($\mathrm{upd}$), operator/probe rewrite ($W_\ast\rightarrow W_\ast^{\prime}$), trace compression ($F$), and baseline threshold migration $(\Omega \to \Omega')$, ensuring every unit of structural change or information loss has explicit accountability during controlled operator evolution or compression.
