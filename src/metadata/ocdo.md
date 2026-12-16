---
layout: ontology_detail
id: ocdo
title: Ocular Disease Ontology
jobs:
  - id: https://travis-ci.org/Buffalo-Ontology-Group/Ocular-Disease-Ontology
    type: travis-ci
build:
  checkout: git clone https://github.com/Buffalo-Ontology-Group/Ocular-Disease-Ontology.git
  system: git
  path: "."
contact:
  email: 
  label: 
  github: 
description: The Ocular Disease Ontology (OCDO) represents diseases of the eye and related structures for clinical and research use.
domain: stuff
homepage: https://github.com/Buffalo-Ontology-Group/Ocular-Disease-Ontology
products:
  - id: ocdo.owl
    name: "Ocular Disease Ontology main release in OWL format"
  - id: ocdo.obo
    name: "Ocular Disease Ontology additional release in OBO format"
  - id: ocdo.json
    name: "Ocular Disease Ontology additional release in OBOJSon format"
  - id: ocdo/ocdo-base.owl
    name: "Ocular Disease Ontology main release in OWL format"
  - id: ocdo/ocdo-base.obo
    name: "Ocular Disease Ontology additional release in OBO format"
  - id: ocdo/ocdo-base.json
    name: "Ocular Disease Ontology additional release in OBOJSon format"
dependencies:
- id: bfo
- id: ro
- id: uberon
- id: hp
- id: mondo
tracker: https://github.com/Buffalo-Ontology-Group/Ocular-Disease-Ontology/issues
license:
  url: http://creativecommons.org/licenses/by/3.0/
  label: CC-BY
activity_status: active
---

OCDO groups many eye diseases by the anatomical structures they affect, such as the cornea, lens, and retina. It carries forward the 2015 source of the original Ocular Disease Ontology (ODO). Patrick Ray and Alexander Diehl introduced the original design at the 2013 International Conference on Biomedical Ontology. [Poster abstract](https://ceur-ws.org/Vol-1060/icbo2013_submission_67.pdf)

