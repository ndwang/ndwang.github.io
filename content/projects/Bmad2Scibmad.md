---
layout: page
title: Bmad to SciBmad Lattice Translation
date: "2025-12-11"
description: A retired web service for converting Bmad lattices to SciBmad.
img: assets/img/bmad2scibmad.jpg # Optional: Replace with an image from your assets
importance: 1
category: tools
---

**The hosted translator has been retired and no longer accepts uploads.**

SciBmad is a next-generation open-source accelerator physics simulation software under active development at Cornell University. As the package matures and people are starting to try it out, I developed this web service to assist colleagues in converting Bmad lattices into the new format.

This tool runs the translation program in the Bmad distribution. You can find the source code [here](https://github.com/bmad-sim/bmad-ecosystem/blob/main/util_programs/bmad_to_scibmad/bmad_to_scibmad.f90). I hosted it as a cloud service so colleagues could use the translator without installing the full Bmad distribution.

> ##### WARNING
>
> SciBmad and the translation program are both under active development. Not all features in Bmad are currently supported in SciBmad, and some lattice elements or configurations may not translate perfectly. If you run the translation program yourself, review the output and consult the SciBmad developers if you need support.
> {: .block-warning }
