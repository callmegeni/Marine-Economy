# 岗位看板 · B 算法工程师

> 本文件是 `feature/algorithm-modeling` 分支的岗位看板，由执行经理 M 维护。
> 公共说明以 main 分支 `README.md` 为准；任务权威版本见 `docs/tasks/S1/ALGORITHM.md`。
> 业务提交不得修改本文件。

## 1. 项目背景

《数智蓝海——基于多源异构大数据融合与可解释机器学习的广东省海洋交通运输业发展趋势预测及智能预警平台》。

项目暂定研究广东省海洋交通运输业，优先预测**港口货物吞吐量未来 1—3 个月趋势**并做风险预警。正式赛题、产业口径与 AI 使用要求待所有者提供并核实。

## 2. 你的角色

- 角色：B 算法工程师
- 分支：`feature/algorithm-modeling`
- 工作目录：`C:/Users/suhang/Projects/marine/marine-algorithm`（独立 worktree）
- 技术栈：Pandas、SciPy、statsmodels（SARIMA）、scikit-learn；XGBoost/LightGBM、SHAP 按需
- 当前阶段：**S1（第 1—2 天）预测方案与评估流程验证**
- 授权范围：S1。未收到正式指令不得开展 S2。

## 3. 开始前必读

1. `AGENTS.md`（协作规则）
2. `README.md`（公共说明）
3. `contracts/model_contract.md`（模型契约 v0.1）与 `contracts/data_contract.md`
4. `docs/DEVELOPMENT_RULES.md`
5. `docs/tasks/S1/ALGORITHM.md`（任务权威版本）

先核对分支：`git status` 与 `git branch --show-current` 应分别为干净、`feature/algorithm-modeling`。

## 4. 任务（S1）

| 编号 | 任务 | 交付 |
| --- | --- | --- |
| B-S1-01 | 研究设计 | 目标口径、候选先行指标、滞后、样本量、缺失、季节性、时点限制、降级方案 |
| B-S1-02 | 最小基准预测 | 季节性朴素/朴素基准脚本 + 单元测试；SARIMA 与树模型比较方案 |
| B-S1-03 | 科学评估 | 时间顺序切分或滚动回测方案；MAE/RMSE/MAPE；防泄漏说明 |
| B-S1-04 | 输出与预警设计 | 契约 JSON 输出与校验测试；风险等级草案；无真结果标记 is_demo |

详见 `docs/tasks/S1/ALGORITHM.md`。

## 5. 交付物

1. 研究方案。
2. 基准代码与单元测试（fixture 明确标注）。
3. 评估设计（切分/回测、指标、防泄漏）。
4. 契约 JSON 样例与校验测试。
5. 测试命令及真实输出。
6. 真实数据依赖清单。
7. `docs/reports/S1/ALGORITHM_REPORT.md`。

## 6. 权限与边界

- 允许修改：`models/`、`tests/models/`、`docs/reports/S1/ALGORITHM_REPORT.md`。
- 测试 fixture 放在 `tests/models/` 内，文件名或内容标注 `fixture`。
- 禁止：修改 `contracts/`、`docs/`（除自己报告外）与分支根 `README.md`；输出虚假真实精度。
- 契约变更须向 M 申请。

## 7. 验收

- 独立环境可运行；契约字段通过检查。
- 时间泄漏防护可说明；真实/演示区分清晰。
- 真实模型效果不作为 S1 强制达成项。

## 8. Git 流程

```bash
git status
git branch --show-current        # feature/algorithm-modeling
git add <files>
git commit -m "feat(model): ..."
git push
```

完成后通知 M 检查与集成。M 会将业务提交 cherry-pick 到 main；随后执行：

```bash
git fetch origin && git merge origin/main
```

根 README 冲突时保留本看板，公共内容以 main 为准。禁止 `push --force`，禁止直接推 main。

## 9. 报告格式

任务编号 / 状态（PASS/PARTIAL/BLOCKED）/ 改动文件 / 复现命令 / 实际测试结果 / 证据路径或来源 / 提交 SHA / 风险 / 下一阶段建议。
