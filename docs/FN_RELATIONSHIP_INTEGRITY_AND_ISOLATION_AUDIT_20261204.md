# FN-SQL-001 V1.1 关系完整性与隔离缺陷审查

- 文档编号：FN-REL-AUDIT-001
- 版本：DRAFT-2026-12-04-01
- 状态：静态审查 / 未批准 / 未执行
- 范围：仅审查已恢复的 FN-SQL-001 V1.1 实施稿 DDL 与触发器；不代表对正式数据库或运行服务的审计。

## 1. 结论摘要

当前实施稿不能作为已验证的多用户隔离数据库方案。它定义了五个用户归属触发器，但均为 `BEFORE INSERT`；没有对应的 `BEFORE UPDATE` 保护。并且多个外键只验证目标 ID 存在，不验证目标记录与当前记录属于同一 user_id。

**风险判断：在修复并完成独立 SQLite 回归前，不应批准十表 DDL，也不应进行数据迁移或承载真实多用户数据。**

## 2. 发现清单

| ID | 严重度 | 发现 | 影响 | 标签 |
|---|---|---|---|---|
| REL-01 | Critical | 五个隔离触发器均只在 INSERT 触发 | 更新 user_id 或关系 ID 后可破坏归属一致性 | SQL_DERIVED |
| REL-02 | High | memories.source_id 仅 FK 到 sources.source_id | 可将用户 A 的记忆关联到用户 B 的来源 | SQL_DERIVED |
| REL-03 | High | memory_revisions.source_id 仅 FK 到 sources.source_id | 版本历史可引用其他用户的来源 | SQL_DERIVED |
| REL-04 | High | outcomes.source_id 仅 FK 到 sources.source_id | 决策结果可引用其他用户的来源 | SQL_DERIVED |
| REL-05 | High | evidence.source_id 仅 FK 到 sources.source_id | 证据可引用其他用户的来源 | SQL_DERIVED |
| REL-06 | High | memories.superseded_by 仅 FK 到 memories.memory_id | 记忆可指向其他用户的记忆，形成跨用户替代链 | SQL_DERIVED |
| REL-07 | High | memory_sources 与 decision_memories 仅有各自 ID 的单列外键及 INSERT 触发器 | UPDATE 可改成跨用户组合；当前外键不表达复合用户归属 | SQL_DERIVED |
| REL-08 | High | 两个多对多表的外键使用 ON DELETE CASCADE | 删除端点会级联删除关系行，可能与保留审计/删除痕迹目标冲突 | SQL_DERIVED + LEADER_DECISION |
| REL-09 | Medium | access_logs.retrieved_memory_ids / retrieved_decision_ids 是 TEXT JSON 注释字段 | 数据库无法验证 JSON 语法、ID 存在性、用户归属及引用时刻 | SQL_DERIVED |
| REL-10 | Medium | revision、outcome、evidence 的 user_id 与父对象用户归属依赖触发器 | 触发器缺 UPDATE，且缺少复合 FK 兜底 | SQL_DERIVED |
| REL-11 | Medium | parent 表未为 (id,user_id) 提供统一复合唯一键供子表复合 FK 使用 | 无法用复合 FK 原生表达同用户引用；当前设计过度依赖触发器 | SQL_DERIVED |

## 3. 逐项证据与风险解释

### REL-01：INSERT-only 触发器

实施稿的五个触发器分别为：
- `trg_memory_revisions_user_isolation`
- `trg_evidence_user_isolation`
- `trg_outcomes_user_isolation`
- `trg_memory_sources_user_isolation`
- `trg_decision_memories_user_isolation`

均声明为 `BEFORE INSERT`。没有同等的 `BEFORE UPDATE` 触发器。应逐一测试修改子表 `user_id`、`memory_id`、`decision_id`、`source_id` 后是否能跨用户引用。还应测试父表 user_id 变更对既有子记录的影响。当前稿没有定义不可变 owner key 约束。

### REL-02 至 REL-06：单列外键不等于同用户外键

以下关系仅验证目标主键存在：
- `memories.source_id -> sources.source_id`
- `memory_revisions.source_id -> sources.source_id`
- `outcomes.source_id -> sources.source_id`
- `evidence.source_id -> sources.source_id`
- `memories.superseded_by -> memories.memory_id`

这些 FK 不包含 `user_id`，也没有对应的来源/替代目标用户一致性触发器。因此“目标 ID 存在”不能推出“目标属于同一用户”。尤其 REL-02、REL-03、REL-04、REL-05 都是来源追溯路径，应按同一 user_id 强制约束。

### REL-07：多对多关系表

`memory_sources` 和 `decision_memories` 的触发器仅在 INSERT 检查两端 user_id。UPDATE 修改关系端点或冗余 user_id 时没有数据库级保护。两表也没有对父表的复合外键，故不能仅凭单列 FK 得出跨用户关系安全。

### REL-08：CASCADE 与审计保留冲突

两个关联表的端点 FK 使用 `ON DELETE CASCADE`。若未来某种删除流程物理删除 memory 或 decision，关联行会自动消失。是否允许删除关系痕迹必须由产品删除政策决定；不能一边声称保留审计结构，一边不评估级联路径。此项不是简单判定 CASCADE 一定错误，而是现有政策未定义，需 K-2 统一决策。

### REL-09：JSON 引用不是外键

`access_logs.retrieved_memory_ids` 与 `retrieved_decision_ids` 只是 TEXT 字段，注释称其为 JSON 数组。它们不具备 JSON 格式校验、元素 ID 存在性、user_id 一致性和删除后的语义。需要决定是保留快照型日志，还是改为规范化日志关联表；两种方式的审计、隐私和删除属性不同。

## 4. 建议的修订方向（均为 PRODUCT_PROPOSAL，未批准）

1. 对每个具备 `user_id` 的实体表，评估增加 `UNIQUE(entity_id, user_id)`，使子表可以使用复合外键表达同用户关系。
2. 对所有关系更新增加 INSERT/UPDATE 双向保护；包括父表 owner key 的不可变策略。触发器应在 NULL、缺失父记录、用户切换、关系端点切换等边界上测试。
3. 对 source 引用与 superseded_by 引用增加同用户约束；不能只修五个现有触发器。
4. 对多对多表决定是否保留关系行审计；在 K-2 明确前，不应将 CASCADE 视为已批准删除语义。
5. 对 access_logs 的 JSON 字段，明确其为不可校验快照还是改为规范化关联；如果保留 JSON，至少定义 JSON_VALID、元素类型、用户归属校验与删除后处理。
6. 为每条关系建立一组正向/反向测试：同用户成功、跨用户 INSERT 拒绝、跨用户 UPDATE 拒绝、父记录 owner 变更拒绝、删除行为符合政策。

## 5. 必须补充的隔离回归矩阵

| 测试组 | 操作 | 预期 |
|---|---|---|
| A | user A 的 memory 引用 user B 的 source | 拒绝 |
| B | 已合法插入后，把 source_id 更新为 user B 的 source | 拒绝 |
| C | user A 的 revision 引用 user B 的 source | 拒绝 |
| D | 已合法插入后，把 revision.source_id 更新为 user B 的 source | 拒绝 |
| E | user A 的 outcome 引用 user B 的 source | 拒绝 |
| F | user A 的 evidence 引用 user B 的 source | 拒绝 |
| G | user A 的 memory.superseded_by 指向 user B 的 memory | 拒绝 |
| H | memory_sources 插入跨用户组合 | 拒绝 |
| I | memory_sources 更新为跨用户组合 | 拒绝 |
| J | decision_memories 插入/更新跨用户组合 | 拒绝 |
| K | 子记录 user_id 更新为另一用户 | 拒绝 |
| L | 父记录 user_id 更新但已有子记录 | 拒绝或按明确批准策略安全处理 |
| M | access_logs 写入非法 JSON / 不存在 ID / 跨用户 ID | 按明确日志模型拒绝或安全记录 |
| N | 删除 memory/decision/source 时观察所有关联和审计行 | 与获批 K-2 策略完全一致 |

## 6. 状态与禁止事项

- 本文为静态审查，不是运行时测试报告。
- 未执行原始 DDL。
- 未运行上述矩阵。
- 未修改正式数据库或应用代码。
- 未批准任何 FK、触发器、CASCADE、删除或 JSON 日志策略。
- K-1/K-2/K-3 继续保持未决。
- PR #7 保持 Draft，不合并。

**审查结论：FN-SQL-001 V1.1 目前存在明确的关系完整性与多用户隔离缺口。下一阶段应先形成关系约束修订稿和隔离回归测试规格，再考虑任何迁移工作。**
