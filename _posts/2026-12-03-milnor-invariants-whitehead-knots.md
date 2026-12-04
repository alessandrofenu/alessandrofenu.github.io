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
