Welcome to the aesop wiki!

[JOSS documentation](https://joss.readthedocs.io/en/latest/submitting.html); example: [Kolby's paper](https://joss.theoj.org/papers/a3d09040637afbcff0a01e0d77c563cf)

JOSS Submission draft: 

`paper.md`:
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
(4) concatenation of multiple echelle orders into a simple 1D spectrum, and (5) approximate
flux calibration. 

Some handy additional utilities include methods for download PHOENIX model spectra
(Husser et al. 2013), and methods for measuring the Mount Wilson Observatory-calibrated 
CaII H & K "S" index (Morris et al. 2017).
```

`paper.bib`:
```
@ARTICLE{Morris:2017,
       author = {{Morris}, Brett M. and {Hawley}, Suzanne L. and {Hebb}, Leslie and
        {Sakari}, Charli and {Davenport}, James. R.~A. and {Isaacson},
        Howard and {Howard}, Andrew W. and {Montet}, Benjamin T. and
        {Agol}, Eric},
        title = "{Chromospheric Activity of HAT-P-11: An Unusually Active Planet-hosting K
        Star}",
      journal = {\apj},
     keywords = {methods: observational, planet─star interactions, stars: activity,
        stars: chromospheres, starspots, Astrophysics - Solar and
        Stellar Astrophysics, Astrophysics - Earth and Planetary
        Astrophysics},
         year = 2017,
        month = Oct,
       volume = {848},
          eid = {58},
        pages = {58},
          doi = {10.3847/1538-4357/aa8cca},
       adsurl = {https://ui.adsabs.harvard.edu/#abs/2017ApJ...848...58M},
      adsnote = {Provided by the SAO/NASA Astrophysics Data System}
}

@ARTICLE{Husser:2013,
       author = {{Husser}, T. -O. and {Wende-von Berg}, S. and {Dreizler}, S. and
        {Homeier}, D. and {Reiners}, A. and {Barman}, T. and
        {Hauschildt}, P.~H.},
        title = "{A new extensive library of PHOENIX stellar atmospheres and synthetic
        spectra}",
      journal = {\aap},
     keywords = {stars: atmospheres, convection, stars: late-type, Astrophysics - Solar
        and Stellar Astrophysics},
         year = 2013,
        month = May,
       volume = {553},
          eid = {A6},
        pages = {A6},
          doi = {10.1051/0004-6361/201219058},
archivePrefix = {arXiv},
       eprint = {1303.5632},
       adsurl = {https://ui.adsabs.harvard.edu/#abs/2013A&A...553A...6H},
      adsnote = {Provided by the SAO/NASA Astrophysics Data System}
}
```