---
title: "Compact surfaces' classification"
published: false       # draft: change to true when ready
tags: [topology, compact, surfaces, classification]
description: Overview on the classification of compact surfaces.
readings:
  - author: J. Gallier, D. Xu
    title: "A Guide to the Classification Theorem for Compact Surfaces"
    link: https://doi.org/10.1007/978-3-642-34364-3
    note: Springer, 2013
---
As a little side quest, I decided to read, once every week (until possible), a little proof of some well-known result which I never read. This week I will try to understand a proof of the famous classification of compact surfaces.

## Introduction

This is an essentially world-known result in topology which most introductory books mention without proof or try to give some sketch of proof based on very advanced ideas. In the first reference [[1]](#reading-1) that I decided to read I discovered that it was really not clear how to formally prove such a theorem and that the real reason was that mathematicians such as Weyl, Alexander, Riemann, Jordan, etc tried to prove it while not really having a well posed definition for surfaces (which has been diffused strictly after Riemann) and conceived them as "modifiable material" for which the right notion of equivalence was "back and forth of non tearing bijections".

We now use invariants such as Euler–Poincaré characteristics or properties such as orientability which are clearly not easy to define without a proper notion of surface, let alone show they are invariant under "good maps".

Essentially, the first proofs are based on the following facts, which for most of the time they assumed (until a rigorous proof was given by Radó):

<div class="theorem" markdown="1">

**Theorem (Radó)**. Every surface is triangulable, that is, it is homeomorphic to the union of (homeomorphic) triangles with identification on edges touching (at most, if someone wants) $$2$$ faces.

</div>

