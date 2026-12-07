# 系统架构 · ARCHITECTURE

## 1. 分层

```
数据层：采集(crawler) → 原始(raw) → 清洗(interim) → Spark ETL → 加工(processed) → MySQL
算法层：特征(features) → 训练(training) → 评估(evaluation) → 预测(forecasting) → 预警(warning)
应用层：FastAPI(backend) → REST /api/v1 → Vue 3 + ECharts(frontend)
```

## 2. 数据流

1. 采集器按来源清单抓取官方指标与企业活动数据，落 `data/raw/`（不入库）。
2. PySpark/脚本完成字段校验、去重、口径统一，产出 `data/interim/`。
3. 聚合为 `data/processed/monthly_features.csv`（主键 `period+region`），写入 MySQL。
4. 模型读取特征，按时间切分训练/验证/测试，产出预测 JSON 与评估指标。
5. 后端读取数据库与模型产物，按契约返回；前端渲染并标注 `is_demo`。

## 3. 技术选型

| 层 | 选型 | 理由 |
| --- | --- | --- |
| 采集 | Requests / BeautifulSoup；Scrapy 按需 | 轻量、可控频 |
| 计算 | Pandas；PySpark 按需 | 本地优先，保留扩展 |
| 存储 | MySQL 8；HDFS 按需 | 结构化查询，环境已有 |
| 建模 | statsmodels、scikit-learn；XGBoost/LightGBM 按需 | 基准可解释，树模型可比较 |
| 服务 | FastAPI + Pydantic | 类型化、自动文档 |
| 前端 | Vue 3 + TypeScript + ECharts | 生态成熟、图表能力强 |

## 4. 模块边界

- A 只产出数据与数据服务（`crawler/` `spark_etl/` `database/` `data/`）。
- B 只消费 `monthly_features` 与模型契约，产出 `models/` 与预测 JSON。
- C 只消费 API 契约，产出 `backend/` `frontend/`。
- 跨边界修改须经 M 审批契约变更。

## 5. 关键设计决策

1. **契约先行**：数据/模型/接口三份契约在开发前冻结（v0.1）。
2. **时点正确**：所有特征带 `published_at`，预测只使用当时可见信息。
3. **空值即空值**：不以 0 填充，避免误导模型与图表。
4. **演示隔离**：`is_demo` 贯穿数据、模型、接口与前端。
5. **口径单一**：全省货物吞吐量与单港、集装箱严格区分。

## 6. 部署（S1 最低要求）

- 本地：Python venv + Node；后端 `uvicorn`，前端 `vite`。
- 生产构建：`npm run build` 成功即可，不要求容器化。
- 配置：`.env` 注入，仓库仅保留 `.env.example`。
