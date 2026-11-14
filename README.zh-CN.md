# Metamorph 评测服务

对齐 [Harness²](https://arxiv.org/abs/2610.14224) §2–§3 的独立 Python 评测服务，与 [Metamorph](https://github.com/linuslin-cto/Metamorph) Java CLI **进程 / 依赖 / runs 分离**。

## 启动

```bash
python -m venv .venv
.venv\Scripts\activate
pip install -e ".[dev]"
pytest -q
copy .env.example .env
uvicorn app.main:app --host 127.0.0.1 --port 8787
```

DeepSeek 百轮战役：`python scripts/run_ds_campaign.py --target 100`
