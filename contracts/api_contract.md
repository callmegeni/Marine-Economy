# 接口契约 · api_contract v0.1

- 前缀：`/api/v1`
- 编码：UTF-8；`Content-Type: application/json; charset=utf-8`
- 时间：ISO 8601；月份 `YYYY-MM`
- S1 仅要求实现 `GET /api/v1/health`，其余为草案，不得返回伪造业务数据。

## 1. 统一响应

成功：

```json
{
  "code": 0,
  "message": "ok",
  "data": {},
  "meta": {"request_id": "req_xxx", "generated_at": "2026-12-07T18:00:00+08:00", "is_demo": false}
}
```

错误：

```json
{
  "code": 40001,
  "message": "invalid parameter: region",
  "data": null,
  "meta": {"request_id": "req_xxx", "generated_at": "...", "is_demo": false}
}
```

空数据：`data` 为 `[]` 或 `null`，`meta.empty=true`，`message` 说明原因；HTTP 仍为 200（除非为错误）。

## 2. 接口清单

| 方法 | 路径 | 说明 | S1 状态 |
| --- | --- | --- | --- |
| GET | /api/v1/health | 服务状态与版本 | 必须实现 |
| GET | /api/v1/overview | 产业总览（KPI、趋势） | 草案 |
| GET | /api/v1/enterprises | 企业列表/画像 | 草案 |
| GET | /api/v1/indicators | 官方指标序列 | 草案 |
| GET | /api/v1/features | 建模特征 | 草案 |
| GET | /api/v1/forecasts | 预测结果 | 草案 |
| GET | /api/v1/warnings | 风险预警 | 草案 |
| GET | /api/v1/model-metrics | 模型评估指标 | 草案 |

## 3. health

`GET /api/v1/health`

```json
{
  "code": 0,
  "message": "ok",
  "data": {
    "status": "ok",
    "service": "marine-economy-api",
    "version": "0.1.0",
    "environment": "local",
    "time": "2026-12-07T18:00:00+08:00",
    "dependencies": {"database": "not_configured"}
  },
  "meta": {"is_demo": false}
}
```

- 不得因数据库未配置而返回 500；应如实报告 `not_configured`。
- 不得暴露凭据、内网地址或堆栈。

## 4. 通用参数约定

| 参数 | 说明 |
| --- | --- |
| region | 默认 `广东省`；须在响应中回显 |
| start / end | `YYYY-MM`，闭区间 |
| page / page_size | 默认 1 / 20，`page_size` 上限 200 |
| is_demo | 响应 `meta` 中标识；`true` 时前端必须显著提示 |

## 5. 累计值与时点

- 返回累计口径数据时必须带 `period_type=cumulative`，前端不得直接与当月值混绘。
- 预测类接口必须带 `forecast_origin` 与 `is_demo`，并保证只使用预测时点前已公开的数据。

## 6. 变更记录

| 版本 | 日期 | 变更 | 审批 |
| --- | --- | --- | --- |
| 0.1 | 2026-12-07 | 初版 | M |
