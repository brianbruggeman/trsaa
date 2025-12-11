---
title: Typed Recursive Slot Affinity Algebra
author: Brian Bruggeman
email: brian.m.bruggeman@gmail.com
doi: https://doi.org/10.5281/zenodo.17842657
---

# Typed Recursive Slot Affinity Algebra

## Abstract

Typed Recursive Slot Affinity Algebra (TRSAA) defines a typed, recursively compositional slot structure with ordered containment, admissibility constraints, affinity dimensions, and cardinality bounds. Slots serve as both schema and instance. The algebra specifies operations for insertion, deletion, and instantiation, and establishes their structural properties.

---

## 1 Introduction

Compositional systems require structures that track identity, type, and arrangement. Programs contain expressions; documents contain sections; configurations contain components. These settings rely on typed elements with recursive containment, ordered positions, admissibility constraints governing which elements may occupy which contexts, and mechanisms for instantiating reusable patterns.

TRSAA defines an algebra of typed slots with ordered containment, admissibility rules, affinity constraints, and cardinality bounds. Admissibility is determined by type patterns and positional constraints. Instantiation produces a fresh copy of a slot's closure. Insertion and deletion are partial operations with preconditions specified by admissibility, acyclicity, and cardinality.

---

## 2 Related Work

Typed hierarchical structures such as abstract syntax trees and XML documents capture containment and order (Kay 2016; Fallside & Walmsley 2004).

Graph-based models including RDF and property graphs support explicit identity and arbitrary relations, with constraints expressed through schema systems such as RDF Schema, OWL, or ShEx (Brickley & Guha 2014; Hitzler et al. 2012; Prud'hommeaux & Warren 2014).

Schema languages such as XML Schema and JSON Schema define valid instance shapes (Fallside & Walmsley 2004; Wright 2020).

Algebraic specification frameworks including OBJ and CASL formalize equational theories over fixed sorts and operations (Goguen & Malcolm 2000; Mossakowski et al. 2012).

Multi-level modeling introduces class–object unification and deep instantiation with potency annotations (Atkinson & Kühne 2001; Atkinson & Kühne 2003).

Model-driven engineering frameworks such as UML and EMF provide typed containment and multiplicities (OMG 2017; Steinberg et al. 2009; OMG 2014).

Graph transformation systems study rewriting with pushout-based semantics (Ehrig et al. 2006; Habel & Plump 2002).

---

## 3 Slot Systems

### 3.1 Definition

A slot system is a tuple:

$$\mathcal{F} = (V, A, \tau, C, \mathcal{R})$$

where:

- $V$ is a non-empty set of slots.
- $A \subseteq V \times V \times \mathbb{N}$ is the containment relation. A triple $(u, v, i)$ indicates that slot $u$ occupies position $i$ within slot $v$.
- $\tau : V \to T$ assigns a type to each slot.
- $C : V \to (\mathbb{N} \times (\mathbb{N} \cup \{\infty\}))$ assigns cardinality bounds $(m, n)$ to each slot.
- $\mathcal{R}$ is a finite set of admissibility rules.

The following are derived from the above:

- $\sigma : T \to \mathcal{P}(T)$ — type admissibility induced by $\mathcal{R}$
- $\Phi^*$ — structural closure operator
- $\sim$ — structural equivalence
- $\iota^*$ — instantiation operator

### 3.2 Slots

Elements of $V$ are slots. A slot may serve as a structural template constraining what may fill it, and as a component within another slot's fillers. Instantiation creates fresh slots whose types and structure match an existing slot's closure.

### 3.3 Types

The type space is a product:

$$T = \text{Family} \times \text{Kind} \times \text{Layer} \times \text{Affinity}$$

- **Family**: top-level classification
- **Kind**: refinement within a family
- **Layer**: compositional depth marker
- **Affinity**: orthogonal constraint dimension

The algebra generalizes to any finite product of sets.

---

## 4 Admissibility

### 4.1 Containment Relation

The containment relation $A \subseteq V \times V \times \mathbb{N}$ satisfies:

1. **Acyclic**: $\pi_{1,2}(A)$ contains no cycles.
2. **Well-founded**: no infinite descending chains exist.
3. **Position uniqueness**: for each $(v, i)$ there is at most one $u$ such that $(u, v, i) \in A$.

### 4.2 Direct Fillers

For slot $v$:

$$\text{Direct}(v) = \langle u_0, u_1, \ldots, u_k \rangle$$

where $u_j$ is the unique slot satisfying $(u_j, v, j) \in A$, if it exists.

### 4.3 Admissibility Rules

Each rule is a triple $(\pi_c, \pi_f, \chi) \in \mathcal{R}$ where:

- $\pi_c$ is a container type pattern
- $\pi_f$ is a filler type pattern
- $\chi$ is a sequence constraint

#### 4.3.1 Type Patterns

A type pattern is $\pi = (p_F, p_K, p_L, p_A)$ with component patterns:

**Family and Kind:**
$$p ::= x \mid \_ \mid \{x_1, \ldots, x_n\}$$

**Layer:**
$$p_L ::= \ell \mid \_ \mid \ell_c + k$$

**Affinity:**
$$p_A ::= a \mid \_ \mid \{a_1, \ldots, a_n\} \mid =_c$$

Pattern matching is componentwise:

$$\text{matches}(\pi, t, t_c)$$

where $t$ is the candidate type and $t_c$ is the container type (used for relative layer $\ell_c + k$ and affinity equality $=_c$).

#### 4.3.2 Sequence Constraints

$$\chi ::= \text{any} \mid \text{first} \mid \text{last} \mid \text{index}(i) \mid \text{range}(i, j) \mid \text{after}(\pi) \mid \text{before}(\pi) \mid \text{not\_adjacent}(\pi) \mid \text{modulo}(m, r)$$

Evaluation of $\text{ok}(\chi, i, S, t_c)$ for position $i$, sibling sequence $S$, and container type $t_c$:

- $\text{ok}(\text{any}, i, S, t_c) = \text{true}$
- $\text{ok}(\text{first}, i, S, t_c) = (i = 0)$
- $\text{ok}(\text{last}, i, S, t_c) = (i = |S| - 1)$
- $\text{ok}(\text{index}(j), i, S, t_c) = (i = j)$
- $\text{ok}(\text{range}(j_1, j_2), i, S, t_c) = (j_1 \le i \le j_2)$
- $\text{ok}(\text{after}(\pi), i, S, t_c) = \exists j < i.\ \text{matches}(\pi, \tau(s_j), t_c)$
- $\text{ok}(\text{before}(\pi), i, S, t_c) = \exists j > i.\ \text{matches}(\pi, \tau(s_j), t_c)$
- $\text{ok}(\text{not\_adjacent}(\pi), i, S, t_c) = \lnot(\text{adj\_match}(i-1) \lor \text{adj\_match}(i+1))$
- $\text{ok}(\text{modulo}(m, r), i, S, t_c) = (i \equiv r \pmod{m})$

where $\text{adj\_match}(j)$ is false for out-of-bounds $j$.

Sequence constraints are atomic; each rule contains exactly one.

#### 4.3.3 Rule Matching

A rule $(\pi_c, \pi_f, \chi)$ admits insertion $(u, v, i)$ with sibling sequence $S$ iff:

$$\text{matches}(\pi_c, \tau(v), \tau(v)) \land \text{matches}(\pi_f, \tau(u), \tau(v)) \land \text{ok}(\chi, i, S, \tau(v))$$

An insertion is admissible if at least one rule admits it.

### 4.4 Type Admissibility

$$\sigma(t_c) = \{ t_f \in T \mid \exists (\pi_c, \pi_f, \chi) \in \mathcal{R}.\ \text{matches}(\pi_c, t_c, t_c) \land \text{matches}(\pi_f, t_f, t_c) \}$$

Edge-level condition:

$$(u, v, i) \in A \implies \tau(u) \in \sigma(\tau(v))$$

---

## 5 Cardinality

$$C : V \to \mathbb{N} \times (\mathbb{N} \cup \{\infty\})$$

$$C(v) = (m_v, n_v), \quad 0 \le m_v \le n_v$$

- Insertion into $v$ requires $|\text{Direct}'(v)| \le n_v$
- Deletion from $v$ requires $|\text{Direct}'(v)| \ge m_v$

---

## 6 Closure

### 6.1 Expansion

$$\Phi_0(v) = \{ u \mid (u, v, i) \in A \}$$

$$\Phi_{k+1}(v) = \Phi_k(v) \cup \bigcup_{u \in \Phi_k(v)} \Phi_0(u)$$

### 6.2 Transitive Closure

$$\Phi^*(v) = \bigcup_{k=0}^{\infty} \Phi_k(v)$$

### 6.3 Structural Extent

$$E(v) = \{v\} \cup \Phi^*(v)$$

---

## 7 Structural Equivalence

Two slots $v$ and $w$ are structurally equivalent, written $v \sim w$, when:

1. $\tau(v) = \tau(w)$

2. There exists a bijection $\phi : E(v) \to E(w)$ such that $\phi(v) = w$ and for all $u \in E(v)$:
   - $\tau(\phi(u)) = \tau(u)$
   - $C(\phi(u)) = C(u)$
   - $(u_1, u_2, i) \in A \iff (\phi(u_1), \phi(u_2), i) \in A$

**Theorem 7.1.** $\sim$ is an equivalence relation.

*Proof.* Reflexivity: $\phi = \text{id}$. Symmetry: $\phi^{-1}$. Transitivity: $\psi \circ \phi$. ∎

---

## 8 Instantiation

### 8.1 Instantiation Context

An instantiation context is an injective mapping:

$$\kappa : E(v) \to V_{\text{fresh}}$$

where $V_{\text{fresh}} \cap V = \varnothing$.

The context is well-typed when $\tau(\kappa(u)) = \tau(u)$ and $C(\kappa(u)) = C(u)$ for all $u \in E(v)$.

### 8.2 Instantiation Operation

$$\iota^*(v, \mathcal{F}) = (\mathcal{F}', \kappa(v))$$

where $\mathcal{F}' = (V', A', \tau', C', \mathcal{R})$:

- $V' = V \cup \text{range}(\kappa)$
- $A' = A \cup \{ (\kappa(u), \kappa(w), i) \mid (u, w, i) \in A,\ u, w \in E(v) \}$
- $\tau'|_V = \tau$, $\tau'(\kappa(u)) = \tau(u)$
- $C'|_V = C$, $C'(\kappa(u)) = C(u)$

Instantiation produces a disconnected copy. Attachment to an existing structure requires a subsequent insertion.

**Theorem 8.1.** $v \sim \kappa(v)$.

*Proof.* $\kappa|_{E(v)}$ is a bijection preserving types, cardinalities, and containment edges. ∎

---

## 9 Operations

### 9.1 Insertion

$\text{insert}(u, v, i, \mathcal{F})$ produces $\mathcal{F}'$ with $A' = A \cup \{(u, v, i)\}$ when:

1. No path $v \to^* u$ exists in $\pi_{1,2}(A)$
2. No $(u', v, i) \in A$ exists
3. $\tau(u) \in \sigma(\tau(v))$
4. Some rule admits $(u, v, i)$
5. $|\text{Direct}'(v)| \le n_v$

### 9.2 Deletion

$\text{delete}(u, v, \mathcal{F})$ produces $\mathcal{F}'$ with $A' = A \setminus \{(u, v, i) \mid (u, v, i) \in A\}$ when:

$$|\text{Direct}'(v)| \ge m_v$$

### 9.3 Coherence

A slot $v$ is locally coherent when:

1. $\forall (u, v, i) \in A: \tau(u) \in \sigma(\tau(v))$
2. Sequence constraints are satisfied
3. $|\text{Direct}(v)| \le n_v$

A slot is fully coherent when additionally $m_v \le |\text{Direct}(v)|$.

---

## 10 Properties

**Theorem 10.1 (Closure Finiteness).** If $A$ is well-founded and every slot has finitely many direct fillers, then $\Phi^*(v)$ is finite for all $v$.

*Proof.* Define $\text{depth}(v) = \sup\{n \mid \exists \text{ path of length } n \text{ descending from } v\}$. Well-foundedness ensures $\text{depth}(v) \in \mathbb{N}$. Induction on depth: base case has empty closure; inductive case is a finite union of finite sets. ∎

**Theorem 10.2 (Insertion Preserves Acyclicity).** Let $A$ be acyclic. If there is no path $v \to^* u$ in $\pi_{1,2}(A)$, then $A \cup \{(u, v, i)\}$ is acyclic.

*Proof.* A cycle in $A'$ must use the new edge. The remaining edges form a path $v \to^* u$ in $A$, contradicting the hypothesis. ∎

**Theorem 10.3 (Insertion Preserves Well-Foundedness).** Let $A$ be well-founded and $A' = A \cup \{(u, v, i)\}$ be acyclic. Then $A'$ is well-founded.

*Proof.* An infinite descending chain uses the new edge at most once. The suffix after that use is a chain in $A$. ∎

**Theorem 10.4 (Instantiation Disjointness).** For instantiation contexts $\kappa_1, \kappa_2$ with disjoint fresh sets:

$$\text{range}(\kappa_1) \cap \text{range}(\kappa_2) = \varnothing$$

*Proof.* Immediate from disjointness of $V_{\text{fresh}}^1$ and $V_{\text{fresh}}^2$. ∎

**Theorem 10.5 (Instantiation Coherence).** If $v$ is locally coherent in $\mathcal{F}$, then $\kappa(v)$ is locally coherent in $\mathcal{F}'$.

*Proof.* Type admissibility: $\tau'(\kappa(u)) = \tau(u) \in \sigma(\tau(v)) = \sigma(\tau'(\kappa(v)))$. Sequence constraints: sibling sequence is preserved under $\kappa$. Cardinality: $|\text{Direct}(\kappa(v))| = |\text{Direct}(v)|$. ∎

---

## 11 Example

### 11.1 Type Space

$$\text{Family} = \{\text{Source}\}, \quad \text{Kind} = \{\text{Module}, \text{Function}\}$$
$$\text{Layer} = \{0, 1\}, \quad \text{Affinity} = \{\text{stable}, \text{nightly}\}$$

Types:

$$t_M^s = (\text{Source}, \text{Module}, 0, \text{stable})$$
$$t_M^n = (\text{Source}, \text{Module}, 0, \text{nightly})$$
$$t_F^s = (\text{Source}, \text{Function}, 1, \text{stable})$$
$$t_F^n = (\text{Source}, \text{Function}, 1, \text{nightly})$$

### 11.2 Rules

**Rule 1:** Stable Module admits stable Function at any position.
$$\pi_c^1 = (\text{Source}, \{\text{Module}\}, 0, \text{stable}), \quad \pi_f^1 = (\text{Source}, \{\text{Function}\}, 1, =_c), \quad \chi_1 = \text{any}$$

**Rule 2:** Nightly Module admits nightly Function at position 0 only.
$$\pi_c^2 = (\text{Source}, \{\text{Module}\}, 0, \text{nightly}), \quad \pi_f^2 = (\text{Source}, \{\text{Function}\}, 1, =_c), \quad \chi_2 = \text{first}$$

**Rule 3:** Nightly Module admits nightly Function after a stable Function.
$$\pi_c^3 = (\text{Source}, \{\text{Module}\}, 0, \text{nightly}), \quad \pi_f^3 = (\text{Source}, \{\text{Function}\}, 1, \text{nightly})$$
$$\chi_3 = \text{after}((\text{Source}, \{\text{Function}\}, 1, \text{stable}))$$

Induced admissibility: $\sigma(t_M^s) = \{t_F^s\}$, $\sigma(t_M^n) = \{t_F^n\}$.

### 11.3 Initial System

$V = \{m, f_1, f_2\}$

$$\tau(m) = t_M^s, \quad \tau(f_1) = t_F^s, \quad \tau(f_2) = t_F^s$$
$$C(m) = (1, \infty), \quad C(f_1) = (0, 0), \quad C(f_2) = (0, 0)$$
$$A = \{(f_1, m, 0), (f_2, m, 1)\}$$

### 11.4 Instantiation

Instantiate $m$ with $\kappa(m) = m'$, $\kappa(f_1) = f_1'$, $\kappa(f_2) = f_2'$.

Result: $m \sim m'$, with $E(m) \cap E(m') = \varnothing$.

### 11.5 Insertion

Insert $f_3$ with $\tau(f_3) = t_F^s$ into $m$ at position 2.

Preconditions:
- No path $m \to^* f_3$: satisfied
- Type: $t_F^s \in \sigma(t_M^s)$: satisfied
- Sequence: Rule 1 with $\chi_1 = \text{any}$: satisfied
- Cardinality: $3 \le \infty$: satisfied

Result: $A'' = A' \cup \{(f_3, m, 2)\}$. Now $m \nsim m'$.

### 11.6 Deletion Blocked

Deleting both $f_1'$ and $f_2'$ from $m'$:
- First deletion: $|\text{Direct}(m')| = 1 \ge 1$: defined
- Second deletion: $|\text{Direct}(m')| = 0 < 1$: not defined

### 11.7 Type Mismatch

Insert $f_4$ with $\tau(f_4) = t_F^n$ into $m$:
- $t_F^n \notin \sigma(t_M^s) = \{t_F^s\}$: not defined

### 11.8 Sequence Constraint

Nightly Module $m_n$ with no fillers. Insert $f_n$ with $\tau(f_n) = t_F^n$ at position 1:
- Rule 2: $\chi_2 = \text{first}$ requires position 0: fails
- Rule 3: $\chi_3 = \text{after}(\pi)$ requires stable sibling: fails

Not defined. Insertion at position 0 is defined via Rule 2.

---

## 12 Conclusion

TRSAA defines typed recursive slots with ordered containment, admissibility rules, affinity constraints, and cardinality bounds. Operations for insertion, deletion, and instantiation are specified with their preconditions. Structural equivalence identifies slots up to typed isomorphism. The metatheory establishes closure finiteness, acyclicity preservation, well-foundedness preservation, instantiation disjointness, and coherence preservation.

---

## References

- Atkinson, C., & Kühne, T. (2001). The Essence of Multilevel Metamodeling. UML 2001.
- Atkinson, C., & Kühne, T. (2003). Model-Driven Development: A Metamodeling Foundation. IEEE Software.
- Brickley, D., & Guha, R. (2014). RDF Schema 1.1. W3C Recommendation.
- Ehrig, H., Ehrig, K., Prange, U., & Taentzer, G. (2006). Fundamentals of Algebraic Graph Transformation. Springer.
- Fallside, D., & Walmsley, P. (2004). XML Schema Part 0: Primer Second Edition. W3C Recommendation.
- Goguen, J., & Malcolm, G. (2000). Algebraic Semantics of Imperative Programs. MIT Press.
- Habel, A., & Plump, D. (2002). Relabelling in Graph Transformation. Fundamenta Informaticae.
- Hitzler, P., Krötzsch, M., Parsia, B., Patel-Schneider, P., & Rudolph, S. (2012). OWL 2 Web Ontology Language Primer. W3C Recommendation.
- Kay, M. (2016). XSLT 3.0: A Markup Language for Transformations. W3C.
- Mossakowski, T., Goguen, J., Lin, H., & Tarlecki, A. (2012). CASL: The Common Algebraic Specification Language. Theoretical Computer Science.
- OMG. (2014). Object Constraint Language (OCL) 2.4.
- OMG. (2017). Unified Modeling Language (UML) 2.5.1.
- Prud'hommeaux, E., & Warren, G. (2014). Shape Expressions (ShEx) Primer. W3C.
- Steinberg, D., Budinsky, F., Merks, E., & Paternostro, M. (2009). EMF: Eclipse Modeling Framework (2nd ed.). Addison-Wesley.
- Wright, A. (2020). JSON Schema: A Media Type for Describing JSON Documents. IETF Draft.
