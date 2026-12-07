---
layout: page
title: IRIS
description: Using a person's eye movements to resolve ambiguous questions to vision-language models.
img: assets/img/iris.png
importance: 2
category: gaze and AI
---

A training-free approach that uses a person's eye movements in real time to resolve ambiguous questions to large vision-language models. Fixations made around the time people start asking their question more than double accuracy on ambiguous questions (35.2% to 77.2%) without hurting unambiguous ones.

<div class="row mt-3">
  <div class="col-sm mt-3 mt-md-0">
    {% include figure.liquid loading="eager" path="assets/img/iris_result.png" title="Gaze improves VLM answers to ambiguous questions" class="img-fluid rounded z-depth-1" %}
  </div>
</div>
<div class="caption">
  Adding the fixations made around speech onset raises accuracy on ambiguous questions from 35.2% to 77.2%, while accuracy on unambiguous questions does not change significantly (83.0% vs 86.0%).
</div>

With Parsa Madinei (equal contribution), Russell Cohen Hoffing, Felix Gervits and Miguel Eckstein, in collaboration with the DEVCOM Army Research Laboratory. [arXiv preprint](https://arxiv.org/abs/2602.16138) · [Code](https://github.com/pmadinei/IRIS-Study)

**Patent pending:** the University of California has filed a U.S. provisional patent application for this method (2026).

<small>Card image: figure from the paper (CC BY 4.0).</small>
