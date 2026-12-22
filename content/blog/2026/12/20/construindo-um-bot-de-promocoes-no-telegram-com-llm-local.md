---
title: "Construindo um bot de promoções no Telegram com LLM local"
date: 2026-12-20T22:35:56-03:00
slug: "construindo-um-bot-de-promocoes-no-telegram-com-llm-local"
description: "Como construí um bot para monitorar grupos de promoções no Telegram usando Arquitetura Hexagonal, SQLite WAL, Granite 4.1 3B e embeddings bge-m3 rodando localmente."
tags:
  - tech
  - ia
  - python
  - arquitetura
authors:
  - name: "Bardo Programador"
    link: "https://github.com/Bardo-programador"
---

Eu gosto de acompanhar canais de promoção de produtos e eletrônicos em canais de Telegram, porém tem um problema: em questão de algumas horas precisaria checar centenas de promoções incluindo coisas que não tenho nenhum interesse. Por isso eu criei um bot de Telegram que faz isso pra mim.

No post de hoje quero compartilhar a evolução de um projeto pessoal que criei para resolver esse problema: um bot que monitora canais de promoções em tempo real, estrutura os dados localmente e permite buscar ofertas e criar alertas de preço no privado — tudo com foco em baixo custo e execução local via **Ollama**.

# A ideia e o objetivo

A arquitetura do Telegram impõe uma restrição logo de cara: bots oficiais não podem entrar sozinhos em canais ou grupos de terceiros para ler mensagens. Por isso, o projeto combina dois papéis:

1. **UserBot:** entra nos grupos de promoções como uma conta de usuário e escuta as mensagens em tempo real.
2. **Bot oficial (`@BotFather`):** conversa comigo no chat privado para responder buscas e gerenciar alertas de preço.

No meio do caminho, cada mensagem bagunçada em português é limpa, processada e salva em um banco `SQLite` local como uma oferta estruturada.

# Hardware e restrições reais

O projeto passou por dois ambientes bem diferentes:

- **Desktop (fase de benchmark):** Ryzen 3 5300G, 16 GB de RAM e AMD Radeon RX 6600 (8 GB VRAM), usado para testar modelos locais quantizados em 4 bits (`Q4_K_M`, entre 7B e 9B) no Ollama.
- **Laptop (desenvolvimento e operação local):** sem GPU dedicada robusta.

Essa limitação do laptop foi decisiva para a arquitetura. Não fazia sentido depender de um modelo pesado para tudo: o objetivo passou a ser rodar um pipeline enxuto com modelos menores (`granite4.1:3b` para extração + `bge-m3` para embeddings) e manter toda lógica determinística em Python.

# TDD e benchmark de LLMs locais

Uma dúvida me surgiu antes de começar a planejar, é possível usar esses modelos menores como agentes orquestrados pelos agentes top tier, tipo Claude, Codex, etc?
Então comecei a base em **TDD Red** com Python 3.13, Pydantic v2 (`models.py`), stubs tipados e **42 testes** unitários e de integração (`pytest` + `pytest-asyncio`).

Com os testes prontos, rodei um benchmark automatizado na RX 6600 (`num_ctx: 16384`, `temperature: 0.1`, com 1 tentativa de reparo automático e restauração dos testes a cada execução):

| Modelo | Testes Individuais (de 42) | Suíte Completa (de 42) | Tempo / Observações |
| :--- | :---: | :---: | :--- |
| **`ornith:9b`** | **34** | **34** | `6m 56s` — vencedor e baseline inicial do repositório |
| **`qwen2.5-coder:7b`** | **31** | **31** | `6m 21s` — mais rápido, falhou em `repository.py` |
| **`qwen3:8b`** | **33** | **0** | Erro de coleta em `extractor.py` (sintaxe Pydantic v1); gabaritou `repository.py`, `alerts.py` e `cleaner.py` |
| **`granite3.3:8b`** | **25** | **0** | `13m 31s` — import inexistente em `extractor.py` |

Repare na diferença brutal entre **rodar os testes módulo a módulo** e **rodar a suíte completa de uma vez**:

- Tanto o `qwen3:8b` quanto o `granite3.3:8b` tiveram nota **0 / 42** na suíte completa, não porque todo o código estivesse quebrado, mas porque **um único erro de importação ou sintaxe em `extractor.py` derrubou a coleta inteira do `pytest`**.
- Quando os módulos são executados isoladamente, o cenário muda completamente: o `qwen3:8b` sobe de `0` para **33 / 42** (chegando perto do vencedor `ornith:9b`) e o `granite3.3:8b` vai de `0` para **25 / 42**.

Essa distinção é importante ao avaliar modelos: olhar apenas o placar "tudo ou nada" da suíte cheia mascara modelos que se saíram muito bem em módulos específicos.

Algumas outras descobertas práticas desse benchmark:

- Na API compatível com OpenAI, o Ollama expunha `context_length: 4096` por padrão, exigindo atenção explícita ao tamanho de contexto.
- Combinando o melhor do `ornith:9b` com o `qwen3:8b`, **39 dos 42 testes** já passavam; os 8 erros restantes no baseline (matching de alerta, caractere invisível `\u200b` no cleaner, markdown code fences no extractor, filtros `None` no repository e regex agressiva demais na observabilidade) foram corrigidos antes de ligar as integrações reais.

Estes testes foram tão interessantes que merecem um post próprio que posso fazer para orquestração que planejo fazer depois.
# Evolução da arquitetura

## Como começou

Voltando ao bot: O primeiro desenho era bem direto e conceitual:
OBS: usei o drawio para criar o diagrama
![bottelegram](https://pub-9e61c7f76b8c4ef496ec79bc80204d16.r2.dev/screenshots/2026/12/2026-12-20-225118-bottelegram.png)


A persistência ficava dividida em dois bancos separados (`DB Preços` e `DB Alertas`), e um único modelo LLM acumulava tanto a extração das promoções quanto o entendimento das buscas do usuário. Não havia camada explícita de adapters, embeddings, normalização de preço BRL, deduplicação entre grupos nem observabilidade.

## Como ficou (Arquitetura Hexagonal)

A versão atual segue **Arquitetura Hexagonal (Ports & Adapters)** rodando em um **processo único assíncrono** (`main.py`), sem Celery ou Redis:
OBS: o layout foi feito usando IA

![bottelegram_v2](https://pub-9e61c7f76b8c4ef496ec79bc80204d16.r2.dev/screenshots/2026/12/2026-12-20-225346-bottelegram_v2.png)

- **Adapters externos (`src/bot_telegram/adapters/`):**
  - `telegram_userbot.py` (Telethon MTProto): escuta os grupos monitorados e extrai tanto o texto quanto **URLs ocultas** em entidades e botões inline.
  - `telegram_bot.py` (Bot API polling): chat privado com allowlist de `user_id`, comando `/id` e retry automático em HTTP `429` (`FloodWaitError`).
  - `llm_client.py`: integra `OllamaLLMClient` (`/api/chat` com `format: json_schema`) e `OllamaEmbeddingClient` (`/api/embed`).
  
- **Core de domínio desacoplado por `Protocol`s:**
  - `ingestion.py`: filtra `allowed_chat_ids` e empurra mensagens em uma `asyncio.Queue(maxsize=500)`.
  - `cleaner.py`: remove `\u200b` e ruído, pré-filtra candidatos (`is_candidate_promo`) e normaliza URLs removendo parâmetros de rastreio (`utm_*`, `tag`, `ref`, `fbclid`, etc.).
  - `extractor.py`: pré-normaliza preços em BRL para decimal, chama o `granite4.1:3b` com JSON Schema (decodificação restrita), remove markdown fences, valida com Pydantic v2 e aplica trava contra erro de `100x`.
  - `query_ie.py`: **extração de informação determinística via Regex** para as buscas do usuário — identifica `max_price`, `store`, `only_with_coupon`, `coupon_keyword` e limpa `product_keyword` em menos de `1 ms`, **sem chamar o LLM**.
  - `embeddings.py`: calcula `hybrid_similarity_score` combinando cosseno do `bge-m3` com bônus lexical direto e códigos técnicos (`120mm`, `DDR4`, `Q30`), com corte em `>= 0.56` na busca e `>= 0.58` nos alertas.
  - `alerts.py`: alertas com **preço opcional** (`target_price: Decimal | None`), match exato ou semântico via `bge-m3`, permanecendo ativos até remoção manual (`/remover <id>`).
  - `repository.py`: **um único banco `SQLite WAL` (`data/bot.db`)** com as tabelas `offers` (com `embedding` em JSON e `normalized_url`) e `alerts` (com `embedding` em JSON e `target_price` anulável), migrações automáticas, `LIMIT 500` na busca e deduplicação em 3 camadas. OBS: WAL é um mecanismo do SQLite para impedir o banco de travar quando escrevem ofertas nele.
  - `observability.py`: logs estruturados em JSON com `trace_id` (`chat_id:message_id`), `latency_ms` e redação de segredos (`BOT_TOKEN`, `API_HASH`, `API_ID`, `SESSION`).
- **Execução e CLI (`config.py`, `worker.py`, `main.py`):**
  - Configuração tipada com Pydantic (`Settings.from_env(".env")`).
  - No startup, executa healthcheck no Ollama (`/api/tags`) e *backfill* automático de embeddings pendentes (ofertas e alertas).
  - Flags úteis de linha de comando: 
	  - `--list-chats`, 
	  - `--bot-only` e 
	  - `--replay-failed`.
  - Dataset contínuo em `data/eval_samples.jsonl`, que pode ser reprocessado e compactado via `--replay-failed`.

### Resumo: antes vs. depois

| Aspecto | Arquitetura Antiga | Arquitetura Atual |
| :--- | :--- | :--- |
| **Bancos** | 2 bancos (`DB Preços`, `DB Alertas`) | 1 banco `SQLite WAL` (`data/bot.db`) |
| **IA** | 1 único LLM para tudo | `granite4.1:3b` (só ingestão) + IE Regex (buscas) + `bge-m3` (busca, alerta e dedup) |
| **Busca** | `LIKE` / LLM 3B gerando filtros | SQL `WHERE` exato + ranking vetorial híbrido (`~0.8s` na CPU vs. `~10–15s` gerando JSON) |
| **Alertas** | Preço obrigatório e substring exata | Preço opcional + match semântico multilíngue PT↔EN |
| **Deduplicação** | Apenas `(chat_id, message_id)` | Também entre grupos diferentes (URL normalizada + mesmo preço, ou similaridade `>= 0.80` + mesmo preço em 24h; quedas de preço continuam passando) |

![screenshot_2026 12 20_23 05 50](https://pub-9e61c7f76b8c4ef496ec79bc80204d16.r2.dev/screenshots/2026/12/2026-12-20-230600-screenshot_2026-12-20_23-05-50.png)
# Bugs e problemas reais enfrentados

Colocar o sistema para rodar em promoções reais expôs vários problemas que nenhum teste mostraria sozinho:

## 1. Timeout por `num_ctx=16384` em CPU local

No laptop sem GPU dedicada, o `granite4.1:3b` estourou **5m48s** tentando processar mensagens com `num_ctx=16384`. Para um post curto de promoção, esse contexto era completamente desnecessário. Reduzir `num_ctx` para `4096` derrubou o tempo para cerca de **10–15s** por extração.

## 2. Ollama do usuário vs. Ollama `systemd` (HTTP `404` silencioso)

Em um dos testes, subi `ollama serve` manualmente olhando para `~/.ollama/models/` (que estava vazio), enquanto os modelos estavam instalados no serviço do `systemd`. Resultado: erro HTTP `404` em todas as 8 primeiras promoções reais.
![screenshot_2026 12 20_23 03 40](https://pub-9e61c7f76b8c4ef496ec79bc80204d16.r2.dev/screenshots/2026/12/2026-12-20-230448-screenshot_2026-12-20_23-03-40.png)

Felizmente, todas haviam sido gravadas em `data/eval_samples.jsonl`. A correção definitiva teve três frentes: log explícito do erro no `extractor.py`, healthcheck do Ollama no startup do `main.py` e o comando:

```bash
uv run bot-telegram --replay-failed
```
Após subir o bot de novo ele conseguiu retornar as promoções:

![screenshot_2026 12 20_23 07 37](https://pub-9e61c7f76b8c4ef496ec79bc80204d16.r2.dev/screenshots/2026/12/2026-12-20-230746-screenshot_2026-12-20_23-07-37.png)
## 3. O bug mais curioso: preços multiplicados por `100x`

Esse foi o erro mais engraçado (e traiçoeiro) de todos:

- Soundcore Q30: `R$ 363,84` virou `36384.0`
- Redragon Zeus: `R$ 136,47` virou `13647.0`
- Water Cooler: `R$ 337,77` virou `33777.0`
![screenshot_2026 12 20_23 10 22](https://pub-9e61c7f76b8c4ef496ec79bc80204d16.r2.dev/screenshots/2026/12/2026-12-20-231028-screenshot_2026-12-20_23-10-22.png)
A causa? O modelo 3B interpretou a vírgula brasileira como separador de milhar em inglês — e o primeiro exemplo no meu prompt terminava em `,00`, reforçando ainda mais esse comportamento.

A solução veio em duas camadas determinísticas:

1. `normalize_brl_prices_for_llm()` antes de montar o prompt.
2. `reconcile_offer_prices()` depois da resposta do modelo, validando os valores contra os `R$ ...` reais encontrados no texto original.

Com isso, também foi possível reparar as 16 ofertas antigas que já estavam salvas erradas no banco.
![screenshot_2026 12 20_23 11 44](https://pub-9e61c7f76b8c4ef496ec79bc80204d16.r2.dev/screenshots/2026/12/2026-12-20-231153-screenshot_2026-12-20_23-11-44.png)

## 4. Por que tirei o LLM da busca do usuário

Quando perguntei `"Tem ventoinha para pc em promoção?"`, o `granite4.1:3b` devolveu todos os campos de `OfferSearchQuery` como `None` (porque todos eram opcionais no schema). Sem cláusula `WHERE`, o SQLite simplesmente retornou as 10 últimas ofertas do banco: iPhone, mouse, DualSense...

Para piorar, o produto real estava anunciado em inglês: **`"Kit 5 Fans Arctic P12"`**.
![screenshot_2026 12 20_23 27 32](https://pub-9e61c7f76b8c4ef496ec79bc80204d16.r2.dev/screenshots/2026/12/2026-12-20-232743-screenshot_2026-12-20_23-27-32.png)

A solução foi remover o LLM da etapa de busca e combinar **IE determinístico (`query_ie.py`) + embeddings `bge-m3`**. O resultado foi imediato: o `Kit 5 Fans Arctic P12` subiu direto para o **1º lugar em `878 ms`**.

# Principais aprendizados

1. **Não use LLM para o que código determinístico resolve melhor.** Regex e SQL para preços, lojas, cupons e comparações numéricas são mais rápidos, previsíveis e nunca "esquecem" campos.
2. **Embeddings e LLMs generativos se complementam.** Um modelo *encoder-only* como o `bge-m3` não gera JSON, mas é excelente e rápido para similaridade semântica PT↔EN (busca, alertas e deduplicação). Já o `granite4.1:3b` entra onde realmente precisa: transformar texto bagunçado em JSON estruturado com *Structured Outputs* (`format: json_schema`). Pesquisei e existem alguns modelos IE Generativa, mas não me aprofundei ou testei no projeto.
3. **Nunca confie cegamente na saída de um LLM pequeno.** Combine sempre `json_schema` + validação Pydantic + pós-processamento determinístico (como a trava contra erro `100x` em preços).
4. **Salve falhas para recuperação e estudo.** O `eval_samples.jsonl` funcionou ao mesmo tempo como rede de segurança (`--replay-failed`) e como um dataset real de promoções brasileiras para futuros benchmarks.
5. **Desacoplar o domínio da infraestrutura compensa cedo.** Como o núcleo só depende de `Protocol` e testes isolados com mocks, trocar componentes, adicionar embeddings e migrar para um único `SQLite WAL` foi simples e seguro.

# Estado atual

Hoje a suíte está com **63 / 63 testes passando** (`0.96s` no `pytest`), e os principais modos de execução estão disponíveis pela CLI:

```bash
uv run bot-telegram                 # Sistema completo: UserBot + Worker + Bot Oficial
uv run bot-telegram --bot-only      # Apenas o bot de consultas e alertas
uv run bot-telegram --list-chats    # Lista chats disponíveis no UserBot
uv run bot-telegram --replay-failed # Reprocessa e compacta falhas do eval_samples.jsonl
```

## Sistema de alertas

O bot também conta com um sistema de alertas de promoções:
![screenshot_2026 12 22_13 01 21](https://pub-9e61c7f76b8c4ef496ec79bc80204d16.r2.dev/screenshots/2026/12/2026-12-22-130238-screenshot_2026-12-22_13-01-21.png)

# Apêndice

O código-fonte completo do projeto está disponível no GitHub: [Bardo-programador/BotTelegram](https://github.com/Bardo-programador/BotTelegram).