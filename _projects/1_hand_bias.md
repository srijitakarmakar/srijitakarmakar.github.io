---
layout: page
title: Hand bias in gaze models
description: Models, but not humans, predict the gazer's hand as the gaze target.
img: assets/img/handbias.png
importance: 1
category: gaze and AI
---

Gaze target estimation models often predict the gazer's hand rather than the true gaze target. Human observers almost never do: 0.7% of photographs, versus up to 63% for models. Controlled image manipulations show that the hand itself attracts the predictions, and retraining without hand-target training images reduces the bias.

With Ziqi Wen and Miguel Eckstein. [arXiv preprint](https://arxiv.org/abs/2612.04780) · [Code](https://github.com/srijitakarmakar/hand-bias-gaze) · [Data (Zenodo)](https://doi.org/10.5281/zenodo.24840241)

