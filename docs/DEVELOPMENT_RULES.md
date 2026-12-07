# 开发规范 · DEVELOPMENT_RULES

## 1. 分支模型

| 分支 | 用途 | 维护者 |
| --- | --- | --- |
| `main` | 集成分支，始终保持可运行 | M |
| `feature/data-engineering` | 数据工程 | A |
| `feature/algorithm-modeling` | 算法建模 | B |
| `feature/platform-system` | 全栈平台 | C |

- 不设 `develop`；长期分支只有以上四个。
- 每个分支使用独立 worktree/克隆目录，**禁止在共享目录切换分支**。
- 分支根 `README.md` 为岗位看板，仅 M 维护；业务提交不得包含该文件。

## 2. 提交与集成

1. 开发者在小步提交，信息遵循 `AGENTS.md` 的格式。
2. 完成后推送自己的分支，并通知 M。
3. M 按任务挑选业务提交 `cherry-pick` 到 main（排除 README 管理提交）。
4. M 在 main 复跑测试，通过后推送；记录原提交与集成提交 SHA。
5. 冲突时停止并人工核对，禁止覆盖。

## 3. 同步

合并后开发者：

```bash
git fetch origin
git merge origin/main
# 如根 README 冲突：保留岗位看板，公共内容以 main 为准
git push
```

禁止 `push --force`、禁止改写已推送历史。

## 4. 代码规范

- Python：PEP 8，函数与模块有 docstring；路径使用 `pathlib`；配置从环境读取。
- 类型：公共函数标注类型；数据帧列名与契约一致。
- 前端：Vue 3 `<script setup lang="ts">`；接口类型与 `api_contract` 对齐。
- 测试：pytest / vitest；命名 `test_*.py` / `*.spec.ts`。
- 禁止硬编码本机绝对路径、凭据、端口以外的环境假设。

## 5. 数据规范

- 原始数据不入库；样例与 fixture 必须标注 `synthetic` / `fixture`。
- 禁止 0 填充缺失；禁止混用累计/当月、全省/单港、集装箱/货物。
- 每个数据集附元数据（来源、单位、发布时点、已知问题）。

## 6. 测试与证据

- 每项交付附复现命令与实际输出。
- 未运行的测试不得写成通过；无法运行时写 `BLOCKED` 及原因。
- 截图/日志存放在 `docs/reports/S1/` 或模块 `evidence/` 下。

## 7. 安全与合规

- 不提交 `.env`、密钥、Cookie、个人数据。
- 采集遵守 robots、访问控制与频率限制；不绕过登录/验证码。
- 依赖按模块维护；公共依赖由 M 汇总，避免全局破坏性安装。

## 8. 评审清单（M 使用）

- [ ] 改动是否在授权目录内
- [ ] 是否包含密钥/未授权文件/大文件
- [ ] 是否覆盖 main 的 README 或公共文档
- [ ] 契约字段是否一致
- [ ] 测试是否真实运行并通过
- [ ] 是否有伪造数据/精度/来源
- [ ] 是否标注 `is_demo` / `fixture`
