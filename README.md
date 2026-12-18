# 🚀 GPT-6.3 Astra: Overview & Notes

A short, source-linked summary of OpenAI's **GPT-6.3 Astra** model: what it is, what's new, how it is reported to perform, and where it's available.

> **Note:** All figures below are reported by OpenAI or by news coverage of the launch. They are vendor-reported, not independently verified by this repo. No "Ultra" variant of this model is mentioned in the sources used.

## 📋 Overview

GPT-6.3 Astra is positioned by OpenAI as a "new flagship model for your hardest work." Coverage dates the announcement to **December 11, 2026**, and OpenAI describes it as rolling out in ChatGPT, Codex, and the API.

## ✨ Key Features

| Area | What's reported |
| --- | --- |
| Software engineering | 89.6% on the Vals Code Migration benchmark; frontend designs preferred over GPT-6.2 Astra in nearly 4 of 5 comparisons |
| Physical engineering | Converting 3D models to 2D technical drawings, circuit board layout, running simulations |
| Multimodal | Native audio and video perception, without relying on transcripts or extracted frames |
| Professional work | Finance and investment banking use cases, plus legal work via "Astra for Law" |
| Long-running tasks | "Persistent mode" in Codex and the Responses API, letting the model work on one request for hours or more than a day |

## 📊 Reported Benchmarks (vendor-reported)

| Benchmark | GPT-6.3 Astra |
| --- | --- |
| Terminal-Bench 4.1 | 67.3% |
| Vals Index v2.3 | 71.7% |
| AA Intelligence Index | 64.0 |
| FrontierCode-AA 2.0 | 48.4% |

OpenAI's own comparison table puts Astra ahead of several competing models on Terminal-Bench 4.1 and Vals Index, and slightly behind one competitor on AA Intelligence Index and FrontierCode-AA. OpenAI also claims its cost per task on Terminal-Bench 4.1 is roughly one-tenth of a leading competitor's.

## 🌐 Availability

- **ChatGPT & Codex:** Plus, Pro, Business, Edu, and Enterprise
- **API:** model name `gpt-6.3-astra`
- **Usage limits:** 3x GPT-6.2 Astra for Plus, Pro, and Business users
- **Speed:** standard and fast API modes up 25%

## 💰 API Pricing (per 1M tokens)

| Type | Price |
| --- | --- |
| Input | $8 |
| Cached input | $0.40 |
| Output | $40 |

Unchanged from GPT-6.2 Astra, per OpenAI's page.

## 🔗 Sources

- [Introducing GPT-6.3 Astra (OpenAI)](https://openai.com/index/introducing-gpt-6-3-astra/)
- [OpenAI Unveils GPT-6.3 Astra (SD Times)](https://sdtimes.com/ai/openai-unveils-gpt-6-3-astra-a-faster-smarter-ai-partner-for-complex-work/)

## 🚀 Ideas to Extend This Repo

- Add a comparison table against other current flagship models
- Add sample prompts / API usage snippets for `gpt-6.3-astra`
- Track changes in a `CHANGELOG.md` as new Astra versions release
