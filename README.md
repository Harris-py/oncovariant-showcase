# OncoVariant AI

Predicts whether a change in a cancer gene is likely to be harmful.

[![OncoVariant AI front page](images/cover.webp)](https://harris-py.github.io/projects/oncovariant.html)

Built by a team of two for our university labs.

![Every model scored on the same 800 test variants](images/post-onco-compare.webp)

*Every model scored on the same 800 test variants.*

## How it works

1. **Search** for a change in any of 106 cancer genes.
2. **Score.** Seven trained models each give their own answer.
3. **Compare.** See how far the models agree.
4. **Check.** Each result links to its public evidence.

## Results

| Model, same 800 variants | ROC-AUC (1 is perfect) |
|---|---|
| **LightGBM, trained by us** | **0.993** |
| Gemini 4 Neon | 0.980 |
| GPT-6.3 Astra | 0.977 |
| Claude Opus 5 | 0.956 |

Fine-tuning raised MedGemma 27B from 0.877 to 0.963.

**Built with** Python, LightGBM, QLoRA, ESM-2 and Three.js.

![The result page for one variant, PIK3CA H1047R](images/onco-variant.webp)

*The result page for one variant, PIK3CA H1047R.*

## Limits

- For research and learning only. It is not a medical device.
- The general AI models were not trained on this data, so the comparison covers one narrow task.

## Source code

The source is private while it is being graded. This repository holds only the description and pictures, so there is nothing to install.

Questions: m.haris2124@gmail.com
