# OncoVariant AI

Predicts whether a change in a cancer gene is likely to be harmful.

[![OncoVariant AI front page](images/cover.webp)](https://harris-py.github.io/projects/oncovariant.html)

**[See it on my website](https://harris-py.github.io/projects/oncovariant.html)**

![Animated results from the project: every model scored on the same test variants](images/post-onco-compare.webp)

*Animated results from the project: every model scored on the same test variants*

## Why I built it

Two of us built this for our university labs. It compares seven trained models, two fine-tuned medical language models and three general AI models on the same held-out variants.

## What it does

- Covers 106 cancer genes and shows how far the models agree.
- Fine-tuning MedGemma 27B raised its ROC-AUC from 0.877 to 0.963.
- On the same 800 variants, LightGBM scored 0.993, Gemini 4 Neon 0.980, GPT-6.3 Astra 0.977 and Claude Opus 5 0.956. Those three were not trained on this data.
- Links each result to its public evidence.

## Built with

Python, LightGBM, QLoRA, ESM-2, Three.js

## More pictures

![The search page with its 3D DNA model](images/post-onco-dna.webp)

*The search page with its 3D DNA model*

![The result page for one variant, PIK3CA H1047R](images/onco-variant.webp)

*The result page for one variant, PIK3CA H1047R*

## Source code

For research and learning only. It is not a medical device. The source is private while it is being graded.

This repository holds only the description and pictures. For questions, email m.haris2124@gmail.com.
