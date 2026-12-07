# database

MySQL 库表结构与迁移脚本。

- 输入：`database/schema/*.sql`
- 输出：`marine_economy` 库表
- 运行：`mysql -u <user> -p < database/schema/001_init.sql`
- 约定：表结构须与 `contracts/data_contract.md` 一致
