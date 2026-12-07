# spark_etl

数据清洗、去重、口径统一与特征加工。

- 输入：`data/raw/` 原始数据
- 输出：`data/interim/`、`data/processed/monthly_features.csv`
- 运行：`python spark_etl/<job>.py`（本地 Pandas 等价流程见脚本说明）
- 说明：PySpark 为按需依赖；环境缺失时记录并采用本地等价流程
