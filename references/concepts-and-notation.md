# Duan HOFAS concepts and notation

`[E]` means verified from a primary source in the catalog. Recheck source-specific equation numbers before publication because numbering differs between the English series, Chinese papers, overview, and 2026 book.

## Canonical terms

| Chinese | English | Avoid |
|---|---|---|
| 高阶系统方法 | high-order system approach | 高阶状态方法 |
| 高阶全驱系统 | high-order fully actuated system (HOFA/HOFAS) | 高阶完全驱动系统 |
| 全驱系统方法 | fully actuated system approach (FAS approach) | 全驱动方法 |
| 亚全驱系统 | sub-fully actuated system (sub-FAS) | 子全驱系统 |
| 大范围全驱系统（简称全驱系统） | (global) fully actuated system | 未经说明的“全局全驱” |
| 标准全驱系统 | standard fully actuated system | — |
| 基础状态向量 | elementary state vector | 广义状态（指 $x$ 时） |
| 控制律 | control law | FAS 反演控制器 |
| 线性定常闭环系统 | linear time-invariant closed-loop system | Hurwitz 线性闭环流 |
| 奇异集 / 可行集 | singular set / feasible set | 失效集 / 有效域 |
| 亚稳定性 / 亚镇定 | substability / substabilization | 子稳定 / 协同镇定 |
| 指数吸引域 | region of exponential attraction (ROEA) | 未经区分的指数收敛域 |
| 有理亚全驱系统 | rational sub-FAS | 自造译名 |
| 临界有理亚全驱系统 | critical rational sub-FAS (`Duan 2023` Def. 4) / critically rational sub-FAS (`Duan 2023` Cor. 2; `Overview 2024` Def. 10) `[E]` | 自造译名 |
| 无理亚全驱系统 | irrational sub-FAS `[E: Duan 2023 Def. 4]` | 自造译名 |
| 消元升阶 | variable elimination and order elevation | 高阶提升 |
| 增元降阶、变量增广 | variable extension and order reduction | 状态提升 |

## Basic stacked notation `[E]`

For $x\in\mathbb R^r$,

$$
x^{(0\sim n)}
=
\begin{bmatrix}
x^{\mathrm{T}}&\dot x^{\mathrm{T}}&\cdots&(x^{(n)})^{\mathrm{T}}
\end{bmatrix}^{\mathrm{T}}.
$$

> **Transpose & symbol-priority discipline `[E]`**: Duan's raw preprints and published PDFs (*Volume I*, *IEEE TCYB*, *IJSS*, *SCIS*, *JSSC*, *自动化学报*) exclusively use upright roman `^{\mathrm{T}}` (never `\top` or italic `^T`). Duan's canonical symbols in the target model family always hold **highest priority**: if an external or newly added module (switching, observer, Lyapunov function, disturbance, etc.) introduces a colliding letter, preserve Duan's symbol and rename/decorate the external symbol.

For parameter matrices ($r>1$),

$$
A_{0\sim n}
=
\begin{bmatrix}
A_0&A_1&\cdots&A_n
\end{bmatrix},
$$

and for single-input / scalar channels ($r=1$), use the lowercase parameter vector $a_{0\sim n} = [\,a_0\ a_1\ \cdots\ a_n\,]\in\mathbb{R}^{1\times (n+1)}$ (or $a_{0\sim n-1}\in\mathbb{R}^{1\times n}$) `[E: Volume I, Appendix A, pp. 415–418]`.

The associated block companion matrix is

$$
\Phi(A_{0\sim n})
=
\begin{bmatrix}
0&I&\cdots&0\\
\vdots&\vdots&&\vdots\\
0&0&\cdots&I\\
-A_0&-A_1&\cdots&-A_n
\end{bmatrix}.
$$

When the source uses $A_{0\sim n-1}$, the final block is $-A_{n-1}$. Do not mix index ranges.

## Single-order affine FAS `[E]`

$$
x^{(n)}
=
f\!\left(x^{(0\sim n-1)},t\right)
+B\!\left(x^{(0\sim n-1)},t\right)u,
$$

where $x,u\in\mathbb R^r$ and $B(\cdot)\in\mathbb R^{r\times r}$. It is globally fully actuated when $B(\cdot)$ is nonsingular on the whole stated domain. It is a sub-FAS when singular points exist and the feasible set is nonempty. The standard FAS has $B(\cdot)\equiv I_r$.

## Nonaffine FAS `[E]`

$$
Ex^{(n)}
=
f\!\left(x^{(0\sim n-1)},\zeta\right)
+g\!\left(x^{(0\sim n-1)},\zeta,u\right).
$$

Full actuation is formulated through the map from $u$ to $w=g(\cdot,u)$ being a differential homeomorphism on the stated domain. Do not replace this by $\det B\ne0$ because a matrix $B$ need not exist.

## Multi-order affine FAS `[E]`

For $k=1,\ldots,\eta$, let $x_k\in\mathbb R^{r_k}$ have order $\mu_k$ and $\sum_{k=1}^{\eta}r_k=r$:

$$
\left.x_k^{(\mu_k)}\right\rvert_{k=1\sim\eta}
=
f\!\left(\left.x_k^{(0\sim\mu_k-1)}\right\rvert_{k=1\sim\eta},t\right)
+B(\cdot)u.
$$

Keep Duan's vertical-bar indexing when reproducing multi-order statements.

## Singular and feasible sets `[E]`

Let $X\in\mathbb R^\kappa$ denote a value of the derivatives entering $B$:

$$
\mathcal S
=
\{X:\det B(X,t)=0\ \text{or}\ \infty,\ t\ge0\},
$$

$$
\mathcal F
=
\mathbb R^\kappa\setminus\mathcal S.
$$

The normal and abnormal parts are

$$
\mathcal S_0=\{X:\det B(X,t)=0\},
\qquad
\mathcal S_\infty=\{X:\det B(X,t)=\infty\}.
$$

A sub-FAS may be 0-type, $\infty$-type, or mixed-type. If a study restricts itself to the 0-type case, state this before using continuity or closed-set arguments.

The Chinese sub-strict-feedback paper further classifies a sub-FAS by the relation between the origin and $\mathcal F$: rational when the feasible set contains the origin, critically rational when the origin is a boundary point, and irrational when the origin is an exterior point. Recheck the corresponding English names before writing an English manuscript.

## Transformed sub-strict-feedback notation `[E]`

The Chinese paper uses breve-marked quantities for the transformed HOFAS:

$$
x^{(n)}
=
\breve h_n\!\left(x^{(0\sim n-1)},t\right)
+\breve B_n\!\left(x^{(0\sim n-1)},t\right)u.
$$

The breve is meaningful: $\breve h_n$ and $\breve B_n$ are recursively obtained after model transformation. Do not silently replace them by the original strict-feedback functions $f_i$ and $G_i$.

## Substability, substabilization, and ROEA `[E]`

For selected $A_{0\sim n-1}$, the designed closed loop is

$$
x^{(n)}+A_{0\sim n-1}x^{(0\sim n-1)}=0.
$$

Its state-space representation and response are

$$
\dot x^{(0\sim n-1)}
=
\Phi(A_{0\sim n-1})x^{(0\sim n-1)},
$$

$$
x^{(0\sim n-1)}(t)
=
e^{\Phi(A_{0\sim n-1})t}X_0,
\qquad X_0=x^{(0\sim n-1)}(0).
$$

The ROEA is the set of initial values for which this response remains in $\mathcal F$ for all $t\ge0$ and converges exponentially to the origin (`Duan 2023` uses blackboard bold $\mathbb S,\mathbb F$ and `ROEA`; `Overview 2024` and `Duan & Wang 2026` also use `RoEA` and $\mathcal R$ `[E]`). Note Duan's consistent three-way symbol division `[E]`: generic point $X$ inside set definitions, initial value $X_0=x^{(0\sim n-1)}(0)$ (never $x_0^{(0\sim n-1)}$), and state trajectory $x^{(0\sim n-1)}(t)$ (or parameterized response $X(t;X_0,\kappa)$ when explicitly equated). Use the exact paper definition when delays or multi-order states are present.

## User-project extensions `[D]`

In the switched sub-FAS line (`main_v2.tex` / `main_v2_idea.tex`), `the ith subsystem` ($i\in\mathcal P=\{1,2,\ldots,N\}$), cross-subsystem comparison of $|\varphi_i(X)|$, continuity of $\varphi_i$ on $\mathbb R^{nr}$ (Assumption 1), extended feasible set $\mathcal F_{\rm ext}=\bigcup_{i\in\mathcal P}\mathcal F_i$, holding/switching regions $\Omega_i,\widetilde\Omega_i$, relative-margin switching law $\kappa^*$, extended ROEA $\mathcal R_\kappa$ / $\mathcal R_{\kappa^*}$, and parameter-dependent subsystem ROEA $\mathcal R_i(A_{0\sim n-1})$ are research extensions `[D]`. Do not present them as Duan's original definitions, and do not coin redundant aliases like `"feasibility score"` or `"fixed-mode ROEA"`.
