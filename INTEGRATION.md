# INTEGRATION - metamorph-eval-service -> skill 改动的 A/B 评测服务

来源: linuslin-cto/metamorph-eval-service (Python, FastAPI, Apache-2.0)

## 是什么
与 Harness² 对齐的独立评测服务：`POST /v1/eval/runs` 跑离线 Demo 记分卡，`GET/PUT /v1/tables/main` 存主表，
`POST /v1/campaign/ds` 调 DeepSeek 判分跑 campaign，`/v1/scorecards/{id}` 取记分卡。
环境变量 `DEEPSEEK_API_KEY` / `OPENAI_API_KEY`；默认 `127.0.0.1:8787`。

## 和 Neo 现有工作的结合点
- Neo 的习惯是「候选方案全部安装实测 A/B 对比」。这个服务可以直接当评测底座：把新旧两版 SKILL.md / 配词规则
  喂进去，跑分、出表、留证据。
- 它本身独立进程，不影响现有 skill。
