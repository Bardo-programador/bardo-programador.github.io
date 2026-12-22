---
title: "Building a Telegram Deals Bot with Local LLMs"
date: 2026-12-20T22:35:56-03:00
slug: "construindo-um-bot-de-promocoes-no-telegram-com-llm-local"
description: "How I built a bot to monitor Telegram deal channels using Hexagonal Architecture, SQLite WAL, Granite 4.1 3B, and bge-m3 embeddings running locally."
tags:
  - tech
  - ai
  - python
  - architecture
authors:
  - name: "Bardo Programador"
    link: "https://github.com/Bardo-programador"
---

I like following product and electronics deal channels on Telegram, but there is a catch: within just a few hours I would have to scroll through hundreds of offers, including plenty of things I have zero interest in. So I built a Telegram bot to do that for me.

In today's post I want to share the evolution of this personal project: a bot that monitors deal channels in real time, structures the data locally, and lets me search offers and create price alerts in a private chat — all focused on low cost and local execution via **Ollama**.

# The idea and the goal

Telegram's design introduces a constraint right away: official bots cannot join third-party channels or groups on their own to read messages. So the project splits into two roles:

1. **UserBot:** joins deal groups as a user account and listens to messages in real time.
2. **Official bot (`@BotFather`):** talks to me in a private chat to answer searches and manage price alerts.

In between, each messy Portuguese message is cleaned, parsed, and stored in a local `SQLite` database as a structured offer.

# Hardware and real-world constraints

The project ran across two very different setups:

- **Desktop (benchmark phase):** Ryzen 3 5300G, 16 GB RAM, and an AMD Radeon RX 6600 (8 GB VRAM), used to evaluate 4-bit quantized local models (`Q4_K_M`, 7B–9B) in Ollama.
- **Laptop (development and local operation):** no beefy dedicated GPU.

That laptop constraint shaped the architecture. Running a heavy model for everything did not make sense, so the goal became a lean pipeline built around smaller models (`granite4.1:3b` for extraction + `bge-m3` for embeddings) with all deterministic logic kept in Python.

# TDD and local LLM benchmarking

Before I even started planning, a question popped into my head: is it possible to use these smaller models as agents orchestrated by top-tier agents like Claude, Codex, and others? So I started the codebase in **TDD Red** with Python 3.13, Pydantic v2 (`models.py`), typed stubs, and **42 unit/integration tests** (`pytest` + `pytest-asyncio`).

With the suite in place, I ran an automated benchmark on the RX 6600 (`num_ctx: 16384`, `temperature: 0.1`, 1 automatic repair attempt, restoring test files on every run):

| Model | Individual Tests (out of 42) | Full-Suite Score (out of 42) | Time / Notes |
| :--- | :---: | :---: | :--- |
| **`ornith:9b`** | **34** | **34** | `6m 56s` — winner and initial repo baseline |
| **`qwen2.5-coder:7b`** | **31** | **31** | `6m 21s` — fastest, failed on `repository.py` |
| **`qwen3:8b`** | **33** | **0** | Collection error in `extractor.py` (Pydantic v1 syntax); scored 100% on `repository.py`, `alerts.py`, and `cleaner.py` |
| **`granite3.3:8b`** | **25** | **0** | `13m 31s` — nonexistent import in `extractor.py` |

Notice the stark gap between **running tests one module at a time** versus **running the full suite at once**:

- Both `qwen3:8b` and `granite3.3:8b` scored **0 / 42** on the full suite — not because all their code was broken, but because **a single import or syntax error in `extractor.py` aborted `pytest` collection for the entire run**.
- When each test module is run individually, the picture flips: `qwen3:8b` jumps from `0` to **33 / 42** (right behind `ornith:9b`) and `granite3.3:8b` jumps from `0` to **25 / 42**.

That distinction matters when benchmarking models: looking only at an all-or-nothing full-suite score hides models that actually performed very well on specific modules.

A couple more practical takeaways from that benchmark:

- Ollama exposed `context_length: 4096` by default on its OpenAI-compatible API, so context size needed to be handled explicitly.
- Combining the best parts of `ornith:9b` and `qwen3:8b` already cleared **39 of 42 tests**; the remaining 8 baseline failures (alert matching, invisible `\u200b` characters in the cleaner, markdown code fences in the extractor, `None` filters in the repository, and over-redacting regex in observability) were fixed before plugging in live Telegram and Ollama.

These tests turned out so interesting that they deserve their own post on orchestration, which I plan to write later.

# Architecture evolution

## Where it started

Getting back to the bot: the first diagram was simple and conceptual.

*Note: I used draw.io to create this diagram.*

![Initial BotTelegram architecture diagram](https://pub-9e61c7f76b8c4ef496ec79bc80204d16.r2.dev/screenshots/2026/12/2026-12-20-225118-bottelegram.png)
*Initial conceptual architecture with two separate databases and a single LLM handling everything.*

Persistence was split across two separate databases (`DB Prices` and `DB Alerts`), and a single LLM handled both offer extraction and user search queries. There was no explicit adapter layer, no embeddings, no BRL price normalization, no cross-group deduplication, and no observability.

## Where it is now (Hexagonal Architecture)

The current version follows **Hexagonal Architecture (Ports & Adapters)** running in a **single async process** (`main.py`), without Celery or Redis.

*Note: the diagram layout was created with AI.*

![Current BotTelegram Hexagonal Architecture diagram](https://pub-9e61c7f76b8c4ef496ec79bc80204d16.r2.dev/screenshots/2026/12/2026-12-20-225346-bottelegram_v2.png)
*Current Hexagonal Architecture (Ports & Adapters) with a single SQLite WAL database, Regex IE for search, Granite 4.1 3B for extraction, and bge-m3 embeddings.*

- **External adapters (`src/bot_telegram/adapters/`):**
  - `telegram_userbot.py` (Telethon MTProto): listens to monitored groups and extracts both text and **hidden URLs** from entities and inline buttons.
  - `telegram_bot.py` (Bot API polling): private chat with `user_id` allowlist, `/id` command, and automatic retry on HTTP `429` (`FloodWaitError`).
  - `llm_client.py`: wraps `OllamaLLMClient` (`/api/chat` with `format: json_schema`) and `OllamaEmbeddingClient` (`/api/embed`).

- **Domain core decoupled via `Protocol`s:**
  - `ingestion.py`: filters `allowed_chat_ids` and pushes messages into an `asyncio.Queue(maxsize=500)`.
  - `cleaner.py`: strips `\u200b` and noise, pre-filters candidates (`is_candidate_promo`), and normalizes URLs by removing tracking parameters (`utm_*`, `tag`, `ref`, `fbclid`, etc.).
  - `extractor.py`: pre-normalizes BRL prices to decimals, calls `granite4.1:3b` with JSON Schema (constrained decoding), strips markdown fences, validates with Pydantic v2, and enforces a guard against `100x` price errors.
  - `query_ie.py`: **deterministic Regex IE** for user searches — extracts `max_price`, `store`, `only_with_coupon`, `coupon_keyword`, and cleans `product_keyword` in under `1 ms`, **without calling the LLM**.
  - `embeddings.py`: computes `hybrid_similarity_score` combining `bge-m3` cosine similarity with direct lexical and technical-code bonuses (`120mm`, `DDR4`, `Q30`), using cutoffs of `>= 0.56` for search and `>= 0.58` for alerts.
  - `alerts.py`: alerts with an **optional target price** (`target_price: Decimal | None`), exact or semantic matching via `bge-m3`, staying active until manually removed (`/remover <id>`).
  - `repository.py`: **a single `SQLite WAL` database (`data/bot.db`)** holding `offers` (JSON `embedding` and `normalized_url`) and `alerts` (JSON `embedding` and nullable `target_price`), automatic migrations, `LIMIT 500` on searches, and 3-layer deduplication. *Note: WAL is a SQLite journaling mechanism that prevents the database from locking while new offers are being written.*
  - `observability.py`: JSON logs with `trace_id` (`chat_id:message_id`), `latency_ms`, and secret redaction (`BOT_TOKEN`, `API_HASH`, `API_ID`, `SESSION`).
- **Runtime and CLI (`config.py`, `worker.py`, `main.py`):**
  - Typed Pydantic settings (`Settings.from_env(".env")`).
  - Startup runs an Ollama healthcheck (`/api/tags`) and automatic embedding *backfill* for pending offers and alerts.
  - Useful CLI flags:
    - `--list-chats`,
    - `--bot-only`, and
    - `--replay-failed`.
  - Continuous dataset in `data/eval_samples.jsonl`, replayable and compacted via `--replay-failed`.

### Summary: before vs. after

| Aspect | Old Architecture | Current Architecture |
| :--- | :--- | :--- |
| **Databases** | 2 databases (`DB Prices`, `DB Alerts`) | 1 `SQLite WAL` database (`data/bot.db`) |
| **AI** | 1 single LLM for everything | `granite4.1:3b` (ingestion only) + Regex IE (search) + `bge-m3` (search, alerts & dedup) |
| **Search** | `LIKE` / 3B LLM generating filters | Exact SQL `WHERE` + hybrid vector ranking (`~0.8s` on CPU vs. `~10–15s` generating JSON) |
| **Alerts** | Required price and exact substring | Optional price + multilingual PT↔EN semantic matching |
| **Deduplication** | `(chat_id, message_id)` only | Also across groups (normalized URL + same price, or similarity `>= 0.80` + same price within 24h; price drops still pass through) |

![Bot running in practice showing structured deals](https://pub-9e61c7f76b8c4ef496ec79bc80204d16.r2.dev/screenshots/2026/12/2026-12-20-230600-screenshot_2026-12-20_23-05-50.png)
*Screenshot of the bot running with the updated architecture.*

# Real bugs and problems encountered

Running against real deal messages exposed issues no test would have caught alone:

## 1. Timeout from `num_ctx=16384` on local CPU

On the laptop without a dedicated GPU, `granite4.1:3b` timed out at **5m48s** with `num_ctx=16384`. A short deal post never needs that much context. Dropping `num_ctx` to `4096` brought extraction down to roughly **10–15s**.

## 2. User Ollama vs. `systemd` Ollama (silent HTTP `404`)

In one session, a manual `ollama serve` pointed at `~/.ollama/models/` (empty), while the models lived under the `systemd` service. Result: HTTP `404` on all 8 of the first real deals.

![HTTP 404 error from Ollama during deal extraction](https://pub-9e61c7f76b8c4ef496ec79bc80204d16.r2.dev/screenshots/2026/12/2026-12-20-230448-screenshot_2026-12-20_23-03-40.png)
*Log showing the silent HTTP 404 error when Ollama looked in the wrong models directory.*

Fortunately, they were all captured in `data/eval_samples.jsonl`. The fix had three parts: explicit error logging in `extractor.py`, an Ollama healthcheck at startup in `main.py`, and:

```bash
uv run bot-telegram --replay-failed
```

After restarting the bot, it successfully returned the deals:

![Bot returning recovered deals after replay](https://pub-9e61c7f76b8c4ef496ec79bc80204d16.r2.dev/screenshots/2026/12/2026-12-20-230746-screenshot_2026-12-20_23-07-37.png)
*Deals properly extracted and returned after replaying the failed samples with `--replay-failed`.*

## 3. The funniest bug: prices multiplied by `100x`

This was the sneakiest bug of the entire build:

- Soundcore Q30: `R$ 363,84` became `36384.0`
- Redragon Zeus: `R$ 136,47` became `13647.0`
- Water Cooler: `R$ 337,77` became `33777.0`

![Offers saved with prices multiplied by 100x](https://pub-9e61c7f76b8c4ef496ec79bc80204d16.r2.dev/screenshots/2026/12/2026-12-20-231028-screenshot_2026-12-20_23-10-22.png)
*Extracted offers showing Brazilian prices mistakenly parsed at 100x their real value.*

Why? The 3B model read the Brazilian decimal comma as an English thousands separator — and my first prompt example ended in `,00`, reinforcing the mistake.

The fix used two deterministic layers:

1. `normalize_brl_prices_for_llm()` before building the prompt.
2. `reconcile_offer_prices()` after the model responded, checking values against the actual `R$ ...` amounts in the raw text.

That also let me repair 16 older offers already stored in the database.

![Offers fixed with correct BRL prices](https://pub-9e61c7f76b8c4ef496ec79bc80204d16.r2.dev/screenshots/2026/12/2026-12-20-231153-screenshot_2026-12-20_23-11-44.png)
*The same offers after applying deterministic BRL normalization and repairing the database.*

## 4. Why I removed the LLM from user search

When I asked `"Tem ventoinha para pc em promoção?"` ("Any PC fans on sale?"), `granite4.1:3b` returned `None` for every field in `OfferSearchQuery` (since all fields were optional). With no `WHERE` clause, SQLite just returned the 10 most recent offers: iPhone, mouse, DualSense...

To make matters worse, the actual product had been posted in English: **`"Kit 5 Fans Arctic P12"`**.

![Search result returning Kit 5 Fans Arctic P12 first](https://pub-9e61c7f76b8c4ef496ec79bc80204d16.r2.dev/screenshots/2026/12/2026-12-20-232743-screenshot_2026-12-20_23-27-32.png)
*Search results after switching to deterministic IE + `bge-m3`: "Kit 5 Fans Arctic P12" jumping straight to #1.*

Replacing the LLM search step with **deterministic IE (`query_ie.py`) + `bge-m3` embeddings** immediately put `Kit 5 Fans Arctic P12` at **#1 in `878 ms`**.

# Key takeaways

1. **Don't use an LLM where deterministic code does it better.** Regex and SQL for prices, stores, coupons, and numeric comparisons are faster, predictable, and never "forget" fields.
2. **Embeddings and generative LLMs complement each other.** An *encoder-only* model like `bge-m3` cannot generate JSON, but it excels at fast PT↔EN semantic similarity (search, alerts, and dedup). `granite4.1:3b` runs only where it shines: turning messy text into structured JSON via *Structured Outputs* (`format: json_schema`). I also found out that some generative IE models exist, though I have not dug deeper or tested them in this project.
3. **Never blindly trust a small LLM's output.** Always pair `json_schema` + Pydantic validation + deterministic post-processing (like the `100x` price guard).
4. **Save failures for recovery and evaluation.** `eval_samples.jsonl` doubled as both a safety net (`--replay-failed`) and a real Brazilian deals dataset for future benchmarks.
5. **Decoupling domain logic from infrastructure pays off early.** Because the core only depends on `Protocol`s and mockable tests, swapping components, adding embeddings, and migrating to a single `SQLite WAL` database stayed straightforward.

# Current status

The suite currently stands at **63 / 63 passing tests** (`0.96s` in `pytest`), with the main modes exposed via CLI:

```bash
uv run bot-telegram                 # Full system: UserBot + Worker + Official Bot
uv run bot-telegram --bot-only      # Query and alert bot only
uv run bot-telegram --list-chats    # List available chats from the UserBot
uv run bot-telegram --replay-failed # Replay and compact failures from eval_samples.jsonl
```

## Alert system

The bot also includes a deal alert system:

![Telegram bot deal alert system screenshot](https://pub-9e61c7f76b8c4ef496ec79bc80204d16.r2.dev/screenshots/2026/12/2026-12-22-130238-screenshot_2026-12-22_13-01-21.png)
*Screenshot of the bot's deal alert system in action.*

# Appendix

The full source code for the project is available on GitHub: [Bardo-programador/BotTelegram](https://github.com/Bardo-programador/BotTelegram).

