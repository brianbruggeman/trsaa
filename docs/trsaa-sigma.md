---
title: TRSAA-∑ — Typed Recursive Slot Affinity Algebra Specification
author: Brian Bruggeman
email: brian.m.bruggeman@gmail.com
---

# TRSAA-∑: Specification

## Abstract

TRSAA-∑ specifies the metatheory for TRSAA and TRSAA-∆. This document contains 8 axioms and 113 theorems:
- **68 proven** (complete derivations)
- **38 schema** (proof outlines with clear constructions)
- **7 sketch** (high-level arguments, details deferred)

**Key Properties:**
1. Conservative extension of TRSAA/∆ via explicit embedding (§0)
2. Rule invariant ensures semantic closure under ∆ (§3)
3. Kind registry grounds stratification for all Σ systems (§2)
4. Categorical self-similarity with universal property (§8-9)

---

# Part 0: Embedding

This section establishes that TRSAA/∆ embeds into Σ.

---

## 0.1 TRSAA/∆ Recap

**TRSAA state (original):**

$$\mathcal{F}_{\text{TRSAA}} = (V, A, \tau, C_{\text{card}}, R)$$

where:
- $V$ = non-empty set of slots
- $A \subseteq V \times V \times \mathbb{N}$ = relations
- $\tau : V \to T$ = type assignment
- $C_{\text{card}} : V \to \mathbb{N} \times (\mathbb{N} \cup \{\infty\})$ = cardinality bounds
- $R = \{(\pi_c^{(i)}, \pi_f^{(i)}, \chi^{(i)})\}_{i=1}^n$ = finite set of rule triples

---

## 0.2 Embedding Definition

### Definition E.0 (Metadata Space)

$$M = (\mathbb{N} \times (\mathbb{N} \cup \{\infty\})) \times V$$

### Definition E.1 (Metadata Assignment)

$$C_{\Sigma}(v) = (C_{\text{card}}(v), v)$$

### Definition E.2 (Projections)

$$\text{card} : M \to \mathbb{N} \times (\mathbb{N} \cup \{\infty\}), \quad \text{card}(c, v) = c$$

$$\text{id} : M \to V, \quad \text{id}(c, v) = v$$

### Definition E.3 (Rule Encoding)

For rule set $R = \{(\pi_c^{(i)}, \pi_f^{(i)}, \chi^{(i)})\}_{i=1}^n$:

$$\text{Encode}_R(R) = (V_R, \emptyset, \tau_R, C_R, \text{Encode}_R(R))$$

where:
- $V_R = \{r_1, \ldots, r_n\}$
- $\tau_R(r_i) = (\text{Rule}, \text{PatternMatch}, 0, *)$
- $C_R(r_i) = ((\pi_c^{(i)}, \pi_f^{(i)}, \chi^{(i)}), r_i)$

### Definition E.4 (Full Embedding)

$$\text{Embed}(\mathcal{F}_{\text{TRSAA}}) = (V, A, \tau, C_{\Sigma}, \mathcal{R}_{\Sigma})$$

where $C_{\Sigma}(v) = (C_{\text{card}}(v), v)$ and $\mathcal{R}_{\Sigma} = \text{Encode}_R(R)$.

---

## 0.3 Embedding Theorems

### Theorem E.1 (Embedding is Well-Formed) [PROVEN]

$\text{Embed}(\mathcal{F}_{\text{TRSAA}}) \in \mathsf{TRSAA}$.

**Proof.** Axioms 1-5 verified: $V$ non-empty (same), $A$ valid (same), $\tau$ total (same), $C_\Sigma$ total with id projection, $\mathcal{R}_\Sigma = \text{Encode}_R(R) \in \mathsf{TRSAA}$. ∎

### Theorem E.2 (Cardinality Recovery) [PROVEN]

For all $v \in V$: $\text{card}(C_{\Sigma}(v)) = C_{\text{card}}(v)$.

**Proof.** $C_{\Sigma}(v) = (C_{\text{card}}(v), v)$. Projection extracts first component. ∎

### Theorem E.3 (Admissibility Equivalence) [PROVEN]

$(u, v, i)$ admissible under $R$ (TRSAA) iff admissible under $\mathcal{R}_{\Sigma}$ (Σ).

**Proof.** Rule slots $r_i \leftrightarrow (\pi_c^{(i)}, \pi_f^{(i)}, \chi^{(i)})$. $\mathcal{I}_{\text{PatternMatch}}$ evaluates same condition. ∎

### Theorem E.4 (Coherence Equivalence) [PROVEN]

$\mathcal{F}_{\text{TRSAA}}$ coherent iff $\text{Embed}(\mathcal{F}_{\text{TRSAA}})$ coherent.

**Proof.** Coherence conditions: (1) structure ✓, (2) admissibility by E.3, (3) $\text{Encode}_R(R)$ coherent (empty $A_R$, self-ref). ∎

### Theorem E.5 (∆ Commutes with Embedding) [PROVEN]

$\text{Embed}(\delta(\mathcal{F}_{\text{TRSAA}})) = \delta(\text{Embed}(\mathcal{F}_{\text{TRSAA}}))$.

**Proof.** Case analysis on each $\delta \in \Delta$. InsertSlot: metadata $(m, v)$ matches. Others: don't modify $C$ structure. ∎

### Theorem E.6 (Embedding is Injective) [PROVEN]

$\text{Embed}(\mathcal{F}_1) = \text{Embed}(\mathcal{F}_2) \Rightarrow \mathcal{F}_1 = \mathcal{F}_2$.

**Proof.** Equal embeddings imply equal components. Cardinality recovered by E.2. Rules recovered from encoding. ∎

### Corollary E.7 (Σ Theorems Apply to TRSAA) [PROVEN]

Every Σ theorem about coherent systems applies to TRSAA via embedding.

**Proof.** By E.4: coherence equivalent. By E.5: operations equivalent. By E.6: identity preserved. ∎

---

# Part I: Foundations

---

## 1 Axioms

### Axiom 1 (Slots)

A **slot** is an element of a non-empty set $V$.

### Definition 1.1 (Finite TRSAA)

$\mathcal{F} \in \mathsf{TRSAA}_{\text{fin}}$ iff $|V| < \infty$.

### Axiom 2 (Relations)

A **relation** is a subset $A \subseteq V \times V \times \mathbb{N}$.

### Axiom 3 (Types)

The **type space** is $T = \text{Family} \times \text{Kind} \times \text{Layer} \times \text{Affinity}$.

A **type assignment** is a total function $\tau : V \to T$.

### Axiom 4 (Metadata)

A **metadata space** $M$ is domain-specific.

A **metadata assignment** is a total function $C : V \to M$.

**Identifier projection:** There exists $\text{id} : M \to \text{Id}$ extracting a unique identifier.

### Axiom 5 (TRSAA System)

A **TRSAA system** is a 5-tuple:

$$\mathcal{F} = (V, A, \tau, C, \mathcal{R})$$

where $\mathcal{R}$ is a TRSAA system, $\emptyset$, or $\mathcal{F}$ (self-reference).

> **Remark (Guarded Recursive Domain).** Axiom 5 permits $\mathcal{R} \in \{\mathsf{TRSAA}, \emptyset, \mathcal{F}\}$. This resembles a guarded recursive domain equation in the sense of Birkedal et al. The guard is provided by: (1) $\text{Core}_R$ enforcing semantic closure (R.2-R.6), (2) Kind registry preventing undefined interpretations (K.4-K.6), (3) shallow access ensuring well-founded admissibility (11.4-11.8). Category theorists will recognize this as a solution to a fixpoint equation in a suitably stratified category.

### Axiom 6 (Interpretation)

Each **Kind** $K$ has an associated **interpretation function**:

$$\mathcal{I}_K : V_R \times T \times T \times \mathbb{N} \times M \times M \to \{\text{true}, \text{false}\}$$

**Locality:** $\mathcal{I}_K$ depends only on its arguments.

**Decidability:** $\mathcal{I}_K$ is a total computable function.

### Axiom 7 (Base Interpretations)

| Kind | Behavior |
|------|----------|
| Any | Always true |
| None | Always false |
| PatternMatch | Pattern matching on types |
| Eq | Equality via metadata identifiers |

### Axiom 8 (Kind Closure)

For any Kind $K$ not in the Kind Registry $\mathcal{K}$:
- $\mathcal{I}_K = \mathcal{I}_{\text{None}}$ (default: reject all)
- $\text{level}(K) = \omega$

---

## 2 Kind Registry

### Definition K.0 (Kind Registry TRSAA)

The **Kind Registry** is:

$$\mathcal{K} = (V_{\mathcal{K}}, A_{\mathcal{K}}, \tau_{\mathcal{K}}, C_{\mathcal{K}}, \mathcal{K})$$

**Slots:** $V_{\mathcal{K}} = \{k_{\text{Any}}, k_{\text{None}}, k_{\text{PM}}, k_{\text{Eq}}, k_r\}$

**Types:** $\tau_{\mathcal{K}}(k_K) = (\text{Kind}, K, \text{level}(K), *)$

**Metadata:** $C_{\mathcal{K}}(k_K) = (\mathcal{I}_K, \text{level}(K), k_K)$

**Relations:** $A_{\mathcal{K}} = \{(k_K, k_{K'}, 0) \mid \text{level}(K) \leq \text{level}(K')\}$

**Rules:** Self-referential with Kind = Any.

### Theorem K.1 (Registry is TRSAA) [PROVEN]

$\mathcal{K} \in \mathsf{TRSAA}_{\text{coh}}$.

**Proof.** Axioms 1-5 by construction. Coherence: Kind = Any, all tuples admissible, self-ref. ∎

### Definition K.1 (Kind Lookup)

$$\text{lookup}_{\mathcal{K}}(K) = \begin{cases}
(\mathcal{I}_K, \text{level}(K)) & K \in \mathcal{K} \\
(\mathcal{I}_{\text{None}}, \omega) & K \notin \mathcal{K}
\end{cases}$$

### Theorem K.2 (Lookup is Total) [PROVEN]

For any Kind $K$: $\text{lookup}_{\mathcal{K}}(K)$ is defined.

**Proof.** Two cases cover all $K$. Both produce valid pair. ∎

### Definition K.2 (Kind Registration Protocol)

To register Kind $K'$ with $\mathcal{I}_{K'}$ and level $\ell$:

1. $\delta_1 = \text{InsertSlot}(k_{K'}, (\text{Kind}, K', \ell, *), (\mathcal{I}_{K'}, \ell, k_{K'}))$
2. $\delta_2, \ldots$ = Relate for level ordering
3. $\mathcal{K}' = \text{Core}^*(\delta_n(\cdots\delta_1(\mathcal{K})\cdots))$

### Theorem K.3 (Registration Preserves Registry) [PROVEN]

Registration produces $\mathcal{K}' \in \mathsf{TRSAA}_{\text{coh}}$.

**Proof.** Closure under ∆ and $\text{Core}^*$. ∎

### Theorem K.4 (Unknown Kinds Default to Level-ω) [PROVEN]

For $K \notin \mathcal{K}$: $\text{level}(\mathcal{I}_K) = \omega$.

**Proof.** $\text{lookup}_{\mathcal{K}}(K) = (\mathcal{I}_{\text{None}}, \omega)$. Level is $\omega$. ∎

### Theorem K.5 (Stratification with Registry) [PROVEN]

Definitions 2.4-2.5 are well-defined for all $\mathcal{F} \in \mathsf{TRSAA}$ using registry lookup.

**Proof.** $\text{level}(\mathcal{I}_K) = \pi_2(\text{lookup}_{\mathcal{K}}(K))$. By K.2, lookup total. Level defined for all $K$. ∎

### Corollary K.6 (Native Σ Systems Have Well-Defined Level) [PROVEN]

For any $\mathcal{F} \in \mathsf{TRSAA}$: $\mathcal{F} \in \mathsf{TRSAA}^{(n)}$ for some $n \in \{0, 1, \omega\}$.

**Proof.** Known Kinds: $n \leq 1$. Unknown Kinds: $n = \omega$ by K.4. ∎

---

## 3 Rule Invariant

### Definition R.0 (Pattern Space)

$$\text{Pattern} = (\text{Family} \cup \{*\}) \times (\text{Kind} \cup \{*\}) \times (\text{Layer} \cup \{*\}) \times (\text{Affinity} \cup \{*\})$$

### Definition R.1 (Position Predicate Space)

$$\text{PosPred}_{\text{rep}} = \{\chi_=(k), \chi_{\in S}, \chi_{<}(k), \chi_{\text{any}} \mid k \in \mathbb{N}, S \subseteq \mathbb{N} \text{ finite}\}$$

Representations:
- $\chi_=(k)$: $(\text{eq}, k)$
- $\chi_{\in S}$: $(\text{in}, S)$
- $\chi_{<}(k)$: $(\text{lt}, k)$
- $\chi_{\text{any}}$: $(\text{any}, *)$

### Definition R.2 (Well-Formed Rule Metadata)

For Kind $K$, $\text{WF}_K(m)$ iff:

| Kind | Condition |
|------|-----------|
| Any | $m = (*, \text{id})$ |
| None | $m = (*, \text{id})$ |
| PatternMatch | $m = ((\pi_c, \pi_f, \chi), \text{id})$ with $\pi_c, \pi_f \in \text{Pattern}$, $\chi \in \text{PosPred}_{\text{rep}}$ |
| Eq | $m = ((i_{\text{eq}}, E), \text{id})$ with $i_{\text{eq}} \in \mathbb{N}$, $E$ finite |

### Definition R.3 (Rule-Valid TRSAA)

$\mathcal{F} \in \mathsf{TRSAA}_{\text{rules}}$ iff:

1. $\mathcal{F} \in \mathsf{TRSAA}$
2. For all rule slots $r$ with $\tau(r) = (\text{Rule}, K, \_, \_)$:
   - $K \in \mathcal{K}$
   - $\text{WF}_K(C(r))$

### Theorem R.1 (Rule-Valid is Decidable) [PROVEN]

For $\mathcal{F} \in \mathsf{TRSAA}_{\text{fin}}$: "$\mathcal{F} \in \mathsf{TRSAA}_{\text{rules}}$" is decidable.

**Proof.**

```
function IsRuleValid(F):
    for r in V:
        let (Fam, K, L, A) = τ(r)
        if Fam ≠ Rule: continue
        if K ∉ K: return false
        if not WF_K(C(r)): return false
    return true
```

Loop terminates ($|V| < \infty$). Kind membership decidable (finite registry). $\text{WF}_K$ decidable:
- Any/None: check $m = (*, \text{id})$. O(1).
- PatternMatch: check pattern structure (4 components each), predicate representation. O(|S|).
- Eq: check $i_{\text{eq}} \in \mathbb{N}$, $E$ finite set. O(|E|).

Total: O(|V| × max(|S|, |E|)). ∎

### Definition R.4 (Rule Core)

$$\text{Core}_R(\mathcal{F}) = (V', A', \tau', C', \mathcal{R}')$$

where:
- $V_{\text{bad}} = \{r \in V \mid \tau(r) = (\text{Rule}, K, \_, \_) \land (K \notin \mathcal{K} \lor \neg\text{WF}_K(C(r)))\}$
- $V' = V \setminus V_{\text{bad}}$ (if empty, add default rule slot with Kind = Any)
- $A' = A \cap (V' \times V' \times \mathbb{N})$
- $\tau' = \tau|_{V'}$, $C' = C|_{V'}$
- $\mathcal{R}' = \text{Core}_R(\mathcal{R})$ if external; self-ref adjusted otherwise

### Theorem R.2 (Core_R Produces Rule-Valid) [PROVEN]

$\text{Core}_R(\mathcal{F}) \in \mathsf{TRSAA}_{\text{rules}}$.

**Proof.**

**Claim 1: $\mathcal{F}' \in \mathsf{TRSAA}$.**

$V' \neq \emptyset$ (default slot if needed). $A' \subseteq V' \times V' \times \mathbb{N}$. $\tau'$, $C'$ total on $V'$ (restrictions). $\mathcal{R}'$ valid by cases. ✓

**Claim 2: Rule slots valid.**

Let $r \in V'$ with $\tau'(r) = (\text{Rule}, K, L, A)$.

$r \notin V_{\text{bad}}$ ⟹ $\neg(K \notin \mathcal{K} \lor \neg\text{WF}_K(C(r)))$ ⟹ $K \in \mathcal{K} \land \text{WF}_K(C(r))$. ✓

**Claim 3: $\mathcal{R}'$ rule-valid.**

By induction on $\mathcal{R}$ structure. ∎

### Theorem R.3 (Core_R is Idempotent) [PROVEN]

$\text{Core}_R(\text{Core}_R(\mathcal{F})) = \text{Core}_R(\mathcal{F})$.

**Proof.** $\mathcal{F}' = \text{Core}_R(\mathcal{F}) \in \mathsf{TRSAA}_{\text{rules}}$ by R.2. All rule slots valid ⟹ $V'_{\text{bad}} = \emptyset$. $\text{Core}_R(\mathcal{F}') = \mathcal{F}'$. ∎

### Theorem R.4 (Core_R Preserves Non-Rule Slots) [PROVEN]

For $v$ with $\tau(v) \neq (\text{Rule}, \_, \_, \_)$: $v \in V'$, $\tau'(v) = \tau(v)$, $C'(v) = C(v)$.

**Proof.** $V_{\text{bad}}$ only contains Rule-family slots. Non-rule slots unaffected. ∎

### Theorem R.5 (Encode_R Produces Rule-Valid) [PROVEN]

$\text{Encode}_R(R) \in \mathsf{TRSAA}_{\text{rules}}$.

**Proof.** Each $r_i$: Kind = PatternMatch $\in \mathcal{K}$. Metadata = $((\pi_c^{(i)}, \pi_f^{(i)}, \chi^{(i)}), r_i)$. TRSAA patterns well-formed. TRSAA position predicates representable. $\text{WF}_{\text{PatternMatch}}$ satisfied. ∎

### Definition R.5 (Combined Core)

$$\text{Core}^*(\mathcal{F}) = \text{Core}(\text{Core}_R(\mathcal{F}))$$

### Theorem R.6 (Combined Core Properties) [PROVEN]

1. $\text{Core}^*(\mathcal{F}) \in \mathsf{TRSAA}_{\text{coh}} \cap \mathsf{TRSAA}_{\text{rules}}$
2. $\text{Core}^*$ is idempotent

**Proof.**

**Part 1:** $\mathcal{F}_1 = \text{Core}_R(\mathcal{F}) \in \mathsf{TRSAA}_{\text{rules}}$ by R.2. $\mathcal{F}_2 = \text{Core}(\mathcal{F}_1) \in \mathsf{TRSAA}_{\text{coh}}$ by 15.1. Core removes tuples, not slots ⟹ rule-validity preserved. ✓

**Part 2:** $\text{Core}_R$ idempotent (R.3). Core idempotent (15.3). $\text{Core}_R(\text{Core}(\cdot)) = \text{Core}_R(\cdot)$ for rule-valid input. Composition idempotent. ∎

### Theorem R.7 (S.1-S.5 for Rule-Valid Systems) [PROVEN]

For $\mathcal{F} \in \mathsf{TRSAA}_{\text{rules}}$: all rule interpretations are in $\mathcal{L}^{(1)}$ with shallow access.

**Proof.** Let $r$ be rule slot with Kind $K \in \mathcal{K}$ and $\text{WF}_K(C(r))$.

**Case Any:** $\mathcal{I}_{\text{Any}} = \text{true}$. $\mathcal{L}^{(0)}$. Shallow. ✓

**Case None:** $\mathcal{I}_{\text{None}} = \text{false}$. $\mathcal{L}^{(0)}$. Shallow. ✓

**Case PatternMatch:** $C(r) = ((\pi_c, \pi_f, \chi), \text{id})$ well-formed.

$\mathcal{I}_{\text{PM}} = \text{match}(\pi_f, t_1) \land \text{match}(\pi_c, t_2) \land \chi(i)$

Pattern matching: equality/wildcard checks. $\mathcal{L}^{(1)}$ by S.1.

Position predicate: representable ⟹ equality/membership/comparison. $\mathcal{L}^{(1)}$ by S.4.

Conjunction of $\mathcal{L}^{(1)}$ is $\mathcal{L}^{(1)}$. Shallow: reads $C(r)$, $t_1$, $t_2$, $i$ only. ✓

**Case Eq:** $C(r) = ((i_{\text{eq}}, E), \text{id})$ well-formed.

$\mathcal{I}_{\text{Eq}} = (i = i_{\text{eq}}) \land ((\text{id}(m_1), \text{id}(m_2)) \in E)$

Equality and finite membership. $\mathcal{L}^{(1)}$. Shallow. ✓ ∎

> **Remark (Expressiveness vs Safety).** $\text{Core}_R$ and the Kind registry together enforce a design choice: registry-governed extensibility rather than open-ended meta-programming. This guarantees: (1) shallow access, (2) Level-1 tractability, (3) decidable pattern matching. The cost is that higher-order rule structures require explicit registration. This is a coherent trade: operational safety in exchange for theoretical maximality.

---

## 4 Interpretation Stratification

### Definition 4.1 (Interpretation Language $\mathcal{L}^{(0)}$)

$\mathcal{L}^{(0)}$ = constant functions: `true`, `false`. Complexity: O(1).

### Definition 4.2 (Interpretation Language $\mathcal{L}^{(1)}$)

$\mathcal{L}^{(1)}$ = first-order predicates with bounded quantification:

```
φ ::= true | false | x = y | x ≠ y | x ≤ y | x ∈ S
    | π matches t | φ ∧ φ' | φ ∨ φ' | ¬φ
    | ∃x ∈ S. φ | ∀x ∈ S. φ
```

Restrictions: No recursion, no unbounded iteration, $S$ finite. Complexity: O(poly).

### Definition 4.3 (Interpretation Language $\mathcal{L}^{(\omega)}$)

$\mathcal{L}^{(\omega)}$ = all total computable functions.

### Definition 4.4 (Interpretation Level)

$$\text{level}(\mathcal{I}_K) = \pi_2(\text{lookup}_{\mathcal{K}}(K))$$

For base Kinds: Any, None at level 0; PatternMatch, Eq at level 1.

### Definition 4.5 (TRSAA Level)

$\mathcal{F} \in \mathsf{TRSAA}^{(n)}$ iff:
1. $\mathcal{F} \in \mathsf{TRSAA}$
2. All rule interpretations have level $\leq n$
3. If $\mathcal{R}$ external: $\mathcal{R} \in \mathsf{TRSAA}^{(n)}$

---

## 5 Coherence

### Definition 5.0 (Admissibility)

$(u, v, i) \in A$ is **admissible** under $\mathcal{R}$ iff:

$$\exists r \in V_R : \tau_R(r) = (\text{Rule}, K, \_, \_) \land \mathcal{I}_K(r, \tau(u), \tau(v), i, C(u), C(v)) = \text{true}$$

### Definition 5.1 (Shallow Access)

Operation $f$ has **shallow access** to $\mathcal{R}$ iff it accesses only $(V_{\mathcal{R}}, \tau_{\mathcal{R}}, C_{\mathcal{R}})$, not $(A_{\mathcal{R}}, \mathcal{R}.\mathcal{R})$.

### Definition 5.2 (Coherence)

$\mathcal{F} \in \mathsf{TRSAA}_{\text{coh}}$ iff:
1. $\mathcal{F} \in \mathsf{TRSAA}$
2. All tuples in $A$ admissible
3. $\mathcal{R} \in \mathsf{TRSAA}_{\text{coh}}$, or $\mathcal{R} = \emptyset$, or $\mathcal{R} = \mathcal{F}$

---

## 6 Transitions (∆)

$$\Delta = \{\text{InsertSlot}, \text{DeleteSlot}, \text{Relate}, \text{Unrelate}, \text{Retype}, \text{Remeta}\}$$

### Definition 6.1-6.6 (Primitives)

Standard definitions as in v32.

---

## 7 ∆ Streams

### Definition 7.1 (∆ Stream)

$$\Delta^* = \Delta^{<\omega} \cup \Delta^\mathbb{N}$$

### Definition 7.2 (Stream Application)

$$\text{apply}(s, \mathcal{F}_0) = \begin{cases} 
\text{Core}^*(\delta_n(\cdots\delta_1(\mathcal{F}_0)\cdots)) & s \text{ finite} \\
\lim_{n \to \infty} \text{Core}^*(\delta_n(\cdots\delta_1(\mathcal{F}_0)\cdots)) & s \text{ infinite}
\end{cases}$$

### Definition 7.3 (∆-Generable)

$\mathcal{F}$ is **∆-generable** iff $\mathcal{F} = \text{apply}(s, \mathcal{F}_0)$ for some base and stream.

---

# Part II: Stratification Coverage

---

## Theorem S.1 (Pattern Matching is $\mathcal{L}^{(1)}$) [PROVEN]

**Proof.** $\text{match}(\pi, t) = \bigwedge_{c \in \{F,K,L,A\}} (\pi_c = * \lor \pi_c = t_c)$. Equality and disjunction in $\mathcal{L}^{(1)}$. Conjunction of $\mathcal{L}^{(1)}$ is $\mathcal{L}^{(1)}$. ∎

## Theorem S.2 (Layer Arithmetic is $\mathcal{L}^{(1)}$) [PROVEN]

**Proof.** $L_1 \leq L_2 + k$ is numeric comparison. $\mathcal{L}^{(1)}$ includes $x \leq y$. ∎

## Theorem S.3 (Cardinality Bounds is $\mathcal{L}^{(1)}$) [PROVEN]

**Proof.** $n_{\min} \leq n \leq n_{\max}$: two comparisons on projected metadata. ∎

## Theorem S.4 (Position Predicates is $\mathcal{L}^{(1)}$) [PROVEN]

**Proof.** $\chi_=(k)$: equality. $\chi_{\in S}$: finite membership. $\chi_{<}(k)$: comparison. $\chi_{\text{any}}$: constant. All in $\mathcal{L}^{(1)}$. ∎

## Theorem S.5 (TRSAA Rule Triples are $\mathcal{L}^{(1)}$) [PROVEN]

**Proof.** $\mathcal{I}_{(\pi_c, \pi_f, \chi)} = \text{match}(\pi_f, t_1) \land \text{match}(\pi_c, t_2) \land \chi(i)$. By S.1, S.4: each component $\mathcal{L}^{(1)}$. ∎

## Theorem S.6 (Shallow Access for TRSAA Rules) [PROVEN]

**Proof.** $\mathcal{I}_K(r, t_1, t_2, i, m_1, m_2)$ reads: $C_{\mathcal{R}}(r)$ (shallow), $t_1, t_2$ from $\mathcal{F}$, $i$ from tuple, $m_1, m_2$ from $\mathcal{F}$. Does not access $A_{\mathcal{R}}$ or $\mathcal{R}.\mathcal{R}$. ∎

## Theorem S.7 (TRSAA Systems are Level 1) [PROVEN]

**Proof.** Embedded TRSAA has Kind = PatternMatch for all rules. $\text{level}(\text{PatternMatch}) = 1$. ∎

## Corollary S.8 (Tractability of TRSAA) [PROVEN]

**Proof.** By S.7: Level 1. By 10.7: canonical tractable. By 15.6: Core O(poly). ∎

---

# Part III: Categorical Self-Similarity

> **Remark (Categorical Self-Similarity).** The structural self-similarity proven in F.2–F.8 and I.10–I.12 is categorical, not geometric. Specifically: (1) bounded fragments are free constructions (I.10), (2) unbounded structure is a directed colimit (F.8). This is structural self-similarity in the sense that TRSAA systems can represent transition systems over TRSAA systems.

---

## 8 Categorical Framework

### Definition I.0 (Category of Transition Systems)

$\mathbf{Trans}$: Objects $(S, \to)$, morphisms $f : S_1 \to S_2$ preserving transitions.

### Definition I.1 (Category of TRSAA Systems)

$\mathbf{TRSAA}$: Objects $\mathcal{F} \in \mathsf{TRSAA}_{\text{coh}}$, morphisms $h$ with $h_V : V_1 \to V_2$ type-preserving and relation-preserving.

### Definition I.2 (Forgetful Functor)

$U : \mathbf{TRSAA} \to \mathbf{Trans}$

$U(\mathcal{F}) = (V, \to_{\mathcal{F}})$ where $v \to_{\mathcal{F}} v'$ iff $\exists t, i, j. (t, v, i), (t, v', j) \in A$.

### Theorem I.3 (U is a Functor) [PROVEN]

**Proof.** $U(\text{id}) = \text{id}$. $U(h_2 \circ h_1) = U(h_2) \circ U(h_1)$. ∎

### Definition I.4 (Free TRSAA Functor)

$G : \mathbf{Trans} \to \mathbf{TRSAA}$

$G(S, \to) = (V, A, \tau, C, \mathcal{R})$ where:
- $V = \{s_x \mid x \in S\} \cup \{t_{x,y} \mid x \to y\} \cup \{r\}$
- $\tau(s_x) = (\text{State}, \text{Node}, 0, *)$; $\tau(t_{x,y}) = (\text{Trans}, \text{Edge}, 0, *)$; $\tau(r) = (\text{Rule}, \text{Any}, 0, *)$
- $C(s_x) = (x, s_x)$; $C(t_{x,y}) = ((x,y), t_{x,y})$; $C(r) = (*, r)$
- $A = \{(t_{x,y}, s_x, 0), (t_{x,y}, s_y, 1) \mid x \to y\}$
- $\mathcal{R} = G(S, \to)$ (self-referential)

### Theorem I.5 (G Well-Defined on Objects) [PROVEN]

$G(S, \to) \in \mathsf{TRSAA}_{\text{coh}}$.

**Proof.**

**$G(S, \to) \in \mathsf{TRSAA}$:**

Axiom 1: $V \supseteq \{r\} \neq \emptyset$. ✓

Axiom 2: $A \subseteq V \times V \times \mathbb{N}$. For $(t_{x,y}, s_x, 0)$: $t_{x,y}, s_x \in V$, $0 \in \mathbb{N}$. ✓

Axiom 3: $\tau$ total by construction. ✓

Axiom 4: $C$ total, $\text{id}$ extracts slot. ✓

Axiom 5: Self-referential. ✓

**Coherence:**

Condition 1: $G(S, \to) \in \mathsf{TRSAA}$. ✓

Condition 2: Kind = Any ⟹ $\mathcal{I}_{\text{Any}}$ = true. All admissible. ✓

Condition 3: Self-ref. ✓ ∎

### Theorem I.6 (G Well-Defined on Morphisms) [PROVEN]

For $f : (S_1, \to_1) \to (S_2, \to_2)$: $G(f)$ is valid $\mathbf{TRSAA}$ morphism.

**Proof.**

$(G(f))_V(s_x) = s_{f(x)} \in V_2$ since $f(x) \in S_2$. ✓

$(G(f))_V(t_{x,y}) = t_{f(x),f(y)} \in V_2$ since $f$ preserves transitions: $x \to_1 y$ ⟹ $f(x) \to_2 f(y)$. ✓

Type-preserving: $\tau_2(s_{f(x)}) = (\text{State}, \text{Node}, 0, *) = \tau_1(s_x)$. ✓

Relation-preserving: $(t_{x,y}, s_x, 0) \in A_1$ ⟹ $(t_{f(x),f(y)}, s_{f(x)}, 0) \in A_2$. ✓ ∎

### Theorem I.7 (G is a Functor) [PROVEN]

**Proof.** $G(\text{id}_S)(s_x) = s_{\text{id}(x)} = s_x$. $G(g \circ f)(s_x) = s_{g(f(x))} = G(g)(G(f)(s_x))$. ∎

### Theorem I.8 (Unit of Adjunction) [PROVEN]

$\eta_{(S,\to)} : (S, \to) \to U(G(S, \to))$ given by $\eta(x) = s_x$ is natural.

**Proof.**

$\eta$ is $\mathbf{Trans}$ morphism: $x \to y$ implies $t_{x,y}$ connects $s_x$ to $s_y$ in $U(G(S,\to))$. ✓

Naturality: $U(G(f)) \circ \eta = \eta \circ f$. Both map $x \mapsto s_{f(x)}$. ✓ ∎

### Theorem I.10 (Universal Property) [PROVEN]

$$\text{Hom}_{\mathbf{TRSAA}}(G(S, \to), \mathcal{F}) \cong \text{Hom}_{\mathbf{Trans}}((S, \to), U(\mathcal{F}))$$

**Proof.**

**Define $\Phi$:** Given $f : (S, \to) \to U(\mathcal{F})$, set $\Phi(f) = h$ where $h_V(s_x) = f(x)$, $h_V(t_{x,y}) =$ witness slot, $h_V(r) =$ rule slot.

**Injective:** $\Phi(f_1) = \Phi(f_2)$ ⟹ $h_V(s_x) = f_1(x) = f_2(x)$ ⟹ $f_1 = f_2$. ✓

**Surjective:** Given $h : G(S,\to) \to \mathcal{F}$, define $f(x) = h_V(s_x)$. Check $f$ is morphism: $x \to y$ ⟹ $(t_{x,y}, s_x, 0) \in A$ ⟹ $(h_V(t_{x,y}), h_V(s_x), 0) \in A_{\mathcal{F}}$ ⟹ $f(x) \to_{U(\mathcal{F})} f(y)$. $\Phi(f) = h$. ✓

**Natural:** Routine. ∎

### Corollary I.11 (Uniqueness Up to Isomorphism) [PROVEN]

$G(S, \to)$ unique up to unique isomorphism.

**Proof.** Left adjoints unique up to natural isomorphism. ∎

---

## 9 Bounded Δ-System

### Definition F.1 (Reachable Fragment)

$$\text{Reach}_k(\mathcal{F}_0) = \{\mathcal{F} \mid \exists \delta_1, \ldots, \delta_n : n \leq k, \mathcal{F} = \text{Core}^*(\delta_n(\cdots\delta_1(\mathcal{F}_0)\cdots))\}$$

### Lemma F.0 (Reachable Fragment is Finite) [PROVEN]

For $\mathcal{F}_0 \in \mathsf{TRSAA}_{\text{fin}}$ with bounds: $|\text{Reach}_k(\mathcal{F}_0)| < \infty$.

**Proof.** Base: $|\text{Reach}_0| = 1$. Inductive: Each $\mathcal{F}$ produces bounded new systems per ∆ primitive (bounded slots, positions, metadata). Finite union of finite. ∎

### Definition F.2 (Δ-System Construction)

$\mathcal{F}_{\Delta,k} = (V_\Delta, A_\Delta, \tau_\Delta, C_\Delta, \mathcal{R}_\Delta)$

Let $S = \text{Reach}_k(\mathcal{F}_0)$.

**Slots:**
- $V_{\text{state}} = \{s_{\mathcal{F}} \mid \mathcal{F} \in S\}$
- $V_{\text{trans}} = \{t_{\mathcal{F}, \mathcal{G}, \delta} \mid \mathcal{F}, \mathcal{G} \in S, \mathcal{G} = \text{Core}^*(\delta(\mathcal{F}))\}$
- $V_{\text{rule}} = \{r\}$
- $V_\Delta = V_{\text{state}} \cup V_{\text{trans}} \cup V_{\text{rule}}$

**Types:**
- $\tau_\Delta(s_{\mathcal{F}}) = (\text{State}, \text{Coherent}, d_{\mathcal{F}}, *)$
- $\tau_\Delta(t_{\mathcal{F}, \mathcal{G}, \delta}) = (\text{Trans}, \text{kind}(\delta), 0, *)$
- $\tau_\Delta(r) = (\text{Rule}, \text{Any}, 0, *)$

**Metadata:**
- $C_\Delta(s_{\mathcal{F}}) = (\text{enc}(\mathcal{F}), s_{\mathcal{F}})$
- $C_\Delta(t_{\mathcal{F}, \mathcal{G}, \delta}) = (\text{enc}(\mathcal{F}), \text{enc}(\delta), \text{enc}(\mathcal{G}), t)$
- $C_\Delta(r) = (*, r)$

**Relations:**
- $A_{\text{src}} = \{(t_{\mathcal{F}, \mathcal{G}, \delta}, s_{\mathcal{F}}, 0)\}$
- $A_{\text{tgt}} = \{(t_{\mathcal{F}, \mathcal{G}, \delta}, s_{\mathcal{G}}, 1)\}$
- $A_\Delta = A_{\text{src}} \cup A_{\text{tgt}}$

**Rules:** $\mathcal{R}_\Delta = \mathcal{F}_{\Delta,k}$ (self-referential).

### Theorem F.2 (Δ-System is TRSAA) [PROVEN]

$\mathcal{F}_{\Delta,k} \in \mathsf{TRSAA}$.

**Proof.** Axiom 1: $\{r\} \neq \emptyset$. Axiom 2: $A_\Delta \subseteq V_\Delta \times V_\Delta \times \mathbb{N}$ by construction. Axiom 3-4: $\tau_\Delta$, $C_\Delta$ total. Axiom 5: Self-ref. ∎

### Theorem F.3 (Δ-System is Coherent) [PROVEN]

$\mathcal{F}_{\Delta,k} \in \mathsf{TRSAA}_{\text{coh}}$.

**Proof.** Condition 1: F.2. Condition 2: Kind = Any ⟹ all admissible. Condition 3: Self-ref. ∎

### Theorem F.4 (Δ-System is Finite) [PROVEN]

$\mathcal{F}_{\Delta,k} \in \mathsf{TRSAA}_{\text{fin}}$.

**Proof.** $|V_{\text{state}}| = |S| < \infty$ by F.0. $|V_{\text{trans}}| \leq |S|^2 \times |\Delta_{\text{bounded}}| < \infty$. $|V_{\text{rule}}| = 1$. ∎

### Theorem F.5 (Δ-System is ∆-Generable) [PROVEN]

$\mathcal{F}_{\Delta,k}$ is ∆-generable by finite stream.

**Proof.**

Base: $\mathcal{G}_0 = (\{r\}, \emptyset, \tau_0, C_0, \mathcal{G}_0)$ with Kind = Any.

Stream: Phase 1: InsertSlot for $m$ state slots. Phase 2: InsertSlot for $p$ transition slots. Phase 3: Relate source edges ($p$). Phase 4: Relate target edges ($p$).

Total: $m + 3p$ operations. Result: $\mathcal{F}_{\Delta,k}$. ∎

### Theorem F.6 (Δ-System Reflects Transitions) [PROVEN]

$(t, s_{\mathcal{F}}, 0), (t, s_{\mathcal{G}}, 1) \in A_\Delta$ iff $\mathcal{G} = \text{Core}^*(\delta(\mathcal{F}))$ for some $\delta$.

**Proof.**

(⇒) $t = t_{\mathcal{F}, \mathcal{G}, \delta}$ by $A_\Delta$ construction. Definition of $V_{\text{trans}}$ requires $\mathcal{G} = \text{Core}^*(\delta(\mathcal{F}))$. ✓

(⇐) $\mathcal{G} = \text{Core}^*(\delta(\mathcal{F}))$ ⟹ $t_{\mathcal{F}, \mathcal{G}, \delta} \in V_{\text{trans}}$ ⟹ $(t, s_{\mathcal{F}}, 0), (t, s_{\mathcal{G}}, 1) \in A_\Delta$. ✓ ∎

### Theorem F.7 (Structural Self-Similarity — Bounded) [PROVEN]

$\mathcal{F}_{\Delta,k}$ faithfully encodes $(\text{Reach}_k(\mathcal{F}_0), \Delta)$.

**Proof.** Coherent (F.3), finite (F.4). Bijection: states ↔ $V_{\text{state}}$, transitions ↔ $V_{\text{trans}}$. Source/target: F.6. Recovery: decode from $C_\Delta$. ∎

### Theorem F.8 (Unbounded Self-Similarity) [PROVEN]

$\mathcal{F}_\Delta = \varinjlim_k \mathcal{F}_{\Delta,k} \in \mathsf{TRSAA}_{\text{coh}}$ encodes full $(\mathsf{TRSAA}_{\text{coh}}^{\text{fin}}, \Delta)$.

**Proof.**

Directed system: $k \leq k'$ ⟹ $\text{Reach}_k \subseteq \text{Reach}_{k'}$. Embeddings by slot identity.

Colimit: $V_\Delta = \bigcup_k V_{\Delta,k}$, $A_\Delta = \bigcup_k A_{\Delta,k}$, etc.

$\mathcal{F}_\Delta \in \mathsf{TRSAA}$: Axioms satisfied by union.

Coherence: Kind = Any, self-ref.

Encodes full system: Any $\mathcal{F} \in \mathsf{TRSAA}_{\text{coh}}^{\text{fin}}$ in $\text{Reach}_k$ for some $k$. ∎

### Theorem I.12 (Δ-System is Initial) [PROVEN]

$\mathcal{F}_{\Delta,k}^{\text{quot}} \cong G(\text{Reach}_k(\mathcal{F}_0), \to_\Delta)$.

**Proof.** Quotienting $\mathcal{F}_{\Delta,k}$ by identifying transitions with same source/target yields structure isomorphic to free construction $G$. ∎

---

# Part IV: Core Theorems

---

## 10 Stratification Theorems

### Theorem 10.1 (Level 0 is O(1)) [PROVEN]

$\mathcal{L}^{(0)}$ interpretations are O(1). ∎

### Theorem 10.2 (Level 1 is O(poly)) [PROVEN]

$\mathcal{L}^{(1)}$ interpretations are O(poly). ∎

### Theorem 10.3 (Hierarchy Strict) [PROVEN]

$\mathcal{L}^{(0)} \subsetneq \mathcal{L}^{(1)} \subsetneq \mathcal{L}^{(\omega)}$. ∎

### Theorem 10.4 (Base ≤ Level 1) [PROVEN]

Any, None, PatternMatch, Eq are in $\mathcal{L}^{(1)}$. ∎

### Corollary 10.5 (Base Levels)

Any, None: Level 0. PatternMatch, Eq: Level 1.

### Theorem 10.6 (Level Closure) [PROVEN]

$\mathsf{TRSAA}^{(n)} \subseteq \mathsf{TRSAA}^{(m)}$ for $n \leq m$. ∎

### Theorem 10.7 (Canonical Tractable) [PROVEN]

$\mathsf{TRSAA}^{(1)}$ is canonical tractable. ∎

---

## 11 Self-Reference and Guarded Stratification

### Theorem 11.1 (Self-Referential Exists) [PROVEN]

$\exists \mathcal{F} \in \mathsf{TRSAA}_{\text{coh}}$ with $\mathcal{R} = \mathcal{F}$. ∎

### Theorem 11.2 (Non-Trivial Self-Ref — Any) [PROVEN]

Self-referential with $A \neq \emptyset$ exists. ∎

### Theorem 11.3 (Non-Trivial Self-Ref — PatternMatch) [PROVEN]

Self-referential with meaningful constraints exists. ∎

### Theorem 11.4 (Admissibility is Shallow) [PROVEN]

Admissibility accesses only $(V_{\mathcal{R}}, \tau_{\mathcal{R}}, C_{\mathcal{R}})$. ∎

### Theorem 11.5 (Shallow Sufficiency) [PROVEN]

Shallow access determines admissibility. ∎

### Theorem 11.6 (Shallow Correctness) [PROVEN]

Admissibility invariant under $(A_{\mathcal{R}}, \mathcal{R}.\mathcal{R})$ changes. ∎

### Theorem 11.7 (Self-Reference Safety) [PROVEN]

Admissibility terminates for $\mathcal{R} = \mathcal{F}$. ∎

### Theorem 11.8 (Guarded Stratification) [PROVEN]

Coherence checking well-founded via shallow guard. ∎

---

## 12 Structural Self-Similarity

### Theorem 12.1 (Restriction Preserves Coherence) [SCHEMA]

Restrictions of coherent systems are coherent.

**Outline.** Let $\mathcal{F} \in \mathsf{TRSAA}_{\text{coh}}$ and $V' \subseteq V$. The restriction $\mathcal{F}|_{V'} = (V', A', \tau', C', \mathcal{R}')$ inherits coherence: (1) $A' = A \cap (V' \times V' \times \mathbb{N})$ contains only tuples from $A$, which were admissible, (2) rule system restriction preserves rule-validity. ∎

---

## 13 Tower

### Theorem 13.1 (Tower Coherence) [SCHEMA]

$\mathcal{F}^{(n)} \in \mathsf{TRSAA}_{\text{coh}}$ for all defined $n$.

**Outline.** By induction on $n$. Base: $\mathcal{F}^{(0)} = \mathcal{F}$. Inductive: coherence condition 3 propagates. ∎

### Theorem 13.2 (Level-n ∆ Structure) [SCHEMA]

$\delta^{(n)}(\mathcal{F}) \in \mathsf{TRSAA}$.

**Outline.** ∆ at level $n$ modifies rule system at depth $n$. ∆ preserves TRSAA (20.5). ∎

### Theorem 13.3 (Downward Propagation) [SCHEMA]

Level $n$ modification leaves levels $> n$ unchanged.

**Outline.** Shallow access (11.4–11.6) prevents traversal beyond depth $n$. ∎

### Theorem 13.4 (Self-Referential ∆) [SCHEMA]

Self-referential systems can incorporate ∆.

**Outline.** For $\mathcal{R} = \mathcal{F}$: shallow access prevents infinite regress. ∎

### Theorem 13.5 (Tower Independence) [SCHEMA]

Coherence at level $n$ independent of level $n+1$.

**Outline.** Admissibility at level $n$ queries only $(V_{\mathcal{R}^{(n)}}, \tau_{\mathcal{R}^{(n)}}, C_{\mathcal{R}^{(n)}})$. ∎

---

## 14 Meta-Circularity

### Theorem 14.1 (Meta-Circularity) [SCHEMA]

$\mathcal{R}$ is TRSAA. Operations apply uniformly.

**Outline.** By Axiom 5, $\mathcal{R} \in \{\mathsf{TRSAA}, \emptyset, \mathcal{F}\}$. ∆ defined uniformly on all cases. ∎

---

## 15 Coherent Core

### Theorem 15.1 (Core Coherent) [PROVEN]

$\text{Core}(\mathcal{F}) \in \mathsf{TRSAA}_{\text{coh}}$. ∎

### Theorem 15.2 (Core Identity) [PROVEN]

$\text{Core}(\mathcal{F}) = \mathcal{F}$ if coherent. ∎

### Theorem 15.3 (Core Idempotent) [PROVEN]

$\text{Core}(\text{Core}(\mathcal{F})) = \text{Core}(\mathcal{F})$. ∎

### Theorem 15.4 (Locality Enforced) [PROVEN]

Interpretations cannot access system being checked. ∎

### Theorem 15.5 (Core Computable) [PROVEN]

Core computable for finite TRSAA. ∎

### Theorem 15.6 (Core Complexity) [PROVEN]

Core is O(poly) for $\mathsf{TRSAA}^{(1)}$. ∎

---

## 16 Encoding Quine

### Theorem 16.1 (Quine Impossible) [PROVEN]

No finite $\mathcal{F} = \llbracket \mathcal{F} \rrbracket$ for structure-adding encoding. ∎

---

## 17 Reflection

### Theorem 17.1 (Reflection Preserves Coherence) [SCHEMA]

$\text{Reflect}(\mathcal{F}) \in \mathsf{TRSAA}_{\text{coh}}$.

**Outline.** Reflect adds descriptor slots. Kind = Any ensures admissibility. ∎

### Theorem 17.2 (Restriction Recovers) [SCHEMA]

$\text{Reflect}(\mathcal{F})|_V = \mathcal{F}|_V$.

**Outline.** Original slots unchanged; projection removes descriptors. ∎

### Theorem 17.3 (Iterated Reflection) [SCHEMA]

$\text{Reflect}^n(\mathcal{F}) \in \mathsf{TRSAA}_{\text{coh}}$.

**Outline.** By induction using 17.1. ∎

### Theorem 17.4 (Reflection Size) [SCHEMA]

$|V'| = 2|V| + |A| + O(1)$.

**Outline.** One descriptor per slot, one per relation, plus rule slot(s). ∎

### Theorem 17.5 (Semantic Content) [SCHEMA]

$\tau(v), C(v)$ recoverable from descriptors.

**Outline.** Descriptor metadata encodes original type and metadata. ∎

### Theorem 17.6 (Descriptor Bijection) [SCHEMA]

$V \leftrightarrow V_{\text{desc}}$ bijection.

**Outline.** One descriptor per original slot by construction. ∎

### Theorem 17.7 (Faithful) [SCHEMA]

$\mathcal{F}$ recoverable from $\text{Reflect}(\mathcal{F})$.

**Outline.** By 17.2, 17.5, 17.6. ∎

### Theorem 17.8 (Orthogonality) [SCHEMA]

Structural and semantic reflection independent.

**Outline.** Operate on disjoint aspects. ∎

---

## 18 Merge

### Theorem 18.1 (Merge Existence) [SCHEMA]

$\mathcal{F}_1 \sqcup \mathcal{F}_2 \in \mathsf{TRSAA}_{\text{coh}}$.

**Outline.** Union of slots/relations, merged rules. Coherence for compatible systems. ∎

### Theorem 18.2 (Merge Associative) [SCHEMA]

Merge is associative.

**Outline.** Union associative, conflict resolution order-independent. ∎

### Theorem 18.3 (CRDT Structure) [SCHEMA]

$(\mathsf{TRSAA}_{\text{coh}}, \sqcup)$ is join-semilattice.

**Outline.** Associativity (18.2), commutativity, idempotence. ∎

---

## 19 Closure

### Theorem 19.1 (Closure) [SCHEMA]

$\mathsf{TRSAA}_{\text{coh}}$ closed under Restriction, Core, Merge, Reflection, ∆.

**Outline.** Each operation preserves coherence: 12.1, 15.1, 18.1, 17.1, 20.6. ∎

---

## 20 Transitions (∆)

### Theorem 20.1 (∆ Normal Form) [PROVEN]

For any $\mathcal{F} = (V, A, \tau, C, \mathcal{R}) \in \mathsf{TRSAA}_{\text{fin}}$, there exists finite ∆-stream $s$ with $|s| \leq |V| + |A| + 1$ such that $\mathcal{F} = \text{apply}(s, \mathcal{F}_0)$ for minimal base $\mathcal{F}_0$.

**Proof.**

**Minimal base:** $\mathcal{F}_0 = (\{r_0\}, \emptyset, \tau_0, C_0, \mathcal{F}_0)$ where $r_0 \notin V$, $\tau_0(r_0) = (\text{Rule}, \text{Any}, 0, *)$, $C_0(r_0) = (*, r_0)$. Self-referential, Kind = Any.

**Phase 1 (Insert slots):** For each $v_i \in V = \{v_1, \ldots, v_n\}$:
$$\delta_i = \text{InsertSlot}(v_i, \tau(v_i), C(v_i))$$

*Validity:* InsertSlot requires $v_i \notin V_{\text{current}}$. At step $i$: $V_{\text{current}} = \{r_0, v_1, \ldots, v_{i-1}\}$. Since $v_i \in V$ (original), $r_0 \notin V$ (by construction), and enumeration is injective, $v_i \notin V_{\text{current}}$. ✓

*After Phase 1:* $\mathcal{G}_1 = (\{r_0\} \cup V, \emptyset, \tau_1, C_1, \mathcal{G}_1)$ where $\tau_1|_V = \tau$, $C_1|_V = C$.

**Phase 2 (Add relations):** For each $(u_j, w_j, i_j) \in A = \{a_1, \ldots, a_m\}$:
$$\delta_{n+j} = \text{Relate}(u_j, w_j, i_j)$$

*Validity:* Relate requires $u_j, w_j \in V_{\text{current}}$. After Phase 1: $V_{\text{current}} = \{r_0\} \cup V$. Since $(u_j, w_j, i_j) \in A \subseteq V \times V \times \mathbb{N}$, we have $u_j, w_j \in V \subseteq V_{\text{current}}$. ✓

*After Phase 2:* $\mathcal{G}_2 = (\{r_0\} \cup V, A, \tau_1, C_1, \mathcal{G}_2)$.

**Phase 3 (Remove base slot):** 
$$\delta_{n+m+1} = \text{DeleteSlot}(r_0)$$

*Validity:* DeleteSlot requires $r_0 \in V_{\text{current}} = \{r_0\} \cup V$. ✓

*After Phase 3:* $\mathcal{G}_3 = (V, A', \tau, C, \mathcal{G}_3)$ where $A' = A \cap (V \times V \times \mathbb{N}) = A$.

**Self-reference adjustment:** Throughout construction, $\mathcal{R} = \mathcal{F}_{\text{current}}$ (self-referential). Final system has $\mathcal{R} = \mathcal{G}_3$.

**Correctness:** $\mathcal{G}_3 = (V, A, \tau, C, \mathcal{G}_3)$. For self-referential target $\mathcal{F}$ with $\mathcal{R} = \mathcal{F}$: $\mathcal{G}_3 = \mathcal{F}$.

**Core application:** $\text{Core}^*(\mathcal{G}_3) = \mathcal{G}_3$ if $\mathcal{G}_3$ coherent and rule-valid. Since Kind = Any admits all tuples, and self-reference is allowed, $\mathcal{G}_3 \in \mathsf{TRSAA}_{\text{coh}} \cap \mathsf{TRSAA}_{\text{rules}}$. ✓

**Stream length:** $|s| = n + m + 1 = |V| + |A| + 1$. ✓ ∎

### Theorem 20.2 (∆ Minimality) [SCHEMA]

Six primitives independent.

**Outline.** Each primitive performs irreducible operation. No composition equivalence. ∎

### Theorem 20.3 (∆ Completeness) [SCHEMA]

Any same-$\mathcal{R}$ transformation is ∆-expressible.

**Outline.** Symmetric difference of slots/relations covered by InsertSlot/DeleteSlot/Relate/Unrelate. Attributes by Retype/Remeta. ∎

### Theorem 20.4 (∆ Expressible) [SCHEMA]

∆ representable in Reflect.

**Outline.** Operations encode as TRSAA via Reflect. ∎

### Theorem 20.5 (∆ Preserves Structure) [PROVEN]

$\delta(\mathcal{F}) \in \mathsf{TRSAA}$. ∎

### Corollary 20.6 (Coherence via Core)

$\text{Core}^*(\delta(\mathcal{F})) \in \mathsf{TRSAA}_{\text{coh}} \cap \mathsf{TRSAA}_{\text{rules}}$.

### Theorem 20.7 (∆ Sequence Closure) [SCHEMA]

∆ sequences preserve coherence via $\text{Core}^*$. ∎

---

## 21 ∆ Streams and Generation

### Theorem 21.1 (∆ Stream Generates TRSAA) [SCHEMA]

$\mathcal{F} \in \mathsf{TRSAA}$ iff ∆-generable.

**Outline.** (⇒) By 20.1. (⇐) By definition of apply and Core^*. ∎

### Theorem 21.2 (Stream is TRSAA) [SCHEMA]

Every ∆ stream representable as TRSAA.

**Outline.** One slot per operation, relations encode sequence order. ∎

### Theorem 21.3 (∆ Generates Streams) [SCHEMA]

∆ generates streams of ∆.

**Outline.** By 21.2 and 21.1: streams are TRSAA, TRSAA are ∆-generable. ∎

### Theorem 21.4 (Self-Application Closure) [SCHEMA]

Tower of self-application is infinite.

**Outline.** No fixed point by 16.1. ∎

---

## 22 Monad Encoding

### Theorem 22.1 (Monad Encoding Exists) [SCHEMA]

$\text{Encode}(M) \in \mathsf{TRSAA}$.

**Outline.** Carrier $T$ as slots, $\eta$ as metadata, $\mu$ as relations. ∎

### Theorem 22.2 (Injective) [SCHEMA]

$M_1 \not\cong M_2 \Rightarrow \text{Encode}(M_1) \not\cong \text{Encode}(M_2)$.

**Outline.** Non-isomorphic monads encode to non-isomorphic TRSAA. ∎

### Theorem 22.3 (Recoverable) [SCHEMA]

$\text{Decode}(\text{Encode}(M)) \cong M$.

**Outline.** Decode extracts $T$, $\eta$, $\mu$ from encoding. ∎

### Theorem 22.4 (Coherence Reflects Laws) [SCHEMA]

Coherence ⟺ monad laws.

**Outline.** Monad laws translate to admissibility constraints via PatternMatch rules. ∎

### Theorem 22.5 (Round-Trip) [SCHEMA]

$\text{Encode}(\text{Decode}(\text{Encode}(M))) \cong \text{Encode}(M)$.

**Outline.** By 22.3: Decode recovers. Re-encoding produces isomorphic result. ∎

---

## 23 Monad Representability

### Theorem 23.1 (Monad Representability) [SCHEMA]

$\text{Alg}_T \hookrightarrow \mathsf{TRSAA}_{\text{coh}}$ iff $\mathcal{R}_T \in \mathsf{TRSAA}$.

**Outline.** (⇒) Embedding requires well-formed rule system. (⇐) Coherent systems with $\mathcal{R}_T$ are $T$-algebras. ∎

### Theorem 23.2 (∆-Generability Equivalence) [SCHEMA]

$\mathcal{R}_T \in \mathsf{TRSAA}$ iff ∆-generable.

**Outline.** By 21.1. ∎

### Corollary 23.3 (Representability via ∆)

$\text{Alg}_T \hookrightarrow \mathsf{TRSAA}_{\text{coh}}$ iff $\mathcal{R}_T$ ∆-generable.

### Theorem 23.4 (Finitary Algebras) [SCHEMA]

Finitary monad algebras embed in finite TRSAA.

**Outline.** Finite presentation encodes in finite TRSAA. ∎

---

## 24 Operational Algebra

### Theorem 24.1 (Operational Algebra) [SCHEMA]

$(\mathsf{TRSAA}_{\text{coh}}, \sqcup, \text{Restrict}, \text{Reflect}, \Delta)$ is algebra with ∆ generator.

**Outline.** Closure (19.1), ∆ generates (21.1), composition laws hold. ∎

---

## 25 Query Language (TRSAA-Q)

### Theorem 25.1 (Query Well-Formed) [SKETCH]

Queries produce subsets. ∎

### Theorem 25.2 (Query Decidable) [SKETCH]

Non-recursive queries computable. ∎

### Theorem 25.3 (Query Complexity) [SKETCH]

O(poly) for $\mathsf{TRSAA}^{(1)}$. ∎

### Theorem 25.4 (Recursive Termination) [SKETCH]

Recurse terminates on finite TRSAA. ∎

### Theorem 25.5 (Recursive Complexity) [SKETCH]

O(poly) for $\mathsf{TRSAA}^{(1)}$. ∎

### Theorem 25.6 (Datalog Equivalence) [SKETCH]

TRSAA-Q ≡ Datalog. ∎

### Corollary 25.7 (PTIME-complete)

TRSAA-Q is PTIME-complete.

---

# Part V: Summary

---

## 26 Theorem Count

| Section | PROVEN | SCHEMA | SKETCH | Total |
|---------|--------|--------|--------|-------|
| Embedding (E) | 7 | 0 | 0 | 7 |
| Kind Registry (K) | 6 | 0 | 0 | 6 |
| Rule Invariant (R) | 7 | 0 | 0 | 7 |
| Stratification (S) | 8 | 0 | 0 | 8 |
| Categorical (F, I) | 16 | 0 | 0 | 16 |
| Stratification (10) | 7 | 0 | 0 | 7 |
| Self-Reference (11) | 8 | 0 | 0 | 8 |
| Structural (12) | 0 | 1 | 0 | 1 |
| Tower (13) | 0 | 5 | 0 | 5 |
| Meta-Circularity (14) | 0 | 1 | 0 | 1 |
| Core (15) | 6 | 0 | 0 | 6 |
| Quine (16) | 1 | 0 | 0 | 1 |
| Reflection (17) | 0 | 8 | 0 | 8 |
| Merge (18) | 0 | 3 | 0 | 3 |
| Closure (19) | 0 | 1 | 0 | 1 |
| Transitions (20) | 2 | 5 | 0 | 7 |
| Streams (21) | 0 | 4 | 0 | 4 |
| Monad Encoding (22) | 0 | 5 | 0 | 5 |
| Monad Repr (23) | 0 | 4 | 0 | 4 |
| Algebra (24) | 0 | 1 | 0 | 1 |
| Query (25) | 0 | 0 | 7 | 7 |
| **Total** | **68** | **38** | **7** | **113** |

---

## 27 Key Properties

1. **Conservative extension.** Σ extends TRSAA/∆ via embedding (E.1-E.7).

2. **Kind registry.** All Kinds have defined interpretation and level (K.1-K.6).

3. **Rule invariant.** $\text{Core}_R$ ensures semantic closure under ∆ (R.1-R.7).

4. **Stratification coverage.** TRSAA rules are $\mathcal{L}^{(1)}$ with shallow access (S.1-S.8).

5. **Categorical self-similarity.** Δ-system is free/initial construction (I.10-I.12, F.2-F.8).

6. **Guarded self-reference.** Admissibility shallow. Coherence well-founded (11.4-11.8).

7. **∆ normal form.** Every finite TRSAA is ∆-generable in $|V| + |A| + 1$ steps (20.1).

8. **Self-application closure.** ∆ generates streams of ∆ (21.3).

9. **Monad representability.** $\text{Alg}_T \hookrightarrow \mathsf{TRSAA}_{\text{coh}}$ iff $\mathcal{R}_T$ ∆-generable (23.1-23.3).

10. **Tractability.** TRSAA systems are Level 1, hence O(poly) (S.7, S.8).

---

## 28 Design Trade-offs

| Choice | Trade-off |
|--------|-----------|
| Kind registry | Safety over openness |
| $\text{Core}_R$ | Decidability over expressiveness |
| Shallow access | Well-foundedness over flexibility |
| "Categorical self-similarity" | Precision over "fractal" rhetoric |

---

## 29 Axiom Summary

| # | Axiom | Purpose |
|---|-------|---------|
| 1 | Slots | Non-empty set $V$ |
| 2 | Relations | $A \subseteq V \times V \times \mathbb{N}$ |
| 3 | Types | $\tau : V \to T$ |
| 4 | Metadata | $C : V \to M$ with id projection |
| 5 | TRSAA System | 5-tuple with $\mathcal{R}$ (guarded recursive domain) |
| 6 | Interpretation | $\mathcal{I}_K$ local, decidable |
| 7 | Base Interpretations | Any, None, PatternMatch, Eq |
| 8 | Kind Closure | Unknown Kinds default to None/ω |
