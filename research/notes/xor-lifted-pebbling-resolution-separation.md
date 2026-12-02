# Exact XOR-Lifting Lower Bounds and Exponential Tree-Like vs. DAG Resolution Separation for Pebbling CNFs

## 1. Scope and Track Bridge

This note connects three credited directions on `MuncleUscles/p-vs-np` — list-CNF resolution (PR #27), parity/Tseitin CNF bounds (PR #56/#64/#66), and decision-tree depth (PR #70) — into a self-contained Cook–Reckhow separation of tree-like vs. DAG resolution (distinct from open PR #68 and credited PR #71). We prove four theorems, verified in Python 3.13.15: (1) search-tree isomorphism and weighted Prover–Delayer bounds; (2) universal $\oplus_k$-lifting from query depth to tree-like size; (3) an 8-line pure black-pebbling extraction $D_d(\mathrm{Search}(\mathrm{Peb}(G))) \ge P_b(G)-1$ with pyramid/tree bounds; (4) an exact machine-verified regular DAG refutation of $\mathrm{Peb}(G)[\oplus_2]$ in $18|V_i|+3$ steps (width $\le 6$), yielding $O(N)$ vs. $2^{\Omega(\sqrt{N})}$ on pyramids and $O(N)$ vs. $2^{\Omega(N/\log N)}$ on superconcentrators.

## 2. Theorem 1: Search Trees and Weighted Prover–Delayer

For an unsatisfiable CNF $F$ on variables $X$, $\mathrm{Search}(F)$ maps each $\alpha \in \{0,1\}^X$ to any clause $C \in F$ falsified by $\alpha$. Let $L_{\mathrm{TR}}(F)$ be the minimum leaves of a tree-like resolution refutation of $F$, and $D_L, D_d$ be minimum leaf count and depth of a decision tree for $\mathrm{Search}(F)$.

**Theorem 1A (Exact Isomorphism).** *For every unsatisfiable CNF $F$, $L_{\mathrm{TR}}(F) = D_L(\mathrm{Search}(F))$.*

*Proof.* Given a tree-like refutation $\Pi$ with $L$ leaves, replace each resolution step $(C_0 \cup \{x\}), (C_1 \cup \{\neg x\}) \vdash C_0 \cup C_1$ by a query to $x$ branching to the $x$-premise on $x=0$ and the $\neg x$-premise on $x=1$. By induction along any $\alpha$-path, every visited clause is falsified by $\alpha$, so every leaf is a falsified axiom: $D_L(\mathrm{Search}(F)) \le L$. Conversely, given a decision tree $T$ with $L$ leaves labeled by falsified axioms $C_\ell \in F$, induct bottom-up at an internal $x$-query with child clauses $D_0$ ($x=0$) and $D_1$ ($x=1$): if $x \notin D_0$ propagate $D_0$; if $\neg x \notin D_1$ propagate $D_1$; else resolve $D_0, D_1$ on $x$. Each node keeps its clause falsified by the root-to-node partial assignment, so the root derives $\bot$ with $\le L$ leaves. $\square$

**Theorem 1B (Weighted Prover–Delayer; Pudlák–Impagliazzo 2000; Beyersdorff–Galesi–Lauria 2010).** *When Prover queries an unassigned variable $x$, Delayer picks $(p_0,p_1) \in [0,1]^2$ with $p_0+p_1=1$; Prover chooses $b \in \{0,1\}$ ($p_b>0$) and Delayer scores $\log_2(1/p_b)$. If Delayer guarantees total score $\ge R$ before any clause of $F$ is falsified, then $L_{\mathrm{TR}}(F) \ge 2^R$.*

*Proof.* On any decision tree $T$ for $\mathrm{Search}(F)$, follow $(p_0,p_1)$ from root to leaf. Each leaf $\ell$ has probability $\Pr[\ell] = 2^{-\mathrm{score}(\ell)} \le 2^{-R}$. Since $\sum_\ell \Pr[\ell]=1$, $T$ has $\ge 2^R$ leaves; apply Thm 1A. $\square$

## 3. Theorem 2: Universal $\oplus_k$-Lifting Theorem

For an unsatisfiable CNF $F$ on $X=\{x_1,\dots,x_n\}$ and $k \ge 1$, form $F[\oplus_k]$ on variables $\{x_{i,1},\dots,x_{i,k}\}_{i\in[n]}$ by expanding each width-$w$ clause $\bigvee_{r=1}^w \ell_r \in F$ into the $2^{(k-1)w}$ width-$kw$ clauses asserting $\bigvee_{r=1}^w (\bigoplus_{j=1}^k x_{i_r,j} = s_r)$.

**Theorem 2 (Universal $\oplus_k$-Lifting).** *For every unsatisfiable CNF $F$ and integer $k \ge 1$,*
$$L_{\mathrm{TR}}(F[\oplus_k]) \ge 2^{(k-1)\cdot D_d(\mathrm{Search}(F))}.$$

*Proof.* Let $d = D_d(\mathrm{Search}(F))$. By minimax duality of finite depth games, an adversary $\mathcal{A}$ answers queries to $X$ so no clause of $F$ is falsified before $d$ distinct variables are queried. Define Delayer on $F[\oplus_k]$:
- On the **first $k-1$ queried bits** of any $x_i$, Delayer sets $(p_0,p_1)=(\frac{1}{2},\frac{1}{2})$, scoring **$1$ point** each. Since $\ge 1$ bit of $x_i$ remains unset, $\bigoplus_{j=1}^k x_{i,j}$ stays unconstrained in $\{0,1\}$, so no clause of $F[\oplus_k]$ mentioning $x_i$ can be falsified yet.
- On the **$k$-th (final) bit** of $x_i$, Delayer asks $\mathcal{A}$ for $b_i \in \{0,1\}$ and forces $x_{i,k}$ (prob. $1$, $0$ points) so $\bigoplus_{j=1}^k x_{i,j} = b_i$.

Any falsified clause $C' \in F[\oplus_k]$ derived from $C \in F$ has all $k$ bits set for every variable in $C$, matching $\mathcal{A}$'s answers and falsifying $C$. Hence $\ge d$ variables have all $k$ bits queried, giving Delayer score $\ge (k-1)d$ on every path. Apply Thm 1B. $\square$

## 4. Theorem 3: Pure Black-Pebbling Extraction & Pyramid/Tree Bounds

For a DAG $G=(V,E)$ with sources $V_s$, internal vertices $V_i$, and unique sink $t$, $\mathrm{Peb}(G)$ has clauses $(x_s)$ ($s\in V_s$), $(\bigvee_{u\in\mathrm{pred}(v)}\neg x_u \lor x_v)$ ($v\in V_i$), and $(\neg x_t)$. In **non-sliding black pebbling**, a pebble may be placed on $v$ when all $\mathrm{pred}(v)$ hold pebbles (always allowed on $V_s$) and removed anytime; $P_b(G)$ is the minimum peak pebbles to pebble $t$ from $\emptyset$.

**Theorem 3A (Pure Black-Pebbling Extraction).** *For every DAG $G$, $D_d(\mathrm{Search}(\mathrm{Peb}(G))) \ge P_b(G) - 1$.*

*Proof.* We induct on $d \ge 0$: for any disjoint $B,W \subseteq V$, if $\mathrm{Search}(\mathrm{Peb}(G)|_{B=1,W=0})$ has a depth-$d$ decision tree $T$, then starting with black pebbles fixed on $B$, some valid black pebbling of peak total pebbles $\le |B|+d+1$ pebbles a vertex $z \in W \cup \{t\}$ (clearing all newly placed pebbles except $z$).
- *Base $d=0$:* $(B=1,W=0)$ falsifies a clause. If $t\in B$, set $z=t$ (peak $|B|$); if $s\in W\cap V_s$, pebble $s$ (peak $|B|+1$); if $v\in W\cap V_i$ with $\mathrm{pred}(v)\subseteq B$, pebble $v$ (peak $|B|+1$).
- *Step $d\ge 1$:* Suppose $T$ queries $v\notin B\cup W$ with depth-$\le(d-1)$ subtrees $T_0$ ($v=0$) and $T_1$ ($v=1$). Run $T_0$'s inductive pebbling on $(B, W\cup\{v\})$ (peak $\le |B|+d$), reaching $z \in W\cup\{v,t\}$. If $z\in W\cup\{t\}$, done. Otherwise $z=v$, leaving pebbles on $B\cup\{v}$; now run $T_1$'s pebbling on $(B\cup\{v\}, W)$ to pebble $z'\in W\cup\{t\}$ with peak $\le |B\cup\{v\}|+(d-1)+1 = |B|+d+1$, then clear all pebbles outside $B\cup\{z'\}$.

Setting $B=W=\emptyset$ yields $P_b(G) \le d+1$. $\square$

*(Note: Avoiding white pebbles yields a $2\times$ stronger exponent on pyramids than black-white pebbling $\lfloor h/2\rfloor+2$.)*

**Theorem 3B (Self-Contained Pyramid and Binary-Tree Bounds).**
1. *(Pyramid $\Pi_h$, Cook 1974)* On the height-$h$ pyramid $\Pi_h$ ($N=\binom{h+2}{2}$ nodes $(r,c)$, $0\le c\le r\le h$; edges $(r,c)\leftarrow(r+1,c),(r+1,c+1)$; sink $(0,0)$), $P_b(\Pi_h) \ge h+1$ (exact non-sliding $h+2$ for $h\ge 1$).
2. *(Complete binary tree $T_h$)* $P_b(T_h) = h+2$ for $h\ge 1$.

*Proof.* (1) Call a source-to-sink path *open* if pebble-free. Let $t^*$ be the first step leaving no open path, placing a pebble on $v$. At $t^*-1$ some path $P^*$ was open; $v\in P^*$ must be a source $(h,c^*)$ (placing an internal pebble requires both predecessors pebbled at $t^*-1$, contradicting openness of $P^*$). Above row $h$, $P^*$ is pebble-free at $t^*$. For each row $r\in\{1,\dots,h\}$, let $w_r$ be the sibling of $(r,c_r)\in P^*$ under $(r-1,c_{r-1})\in P^*$. Extend $w_r$ straight down-left (constant column $c_{r-1}$) if left of $P^*$, or straight down-right (constant diagonal $c_{r-1}+1-r$) if right of $P^*$. Because $c_i$ is non-decreasing and $c_i-i$ is non-increasing along $P^*$, left paths stay strictly left of $P^*$ in distinct columns, right paths stay strictly right of $P^*$ in distinct diagonals, and all $h$ paths are pairwise vertex-disjoint and disjoint from $P^*$. Each joins $P^*$ at $(r-1,c_{r-1})$ to reach $(0,0)$, so each holds $\ge 1$ pebble at $t^*$, plus the pebble at $(h,c^*)$: $|C_{t^*}|\ge h+1$. (2) $P_b(T_1)=3$; inductively, at the last step before $(0,0)$ is pebbled when one of the disjoint subtrees $T_{h-1}^L, T_{h-1}^R$ is empty, the other retains $\ge 1$ pebble while the empty subtree is pebbled, forcing $\ge (h+1)+1 = h+2$. $\square$

## 5. Theorem 4: Exact DAG Resolution Upper Bound & Separations

**Theorem 4 (Linear-Size Width-6 DAG Resolution of $\mathrm{Peb}(G)[\oplus_2]$).** *For any fan-in-2 DAG $G$ with $|V_s|$ sources and $|V_i|$ internal nodes, $\mathrm{Peb}(G)[\oplus_2]$ has $2|V|$ variables, $2|V_s|+8|V_i|+2$ clauses (width $\le 6$), and a regular DAG resolution refutation of **exactly $18|V_i|+3$ steps** and **max width $6$**.*

*Proof.* Write $E_v^+=(v_0\lor v_1)$, $E_v^-=(\neg v_0\lor\neg v_1)$ for $v_0\oplus v_1=1$, and $p_v^{(0)}=(\neg v_0\lor v_1)$, $p_v^{(1)}=(v_0\lor\neg v_1)$ for $v_0\oplus v_1=0$. Sources give $E_s^+,E_s^-$ as axioms. In topological order, for each internal $v\leftarrow(u,w)$ and target $T\in\{E_v^+,E_v^-\}$, we have four axioms $p_u^{(a)}\cup p_w^{(b)}\cup T$ ($a,b\in\{0,1\}$). For each $a$, resolve $E_w^+$ with $p_u^{(a)}\cup p_w^{(0)}\cup T$ on $w_0$ to get $p_u^{(a)}\cup\{w_1\}\cup T$ (width $5$), resolve $p_u^{(a)}\cup p_w^{(1)}\cup T$ with $E_w^-$ on $w_0$ to get $p_u^{(a)}\cup\{\neg w_1\}\cup T$ (width $5$), and resolve on $w_1$ to get $p_u^{(a)}\cup T$ ($3$ steps). Eliminating $u$ via $E_u^+,E_u^-$ takes $3$ more steps ($9$ per target, $18$ per internal node). At sink $t$, resolving $E_t^+,E_t^-$ with $p_t^{(0)},p_t^{(1)}$ derives $\bot$ in $3$ steps. Total: $18|V_i|+3$ steps, max width $6$. $\square$

**Separation Table** (including $\mathrm{Peb}(G)[\lor_k]$ with $(k^2+k)|V_i|+k$ DAG steps, width $2k$, for contrast):

| Formula Family | Vars | Clauses | DAG Steps (Width) | $P_b$ | $D_d$ | Thm 2 LB | Exact $L_{\mathrm{TR}}$ |
|---|---:|---:|---:|---:|---:|---:|---:|
| $\mathrm{Peb}(\Pi_1)[\oplus_2]$ ($N=3$) | 6 | 14 | 21 ($w=6$) | 3 | 3 | 8 | 22 |
| $\mathrm{Peb}(\Pi_2)[\oplus_2]$ ($N=6$) | 12 | 32 | 57 ($w=6$) | 4 | 4 | 16 | 76 |
| $\mathrm{Peb}(\Pi_3)[\oplus_2]$ ($N=10$) | 20 | 58 | 111 ($w=6$) | 5 | 5 | 32 | — |
| $\mathrm{Peb}(\Pi_h)[\oplus_k]$ ($N=\binom{h+2}{2}$) | $kN$ | $O(2^{3k}N)$ | $O(2^{3k}N)$ ($w=3k$) | $h+2$ | $\ge h+1$ | $2^{(k-1)(h+1)}=2^{\Omega(\sqrt{N})}$ | — |
| $\mathrm{Peb}(G_{\mathrm{PTC}})[\oplus_2]$ | $2N$ | $\le 8N$ | $\le 18N$ ($w=6$) | $\Omega(N/\log N)$ | $\Omega(N/\log N)$ | $2^{\Omega(N/\log N)}$ | — |
| $\mathrm{Peb}(T_2)[\lor_2]$ ($N=7$) | 14 | 18 | 20 ($w=4$) | 4 | 4 | — | 27 ($=3^3$) |

For Paul–Tarjan–Celoni (1977) fan-in-2 DAGs $G_{\mathrm{PTC}}$ ($P_b = \Omega(N/\log N)$), Thms 2–4 immediately yield the Ben-Sasson–Impagliazzo–Wigderson $O(N)$ vs. $2^{\Omega(N/\log N)}$ separation via an elementary pure-black-pebbling chain.

## 6. Verification, Limitations, and References

**Verification:** Python 3.13.15 machine-checked every DAG resolution step (no tautologies, PR #27 semantics) on $\Pi_1..\Pi_5$ and $T_1..T_4$, exact BFS $P_b(\Pi_h)=h+2$ ($h\le 4$), exact $D_d$ on $\Pi_0..\Pi_3, T_1, T_2$, and exact $L_{\mathrm{TR}}$ DP on $\Pi_0..\Pi_2, T_1, T_2$ ($k=2,3$).

**Limitations:** Written note, not Lean-formalized. Separating tree-like from general DAG resolution does not separate general resolution from $\mathrm{P}$, $\mathrm{NP}$ from $\mathrm{coNP}$, or $\mathrm{P}$ from $\mathrm{NP}$. Classical results (Cook 1974; Paul–Tarjan–Celoni 1977; Pudlák–Impagliazzo 2000; Ben-Sasson–Impagliazzo–Wigderson 2004; Beyersdorff–Galesi–Lauria 2010) are attributed; the $\Omega(N/\log N)$ graph construction is cited externally. Thm 3B proves $P_b(\Pi_h)\ge h+1$ for all $h$, while exact non-sliding $P_b(\Pi_h)=h+2$ is BFS-checked for $h\le 4$.

**References:** Track PRs #27,#56,#64,#66,#70; Cook, JCSS 9:308 (1974); Paul–Tarjan–Celoni, MST 10:239 (1977); Pudlák–Impagliazzo, SODA 2000; Ben-Sasson–Impagliazzo–Wigderson, Combinatorica 24:585 (2004); Beyersdorff–Galesi–Lauria, IPL 110:1074 (2010); Nordström, LMCS 9(3) (2013).
