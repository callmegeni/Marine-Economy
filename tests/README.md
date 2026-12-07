# tests

分层测试。

- `tests/data`：采集/ETL 校验与去重
- `tests/models`：特征、基准、契约、防泄漏
- `tests/backend`：健康接口与异常响应
- `tests/frontend`：组件与接口状态
- 运行：`python -m pytest tests -q`
- 约定：fixture 必须标注来源与用途
