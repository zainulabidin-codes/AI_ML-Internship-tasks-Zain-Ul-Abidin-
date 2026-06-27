# Task 5: Mental Health Support Chatbot (Fine-Tuned)

## Objective
Fine-tune a small language model on real empathetic dialogues to produce a chatbot that responds with a warm, supportive tone to messages about stress, anxiety, and emotional wellness.

## Dataset
[EmpatheticDialogues](https://huggingface.co/datasets/facebook/empathetic_dialogues) (Facebook AI Research) — ~25,000 crowd-sourced conversations across 32 emotion categories. Utterances were reconstructed into `(user message → empathetic reply)` pairs and the dataset's `_comma_` text artifact was cleaned before training. Trained on a 15,000-pair subset for faster iteration on a free-tier GPU.

## Base Model
DistilGPT2 (82M parameters), fine-tuned with the Hugging Face `Trainer` API for 3 epochs. Special tokens (`<|user|>`, `<|bot|>`, `<|end|>`) were added to the tokenizer to structure conversation turns.

## Platform
Google Colab, free T4 GPU.

## Results
| Metric | Value |
|---|---|
| Final training loss | 2.75 |
| Validation loss | 2.96 |
| Perplexity | 19.4 |

Perplexity dropped sharply from an untrained baseline (~100–200) to ~19, confirming the model adapted to the empathetic-dialogue domain.

## Interface
Command-line chat loop (`run_cli_chat()`) for live interactive testing.

## Key Findings
- Fine-tuning measurably shifted the model's tone toward more conversational, empathetic-sounding replies compared to the base model.
- The model performs reasonably on inputs that resemble the training format (full sentences describing a feeling or situation) but degrades on out-of-distribution input (e.g. short greetings like "hey"), since the training data contained no such examples.
- At 82M parameters and 15K training examples, responses can ramble or lose topical focus over longer generations — a known limitation of small-scale fine-tunes.

## Limitations & Next Steps
- A larger base model (GPT-Neo-1.3B, Mistral-7B) would likely produce more coherent, on-topic responses.
- No safety/crisis-keyword filter is implemented here (see Task 4's two-layer safety pattern for a model to extend this with).
- No cross-turn memory — each response is generated independently of conversation history.
- Evaluation is limited to perplexity; a human-rated empathy/coherence rubric would give a fuller picture of quality.

## Tools
`transformers`, `datasets`, `torch`, Hugging Face `Trainer` API

## Mental Health Disclaimer
This chatbot is for general emotional support only and is not a substitute for professional care. If you are in crisis: **US: 988** | **UK: 116 123** | **International: findahelpline.com**
