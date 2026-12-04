# FNIDO P1-2 · SQLite 外键执行核验与修订记录

日期：2026-12-05
状态：隔离候选修订；未合入 GitHub 产品源码；未部署；未触碰正式数据库。

## 1. 发现

原恢复候选的 `backend/db.py:get_conn()` 创建 SQLite 连接后没有执行 `PRAGMA foreign_keys=ON`。SQLite 外键约束是连接级开关，默认关闭。因此虽然 `memory_context_links`、`memory_projects` 声明了 `ON DELETE CASCADE`，原连接实际不执行级联，也不拒绝孤儿引用。

## 2. 修订

每次 `get_conn()` 创建连接后立即执行 `PRAGMA foreign_keys = ON`。

新增 `tests/test_sqlite_foreign_keys.py` 三项数据库级断言：
1. 新连接 `PRAGMA foreign_keys` 返回 1。
2. 删除测试锚点后，其 `memory_context_links` 关系记录级联清除。
3. 插入不存在的 memory 外键引用被 SQLite 拒绝。

统一验收入口增加该测试脚本。README 同步更正旧的“按共同项目扩展”描述，明确项目归属只用于整理，召回扩展依赖用户明确建立的记忆关联。

## 3. 回归证据

修订前新测试：0/3 PASS。外键开关读数为 0；删除记忆后关联残留 1 条；孤儿关联插入被意外接受。

修订后：3/3 PASS。外键开关读数为 1；删除记忆后关联残留 0 条；孤儿关联插入被拒绝。

完整统一验收：8/8 脚本通过，0 失败；Python compileall 通过；所有前端 JS `node --check` 通过。测试使用合成数据和临时 SQLite 数据库。

## 4. 边界与后续

- 这是恢复候选的隔离补丁，不是 GitHub 正式产品源码。
- 未修改 `main` 或 `feature/mvp-t0`，未合并 PR，未部署。
- 未执行正式数据库迁移或清理既有数据库中的潜在孤儿行；启用约束不会自动修复历史脏数据。
- 正式十表 FN-DATA-001 V1.1、写入前用户确认、身份/授权边界、永久删除仍是独立阻断项。
- 正式导入前，需要对实际旧库做只读 `PRAGMA foreign_key_check` 审计；审计结果经 leader 审核后再决定迁移策略。
