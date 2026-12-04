# Turkish Audio Deepfake Detection

Detecting AI-generated (cloned) speech in Turkish, and making the detector usable through a mobile application.

> **Status:** Work in progress — undergraduate graduation project, Fırat University, Software Engineering (2026–2027 Fall).

## Motivation

Modern voice-cloning models can imitate a person's voice from only a few seconds of audio, and this is increasingly used in phone scams. Most audio deepfake detection research and datasets focus on English or Chinese speech; this project focuses on **Turkish**.

## Planned components

| Module | Description |
|---|---|
| Dataset | Real Turkish speech (Mozilla Common Voice) paired with synthetic speech generated from the same reference speakers using open voice-cloning models |
| Preprocessing | Resampling to 16 kHz, silence trimming, amplitude normalization |
| Models | wav2vec 2.0 + AASIST (main model), RawNet2 (baseline) |
| Evaluation | Equal Error Rate (EER), F1; tests on an unseen speech generator |
| API | FastAPI service returning the probability that a recording is synthetic |
| Mobile app | Flutter app to record or upload audio and view the result |

## Dataset

**Real speech:** [Mozilla Common Voice](https://commonvoice.mozilla.org) Scripted Speech 27.0 – Turkish (CC0-1.0)

| | |
|---|---|
| Validated clips | 120,474 |
| Speakers | 1,719 |
| Total duration | ~128 hours |
| Average clip length | 3.8 s |

The data is highly imbalanced: the most active speaker contributed ~16% of all clips and the top 10 speakers ~56%. Therefore:

- Train/validation/test splits will be **speaker-disjoint** (no speaker appears in more than one split)
- The number of clips per speaker will be capped to keep the dataset diverse
- Very short clips will be filtered out

*Synthetic speech will be generated from these speakers' reference clips (in progress).*
## Roadmap

- [x] Project proposal approved
- [ ] Audio preprocessing pipeline
- [ ] Turkish real/synthetic speech dataset
- [ ] Baseline model (RawNet2)
- [ ] Main model (wav2vec 2.0 + AASIST)
- [ ] Evaluation and generalization experiments
- [ ] REST API
- [ ] Mobile application

## Ethics

This project is intended for **detecting** synthetic speech to help protect people from voice-cloning fraud. Synthetic samples are generated only from openly licensed datasets for research purposes. Audio data is not distributed in this repository.

## Author

**Sena Doğan** — Fırat University, Software Engineering
Advisor: Dr. İrfan Kılıç

---

## Türkçe

**Türkçe Deepfake Ses Tespiti:** Bir ses kaydının gerçek bir insana mı ait olduğunu yoksa yapay zekâ ile mi üretildiğini tespit eden bir sistem ve bu sistemi kullanıcıya sunan bir mobil uygulama. Fırat Üniversitesi Yazılım Mühendisliği bitirme projesi kapsamında geliştirilmektedir. Çalışma devam etmektedir.
