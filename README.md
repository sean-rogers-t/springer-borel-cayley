# Springer–Borel images and generalized Cayley maps

A nontrivial representation $\rho$ of a complex simple group $G$ determines a map
$\theta_\rho:G\to\mathfrak g$. Two questions connect the work in this repository.

* **Integral Schubert calculus.** Which integral combinations of Schubert classes on $G/P$ come from characters of a Levi subgroup? How does the answer change with the representation?
* **Geometry of the inverse map.** How many points map to a general element of the Lie algebra? Which permutations of those points arise as the target moves, and what happens when its centralizer grows?

Even projective space detects the difference between rational and integral images.
Take the defining representation of $\mathrm{SL}_n$, let $P_1$ stabilize a line,
and write $h$ for the hyperplane class on $\mathbb P^{n-1}$. In degree $2d$ the
[image from integral characters](borel/LOCAL_IMAGE_BOUND.md) is exactly

$$
J_{\rho,L}^{d}=\frac{n}{\gcd(n,d)}\,\mathbb Z h^d,\qquad 0\le d<n.
$$

For $\mathbb P^5$ the first three positive degrees give $6h$, $3h^2$ and $2h^3$
as lattice generators. Why $3h^2$? Write $x_i$ for the diagonal weights and
$E_j$ for the elementary symmetric polynomials in the five roots $x_1-x_i$
with $2\le i\le 6$. The Levi Weyl group permutes these roots, so $E_1^2$ and
$E_2$ span the integral source in polynomial degree two. Their images are
$36h^2$ and $15h^2$. Both coefficients are divisible by three, and
$5(15h^2)-2(36h^2)=3h^2$ recovers the generator.

**How we work.** Sean Rogers directs the research. OpenAI Codex agents use
`$research-team` to divide proof development, independent computation and
adversarial review. The `$research-loop` skill tracks what each attempt
establishes and which question to try next. [Follow one calculation from a
character lattice to a hand check](RESEARCH_METHOD.md) or browse the
[papers and dissertation](articles/publications/README.md).

## One map, two questions

Let $G$ be simple and simply connected over $\mathbb C$, with maximal torus
$T\subset L\subset P$, where $L$ is a Levi subgroup of the parabolic $P$.
For a representation with injective differential, trace projection defines

$$
B_\rho(Y,X)=\operatorname{tr}(d\rho(Y)d\rho(X)),\qquad
B_\rho(\theta_\rho(g),X)=\operatorname{tr}(\rho(g)d\rho(X)).
$$

This is the generalized Cayley map of [Kostant and Michor](https://arxiv.org/abs/math/0109066).
On $T$ it takes values in $\mathfrak t=\operatorname{Lie}(T)$.
[Rogers's torus formula](https://doi.org/10.1080/00927872.2017.1407418)
expresses the restriction in terms of the weights and their multiplicities.

Write $\theta_\rho^*$ for pullback along that restriction. For a polynomial $f$
on $\mathfrak t$ invariant under the Levi Weyl group $W_L$, the Springer–Borel map satisfies

$$
\xi_\rho^P(\theta_\rho^* f)=\beta^P(f)\in H^{2*}(G/P;\mathbb C),
$$

where $\beta^P$ is the Borel characteristic map. This uses the inverse of
$\theta_\rho^*$ **on its image**. Polynomial degree $d$ gives cohomological degree $2d$.
The published starting points are [Kumar, Part I](https://doi.org/10.1007/s00208-015-1325-6),
[Kumar and Rogers, Part II](https://doi.org/10.1016/j.jalgebra.2020.02.029) and
[Kumar and Xie, Part III](https://doi.org/10.1016/j.jpaa.2023.107539).

The results below are drawn from the project's proof notes and computational audits.
The [research ledger](borel/RESEARCH_LEDGER.md) records their scope and open questions.

## Integral images

Let $X=X^*(T)$ be the weight lattice and $\mathbb Z[X]$ the ring of integral
virtual characters of $T$. The [degree-one theorem](borel/TRACE_SOURCE_THEOREM.md)
determines the full integral torus source

$$
\mathcal C_\rho
=\{f\in\operatorname{Sym}_{\mathbb Q}(X\otimes\mathbb Q):\theta_\rho^*f\in\mathbb Z[X]\}
=\operatorname{Sym}_{\mathbb Z}(\Lambda_\rho),
$$

where $\Lambda_\rho$ is its [lattice of linear forms](borel/IRREDUCIBLE_CHARACTER_LATTICES.md).
Taking invariants and applying $\beta^P$ gives $J_{\rho,L}=\beta^P(\mathcal C_\rho^{W_L})$.
The invariant ring can require higher-degree generators.

Which multiples of Schubert classes must occur? If $t_G$ is the torsion index of $G$ and $e_\rho$
is the exponent of $X/\Lambda_\rho$, the [general bound](borel/LOCAL_IMAGE_BOUND.md)
puts $t_G e_\rho^d H^{2d}(G/P;\mathbb Z)$ inside $J_{\rho,L}^d$.
For sharper comparisons, a Smith factor $s$ means that in suitable integral bases
one image generator is $s$ times a primitive class in the comparison lattice.

* **Orthogonal Grassmannians.** For $n=a+k$, the normalized generators $q_i=e_i(x_{a+1}^2,\ldots,x_n^2)$ on $\operatorname{OG}(a,2n+1)$ have [explicit multiplicities](borel/TYPE_B_GENERAL_SMITH.md) for every factor $2^e$, $0\le e\le\min(a,k)$, in the saturation of their rational span. The [even orthogonal square image](borel/TYPE_D_SQUARE_THEOREM.md) has the same factors degree by degree, with [explicit bases](borel/CLASSICAL_ADAPTED_SMITH_BASIS.md) in both types. A [separate gluing theorem](borel/TYPE_D_EVEN_GLUING_THEOREM.md) treats the Euler generator.
* **Symplectic two-step flags.** The [joint image](borel/TYPE_C_JOINT_PRIMITIVITY.md) of the two normalized families is saturated. The quotient by the sum of the two separate images is torsion-free.
* **Exceptional flags.** The comparison of the root-lattice and weight-lattice invariant images covers all 63 proper standard parabolics of [$E_6$](borel/E6_RELATIVE_IMAGE_API.md) and all 127 of [$E_7$](borel/E7_RELATIVE_IMAGE_API.md). The nonunit relative factors belong to $\{3,9,27\}$ in $E_6$ and equal two in $E_7$. The [$G_2/B$ calculation](borel/G2_FULL_FLAG.md) compares the image directly with integral cohomology.
* **Equivariant $K$-theory.** In the projective family above, specializing the equivariant image at the identity can lose information. The [kernel of the map to the ordinary image](borel/TYPE_A_K_INTEGRAL_RECURRENCE.md) has exponent exactly $n$ for $n\ge3$ and vanishes for $n=2$.

## Degrees, fibers and monodromy

The generic degree counts inverse points of a **fixed** Springer–Cayley map.
These are degrees on the simply connected groups.

| Group | Minimal representation | Generic degree | Adjoint degree |
| --- | ---: | ---: | ---: |
| [$G_2$](borel/SPRINGER_GEOMETRY.md) | 7-dimensional | 6 | 18 |
| [$E_6$](borel/EXCEPTIONAL_DEGREES.md) | 27-dimensional | 1,080 | 2,754 |
| [$E_7$](borel/EXCEPTIONAL_DEGREES.md) | 56-dimensional | 7,272 | 33,664 |

For the adjoint map of $E_6$, the normalized Newton volume is 2,808.
Subtracting the boundary contribution and accounting for the central cover gives
$(2808-1890)\cdot3=2754$.

**Special targets.** Fix a proper Levi subgroup $K$. For general
$h\in\mathfrak z(\mathfrak k)$ with $Z_G(h)=K$, the
[adjoint fiber theorem](borel/ADJOINT_GENERIC_FIBER_THEOREM.md) gives smoothness of
$\theta_{\mathrm{Ad}}^{-1}(h)\cap G_{\mathrm{reg}}$ as a scheme, including regular
nonsemisimple points. It can be empty. Among nonempty fibers, the
[dimension classification](borel/ADJOINT_GENERIC_EXCESS_CLASSIFICATION.md)
finds exactly three pairs $(G,K)$ up to conjugacy with dimension above
$\dim K-\operatorname{rank}G$.

**Monodromy.** Following inverse points around loops permutes them. The
[exceptional classification](borel/EXCEPTIONAL_ALL_CLASSIFICATION.md) treats every nontrivial
irreducible representation. In $G_2,F_4,E_8$ the full symmetric group occurs.
In $E_7$ the points come in pairs, and the action allows arbitrary permutations
of pairs with an even number of reversals. In $E_6$ the central character determines
whether one gets the full symmetric group or an action on triples. For type A, see the
[strictly dominant theorem](borel/A_STRICT_SECOND_GUIDE.md) and the
[consecutive-support criterion](borel/A_WALL_INTERVAL_GUIDE.md).

**Open in this project.** For $\mathrm{SL}_n$ with $n\ge7$, can one prove full
symmetric monodromy on the set of deck-group orbits for longer consecutive
supports without the current sign test? A second problem is to treat disconnected
supports uniformly.

## Reproduce the integral calculation and inspect a degree formula

With Python alone, you can check the $G_2/B$ calculation from the repository
root. The [audit](borel/experiments/audit_g2_full_flag.py) reconstructs 72
columns by Chevalley multiplication and refreshes its
[report](borel/experiments/g2-full-flag-audit.json), including the runtime.

```sh
python -B borel/experiments/audit_g2_full_flag.py
```

To use the library, start a SageMath Python session from the repository root
in a POSIX shell.

```sh
cd borel
PYTHONPATH=src sage -python
```

```python
from sage_borel import g2_character_algebra, exceptional_springer_degree

# Full character image of the 7-dimensional representation in H^6(G2/B, Z)
g2 = g2_character_algebra()
factors = g2.integral_degree(3, include_ambient=True).smith_factors
assert factors == (24, 144)

# Generic degree of the adjoint map on simply connected E6
e6 = exceptional_springer_degree("E6", representation="adjoint")
assert (e6.normalized_volume, e6.boundary_contribution, e6.central_cover) == (2808, 1890, 3)
assert e6.degree == 2754
print(factors, e6.degree)
```

The first call computes the image with quotient $\mathbb Z/24\oplus\mathbb Z/144$.
The second [evaluates the formula](borel/src/sage_borel/degrees.py) using
the counts established in the [degree calculation and audit](borel/EXCEPTIONAL_DEGREES.md).
To check the boundary contribution itself, start with that argument.

## Reading and verification

The [papers and expositions](articles/README.md) give the published background.
The [proof status guide](borel/PROOF_STATUS.md) distinguishes written arguments
from finite checks and conjectures. The audits are internal. No claim of
publication priority is implied.

For new calculations, use the [SageMath library](borel/README.md), which
incorporates the corrections from the audit of the historical scripts.
See [Schubert multiplication and inverse Borel calculations](borel/SCHUBERT_CALCULUS.md)
or [orthogonal generators](borel/ORTHOGONAL_API.md). The repository root
preserves the original programs, including [open.sage](open.sage).
The [migration guide](borel/MIGRATION.md) pairs old functions with current calls.
