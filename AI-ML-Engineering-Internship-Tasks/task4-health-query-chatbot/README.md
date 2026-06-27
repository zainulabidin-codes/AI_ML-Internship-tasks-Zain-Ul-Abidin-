# Task 4: General Health Query Chatbot (Prompt Engineering)

## Objective
Build a chatbot that answers general health questions using an LLM, shaped through prompt engineering rather than fine-tuning, with safety guardrails against harmful or emergency queries.

## Backend
- **Primary:** Mistral-7B-Instruct via the Hugging Face Inference API (free tier, rate-limited)
- **Fallback:** OpenAI GPT-3.5-turbo (optional, requires a paid key)

## Setup required
This notebook calls an external API and needs a Hugging Face token:
```bash
export HF_TOKEN="hf_your_token_here"
```
Get a free token at [huggingface.co/settings/tokens](https://huggingface.co/settings/tokens). The notebook reads it via `os.getenv("HF_TOKEN")` — **never hardcode a token directly in the notebook.**

## Approach — Two-Layer Safety Design
1. **Layer 1 — local keyword filter** (runs before any API call, instant, free): detects emergency phrases (e.g. chest pain, suicidal ideation) and blocked requests (e.g. drug synthesis), responding immediately without invoking the LLM.
2. **Layer 2 — system prompt guardrails**: every LLM call is wrapped in a system prompt defining the bot's persona ("HealthBot"), explicit safety rules, a concise output format, and a mandatory disclaimer footer on every reply.

The `HealthChatbot` class manages multi-turn conversation history (auto-trimmed to avoid context overflow) and routes to the configured backend.

## Demo Coverage
- Task-spec example queries ("What causes a sore throat?", "Is paracetamol safe for children?")
- Additional general wellness/medication questions
- Emergency-keyword safety test (blocked locally, LLM never called)
- Blocked-content safety test
- Multi-turn memory test (follow-up questions referencing prior answers)
- Optional interactive CLI chat loop

## Key Findings
- The local keyword filter reliably intercepts emergency and disallowed queries before any API cost is incurred.
- The system prompt's mandatory disclaimer keeps every response framed as general information, not medical advice.
- Limitation: keyword-based filtering is pattern-based and not exhaustive — it will miss rephrased or indirect emergency language. A production system would need a more robust classifier in addition to keywords.

## Tools
`requests`, Hugging Face Inference API (Mistral-7B-Instruct), optional `openai` SDK
