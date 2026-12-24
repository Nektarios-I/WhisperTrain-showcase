<div align="center">

# WhisperTrain

**Speech recognition for Greek and Cypriot Greek lectures: from raw recordings to honest, held-out evaluation.**

<img alt="Python: PyTorch" src="https://img.shields.io/badge/Python-PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white">
<img alt="Hugging Face: Transformers + PEFT" src="https://img.shields.io/badge/Hugging%20Face-Transformers%20%2B%20PEFT-FFB000?style=flat-square&logo=huggingface&logoColor=white">
<img alt="source: private" src="https://img.shields.io/badge/source-private-59636e?style=flat-square">

[How it works](#how-it-works) · [Results](#results) · [Engineering](#engineering)

</div>

General speech models struggle with Cypriot Greek, and labelled audio is scarce. WhisperTrain builds the training data, fine-tunes the models, and measures them only on lecturers they have never heard.

## How it works

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/architecture-dark.svg">
  <img alt="Lecture audio is split, transcribed, corrected and aligned, then split by lecturer into training and testing. A model must beat the untouched baseline." src="images/architecture-light.svg" width="100%">
</picture>

## Results

**Which model to start from?** Five published models on one full lecture:

![Five published models compared on one lecture](images/model-comparison.png)

**Does fine-tuning help?** Not yet. On 85 held-out clips, the first fine-tuned model was worse than its own baseline:

| Model | Word error rate | Character error rate |
|---|:---:|:---:|
| Whisper large-v3 | **61.3%** | 41.0% |
| Whisper large-v3 turbo | 71.5% | 45.9% |
| Turbo + first fine-tune | 130.2% | 117.7% |

**Can the numbers be trusted?** The same scoring code reproduces two published results on a public Cypriot Greek test set (371 clips): 24.9% against 24.7%, and 53.3% against 52.6%.

## Engineering

- **Tracing the failure to a real defect.** Whisper uses one token for both padding and "end of text". The data loader hid both, so the model was never taught when to stop. The old test missed it because its fake tokenizer used two tokens. The corrected training run is next.
- **Cutting audio without losing speech.** Aligning text to audio raised the usable audio kept from 88.8% to 98.1% in a test lecture.
- **No shared voices.** Each lecturer is entirely in training or entirely in testing, and this is checked automatically.

## About

Solo project, in progress. I set the goals, choose the data and check transcripts; most of the code was written with AI coding agents under my direction. No lecture audio, transcripts or model weights are published. Source code is private; I am happy to walk through it in an interview.

© 2026 Nektarios Ioannou. All rights reserved.
