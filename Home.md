Welcome to the aesop wiki!

[JOSS documentation](https://joss.readthedocs.io/en/latest/submitting.html); example: [Kolby's paper](https://joss.theoj.org/papers/a3d09040637afbcff0a01e0d77c563cf)

JOSS Submission draft: 

```
---
title: 'aesop: ARC Echelle Spectrograph Observation Pipeline'
tags:
  - Python
  - astronomy
  - spectroscopy
authors:
  - name: Brett M. Morris
    orcid: 0000-0003-2528-3409
    affiliation: 1
  - name: Trevor Dorn-Wallenstein
    orcid: 0000-0003-3601-3180
    affiliation: 1
affiliations:
 - name: Astronomy Department, University of Washington, Seattle, WA
   index: 1
date: XX July 2018
bibliography: paper.bib
---

# Summary

The ARC Echelle Spectrograph Observation Pipeline, or "aesop", is a high resolution 
spectroscopy software toolkit tailored for observations from the Astrophysics Research 
Consortium (ARC) Echelle Spectrograph mounted on the ARC 3.5 m Telescope at Apache 
Point Observatory. aesop picks up where the traditional IRAF reduction scripts leave 
off, offering an open development, object-oriented Pythonic analysis framework. 

Basic functionality of aesop includes: (1) blaze function normalization by polynomial 
fits to observations of early-type stars, (2) an additional/alternative robust least-squares 
normalization method, (3) radial velocity measurements (or offset removals) via 
cross-correlation with model spectra, including barycentric radial velocity calculations, 
and (4) stitching of multiple echelle orders into a simple 1D spectrum. 


```