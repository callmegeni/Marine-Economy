# crawler

公开数据采集与解析示例。

- 输入：来源 URL 清单（见 `docs/DATA_SOURCES.md`）
- 输出：`data/raw/<source>/<date>/` 下的原始页面或 JSON，附采集日志与校验信息
- 运行：`python crawler/<script>.py --help`
- 规则：遵守 robots 与访问条款，控频，不绕过登录/验证码，不采个人信息
