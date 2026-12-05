---
title: "Milnor's Invariants of Whitead's $$W_k$$ knots"
published: true        # set to true to see it on the site, then delete this file
tags: [homotopy theory, knots, knot-theory, invariants, milnor, massey]
description: A calculation of the Milnor's invariants of the knots W_k
readings:
  - author: V. Turaev
    title: "Introduction to Combinatorial Torsion"
---
A couple of days ago I had to prepare a short talk for a working group about configuration spaces, Massey products and string topology.

It was the first time I had seen the definitions of Milnor's $$\mu$$-invariants and the generalized Massey products using defining systems. The goal of the talk was simply *stating*, explicitely without the intensions of giving insights which I did not have, a theorem linking these two invariants and the Conway polynomials. I then thought of giving an example computation on the board: fortunately for me there was not enough time to do everything.

Preparing the example was nonetheless very interesting and formative, I decided I will put a short recap of the work as a way of re-checking it.

## Definitions

**Definition (Massey product)** Let $$u_1, \dots, u_n \in H^{\bullet}(C)$$, where $$C$$ is a cochain complex. We will call a *defining system* for $$\{u_i\}$$ a collection of cochains $$\{c_{i,j}\}$$ where the indices range in $$\{1\le i<j\le n+1, \,\, (i, j)\ne (1, n+1)\}$$ satisfying the equations

$$
H^{\bullet}(C)\ni[c_{i, i+1}]=u_i, \,\, 1\leq i\leq n \qquad dc_{i, j}=\sum_{i<k<j} \bar{c_{i, k}}\cdot c_{k, j}
$$

where $$\bar{c}=(-1)^{\lvert c \rvert+1} c$$ is just an eventual sign-changing. Then the element $$\sum\limits_{1<i< n+1} \bar{c_{1, i}}c_{i, n+1}$$ are cocycles, which then represent classes inside $$H^{\bullet}(C)$$. We will call *Massey product of* and indicate it with $$<u_1, \dots, u_n>$$ the **set** of classes in $$H^{\bullet}(C)$$ attained varying amongst all of the defining systems (this set can be empty).


For $$n=3$$ we find the usual notion of triple massey product: the "usual" indeterminacy is hidden under the "varying amongst all of the defining systems" part, while the condition $$u_1\smile u_2=u_2\smile u_3=0$$ is visible via the equations $$[c_{1, 2}]=u_1, [c_{2, 3}]=u_2, [c_{34}]=u_3, \pm c_{12}c_{23}=dc_{1,3}, \pm c_{2,3}c_{3, 4}=dc_{2, 4}$$ and the trivial observation that images of $$d$$ are zero in cohomology.

Let us define now the Milnor's $$\bar{\mu}$$-invariants. To properly define them we will need a bit more context than a generic cochain complex.

We will call $$E$$ the exterior of an $$l$$ components _oriented_ link in $$S^3$$ and let us fix $$x_1, \dots, x_l$$ standard oriented meridians for these knots. We will also indicate with the letters $$\lambda_i$$ the standard longitudes: sufficiently close curve to the $$i$$'th link component and whit linking number $$0$$ with it. In what follows, the choice of a fixed base points and a path to each torus $$T_i$$ seen as border of a tubular neighbourhood of each component is assumed, so as to make $$x_i, \lambda_i$$ actual (representative of) element of the fundamental group of $$E$$

A cool thing happens.

**Theorem, Milnor** Let $$\gamma_n \pi_1(E)$$ be the $$n$$'th term of the central lower serie of $$\pi_1(E)$$. Then there exist an isomorphism
$$
\frac{\pi_1(E)}{\gamma_n \pi_1(E)}\cong \langle x_1, \dots, x_l  \mid \gamma_n F, [x_1, \lambda_1], [x_2, \lambda_2], \dots, [x_l, \lambda_l]\rangle
$$
where $$F$$ is the free group on $$x_1, \dots, x_l$$.




This first paragraph is the excerpt shown on the blog index when no `description` is given. Inline math uses double dollars: $$\pi_1(X)$$, $$H_*(X;\Z)$$, $$\colim_i X_i$$.

## Display math

A display formula is a `$$ … $$` block with a blank line before and after:

$$
K_n(R) = \pi_n\big(BGL(R)^+\big), \qquad n \geq 1.
$$

Numbered equation, referenced later as $$\eqref{eq:plus}$$:

$$
H_*(X;\Z) \xrightarrow{\ \cong\ } H_*(X^+;\Z) \tag{1}\label{eq:plus}
$$

Multi-line formulas use `aligned` inside `$$`:

$$
\begin{aligned}
  \Hom(A \otimes B, C) &\cong \Hom\big(A, \Hom(B, C)\big) \\
  \Map(X \times Y, Z) &\cong \Map\big(X, \Map(Y, Z)\big)
\end{aligned}
$$

## Commutative diagrams

$$
\begin{CD}
X @>f>> X^+ \\
@VVV @VVV \\
BG @>>> BG^+
\end{CD}
$$

## Theorems and proofs

**Theorem 1** (Quillen). Let $$P \trianglelefteq \pi_1(X)$$ be a perfect normal subgroup. There is a map $$X \to X^+$$ inducing $$\pi_1(X) \to \pi_1(X)/P$$ on fundamental groups and an isomorphism on homology with local coefficients.
{: .theorem}

*Proof.* Attach 2-cells to kill $$P$$, then 3-cells to repair homology.
{: .proof}

<div class="definition" markdown="1">
**Definition.** A group $$G$$ is *perfect* if $$G = [G,G]$$.

Equivalently, $$H_1(G;\Z) = 0$$.
</div>

**Remark.** Plain text with a coloured border: `{: .remark}` or `{: .example}`.
{: .remark}

## Other things

> Quotes are blockquotes.

Footnotes work.[^1] So do lists, **bold**, *italics*, [links](https://alefenu.com/) and `code`.

1. first item
2. second item

[^1]: Footnote text, with math: $$S^n$$.
