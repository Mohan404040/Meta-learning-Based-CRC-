# Few-Shot Colorectal Histopathology | Meta-Learning

<div align="center">

<a href="https://github.com/Mohan404040"><img src="https://github.com/Mohan404040.png?size=110" width="95" alt="Mohan V S GitHub profile avatar" /></a>

**Mohan V S** · AI & Robotics · Dayananda Sagar University, Bengaluru

[![Typing SVG](https://readme-typing-svg.demolab.com?font=Inter&size=19&duration=3400&pause=1000&color=2F81F7&center=true&vCenter=true&width=730&lines=Few-Shot%20Learning;ProtoNet%20%2B%20DenseNet121)](https://git.io/typing-svg)

[GitHub](https://github.com/Mohan404040) · [LinkedIn](https://www.linkedin.com/in/mohan077/) · [Portfolio](https://mohan-v-s-aiml-portfolio.lovable.app/)

</div>

---

 ![Python](https://img.shields.io/badge/Python-Research_Toolkit-3776AB?logo=python&logoColor=white) ![Focus](https://img.shields.io/badge/Focus-AI%2FML-4C78A8) ![Method](https://img.shields.io/badge/Method-Prototypical_Networks-7A4FA3)

## Overview
A few-shot learning study for colorectal tissue-image classification based on **Prototypical Networks with a DenseNet121 feature extractor**. The motivation is to learn representations that can adapt from only a few labelled examples rather than training a conventional supervised classifier from scratch for each task.

## Method
1. Extract features from histology images using a convolutional backbone.
2. Build episodic support/query classification tasks.
3. Compute class prototypes from support-set embeddings.
4. Classify query examples by similarity to those prototypes.
5. Examine few-shot generalization and stain-shift robustness.

## Contents
- [`Meta_learning_DENSENET121.ipynb`](Meta-learning-Based-CRC--main/Meta_learning_DENSENET121.ipynb) — the core notebook.
- [Original uploaded project folder](Meta-learning-Based-CRC--main/) — supporting project materials.

## Dataset and evaluation
**Kather 2016 colorectal histology.** The academic achievement profile identifies this as a self-directed project and later stain-shift extension. Use the notebook's recorded evaluation protocol for numerical claims; this README deliberately avoids claiming a generalizable accuracy from experiments with potentially different few-shot settings.

## Running the notebook
Launch the notebook in Jupyter or Colab, configure the Kather dataset path, install packages called for by the notebook and run the episodic experiments.

## Scope
Research prototype only. Few-shot performance is sensitive to the number of support examples, the episode construction, data splits and stain distribution.

## Researcher
**Mohan V S**, B.Tech AI & Robotics · Dayananda Sagar University.

[GitHub](https://github.com/Mohan404040) · [LinkedIn](https://www.linkedin.com/in/mohan077/) · [Portfolio](https://mohan-v-s-aiml-portfolio.lovable.app/)
