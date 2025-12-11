---
title: Typed Recursive Slot Affinity Algebra — Transitions (TRSAA-Δ, rev7)
author: Brian Bruggeman
email: brian.m.bruggeman@gmail.com
---

# 1. State, types, affinity, admissibility

A base TRSAA state is:

$$
\mathcal{F} = (V, A, \tau, C, \mathcal{R})
$$

with:

- $$V$$ a set of SlotIds (subset of a fixed universe $$V_{\mathrm{pot}}$$).
- $$A \subseteq V \times V \times I$$ with $$(u,v,i) \in A$$ meaning: **u is the child, v is the parent, and u occupies position i within v**.
- $$\tau : V \to T$$ assigns each slot a type.
- $$C : V \to \mathbb{N} \times (\mathbb{N} \cup \{\infty\})$$ with $$C(v) = (m_v, n_v)$$ and $$0 \le m_v \le n_v$$.
- $$\mathcal{R}$$ a finite set of schema/rule constraints.

Types are decomposed as:

$$
T = \mathsf{Family} \times \mathsf{Kind} \times \mathsf{Layer} \times \mathsf{Affinity}
$$

and rules may reference components (family, kind, layer, affinity) and equality patterns such as $$=_c$$ (equality in a selected component).

From $$\mathcal{R}$$ we derive an **admissibility function**:

$$
\sigma_\mathcal{R} : T \to \mathcal{P}(T),
$$

where $$\sigma_\mathcal{R}(t_p)$$ is the set of child types admitted under parent type $$t_p$$, respecting family/kind/layer/affinity and sequence constraints defined in $$\mathcal{R}$$. For brevity we write $$\sigma$$ when $$\mathcal{R}$$ is clear.

Whenever $$\mathcal{R}$$ changes by InsertRule/DeleteRule, $$\sigma$$ is conceptually recomputed as a pure function of $$\mathcal{R}$$. TRSAA-Δ does not store $$\sigma$$ as an independent mutable component; it is derived.

Children of $$v$$:

$$
\mathrm{children}(v)
=
\{ (u,i) \mid (u,v,i) \in A \}.
$$

Parents of $$u$$:

$$
\Phi(u)
=
\{ (v,i) \mid (u,v,i) \in A \}.
$$

We keep **position uniqueness**:

$$
\forall v \in V,\, \forall i \in I.~ \exists\le 1\,u.\ (u,v,i) \in A.
$$

Let **Direct(v)** be the **dense sequence** induced by A:

- take all edges $$(u,v,i) \in A$$,
- sort by i ascending,
- define $$\mathrm{Direct}(v) = \langle u_0, \dots, u_{k-1} \rangle$$ where $$u_j$$ is the child at the j-th smallest index,
- the raw index i is not required to be contiguous; density is recovered by projection.

Thus TRSAA-Δ allows sparse indices in A but defines Direct(v) as the dense projection; this respects the base TRSAA sequence semantics.

Descendants (upwards reachability to v):

$$
\mathrm{desc}^*(v)
=
\{
w \in V
\mid
\exists k \ge 1,\ w_0,\dots,w_k.~w_0 = w,\ w_k = v,\ (w_j,w_{j+1},i_j) \in A
\}.
$$

Acyclicity:

$$
\forall v \in V.~ v \notin \mathrm{desc}^*(v).
$$

Well-foundedness (as in the base TRSAA document):

- There is no infinite descending chain $$v_0, v_1, v_2,\dots$$ with $$(v_{k+1}, v_k, i_k) \in A$$ for all k.

We define two state classes:

- $$\mathsf{TRSAA}_{\text{struct}}$$: well-typed, acyclic, well-founded, with upper bounds respected:

  $$
  \forall v \in V.~ |\mathrm{children}(v)| \le n_v.
  $$

  Lower bounds and schema/sequence rules may be violated.

- $$\mathsf{TRSAA}_{\text{coh}}$$: $$\mathcal{F} \in \mathsf{TRSAA}_{\text{struct}}$$ plus:

  - $$m_v \le |\mathrm{children}(v)|$$,
  - all admissibility and sequence constraints induced by $$\mathcal{R}$$ and $$\sigma_\mathcal{R}$$ hold.

TRSAA-Δ transitions operate on $$\mathsf{TRSAA}_{\text{struct}}$$ and can preserve $$\mathsf{TRSAA}_{\text{coh}}$$ under suitable policies.

Affinity and layer dimensions are **not mutated directly** by TRSAA-Δ primitives; they move only as part of type mutations via ReplaceSlot or AdjustBounds, and their admissibility is enforced through $$\sigma_\mathcal{R}$$ and $$\mathcal{R}$$. Any affinity-based violations are handled by the violation policy described next.

---

# 2. Policies and closure

Core transitions $$\Delta_0$$ rewrite $$(V,A,\tau,C)$$; schema transitions $$\Delta_{\text{schema}}$$ rewrite $$\mathcal{R}$$ and thus $$\sigma_\mathcal{R}$$.

Violation policy:

- $$\rho_v \in \{\mathrm{Evict}, \mathrm{Reject}, \mathrm{Queue}\}$$ handles rule/sequence/cardinality-lower-bound violations, including affinity-based mismatches.
- $$\rho_o \in \{\mathrm{Reject}, \mathrm{Queue}, \mathrm{Reroot}(v_\perp)\}$$ handles orphans $$u$$ with $$\Phi(u)=\emptyset$$ not designated as roots.

Policy closure:

For any $$\mathcal{F} \in \mathsf{TRSAA}_{\text{struct}}$$ and primitive $$\delta$$, the combined effect of $$\delta$$ with $$\rho_v,\rho_o$$ satisfies:

- either $$\delta(\mathcal{F})$$ is undefined (rejected),
- or $$\delta(\mathcal{F}) \in \mathsf{TRSAA}_{\text{struct}}$$.

For Evict/Reject:

- if $$\mathcal{F} \in \mathsf{TRSAA}_{\text{coh}}$$ and $$\delta(\mathcal{F})$$ is defined, then $$\delta(\mathcal{F}) \in \mathsf{TRSAA}_{\text{coh}}$$.

Queue may produce $$\mathsf{TRSAA}_{\text{struct}} \setminus \mathsf{TRSAA}_{\text{coh}}$$ but violations must be explicitly marked.

Order of application on a primitive step that creates multiple violations:

1. Apply the core primitive on $$(V,A,\tau,C)$$.
2. Apply $$\rho_v$$ to resolve all slot-local rule/sequence/cardinality-lower-bound violations, in a deterministic order (e.g. ascending v).
3. Apply $$\rho_o$$ to resolve all orphans, in a deterministic order (e.g. ascending u), using Reroot or eviction as configured.

This order is part of the semantics.

All policies must preserve well-typedness, acyclicity, well-foundedness, and upper bounds.

---

# 3. Primitive transitions

Each primitive $$\delta$$ is a partial function:

$$
\delta : \mathsf{TRSAA}_{\text{struct}} \rightharpoonup \mathsf{TRSAA}_{\text{struct}}.
$$

## 3.1 InsertSlot / DeleteSlot / ReplaceSlot / AdjustBounds

Let $$\mathcal{F} = (V, A, \tau, C, \mathcal{R}) \in \mathsf{TRSAA}_{\text{struct}}$$.

### InsertSlot

$$
\mathrm{InsertSlot}(v,t,m,n)(\mathcal{F})
=
(V', A, \tau', C', \mathcal{R})
$$

with preconditions:

- $$v \notin V$$,
- $$m \in \mathbb{N},\ n \in \mathbb{N} \cup \{\infty\}$$,
- $$0 \le m \le n$$,

and:

$$
V' = V \cup \{v\},
$$

$$
\tau'(x) =
\begin{cases}
t & x = v\\
\tau(x) & x \in V
\end{cases},
\quad
C'(x) =
\begin{cases}
(m,n) & x = v\\
C(x) & x \in V
\end{cases}.
$$

InsertSlot does **not** enforce $$m = 0$$; it may introduce a node whose lower bound is not yet satisfied. This is allowed inside $$\mathsf{TRSAA}_{\text{struct}}$$; coherence is governed by $$\rho_v$$ when $$\mathsf{TRSAA}_{\text{coh}}$$ must be preserved.

InsertSlot preserves acyclicity and well-foundedness: it adds an isolated node.

---

### DeleteSlot

Incident edges:

$$
\mathsf{Inc}_{\mathrm{parent}}(v) = \{(c,v,i)\in A\},
\quad
\mathsf{Inc}_{\mathrm{child}}(v) = \{(v,p,i)\in A\}.
$$

Primitive:

$$
\mathrm{DeleteSlot}(v)(\mathcal{F})
=
(V', A', \tau', C', \mathcal{R})
$$

with precondition $$v \in V$$ and:

$$
V' = V \setminus \{v\},
$$

$$
A' = A
  \setminus \{ (v,p,i) \mid (v,p,i) \in A \}
  \setminus \{ (c,v,i) \mid (c,v,i) \in A \},
$$

and $$\tau', C'$$ are the restrictions of $$\tau, C$$ to $$V'$$.

DeleteSlot **does not** delete descendants of v. Children become orphans unless also deleted by a surrounding CascadeDelete or subsequently rerooted/evicted by $$\rho_o$$. Removing a node and its incident edges cannot introduce new paths in the child→parent relation; acyclicity and well-foundedness are preserved.

When applied inside CascadeDelete, DeleteSlot is always used in a children-before-parent order so that descendants are removed (or handled) before ancestors.

---

### ReplaceSlot

$$
\mathrm{ReplaceSlot}(v,t',m',n')(\mathcal{F})
=
(V, A, \tau', C', \mathcal{R})
$$

with preconditions:

- $$v \in V$$,
- $$m' \in \mathbb{N}, n' \in \mathbb{N} \cup \{\infty\}$$,
- $$0 \le m' \le n'$$,

and:

$$
\tau'(x) =
\begin{cases}
t' & x = v\\
\tau(x) & x \ne v
\end{cases},
\quad
C'(x) =
\begin{cases}
(m',n') & x = v\\
C(x) & x \ne v
\end{cases}.
$$

ReplaceSlot may change family/kind/layer/affinity and cardinality bounds arbitrarily, potentially making existing edges inadmissible or violating lower bounds. This is allowed in $$\mathsf{TRSAA}_{\text{struct}}$$; when preserving coherence, $$\rho_v$$ must repair (via eviction, queueing, or rejection) edges and counts that violate $$\sigma_{\mathcal{R}}$$ or lower bounds.

---

### AdjustBounds

To adjust cardinality bounds without changing type:

$$
\mathrm{AdjustBounds}(v,m',n')(\mathcal{F})
=
(V, A, \tau, C', \mathcal{R})
$$

with preconditions:

- $$v \in V$$,
- $$m' \in \mathbb{N}, n' \in \mathbb{N} \cup \{\infty\}$$,
- $$0 \le m' \le n'$$,

and:

$$
C'(x) =
\begin{cases}
(m',n') & x = v\\
C(x) & x \ne v
\end{cases}.
$$

AdjustBounds behaves like ReplaceSlot on C only; same coherence caveats apply. Any affinity- or layer-based admissibility constraints that depend on bounds are enforced by $$\rho_v$$ and $$\sigma_{\mathcal{R}}$$ at or after this transition.

---

## 3.2 Attach / Detach

Attach is the TRSAA-Δ refinement of insertion; Detach is deletion of a single edge.

### Attach

$$
\mathrm{Attach}(u,v,i)(\mathcal{F})
=
(V, A', \tau, C, \mathcal{R})
$$

with preconditions:

- existence: $$u \in V,\ v \in V$$,
- acyclicity (local check):

  $$
  v \notin \mathrm{desc}^*(u),
  $$

- position uniqueness:

  $$
  \neg\exists u'.\ (u',v,i) \in A,
  $$

- cardinality upper bound:

  $$
  |\mathrm{children}(v)| + 1 \le n_v,
  $$

- type/affinity admissibility:

  $$
  \tau(u) \in \sigma_\mathcal{R}(\tau(v)),
  $$

- sequence constraints: for Direct(v) and child type $$t_u = \tau(u)$$, all $$\chi \in \mathcal{R}$$ relevant to $$\tau(v)$$ and $$t_u$$ satisfy:

  $$
  \mathrm{ok}(\chi, i, \mathrm{Direct}(v), t_u) = 1,
  $$

where ok implements TRSAA’s `after`, `before`, `not_adjacent`, etc., against sibling sequence and the insertion position i.

Update:

$$
A' = A \cup \{(u,v,i)\}.
$$

Attach preserves acyclicity and well-foundedness: it adds a single edge that does not create a cycle; in a finite well-founded DAG, this remains well-founded.

---

### Detach

$$
\mathrm{Detach}(u,v,i)(\mathcal{F})
=
(V, A', \tau, C, \mathcal{R})
$$

with precondition $$(u,v,i) \in A$$ and:

$$
A' = A \setminus \{(u,v,i)\}.
$$

Detach removes a single edge and does **not** compact indices in A. Direct(v) is always recomputed as the dense projection over the remaining children; sequences remain valid up to isomorphism of index assignments. Sequence rules apply to Direct(v), not raw A. Lower bounds and orphan creation are handled by $$\rho_v,\rho_o$$.

Removing edges cannot introduce new paths; acyclicity and well-foundedness are preserved.

---

## 3.3 Schema primitives and rule-induced invalidation

InsertRule:

$$
\mathrm{InsertRule}(r)(\mathcal{F})
=
(V, A, \tau, C, \mathcal{R} \cup \{r\}),
$$

followed by a **schema coherence pass**:

- recompute $$\sigma_{\mathcal{R} \cup \{r\}}$$,
- optionally re-evaluate affected parents v (those whose child types or affinities might newly violate sequence/admissibility constraints under stricter rules),
- apply $$\rho_v$$ to resolve any rule violations.

DeleteRule:

$$
\mathrm{DeleteRule}(r)(\mathcal{F})
=
(V, A, \tau, C, \mathcal{R} \setminus \{r\}),
$$

with precondition $$r \in \mathcal{R}$$ and a schema coherence pass:

- recompute $$\sigma_{\mathcal{R} \setminus \{r\}}$$,
- recompute admissibility for all existing edges,

TRSAA allows **structural** states that are temporarily inconsistent with rules; in TRSAA-Δ:

- edges that become inadmissible after DeleteRule **may remain** structurally present if $$\rho_v = \mathrm{Queue}$$,
- if $$\rho_v \in \{\mathrm{Evict}, \mathrm{Reject}\}$$, the schema maintenance step must repair or remove such edges so that the resulting state is in $$\mathsf{TRSAA}_{\text{coh}}$$.

Rule deletion does not silently change the shape semantics; it may induce follow-up repairs.

---

## 3.4 OrphanReroot

OrphanReroot attaches an orphan under a designated “orphan root” $$v_\perp$$:

$$
\mathrm{OrphanReroot}(u,v_\perp)(\mathcal{F})
=
\mathrm{Attach}(u,v_\perp,i^*)(\mathcal{F})
$$

where:

- preconditions:

  - $$u \in V$$, $$v_\perp \in V$$,
  - $$\Phi(u) = \emptyset$$,
  - Attach preconditions hold for $$(u,v_\perp)$$ at the chosen index,

- determinism:

  $$
  i^*
  =
  \min\{ j \in I \mid \neg\exists u'.~(u',v_\perp,j) \in A\}.
  $$

This canonical “first free index wins” rule ensures that all replicas choose the same index, preserving convergence.

Type/affinity admissibility is enforced via $$\sigma_\mathcal{R}$$ and $$\rho_v$$. If no admissible index exists without violating cardinality or sequence constraints, $$\rho_v$$ may evict the orphan or mark it as queued.

---

# 4. Evaluation

For primitives:

$$
\mathrm{valid}(\delta,\mathcal{F})
=
\begin{cases}
1 & \delta(\mathcal{F})\ \text{defined}\\
0 & \text{otherwise}
\end{cases},
$$

$$
\mathrm{eval}(\delta,\mathcal{F})
=
\begin{cases}
\mathrm{Ok}(\delta(\mathcal{F})) & \mathrm{valid}(\delta,\mathcal{F}) = 1\\
\mathrm{Err}(\varepsilon) & \text{otherwise}
\end{cases}
$$

with error kinds including at least:

- $$\mathsf{PreconditionFailed}$$,
- $$\mathsf{CardinalityViolation}$$ (upper-bound),
- $$\mathsf{CycleDetected}$$,
- $$\mathsf{RuleViolation}$$ (admissibility, sequence, affinity, layer),
- $$\mathsf{Orphaned}$$ (when $$\rho_o = \mathrm{Reject}$$).

Hosts must never panic or leave $$\mathsf{TRSAA}_{\text{struct}}$$.

---

# 5. Locations and R/W sets (including Φ*-style summaries and CascadeDelete)

We approximate conflicts via R/W sets over abstract locations. There is a tradeoff between precision and tractability; acyclicity and well-foundedness are also checked globally at replay/merge.

## 5.1 Location spaces

For $$\mathcal{F} = (V,A,\tau,C,\mathcal{R})$$:

- Slot existence:

  $$
  \mathsf{Loc}_V = \{(V,v) \mid v \in V_{\mathrm{pot}}\}.
  $$

- Edges:

  $$
  \mathsf{Loc}_A(\mathcal{F}) =
  \{(A,(u,v,i)) \mid (u,v,i) \in A\}.
  $$

- Position occupancy:

  $$
  \mathsf{Loc}_{A_{\mathrm{pos}}}(\mathcal{F}) =
  \{(A_{\mathrm{pos}},(v,i)) \mid \exists u.\ (u,v,i) \in A\}.
  $$

- Types:

  $$
  \mathsf{Loc}_\tau(\mathcal{F}) =
  \{(\tau,v) \mid v \in V\}.
  $$

- Cardinality bounds:

  $$
  \mathsf{Loc}_C(\mathcal{F}) =
  \{(C,v) \mid v \in V\}.
  $$

- Child-count / occupancy:

  $$
  \mathsf{Loc}_{C_{\mathrm{occ}}}(\mathcal{F}) =
  \{(C_{\mathrm{occ}},v) \mid v \in V\}.
  $$

- Sibling sequence:

  $$
  \mathsf{Loc}_S(\mathcal{F}) =
  \{(S,v) \mid v \in V\}.
  $$

- Rules:

  $$
  \mathsf{Loc}_\mathcal{R}(\mathcal{F}) =
  \{(\mathcal{R},r) \mid r \in \mathcal{R}\}.
  $$

- **Ancestor/descendant pair summaries**:

  $$
  \mathsf{Loc}_{\mathrm{AncPair}}(\mathcal{F}) =
  \{(\mathrm{AncPair},\{x,y\}) \mid x,y \in V_{\mathrm{pot}}, x \ne y\}.
  $$

Here $$(\mathrm{AncPair},\{x,y\})$$ abstracts reachability between x and y under the current A. Any transition that can create/destroy a path between x and y must read/write this location. Operationally this is a summary of Φ* (transitive closure of the parent relation).

Total location set:

$$
\mathsf{Loc}(\mathcal{F})
=
\mathsf{Loc}_V
\cup \mathsf{Loc}_A(\mathcal{F})
\cup \mathsf{Loc}_{A_{\mathrm{pos}}}(\mathcal{F})
\cup \mathsf{Loc}_\tau(\mathcal{F})
\cup \mathsf{Loc}_C(\mathcal{F})
\cup \mathsf{Loc}_{C_{\mathrm{occ}}}(\mathcal{F})
\cup \mathsf{Loc}_S(\mathcal{F})
\cup \mathsf{Loc}_\mathcal{R}(\mathcal{F})
\cup \mathsf{Loc}_{\mathrm{AncPair}}(\mathcal{F}).
$$

R/W sets:

$$
R,W : \Delta \times \mathsf{TRSAA}_{\text{struct}} \to \mathcal{P}(\mathsf{Loc}(\mathcal{F})).
$$

Rule-read locations $$R^{(-)}_{\mathrm{rule}}(\mathcal{F}) \subseteq \mathsf{Loc}_\mathcal{R}(\mathcal{F})$$ abstract which rules are considered during admissibility/sequence checks.

## 5.2 Primitive R/W sets (shape and rules)

We only sketch the critical ones here.

### InsertSlot(v,t,m,n)

Reads:

$$
R(\delta,\mathcal{F})
=
\{(V,v)\}
\cup R^{\mathrm{InsertSlot}}_{\mathrm{rule}}(t,m,n,\mathcal{F}).
$$

Writes:

$$
W(\delta,\mathcal{F})
=
\{(V,v), (\tau,v), (C,v), (C_{\mathrm{occ}},v), (S,v)\}
\cup\{(\mathrm{AncPair},\{v,x\}) \mid x \in V_{\mathrm{pot}}, x \ne v\}.
$$

AncPair entries involving v are logically updated; an implementation may re-derive them from A instead of storing them explicitly.

---

### DeleteSlot(v)

Reads:

$$
\begin{aligned}
R(\delta,\mathcal{F})
=&~
\{(V,v), (\tau,v), (C,v), (C_{\mathrm{occ}},v), (S,v)\}\\
&\cup\{(A,e) \mid e \in \mathsf{Inc}_{\mathrm{parent}}(v) \cup \mathsf{Inc}_{\mathrm{child}}(v)\}\\
&\cup\{(A_{\mathrm{pos}},(p,i)) \mid (v,p,i) \in \mathsf{Inc}_{\mathrm{child}}(v)\}\\
&\cup\{(C_{\mathrm{occ}},p), (S,p) \mid (v,p,i) \in \mathsf{Inc}_{\mathrm{child}}(v)\}\\
&\cup\{(\mathrm{AncPair},\{v,x\}) \mid x \in V_{\mathrm{pot}}, x \ne v\}\\
&\cup R^{\mathrm{DeleteSlot}}_{\mathrm{rule}}(v,\mathcal{F}).
\end{aligned}
$$

Writes:

$$
\begin{aligned}
W(\delta,\mathcal{F})
=&~
\{(V,v), (\tau,v), (C,v), (C_{\mathrm{occ}},v), (S,v)\}\\
&\cup\{(A,e) \mid e \in \mathsf{Inc}_{\mathrm{parent}}(v) \cup \mathsf{Inc}_{\mathrm{child}}(v)\}\\
&\cup\{(A_{\mathrm{pos}},(p,i)) \mid (v,p,i) \in \mathsf{Inc}_{\mathrm{child}}(v)\}\\
&\cup\{(C_{\mathrm{occ}},p), (S,p) \mid (v,p,i) \in \mathsf{Inc}_{\mathrm{child}}(v)\}\\
&\cup\{(\mathrm{AncPair},\{v,x\}) \mid x \in V_{\mathrm{pot}}, x \ne v\}.
\end{aligned}
$$

All AncPair locations involving v are logically written, even if physically derived.

---

### Attach(u,v,i)

Reads:

$$
R(\delta,\mathcal{F})
=
\{(V,u), (V,v),
  (A_{\mathrm{pos}},(v,i)),
  (C_{\mathrm{occ}},v),
  (S,v),
  (\mathrm{AncPair},\{u,v\})
\}
\cup R^{\mathrm{Attach}}_{\mathrm{rule}}(u,v,i,\mathcal{F}).
$$

The rule-read set must capture:

- all rules concerned with $$\tau(v)$$ and $$\tau(u)$$,
- any sequence constraints over Direct(v) referencing neighboring types.

Writes:

$$
W(\delta,\mathcal{F})
=
\{(A,(u,v,i)),
  (A_{\mathrm{pos}},(v,i)),
  (C_{\mathrm{occ}},v),
  (S,v)
\}
\cup\{(\mathrm{AncPair},\{x,y\}) \mid \text{reachability between x,y can change via edge }(u,v,i)\}.
$$

In particular, any pair {x,y} that becomes ancestor/descendant or ceases to be so because of the new edge must be written. At minimum, this includes {u,v}; in a precise implementation it includes all {x,y} in the transitive closure region affected by the new path. The specification treats this as declarative; an implementation may store no AncPair table and instead treat these locations as virtual views.

Two attaches to the same (v,i) conflict via $$(A_{\mathrm{pos}},(v,i))$$, and Attach(u₁,v,i) vs Attach(v,u₁,j) conflict via $$(\mathrm{AncPair},\{u_1,v\})$$.

---

### Detach(u,v,i)

Reads:

$$
R(\delta,\mathcal{F})
=
\{(A,(u,v,i)),
  (A_{\mathrm{pos}},(v,i)),
  (C_{\mathrm{occ}},v),
  (S,v),
  (\mathrm{AncPair},\{u,v\})
\}
\cup R^{\mathrm{Detach}}_{\mathrm{rule}}(u,v,i,\mathcal{F}).
$$

Writes:

$$
W(\delta,\mathcal{F})
=
\{(A,(u,v,i)),
  (A_{\mathrm{pos}},(v,i)),
  (C_{\mathrm{occ}},v),
  (S,v)
\}
\cup\{(\mathrm{AncPair},\{x,y\}) \mid \text{reachability between x,y can change via removing }(u,v,i)\}.
$$

---

### CascadeDelete(v)

CascadeDelete is a semantic primitive that expands at application/merge time.

Given $$\mathcal{F}$$, let:

$$
S(v,\mathcal{F}) = \{v\} \cup \mathrm{desc}^*(v).
$$

A children-before-parent linear extension of S is any sequence $$w_1,\dots,w_k$$ such that:

- $$\{w_1,\dots,w_k\} = S(v,\mathcal{F})$$,
- whenever $$(u,p,i) \in A$$ with $$u,p \in S(v,\mathcal{F})$$, u appears before p.

At application/merge time, we compute S and a deterministic linearization (e.g. lexicographically minimal by SlotId subject to children-before-parent), then define:

$$
\mathrm{CascadeDelete}(v)(\mathcal{F})
=
[\mathrm{DeleteSlot}(w_1),\dots,\mathrm{DeleteSlot}(w_k)].
$$

R/W sets for CascadeDelete are:

$$
R(\mathrm{CascadeDelete}(v),\mathcal{F})
=
\bigcup_{w \in S(v,\mathcal{F})} R(\mathrm{DeleteSlot}(w),\mathcal{F}_w),
$$

$$
W(\mathrm{CascadeDelete}(v),\mathcal{F})
=
\bigcup_{w \in S(v,\mathcal{F})} W(\mathrm{DeleteSlot}(w),\mathcal{F}_w),
$$

where $$\mathcal{F}_w$$ denotes the intermediate local state when DeleteSlot(w) is logically considered. For independence reasoning, it is sufficient (and simpler) to approximate these as:

$$
R(\mathrm{CascadeDelete}(v),\mathcal{F})
\supseteq
\bigcup_{w \in S(v,\mathcal{F})} R(\mathrm{DeleteSlot}(w),\mathcal{F}),
$$

$$
W(\mathrm{CascadeDelete}(v),\mathcal{F})
\supseteq
\bigcup_{w \in S(v,\mathcal{F})} W(\mathrm{DeleteSlot}(w),\mathcal{F}).
$$

This ensures that any transition touching any vertex in S(v,𝔽) or their incident edges is never considered independent of the cascade.

---

# 6. Independence (with acyclicity/well-foundedness caveat)

For primitives:

$$
\mathrm{indep}(\delta_1,\delta_2,\mathcal{F}) \iff
\mathrm{valid}(\delta_1,\mathcal{F}) = \mathrm{valid}(\delta_2,\mathcal{F}) = 1
$$

and:

$$
W(\delta_1,\mathcal{F}) \cap W(\delta_2,\mathcal{F}) = \emptyset,
$$

$$
W(\delta_1,\mathcal{F}) \cap R(\delta_2,\mathcal{F}) = \emptyset,
$$

$$
W(\delta_2,\mathcal{F}) \cap R(\delta_1,\mathcal{F}) = \emptyset.
$$

Analogously for transactions (see below).

**Independence–commutativity law (precise).**

If $$\mathrm{indep}(\delta_1,\delta_2,\mathcal{F})$$ then:

- both compositions either fail global acyclicity/well-foundedness checks at replay/merge time (and are rejected), or
- both compositions pass those checks and yield the same structurally valid state:

  $$
  \text{if both }
  \delta_2(\delta_1(\mathcal{F})),\ \delta_1(\delta_2(\mathcal{F}))
  \text{ pass global acyclicity/well-foundedness checks, then}
  $$

  $$
  \delta_2(\delta_1(\mathcal{F}))
  =
  \delta_1(\delta_2(\mathcal{F}))
  \in
  \mathsf{TRSAA}_{\text{struct}}.
  $$

R/W independence is sound for:

- position uniqueness,
- cardinality upper bounds,
- sibling sequence constraints,
- type/affinity admissibility,

subject to a **separate** global acyclicity/well-foundedness check that may still reject a composition even if R/W sets do not overlap.

Position conflicts during concurrent Attach are resolved deterministically by replay order:

- Attach operations are applied in a total order at each replica,
- the first Attach to a given (v,i) that satisfies preconditions succeeds,
- subsequent Attaches to the same (v,i) fail their position-uniqueness precondition and are rejected.

This is “first writer wins” under the canonical replay order.

---

# 7. Transactions and upper bounds

A transaction is a finite sequence:

$$
T = [\delta_1,\dots,\delta_n].
$$

For $$\mathcal{F}_0 = \mathcal{F}$$, define:

- $$\mathcal{F}_k = \delta_k(\mathcal{F}_{k-1})$$ when defined.

Validity:

- T is valid on $$\mathcal{F}$$ if every $$\delta_k(\mathcal{F}_{k-1})$$ is defined and $$\mathcal{F}_n \in \mathsf{TRSAA}_{\text{struct}}$$.

Intermediate states:

- must preserve:
  - well-typedness,
  - acyclicity and well-foundedness,
  - cardinality **upper bounds** (because each Attach enforces $$|\mathrm{children}(v)| + 1 \le n_v$$ against the current intermediate state),
- may violate:
  - lower bounds (m_v),
  - rule/sequence coherence (depending on $$\rho_v$$).

Thus upper bounds are enforced step-wise; a transaction cannot temporarily exceed n_v; instead, the offending primitive becomes invalid and the transaction fails.

R/W sets:

$$
R(T,\mathcal{F})
=
\bigcup_{k=1}^n R(\delta_k,\mathcal{F}_{k-1}),
\quad
W(T,\mathcal{F})
=
\bigcup_{k=1}^n W(\delta_k,\mathcal{F}_{k-1}).
$$

Transaction-level independence and commutativity are defined as in the primitive case, with the same acyclicity/well-foundedness caveat:

> If indep(T₁,T₂,𝔽), then wherever both compositions pass the global acyclicity/well-foundedness checks, they yield the same $$\mathcal{F}' \in \mathsf{TRSAA}_{\text{struct}}$$.

---

# 8. Instantiation bridge and structural equivalence

Base TRSAA defines deep instantiation $$\iota^*(v,\mathcal{F})$$ over the structural extent:

$$
E(v) = \{v\} \cup \Phi^*(v),
$$

where $$\Phi^*$$ is the transitive closure of the parent relation. Theorems such as 8.1 assert structural equivalence $$v \sim \kappa(v)$$ under a suitable injection $$\kappa: E(v) \to V_{\mathrm{fresh}}$$.

TRSAA-Δ realizes instantiation by a deterministic transaction $$T_{\iota}(v,p,i)$$.

Let:

- $$E = E(v)$$,
- $$\mathrm{ctx}(w) = (\mathrm{template\_id}(v), \mathrm{parent}'(w), \mathrm{position}'(w), \mathrm{origin}, \mathrm{seq})$$,
- $$w' = \mathrm{fresh}(\mathrm{ctx}(w))$$ be a deterministic injective map from E into $$V_{\mathrm{pot}}$$, depending only on context.

Transaction $$T_{\iota}(v,p,i)$$:

1. For each $$w \in E$$ in a fixed deterministic order:

   $$
   \mathrm{InsertSlot}(w',\tau(w),m_w,n_w).
   $$

2. For each edge $$(u,w,j) \in A$$ with $$u,w \in E$$:

   $$
   \mathrm{Attach}(u',w',j).
   $$

3. Attach v' under p at i:

   $$
   \mathrm{Attach}(v',p,i).
   $$

This yields a subgraph isomorphic to $$E(v)$$ via $$\kappa(w)=w'$$. Consequently, the structural equivalence and instantiation theorems from TRSAA lift:

- for all $$w \in E(v)$$, $$w \sim \kappa(w)$$ in the instantiation result,
- $$T_{\iota}(v,p,i)$$ realizes $$\iota^*(v,\mathcal{F})$$ up to canonical renaming.

Layer arithmetic and affinity propagation are purely encoded in $$\tau$$ and $$\sigma_\mathcal{R}$$; instantiation copies those faithfully.

---

# 9. Replay, merge, and convergence

Each committed transaction is tagged with:

- origin ∈ ReplicaId,
- vector clock vc ∈ ℕ^{\mathrm{ReplicaId}},
- per-replica sequence number seq ∈ ℕ.

Total order on tagged transactions, ≺\_δ:

1. Compare vector clocks as tuples in a fixed replica ordering using lexicographic ordering. This linearizes the partial order into a deterministic total order.
2. If vc₁ = vc₂, tie-break by (origin, seq) lexicographically, with origin uniquely identifying the replica.

Given a multiset H of tagged transactions, sort(H) = [T₁,…,T_k] with T₁ ≺\_δ … ≺\_δ T_k.

Replay:

$$
\mathrm{replay}(H,\mathcal{F}_0)
=
\mathrm{eval}_T(T_k,\dots\mathrm{eval}_T(T_1,\mathcal{F}_0)\dots),
$$

where eval_T applies T under policies $$\rho_v,\rho_o$$, and after each application the host may run a global acyclicity/well-foundedness check on A:

- if a cycle is detected, or a pattern inconsistent with well-foundedness invariants (in practice, any cycle in a finite graph), the transaction is rejected or compensated.

Merge:

- A merge operator μ(H₁,H₂) is correct if μ(H₁,H₂) = H₁ ⊎ H₂ (multiset union) and for all $$\mathcal{F}_0$$:

  $$
  \mathrm{replay}(\mu(H_1,H_2),\mathcal{F}_0)
  =
  \mathrm{replay}(H_1 \uplus H_2,\mathcal{F}_0).
  $$

Associativity of replay follows from:

- replay depends only on the multiset H and the fixed total order ≺\_δ,
- R/W-based independence plus global acyclicity/well-foundedness checks ensure that convergence is deterministic for any replica that processes the same H under the same policies.