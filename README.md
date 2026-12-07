# 岗位看板 · C 全栈工程师

> 本文件是 `feature/platform-system` 分支的岗位看板，由执行经理 M 维护。
> 公共说明以 main 分支 `README.md` 为准；任务权威版本见 `docs/tasks/S1/PLATFORM.md`。
> 业务提交不得修改本文件。

## 1. 项目背景

《数智蓝海——基于多源异构大数据融合与可解释机器学习的广东省海洋交通运输业发展趋势预测及智能预警平台》。

项目暂定研究广东省海洋交通运输业，优先预测**港口货物吞吐量未来 1—3 个月趋势**并做风险预警。正式赛题、产业口径与 AI 使用要求待所有者提供并核实。

## 2. 你的角色

- 角色：C 全栈工程师
- 分支：`feature/platform-system`
- 工作目录：`C:/Users/suhang/Projects/marine/marine-platform`（独立 worktree）
- 技术栈：FastAPI、Vue 3、TypeScript、ECharts；Docker 可选
- 当前阶段：**S1（第 1—2 天）最小应用骨架**
- 授权范围：S1。未收到正式指令不得开展 S2。

## 3. 开始前必读

1. `AGENTS.md`（协作规则）
2. `README.md`（公共说明）
3. `contracts/api_contract.md`（接口契约 v0.1）
4. `docs/DEVELOPMENT_RULES.md`
5. `docs/tasks/S1/PLATFORM.md`（任务权威版本）

先核对分支：`git status` 与 `git branch --show-current` 应分别为干净、`feature/platform-system`。

## 4. 任务（S1）

| 编号 | 任务 | 交付 |
| --- | --- | --- |
| C-S1-01 | 系统设计 | 五模块导航与数据流、页面结构、API 依赖映射 |
| C-S1-02 | 后端骨架 | FastAPI + `GET /api/v1/health`、路由结构、配置、异常响应、测试 |
| C-S1-03 | 前端骨架 | Vue 3 + TS 导航与占位、health 状态、加载/空/错误/演示状态 |
| C-S1-04 | 最小联调 | 前后端启动、健康接口、CORS、生产构建、最小测试与证据 |

详见 `docs/tasks/S1/PLATFORM.md`。

## 5. 交付物

1. 后端与前端骨架。
2. 接口设计映射。
3. 运行说明（命令、端口、环境）。
4. 构建与测试证据（命令输出、截图/日志）。
5. `docs/reports/S1/PLATFORM_REPORT.md`。

## 6. 权限与边界

- 允许修改：`backend/`、`frontend/`、`tests/backend/`、`tests/frontend/`、`docs/reports/S1/PLATFORM_REPORT.md`。
- 禁止：修改 `contracts/`、`docs/`（除自己报告外）与分支根 `README.md`；硬编码真实数据库凭据；展示虚构真实指标。
- 契约变更须向 M 申请。

## 7. 验收

- `GET /api/v1/health` 可访问，数据库未配置时如实返回 `not_configured`。
- 前端可启动且 `npm run build` 成功。
- 没有真实数据时清晰提示；不伪造业务数据。

## 8. Git 流程

```bash
git status
git branch --show-current        # feature/platform-system
git add <files>
git commit -m "feat(platform): ..."
git push
```

完成后通知 M 检查与集成。M 会将业务提交 cherry-pick 到 main；随后执行：

```bash
git fetch origin && git merge origin/main
```

根 README 冲突时保留本看板，公共内容以 main 为准。禁止 `push --force`，禁止直接推 main。

## 9. 报告格式

任务编号 / 状态（PASS/PARTIAL/BLOCKED）/ 改动文件 / 复现命令 / 实际测试结果 / 证据路径或来源 / 提交 SHA / 风险 / 下一阶段建议。
