# models/warning

风险等级与触发逻辑。

- 输入：预测值与区间
- 输出：`low/medium/high/unknown` + 原因
- 约束：阈值仅在训练/验证期标定
