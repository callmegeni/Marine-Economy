# models

算法建模模块：特征、训练、评估、预测、预警。

- 输入：`data/processed/monthly_features.csv`（含 fixture 时标注）
- 输出：预测 JSON（见 `contracts/model_contract.md`）、评估指标、模型产物
- 运行：见各子目录 README 与 `docs/tasks/S1/ALGORITHM.md`
- 规则：时间顺序切分，禁止泄漏；未校准结果标记 `is_demo=true`
