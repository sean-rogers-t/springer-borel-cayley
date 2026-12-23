# How we check a Springer–Borel calculation

**Which integral classes occur?** Two lattices can have the same rational
span and still differ by a large index. Here is how a reader can check
one answer, see what the research agents contributed, and identify which
mathematical inputs still require reading a proof.

## From a character to a matrix

Take the seven-dimensional representation of $G_2$ and the full flag
variety $G_2/B$. The [torus-source argument](borel/TRACE_SOURCE_THEOREM.md)
and the [$G_2$ lattice calculation](borel/G2_CHARACTER_FORM.md) give the
integral polynomial source $\mathbb Z[6\omega_1,2\omega_2]$ in fundamental
weights. There are no further Levi Weyl group invariants to take for $B$.
Write $X$ and $Y$ for the images of these generators under the Borel map.

In cohomological degree six, the products $Y^3,XY^2,X^2Y,X^3$ give the
following columns in the integral Schubert basis, in the order used by
the [saved calculation](borel/experiments/g2-full-flag.json).

$$
M=\begin{pmatrix}
0&72&216&432\\
48&72&72&0
\end{pmatrix}.
$$

The gcd of the entries is $24$. The first two columns have determinant
$-3456$. Every column belongs to the integer span of those two, since
$C_3=3C_2-3C_1$ and $C_4=6C_2-9C_1$. Thus the index is $3456$ and the
Smith factors are $24$ and $3456/24=144$. The quotient of the full
degree-six lattice by the image is $\mathbb Z/24\oplus\mathbb Z/144$.

## What counts as an independent check?

The hand calculation checks the conclusion **given the matrix**. A more
demanding question is whether the matrix itself is correct.

* The [SageMath calculation](borel/experiments/g2_full_flag.py) applies
  divided differences and computes Smith forms.
* The [Python audit](borel/experiments/audit_g2_full_flag.py) builds the
  roots, coroots and Weyl group from the Cartan data. It multiplies divisor
  classes by the Chevalley formula, compares each reconstructed column
  with the saved calculation, and takes gcds of minors.
* The [report](borel/experiments/g2-full-flag-audit.json) covers 72 columns
  across the minimal and adjoint representations. [Run it locally](README.md#reproduce-the-integral-calculation-and-inspect-a-degree-formula).

Both methods rely on the same characteristic map and source lattice.
If the proposed source missed an integral generator, both calculations
could agree and still give the wrong image. This is why the
[full proof](borel/G2_FULL_FLAG.md) identifies its inputs and gives a
separate argument that the displayed relations generate the kernel.

## How the research agents work

Sean Rogers chooses the questions and priorities. OpenAI Codex agents
assist with proofs, computations, code, writing and review. A *skill* is a
reusable set of instructions for that work. Readers can check the mathematics
and run the code without either skill.

**`$research-team` assigns complementary roles.** A coordinator fixes the
claim, conventions and success criteria. A theorist develops a structural
argument. A computational verifier tries a different construction. A
referee challenges the weakest step or checks exactly which result the
literature supplies. Roles can rotate. The coordinator records unresolved
disagreements and the inputs shared by apparently independent methods.

**`$research-loop` chooses the next question.** Keep the main goal fixed,
isolate a missing implication and look for a proof or a counterexample.
After a failure, record the first unsupported step and keep any valid
weaker result. After a success, apply it to the original question.
The [research ledger](borel/RESEARCH_LEDGER.md) preserves those decisions.
The [proof status guide](borel/PROOF_STATUS.md) separates published inputs,
project deductions, computations and remaining questions. These skills
describe the workflow. Individual files record which checks actually ran.

On the **Cayley** side, the same distinction matters for the
[$E_6$ adjoint degree](borel/EXCEPTIONAL_DEGREES.md). Evaluating
$(2808-1890)\cdot3=2754$ checks the arithmetic. The substantive question is
why the boundary contributes $1890$. The proof and its
[geometry audit](borel/experiments/exceptional-degree-geometry.json)
address that question.

These are internal checks. External peer review and publication priority
are separate questions. The companion [Schubert monodromy project](https://github.com/sean-rogers-t/schubert-monodromy)
also uses Lean to check formal statements and their hypotheses.
