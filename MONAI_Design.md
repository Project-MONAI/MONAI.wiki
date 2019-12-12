# Introduction

This page is the base page of the MONAI design document. If you are intending to contribute to the MONAI code base, it is important that you get an understanding of the design and design philosophy of MONAI so that we can ensure that MONAI is a success into the future.

This document is separated into a number of sections:
* Design philosophy - the type of framework we want MONAI to be and why
* High-level design - critical elements of design that sit at the architecture layer and above
* Design conventions - design and code-level conventions that should be adhered to if possible when considering new applications, networks, layers, mechanisms, etc.
  * Application design conventions
  * Network design conventions
* Design discussions - highlighting design decisions for optional extensions to the standard MONAI componentry

# Design Philosophy

Our design philosophy is to build a framework that is, above all other things, unopinionated. This is a central tenet to the philosophy of MONAI, and gives easy access to MONAI for new users coming to the framework from various different directions.

## What does 'unopinionated' mean in this context?
We want a design for Monai that closely follows the philosophy of pytorch and ignite, the two deep learning (DL) packages on which Monai is being built. When we use the term 'unopinionated', we mean the following:
1. The design should not apply radically different design decisions to those made by pytorch and ignite, except where there is a very strong reason to do so
2. The dseign should provide useful extensions to pytorch and ignite such that they should appear to be the natural ways that pytorch / ignite would provide such functionality
3. The fundamental nature of pytorch / ignite should not be hidden from the MONAI user
4. an existing code-base should be extensible using MONAI without requiring a rewrite to conform to the 'MONAI way'

## Vanilla and additive
Everything that we add in terms of layers, networks, applications and so forth should be as if they were written for those frameworks by those teams. This is the vanilla version of all functionality, and all functionality that we add should be present in vanilla form. This way, there is no impedance mismatch to be overcome by someone who wants to dip their toe into MONAI on a project.


