# 🧪 The experiment: comparing AI models

[![CI](https://github.com/Yucsan/comparativa-llm-oposiciones/actions/workflows/ci.yml/badge.svg)](https://github.com/Yucsan/comparativa-llm-oposiciones/actions/workflows/ci.yml)

**[Leer este README en español](README.md)**

**This is where we measure which model and which prompts work best**, against 80 hand-labelled BOE
announcements. **It is not the web app.**

👉 The working application is in [buscador-oposiciones-andalucia](https://github.com/Yucsan/buscador-oposiciones-andalucia).

<p align="center">
  <a href="https://yucsan.github.io/buscador-oposiciones-andalucia/"><img src="docs/boton-web-en.svg" width="440" alt="Open the live app"></a><br>
  <sub>Updates itself Monday to Saturday. Nothing to install.</sub>
</p>

## Why we built this

**The problem:** Spanish public-sector openings are scattered across several official gazettes (BOE, BOP,
BOJA), written as long texts with no common format, and reading them by hand every day is not practical.
**The goal:** a system that reads the announcements and extracts only what matters: which position it is
and whether you can apply.

Before building the web app we had to answer one question with data: **can a small, free AI model do this
reliably on a laptop with no GPU?** This repository is that answer. It starts with the BOE; BOP and BOJA
are left for later.

## Results

80 labelled announcements · laptop **with no GPU** (Intel i5-13420H, 16 GB) · Ollama 0.40 · temperature 0.
Full data in [`experimentos/experimentos.csv`](experimentos/experimentos.csv).

| Model | Prompt | All 5 fields correct | Category | Category macro F1 | Access | "Can I apply" precision / recall | Rejected by guardrail | Mean latency |
|---|---|---|---|---|---|---|---|---|
| Qwen2.5 1.5B | v1 | 4% | 21% | 0.15 | 62% | 91% / 81% | 30% | 13.8 s |
| Qwen2.5 1.5B | v2 | 16% | 29% | 0.23 | 38% | 79% / 50% | 50% | 26.5 s |
| Qwen2.5 1.5B | v3 | 42% | 57% | 0.38 | 76% | 87% / 87% | 10% | 5.6 s |
| Qwen2.5 3B | v1 | 39% | 42% | 0.33 | 78% | 90% / 90% | 14% | 10.4 s |
| Qwen2.5 3B | v2 | 55% | 62% | 0.58 | 74% | 88% / 85% | 11% | 11.0 s |
| **Qwen2.5 3B** | **v3** | **62%** | **74%** | **0.63** | **82%** | **89% / 98%** | **1%** | **11.6 s** |
| Qwen2.5 1.5B | v4 | 29% | 56% | 0.45 | 81% | 83% / 100% | 0% | 5.5 s |
| Qwen2.5 3B | v4 | 46% | 69% | 0.54 | 89% | 92% / 87% | 0% | 9.9 s |

An answer rejected by the guardrail counts as a failure in every metric.

**Lessons learned:**

1. **The guardrail found the flaw in the prompt.** In the first test, the 1.5B model copied the example from
   prompt v2 ("Auxiliar Administrativo/a") as the position name in announcements for other positions. The
   anti-hallucination check rejected it (50% of answers). Prompt v3 is v2 without that example: accuracy
   goes from 16% to 42% with the small model and from 55% to 62% with the 3B one.
2. **A better prompt makes up for a smaller model:** 1.5B + v3 (42%) beats 3B + v1 (39%) and is twice as
   fast.
3. **For real-world use ("can I apply?")**, 3B + v3 finds 98% of open calls (recall), with 89% precision.
4. **Fixing the cases you see is not the same as improving (v4, discarded).** v4 adds three rules and four
   *made-up* examples to v3 to address the failures below. On 4 hand-written hard cases, v4 does better than
   v3 (several positions, mixed access, texts that are not about jobs). But on the 80 real announcements,
   overall accuracy **drops from 62% to 46%**: the model over-generalises the examples. It marks as
   `modificacion` 10 calls that merely mention their rules "were amended", labels 13 contract positions as
   `funcionario`, and returns `varias` ("several") for announcements with several positions of the same
   category. **The default prompt is still v3.**

**Most frequent errors of 3B + v3** (from `experimentos/predicciones/`):

- It classifies 7 technical positions (architect, planning inspector, senior administration officer, head
  of department) as `administrativo`: it is misled by the formula "belonging to the General/Special
  **Administration** scale" that every announcement repeats.
- **It fills in what the text does not say:** it returns `libre` or `oposicion` for announcements that
  mention neither, instead of `no_consta` ("not stated").
- It misses 4 of the 6 **amendment** announcements (corrections to the rules).
- It classifies the 2 **IT** positions as `tecnico` (technician).

Possible next steps: return a **list of positions** per announcement instead of a `varias` category, set
aside a test set that is never used to tune prompts, and try a 7–9B model on a machine with a GPU.

## What it does

A FastAPI service that classifies Spanish public-sector job announcements from the Official State Gazette
(BOE) with a local LLM (Ollama, CPU only). Pydantic guardrails reject hallucinated or out-of-schema answers,
an offline A/B harness compares models and prompts against a hand-labelled set of 80 real announcements,
every experiment is logged to CSV, and the API exposes Prometheus metrics. CI runs lint and tests with a
mocked LLM, then builds and smoke-tests the Docker image.

It reads a job announcement and returns these validated fields (names and values are in Spanish, as in the
source data):

| Field | Meaning | Example values |
|---|---|---|
| `tipo_anuncio` | announcement type | convocatoria (call) / modificacion (amendment) |
| `categoria` | job category | peon_limpieza_subalterno (cleaning/auxiliary), administrativo, informatica (IT), policia_bomberos (police/firefighters)… |
| `sistema` | selection system | oposicion (exam) / concurso_oposicion (merits + exam) / concurso (merits)… |
| `acceso` | who can apply | libre (open) / promocion_interna (internal promotion) / movilidad (transfer) / mixto (mixed) |
| `personal` | employment type | funcionario (civil servant) / laboral (contract staff) |
| `plaza` | position name | copied literally from the announcement |

With those, a fixed business rule (not decided by the LLM) answers **can I apply?**
(`convocatoria` + `libre` or `mixto` access).

## Architecture

```
announcement ──► POST /clasificar ──► prompt (v1 … v4) ──► Ollama (Qwen2.5, CPU)
                                                              │  output constrained to JSON Schema
                                                              ▼
                                      Pydantic guardrails ◄── JSON
                                      · closed set of fields and values (extra="forbid", Literal)
                                      · the quoted position must appear in the text (anti-hallucination)
                                      · on failure: 1 retry explaining the error; if it fails again → 502
                                                              │
                                      /metrics (Prometheus) · JSON logs · x-request-id
```

| Folder | Contents |
|---|---|
| `app/` | FastAPI API, schema and guardrails, prompts, Ollama client and mock LLM, metrics |
| `scripts/descargar_boe.py` | downloads announcements from the BOE open-data API |
| `scripts/evaluar.py` | offline A/B evaluation and experiment logging |
| `data/` | 201 public announcements; 80 hand-labelled ([labelling guide](data/GUIA_ETIQUETADO.md), in Spanish) |
| `experimentos/experimentos.csv` | one row per experiment: date, commit, model, prompt and metrics |
| `tests/` | tests with a mock LLM (no GPU or Ollama needed) |

## Usage

Requirements: Python 3.12+ and [Ollama](https://ollama.com).

```bash
ollama pull hf.co/Qwen/Qwen2.5-3B-Instruct-GGUF:Q4_K_M
python -m venv .venv && .venv/Scripts/pip install -r requirements-dev.txt   # Linux/Mac: .venv/bin/pip
uvicorn app.main:app --port 8000          # interactive docs at http://localhost:8000/docs
```

```bash
curl -X POST localhost:8000/clasificar -H "Content-Type: application/json" \
  -d '{"texto": "Se han publicado las bases para proveer: Dos plazas de Peón de Limpieza de la plantilla de personal laboral fijo, por el sistema de concurso-oposición, en turno libre."}'
```

With Docker (uses the Ollama running on the host): `docker compose up --build`.

Variables: `OLLAMA_URL`, `OLLAMA_MODEL`, `PROMPT_VERSION` (v1 to v4; default v3) and `LOG_LEVEL`.

### Evaluation

```bash
python scripts/evaluar.py --config "hf.co/Qwen/Qwen2.5-3B-Instruct-GGUF:Q4_K_M:v3" \
                          --config "hf.co/Qwen/Qwen2.5-1.5B-Instruct-GGUF:Q4_K_M:v3"
```

Each `--config` is `model:prompt`. A row is added to `experimentos/experimentos.csv` and the predictions are
saved (including failed ones, with the guardrail error) in `experimentos/predicciones/`.

### Tests and lint

```bash
ruff check . && ruff format --check . && pytest
```

## Limitations

- 80 validation examples: enough to compare configurations, not to give a very precise figure. Some
  categories have only 2 or 3 examples.
- Prompts v2 and v3 were tuned by looking at errors on this same set: there is no separate test set.
- Only BOE announcements (section II.B, local government in Andalusia), which follow a very regular
  template. Texts from the provincial (BOP) or regional (BOJA) gazettes are longer and more varied.
- CPU-only execution (laptop with no GPU): latency is that of an i5-13420H, not of a server.
