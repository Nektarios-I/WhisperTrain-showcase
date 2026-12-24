# WhisperTrain: Greek and Cypriot Greek speech recognition

A pipeline that turns lecture recordings into checked training data, fine-tunes speech recognition models, and tests them on speakers they have never heard.

![Word error rate of two baselines and the first fine-tuned model](images/held-out-wer.png)

*Results chart from a saved evaluation. The first fine-tuned model failed, and finding out why shaped the project.*

## The problem

General speech models struggle with Cypriot Greek and with technical lectures. There is little labelled audio, automatic drafts contain mistakes, and a model can look good simply because it has heard the speaker before.

## My role

Solo project. I set the goals, choose the data, check transcripts and make the decisions. Most of the code was written with AI coding agents working under my direction.

## Main features

- Splits long recordings into clips and aligns the text to the audio
- Uses automatic drafts as starting labels, with human correction
- Keeps every lecturer entirely in training or entirely in testing
- Fine-tunes Whisper with LoRA on free cloud GPUs, including two-GPU runs
- Measures word and character errors, repetition loops and lost words
- Records evidence for each step before the next one may start

## Tech stack

Python, PyTorch, Hugging Face Transformers, PEFT (LoRA), Whisper large-v3 and turbo, forced alignment, Kaggle and Colab GPUs, pytest.

```mermaid
flowchart TD
  A[Lecture audio] --> B[Split into clips]
  B --> C[Draft text]
  C --> D[Human correction]
  D --> E[Align text to audio]
  E --> F{Split by lecturer}
  F -->|training| G[LoRA fine-tuning]
  F -->|held out| H[Evaluation]
  G --> H
  H --> I{Better than<br/>the baseline?}
  I -->|no| J[Audit and fix]
  J --> G
  I -->|yes| K[Candidate model]
```

*High-level diagram.*

## Hard problems

**A fine-tuned model that got worse.** On held-out audio the first fine-tuned model reached 130.2% word error rate, against 71.5% for the same model before fine-tuning. The whole increase came from extra words, mostly repetition in a few clips. An audit then found a training defect: Whisper uses the same token for padding and for "end of text", and the data loader hid both, so the model was never taught when to stop. The existing test missed it because its fake tokenizer used two different tokens. Whether this explains the whole failure is still being tested.

**Cutting audio without losing speech.** The first splitting method kept 88.8% of the usable audio in a test lecture. Aligning the text to the audio raised this to 98.1%. A second model checked the cut points and agreed with 58 of the 61 it could judge.

## Results

**Held-out audio:** 85 clips from one lecture that was kept out of training, normalised text.

| Model | Word error rate | Character error rate |
|---|---|---|
| Whisper large-v3, not fine-tuned | **61.3%** | 41.0% |
| Whisper large-v3 turbo, not fine-tuned | 71.5% | 45.9% |
| Turbo with the first fine-tune | 130.2% | 117.7% |

**Is the measurement right?** I repeated two published results on the public Cypriot Greek test set (371 clips).

| Model | Published | My measurement |
|---|---|---|
| Rumble-Cypriot | 24.7% | 24.9% |
| Whisper large-v3 | 52.6% | 53.3% |

**Choosing the next starting point:** five existing models on one full lecture. This is one speaker, so it is preliminary.

![Five existing models compared on one lecture](images/model-comparison.png)

## Testing

Unit tests cover the splitting, labels, scoring and training code. The current split was checked for shared lecturers, recordings and files between training and held-out data, and found none.

## Limitations and next steps

- No fine-tuned model beats the baseline in a result I can publish yet.
- The held-out set is small: one lecture, 85 clips.
- Next: train again with the corrected labels, then test on more held-out lecturers.

No lecture audio, transcripts, names or model weights are published here.

## Source code

The source code is private. I can walk through it in an interview.

© 2026 Nektarios Ioannou. All rights reserved.
