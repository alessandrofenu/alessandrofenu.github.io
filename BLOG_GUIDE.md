# Blog: how to write a post

Not published (excluded in `_config.yml`).

## New post

Create `_posts/YYYY-MM-DD-short-title.md` (on github.com: *Add file → Create new file*).
The post goes live at `alefenu.com/blog/short-title/` about a minute after the commit.

```markdown
---
title: "Title of the post"
tags: [homotopy theory, operads]
description: One sentence for the blog index and link previews (optional).
readings:                          # optional, shown in a box under the title
  - author: D. Quillen
    title: "Higher algebraic K-theory: I"
    link: https://doi.org/10.1007/BFb0067053
    note: Sections 1–2              # optional
---

First paragraph = excerpt on the index (if no description).

Text with inline math $$\pi_n(X)$$.
```

- Draft: add `published: false` to the front matter.
- Readings are numbered [1], [2], … under the title. Cite one in the text as `[[1]](#reading-1)`.
- Images: put them in `blog/img/` and write `![caption](/blog/img/file.png)`.
- `_posts/2026-12-02-formatting-test.md` shows every feature (it has `published: false`).

## Math

| What | Write |
|---|---|
| inline | `$$x^2$$` (always double dollars) |
| display | `$$ … $$` as its own paragraph, blank line before and after |
| multi-line | `\begin{aligned} … \end{aligned}` inside `$$` |
| numbered | `$$ a = b \tag{1}\label{eq:ab} $$`, then `$$\eqref{eq:ab}$$` |
| diagram | `\begin{CD} A @>f>> B \\ @VVV @VVV \\ C @>>g> D \end{CD}` inside `$$` |
| math in a title | `title: "The \\(E_2\\) page"` |

- Do not use `\begin{align}` / `\begin{equation}` inside `$$` (MathJax error). Use `aligned` + `\tag`,
  or put the raw environment in a `<div>…</div>` block (then write `\lt` instead of `<`).
- If `|` inside inline math breaks a line into a table, use `\vert` / `\lvert … \rvert`.
- Shared macros (`\Z \Q \R \C \N \Hom \Map \Conf \colim \hocolim \cat{Top}` …) are in
  `_includes/mathjax.html`; add new ones there. Per-post macros: `$$\newcommand{\foo}{…}$$`.
- Big diagrams: draw them in quiver (q.uiver.app) or tikz-cd, export SVG, embed as an image.

## Theorem-like blocks

```markdown
**Theorem 2.** Statement.
{: .theorem}

*Proof.* Argument.
{: .proof}

<div class="definition" markdown="1">
**Definition.** Several paragraphs...

...are fine inside a div.
</div>
```

Classes: `theorem`, `definition`, `remark`, `example`, `proof`.
A bold `**Definition.**` without a class or div is plain text, with no box.
Use the div form as soon as the block has display math, a list or a second paragraph.

## Common mistakes (seen in real posts)

| Wrong | Right | Why |
|---|---|---|
| `$x$` | `$$x$$` | single dollars are not math: shown literally |
| `\text{# crossings}` | `\text{\# crossings}` | bare `#` breaks the formula |
| `\deteq` (or any made-up command) | `\doteq` | unknown commands show as red errors; check `_includes/mathjax.html` for the shortcuts |
| formula / paragraph inside a numbered item, not indented | indent it 3 spaces, blank line before | otherwise the list ends and the next item restarts at 1 |
| `$$n$$big` | `$$n$$ big` | no automatic space after inline math |

- Do not leave the demo text of the formatting test in a real post; copy only the front matter.

## Files

- `_config.yml` – Jekyll settings
- `_layouts/default.html`, `_layouts/post.html` – page templates
- `_includes/mathjax.html` – MathJax config and macros
- `assets/css/blog.css` – styles
- `blog/index.html`, `blog/tags/index.html` – post list, tag list
- RSS: `alefenu.com/blog/feed.xml` (generated)
