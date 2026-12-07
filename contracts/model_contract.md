# 模型契约 · model_contract v0.1

- 状态：草案（S1 冻结版，变更须经 M 审批）
- 编码：UTF-8；日期 ISO 8601；月份 `YYYY-MM`

## 1. 预测输出 JSON

```json
{
  "model_name": "seasonal_naive",
  "model_version": "0.1.0",
  "training_end": "2026-09",
  "forecast_origin": "2026-10",
  "forecast_period": "2026-11",
  "predicted_value": 12345.6,
  "lower_bound": null,
  "upper_bound": null,
  "unit": "万吨",
  "risk_level": "unknown",
  "risk_reason": "区间与阈值未经标定",
  "generated_at": "2026-12-07T18:00:00+08:00",
  "is_demo": true
}
```

| 字段 | 类型 | 可空 | 说明 |
| --- | --- | --- | --- |
| model_name | string | 否 | 模型标识，如 `seasonal_naive` |
| model_version | string | 否 | 语义化版本 |
| training_end | string(7) | 否 | 训练数据最后月份 |
| forecast_origin | string(7) | 否 | 预测起点（可用信息截止月） |
| forecast_period | string(7) | 否 | 被预测月份 |
| predicted_value | number | 否 | 预测值 |
| lower_bound | number | 是 | 区间下界；无可靠区间时为 `null` |
| upper_bound | number | 是 | 区间上界；无可靠区间时为 `null` |
| unit | string | 否 | 与训练目标一致 |
| risk_level | string | 否 | `low` / `medium` / `high` / `unknown` |
| risk_reason | string | 否 | 触发原因；`unknown` 时说明依据不足 |
| generated_at | datetime | 否 | 生成时间（含时区） |
| is_demo | boolean | 否 | `true` 表示演示/未校准结果 |

**约束**

1. 无可靠区间时 `lower_bound`/`upper_bound` 必须为 `null`，不得编造。
2. 无足够依据时 `risk_level` 必须为 `unknown`。
3. 阈值只能在训练/验证期标定，禁止用测试期或全样本标定。
4. `is_demo=true` 的结果不得进入生产或对外宣称真实精度。

## 2. 评估输出

```json
{
  "model_name": "seasonal_naive",
  "model_version": "0.1.0",
  "split": {"train": ["2019-01", "2024-12"], "valid": ["2025-01", "2025-06"], "test": ["2025-07", "2025-12"]},
  "n_train": 72,
  "n_valid": 6,
  "n_test": 6,
  "metrics": {"mae": 123.4, "rmse": 180.2, "mape": 0.031},
  "runtime_seconds": 0.42,
  "is_demo": false
}
```

| 字段 | 说明 |
| --- | --- |
| split | 时间顺序切分区间，禁止随机切分时间序列 |
| n_* | 各集合样本数 |
| metrics | MAE、RMSE；MAPE 仅在分母适用（非零且量级合理）时报告 |
| runtime_seconds | 运行耗时 |

## 3. 风险等级定义（草案）

| 等级 | 含义 | 触发草案 |
| --- | --- | --- |
| low | 预测趋势平稳或向好 | 预测值高于基线且置信区间不跨越预警阈值 |
| medium | 存在下行压力 | 预测值低于基线但未跌破阈值 |
| high | 显著下行风险 | 预测值或区间下界跌破阈值 |
| unknown | 依据不足 | 数据/区间/阈值未校准 |

> 阈值数值必须在有真实训练/验证数据后另行确定并记录于 `docs/DECISIONS.md`。

## 4. 变更记录

| 版本 | 日期 | 变更 | 审批 |
| --- | --- | --- | --- |
| 0.1 | 2026-12-07 | 初版 | M |
