# backend

FastAPI 服务。

- 输入：MySQL/模型产物（S1 可未配置）
- 输出：`/api/v1/*` JSON（见 `contracts/api_contract.md`）
- 运行：`uvicorn app.main:app --reload --port 8000`
- S1 要求：`GET /api/v1/health` 可用
