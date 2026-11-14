# Metamorph Eval Service

Standalone **Python** evaluation service aligned with [Harness²](https://arxiv.org/abs/2610.14224) §2–§3.

Independent from the [Metamorph](https://github.com/linuslin-cto/Metamorph) Java CLI — separate process, deps, and `runs/`.

## What it measures

| Paper item | Service |
|---|---|
| Propose–Probe–Compose / R=4k P=3k / dual modes | `POST /v1/eval/runs` offline Demo scorecard |
| Base → evolved lift, Library, Judge→Report | scorecard dimensions |
| WB / JB / LAB LiveLLM main tables | `GET/PUT /v1/tables/main` + JSONL import |
| DeepSeek paper-alignment campaigns | `POST /v1/campaign/ds` |

## Quick start

```bash
python -m venv .venv
# Windows: .venv\Scripts\activate
source .venv/bin/activate
pip install -e ".[dev]"
pytest -q
cp .env.example .env   # set DEEPSEEK_API_KEY / OPENAI_* for DS campaigns
uvicorn app.main:app --host 127.0.0.1 --port 8787
```

### Docker

```bash
docker build -t metamorph-eval .
docker run --rm -p 8787:8787 -v "%cd%/runs:/data/runs" metamorph-eval
# or: docker compose up --build
```

## API

- `GET /health` · `GET /v1/protocol`
- `POST /v1/eval/runs` — `{"k":1,"sync":true}`
- `GET/PUT /v1/tables/main` · `?format=md`
- `GET /v1/tables/main/completeness`
- `POST /v1/tables/main/export`
- `POST /v1/import/livellm` — path / JSON / JSONL (per-`seed` → mean±SD)
- `POST /v1/sync/docs`
- `POST /v1/campaign/ds` — DeepSeek-judged framework loops
- `GET /v1/scorecards/{id}`

### CLI

```bash
python scripts/sync_main_table.py --demo --import tests/fixtures/livellm_sample.jsonl
python scripts/run_ds_campaign.py --target 100
```

## Env

| Variable | Default |
|---|---|
| `METAMORPH_EVAL_HOST` | `127.0.0.1` |
| `METAMORPH_EVAL_PORT` | `8787` |
| `METAMORPH_EVAL_WORK` | `runs/eval-service` |
| `METAMORPH_EVAL_DOCS` | `docs/MAIN_TABLE.md` |
| `DEEPSEEK_API_KEY` / `OPENAI_API_KEY` | (required for DS campaigns) |
| `OPENAI_BASE_URL` | `https://api.deepseek.com` |
| `METAMORPH_IMPROVER_MODEL` | `deepseek-chat` |

## License

Apache-2.0 (same as Metamorph).
