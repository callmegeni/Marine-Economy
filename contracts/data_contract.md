# 数据契约 · data_contract v0.1

- 状态：草案（S1 冻结版，变更须经 M 审批）
- 生效日期：2026-12-07
- 编码：UTF-8（无 BOM）
- 日期：ISO 8601（`YYYY-MM-DD` / `YYYY-MM-DDTHH:MM:SS+08:00`）
- 月份：`YYYY-MM`
- 时区：统一 `Asia/Shanghai`
- 缺失值：保留空值（`NULL` / 空字符串），**禁止用 0 冒充缺失**
- 金额单位：人民币元（`CNY`）；如原始为万元，须在 `unit` 或元数据中显式标注并换算
- 版本：新增或修改字段 → 升次版本；破坏性变更 → 升主版本并通知三方

## 1. 企业表 `enterprise`

| 字段 | 类型 | 可空 | 主键/索引 | 说明 |
| --- | --- | --- | --- | --- |
| enterprise_id | string(64) | 否 | PK | 内部稳定 ID，建议 `ent_` + 哈希 |
| enterprise_name | string(255) | 否 | IDX | 企业名称（保留原始写法） |
| credit_code | string(32) | 是 | IDX | 统一社会信用代码；无则空 |
| province | string(32) | 否 | IDX | 省级行政区，规范为「广东省」等 |
| city | string(32) | 是 | IDX | 地级市；未知留空 |
| industry_category | string(64) | 否 | IDX | 按项目分类字典，如「水上货运」 |
| business_scope | text | 是 | — | 经营范围原文 |
| identification_method | string(32) | 否 | — | 识别方式：`keyword` / `registry` / `manual` |
| source_url | string(1024) | 否 | — | 可回溯的原始页面 URL |
| collected_at | datetime | 否 | — | 采集时间（ISO 8601，含时区） |

## 2. 经营活动表 `event`

| 字段 | 类型 | 可空 | 主键/索引 | 说明 |
| --- | --- | --- | --- | --- |
| event_id | string(64) | 否 | PK | 事件稳定 ID |
| enterprise_id | string(64) | 是 | IDX | 关联企业；无法关联时为空并说明 |
| event_type | string(32) | 否 | IDX | `tender` / `patent` / `recruitment` / `other` |
| event_date | date | 是 | IDX | 事件发生日期 |
| published_at | date | 是 | IDX | 公开发布日期（用于时点约束） |
| title | string(512) | 否 | — | 标题原文 |
| amount | decimal(18,2) | 是 | — | 金额；单位见 `currency`/元数据 |
| currency | string(8) | 是 | — | ISO 4217，如 `CNY` |
| source_url | string(1024) | 否 | — | 原始 URL |
| collected_at | datetime | 否 | — | 采集时间 |

## 3. 官方指标表 `indicator`

| 字段 | 类型 | 可空 | 主键/索引 | 说明 |
| --- | --- | --- | --- | --- |
| period | string(7) | 否 | PK1 | `YYYY-MM` |
| region | string(32) | 否 | PK2 | 统计区域，如「广东省」「广州市」 |
| indicator_code | string(64) | 否 | PK3 | 指标编码，如 `port_cargo_throughput` |
| indicator_name | string(128) | 否 | — | 中文名称 |
| value | decimal(18,4) | 是 | — | 数值；缺失为空 |
| unit | string(32) | 否 | — | 单位，如「万吨」「TEU」 |
| period_type | string(16) | 否 | — | `month`（当月）/ `cumulative`（累计） |
| published_at | date | 是 | — | 官方发布日期（时点约束依据） |
| source_url | string(1024) | 否 | — | 来源 URL |

**口径规则**

1. 累计值转当月值：同一年内相邻累计值差分；跨年、缺月或口径变更时**不得**盲目差分。
2. 不得混用：单港 / 全省；集装箱 / 货物吞吐量；内河 / 沿海。
3. 必须保留原始口径、修订记录与来源；修订后的值以最新发布为准并记录 `revision_note`（附属表或元数据）。

## 4. 建模交换表 `data/processed/monthly_features.csv`

主键：`period + region`

| 字段 | 类型 | 可空 | 说明 |
| --- | --- | --- | --- |
| period | string(7) | 否 | `YYYY-MM` |
| region | string(32) | 否 | 默认「广东省」 |
| target_cargo_throughput | decimal | 是 | 目标：港口货物吞吐量（当月值） |
| tender_count | integer | 是 | 招投标数量 |
| tender_amount | decimal | 是 | 招投标金额（元） |
| patent_count | integer | 是 | 专利数量 |
| recruitment_count | integer | 是 | 招聘岗位/公告数量 |
| enterprise_count | integer | 是 | 涉海企业存量/新增（须注明口径） |

要求：

- 特征是否可用按 S1 实测决定；未验证的特征列可保留但须在字段字典中标记 `status: unverified`。
- 空值保留为空，禁止填 0。
- 必须配套字段字典与元数据：`data/processed/monthly_features.schema.json` + `*.meta.json`，包含每个字段的来源、单位、更新频率、`published_at` 可用时点。
- 预测时点只能使用当时已公开的信息；**禁止使用未来数据或修订后的未来值**。

## 5. 元数据与溯源

每个数据集交付时须提供：

```json
{
  "dataset": "monthly_features",
  "version": "0.1.0",
  "generated_at": "2026-12-07T18:00:00+08:00",
  "sources": [{"name": "广东省统计局", "url": "https://stats.gd.gov.cn/...", "accessed_at": "2026-12-07T17:00:00+08:00"}],
  "fields": {"target_cargo_throughput": {"unit": "万吨", "status": "verified", "source": "..."}},
  "known_issues": ["2024-02 缺失，原因未知"],
  "is_demo": false
}
```

## 6. 变更记录

| 版本 | 日期 | 变更 | 审批 |
| --- | --- | --- | --- |
| 0.1 | 2026-12-07 | 初版 | M |
