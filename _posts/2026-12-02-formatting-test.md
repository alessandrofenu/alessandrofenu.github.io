---
title: "Formatting test"
published: false        # set to true to see it on the site, then delete this file
tags: [homotopy theory, K-theory]
description: Test post showing every formatting feature of the blog.
readings:
  - author: D. Quillen
    title: "Higher algebraic K-theory: I"
    link: https://doi.org/10.1007/BFb0067053
    note: Sections 1–2
  - title: My notes on the plus construction
    link: /quillensplusconstruction.pdf
---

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
