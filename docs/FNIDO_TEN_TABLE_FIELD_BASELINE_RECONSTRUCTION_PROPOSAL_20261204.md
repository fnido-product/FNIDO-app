# FNIDO 十表字段基线重建提案

> **暂缓项清单（UNRESOLVED，2026-12-07 补，按 FNIDO-DECISION-001）**
> 本提案中以下内容**均属暂缓项，未获批准，不得作为已定口径引用**：
> 1. **retention / 保留期任何具体数值**（含备份清除周期）—— 待 leader 另行拍板；文中出现的数值一律视为讨论值，标 UNRESOLVED。
> 2. **跨用户共享来源归属规则** —— V1 不支持跨用户共享，本项暂缓设计。
> 3. **删除冷静期时长** —— 待 leader 另行拍板。
> 4. **多用户字段（user_id 等）** —— 仅作数据完整性约束设计，不构成 V1 多租户承诺（见 FNIDO-DECISION-001 第 1 条）。
> 本提案标题已注明 "new proposal, not FN-DATA-001"，方向正确；本清单只补边界，不改变提案性质。


- 文档编号：FN-DATA-RECON-001
- 版本：DRAFT-2026-12-04-01
- 状态：**新提案 / 未批准 / 不可执行**
- 目的：在原始 FN-DATA-001 V1.1 数据字典未恢复的情况下，基于可核验材料重建字段讨论基线。
- 重要声明：**本文件不是 FN-DATA-001 V1.1 原件，不得回填或改称为原件。**本文件不构成数据库设计批准、DDL、迁移脚本或发布授权。

## 0. 证据标签

| 标签 | 含义 | 使用规则 |
|---|---|---|
| `SOURCE_SUPPORTED` | 由实际读取的 2026-11-28 四表源码直接支持 | 只用于四表当前实现字段/行为 |
| `SQL_DERIVED` | 只在 FN-SQL-001 V1.1 实施稿 DDL 中出现 | 证明该实施稿提出过，不证明它就是 FN-DATA-001 原始字典 |
| `PRODUCT_PROPOSAL` | 为满足 FNIDO 产品原则提出的新建议 | 需要评审，不得伪装成历史决定 |
| `LEADER_DECISION` | 涉及隐私、删除、账户、关系语义或兼容策略，必须由 leader 决定 | 未决定前不得固化约束/迁移 |
| `UNRESOLVED` | 现有证据不足或存在冲突 | 保持空缺，不推测填充 |

## 1. 本次实际读取的材料与边界

### 1.1 四表当前实现（SOURCE_SUPPORTED）

从 2026-11-28 交付包恢复的 `FNIDO_MVP_源文件包_20261128.tar.gz` 内实际读取 `backend/db.py`，并交叉读取 P1-6 独立验收候选包中的 `FNIDO/backend/db.py`。当前 SQLite 初始化函数创建四张业务表：

1. `memories`：`id INTEGER PRIMARY KEY AUTOINCREMENT`、`content TEXT NOT NULL`、`category TEXT NOT NULL DEFAULT '其他'`、`source TEXT DEFAULT ''`、`confidence INTEGER DEFAULT 70`、`tags TEXT DEFAULT ''`、`status TEXT DEFAULT 'active'`、`version INTEGER DEFAULT 1`、`created_at TEXT NOT NULL`、`updated_at TEXT NOT NULL`。
2. `context_generations`：`id INTEGER PRIMARY KEY AUTOINCREMENT`、`task_text TEXT NOT NULL`、`generated_context TEXT NOT NULL`、`memory_ids TEXT DEFAULT ''`、`created_at TEXT NOT NULL`。
3. `settings`：`key TEXT PRIMARY KEY`、`value TEXT DEFAULT ''`。
4. `memory_versions`：`id INTEGER PRIMARY KEY AUTOINCREMENT`、`memory_id INTEGER NOT NULL`、`version INTEGER NOT NULL`、`content TEXT NOT NULL`、`category TEXT`、`source TEXT`、`confidence INTEGER`、`tags TEXT`、`status TEXT`、`created_at TEXT NOT NULL`。

代码可直接证明的行为：更新前快照写入 `memory_versions`；版本更新使用 `expected_version`、`BEGIN IMMEDIATE` 和条件 UPDATE；删除 API 对应数据库行为是把状态改为 `archived`，属于软归档；关键词检索只检索 active 记忆；上下文生成记录保存 task、生成文本、memory_ids 和时间戳。

当前四表源码未定义 `users`、`sources`、`decisions`、`evidence`、`outcomes`、`access_logs`、`memory_sources`、`decision_memories`；未见显式外键或隔离触发器。此结论只针对本次读取的候选源码，不代表所有历史分支或正式运行库。

### 1.2 十表 SQL 来源（SQL_DERIVED）

已恢复并读取 `FN-SQL-001_V1.1_龙虾返工实施稿_原文.txt`。它自称基线文件为 FN-DATA-001 V1.1，并列出十表及 DDL，但其自身状态明确为“待查特审查、待 leader 批准、未执行、未测试”。因此：
- 可以将 DDL 中的字段、类型、默认值、索引和关系登记为“实施稿提出的内容”；
- 不得将其视为原始 FN-DATA-001 数据字典的独立证明；
- `memory_sources.user_id`、`decision_memories.user_id` 是实施稿明确标注的技术细化字段；
- K-1（evidence 关系拆分）、K-2（内容销毁+审计保留）需 leader 批准；
- K-3 所列多组 CHECK 枚举是技术建议，不是已确认的原始业务枚举。

### 1.3 缺失证据

本轮恢复的 2026-11-28 两个 ZIP 中，未找到独立的 `SCHEMA_GAP_MATRIX.md`。2026-11-30 只读兼容审查稿提及其曾作为候选材料，但当前无法从本次 ZIP 内容独立复核该文件。因此本提案以实际读取的 `backend/db.py` 和 SQL 实施稿为字段证据，不引用未取得的矩阵内容。原始 FN-DATA-001 V1.1 数据字典仍标记为 NOT FOUND。

## 2. 十表字段重建清单（全部 SQL_DERIVED，除特别标注）

以下字段逐项来自 FN-SQL-001 V1.1 DDL；字段存在于该 DDL，不代表业务含义、枚举、删除策略已获批准。

### 2.1 users — 账户与数据归属

| 字段 | DDL 类型/约束 | 标签 | 说明 |
|---|---|---|---|
| user_id | TEXT NOT NULL PRIMARY KEY | SQL_DERIVED | 账户主键 |
| email | TEXT NOT NULL UNIQUE | SQL_DERIVED | 唯一邮箱；隐私/验证/更改流程未定义 |
| password_hash | TEXT NOT NULL | SQL_DERIVED | 哈希字段；算法、参数、升级策略未定义 |
| display_name | TEXT NOT NULL | SQL_DERIVED | 展示名称 |
| account_status | TEXT NOT NULL DEFAULT 'active' + CHECK | SQL_DERIVED + LEADER_DECISION | 枚举 active/suspended/deleted 是 K-3 技术建议 |
| created_at | TEXT NOT NULL DEFAULT UTC strftime | SQL_DERIVED | 创建时间 |
| updated_at | TEXT NOT NULL DEFAULT UTC strftime | SQL_DERIVED | 更新时间 |
| deleted_at | TEXT NULL | SQL_DERIVED + LEADER_DECISION | 账户删除与内容清除语义待决 |

### 2.2 sources — 来源实体

| 字段 | DDL 类型/约束 | 标签 | 说明 |
|---|---|---|---|
| source_id | TEXT NOT NULL PRIMARY KEY | SQL_DERIVED | 来源主键 |
| user_id | TEXT NOT NULL FK users | SQL_DERIVED | 归属账户 |
| source_type | TEXT NOT NULL | SQL_DERIVED | 类型字典未提供 |
| source_name | TEXT NULL | SQL_DERIVED | 名称 |
| source_reference | TEXT NULL | SQL_DERIVED | 外部引用/定位信息 |
| source_excerpt | TEXT NULL | SQL_DERIVED + LEADER_DECISION | 来源摘录可能含个人正文，保留/删除规则待定 |
| author_type | TEXT NOT NULL DEFAULT 'unknown' + CHECK | SQL_DERIVED + LEADER_DECISION | user/ai/third_party/unknown 为 K-3 建议 |
| captured_at | TEXT NULL | SQL_DERIVED | 来源发生/采集时间的语义需统一 |
| recorded_at | TEXT NOT NULL DEFAULT UTC strftime | SQL_DERIVED | 入库记录时间 |
| verification_status | TEXT NOT NULL DEFAULT 'unverified' + CHECK | SQL_DERIVED + LEADER_DECISION | verified/unverified/disputed 为 K-3 建议 |
| notes | TEXT NULL | SQL_DERIVED + LEADER_DECISION | 自由文本隐私分类待定 |

### 2.3 memories — 当前记忆主体

| 字段 | DDL 类型/约束 | 标签 | 说明 |
|---|---|---|---|
| memory_id | TEXT NOT NULL PRIMARY KEY | SQL_DERIVED | 目标稳定 ID；与旧 INTEGER id 不兼容 |
| user_id | TEXT NOT NULL FK users | SQL_DERIVED | 归属账户 |
| title | TEXT NULL | SQL_DERIVED | 标题 |
| content | TEXT NULL | SQL_DERIVED + LEADER_DECISION | 允许 NULL 与 K-2 内容销毁方案相关 |
| category | TEXT NULL | SQL_DERIVED | 分类字典未提供 |
| tags_json | TEXT NULL | SQL_DERIVED | JSON 格式/校验规则未在该 DDL 明确 |
| memory_type | TEXT NOT NULL + CHECK | SQL_DERIVED + LEADER_DECISION | fact/inference/unverified 为 DDL 枚举建议 |
| status | TEXT NOT NULL DEFAULT 'active' + CHECK | SQL_DERIVED + LEADER_DECISION | active/pending/superseded/expired/deleted；状态机未定义 |
| confidence | REAL NOT NULL DEFAULT 0.5 + 0–1 CHECK | SQL_DERIVED | 与旧整数百分制需转换；旧值范围需核验 |
| valid_from | TEXT NULL | SQL_DERIVED | 有效期起点 |
| valid_until | TEXT NULL | SQL_DERIVED | 有效期终点 |
| source_id | TEXT NULL FK sources | SQL_DERIVED | 单一主来源字段 |
| version | INTEGER NOT NULL DEFAULT 1 + >=1 CHECK | SQL_DERIVED | 当前版本号 |
| last_confirmed_at | TEXT NULL | SQL_DERIVED | 最近确认时间 |
| superseded_by | TEXT NULL self-FK | SQL_DERIVED | 替代记忆引用；循环/自引用保护待验证 |
| created_at | TEXT NOT NULL DEFAULT UTC strftime | SQL_DERIVED | 创建时间 |
| updated_at | TEXT NOT NULL DEFAULT UTC strftime | SQL_DERIVED | 更新时间 |
| deleted_at | TEXT NULL | SQL_DERIVED + LEADER_DECISION | 删除时间戳，不等于已完成不可恢复删除 |

### 2.4 memory_revisions — 版本快照

| 字段 | DDL 类型/约束 | 标签 | 说明 |
|---|---|---|---|
| revision_id | TEXT NOT NULL PRIMARY KEY | SQL_DERIVED | 修订记录主键 |
| memory_id | TEXT NOT NULL FK memories | SQL_DERIVED | 所属记忆 |
| user_id | TEXT NOT NULL FK users | SQL_DERIVED | 归属账户 |
| version | INTEGER NOT NULL + >=1 CHECK | SQL_DERIVED | 版本序号；与 memory_id UNIQUE |
| title_snapshot | TEXT NULL | SQL_DERIVED + LEADER_DECISION | 删除时清除范围待定 |
| content_snapshot | TEXT NULL | SQL_DERIVED + LEADER_DECISION | 删除时清除范围待定 |
| category_snapshot | TEXT NULL | SQL_DERIVED + LEADER_DECISION | 删除时清除范围待定 |
| type_snapshot | TEXT NULL | SQL_DERIVED + LEADER_DECISION | 删除时清除范围待定 |
| status_snapshot | TEXT NULL | SQL_DERIVED + LEADER_DECISION | 删除时清除范围待定 |
| source_id | TEXT NULL FK sources | SQL_DERIVED | 版本关联来源 |
| change_reason | TEXT NULL | SQL_DERIVED | 变更原因 |
| changed_by | TEXT NOT NULL DEFAULT 'user' + CHECK | SQL_DERIVED + LEADER_DECISION | user/system 为 K-3 建议 |
| content_hash | TEXT NULL | SQL_DERIVED + LEADER_DECISION | 哈希能否构成可恢复/关联信息需隐私审查 |
| created_at | TEXT NOT NULL DEFAULT UTC strftime | SQL_DERIVED | 修订时间 |

### 2.5 decisions — 决策实体

| 字段 | DDL 类型/约束 | 标签 | 说明 |
|---|---|---|---|
| decision_id | TEXT NOT NULL PRIMARY KEY | SQL_DERIVED | 决策主键 |
| user_id | TEXT NOT NULL FK users | SQL_DERIVED | 归属账户 |
| title | TEXT NOT NULL | SQL_DERIVED | 决策标题 |
| problem | TEXT NULL | SQL_DERIVED | 问题描述 |
| context | TEXT NULL | SQL_DERIVED + LEADER_DECISION | 可能包含个人正文 |
| options_json | TEXT NULL | SQL_DERIVED | JSON 格式/校验规则未明确 |
| chosen_option | TEXT NULL | SQL_DERIVED | 选定方案 |
| reasons | TEXT NULL | SQL_DERIVED | 决策理由 |
| risks_json | TEXT NULL | SQL_DERIVED | JSON 格式/校验规则未明确 |
| assumptions_json | TEXT NULL | SQL_DERIVED | JSON 格式/校验规则未明确 |
| expected_outcome | TEXT NULL | SQL_DERIVED | 预期结果 |
| decision_date | TEXT NULL | SQL_DERIVED | 决策日期 |
| review_date | TEXT NULL | SQL_DERIVED | 复盘日期 |
| status | TEXT NOT NULL DEFAULT 'open' + CHECK | SQL_DERIVED + LEADER_DECISION | open/decided/completed/cancelled 为 K-3 建议 |
| created_at | TEXT NOT NULL DEFAULT UTC strftime | SQL_DERIVED | 创建时间 |
| updated_at | TEXT NOT NULL DEFAULT UTC strftime | SQL_DERIVED | 更新时间 |

### 2.6 evidence — 证据实体（K-1 未批准）

| 字段 | DDL 类型/约束 | 标签 | 说明 |
|---|---|---|---|
| evidence_id | TEXT NOT NULL PRIMARY KEY | SQL_DERIVED | 证据主键 |
| user_id | TEXT NOT NULL FK users | SQL_DERIVED | 归属账户 |
| related_type | TEXT NOT NULL + CHECK | LEADER_DECISION | 该实现稿采用 K-1 改造后的字段；并非已批准结构 |
| related_memory_id | TEXT NULL FK memories | LEADER_DECISION | K-1 拆分关联列 |
| related_decision_id | TEXT NULL FK decisions | LEADER_DECISION | K-1 拆分关联列 |
| source_id | TEXT NULL FK sources | SQL_DERIVED | 证据来源 |
| evidence_type | TEXT NULL | SQL_DERIVED | 类型字典未提供 |
| description | TEXT NULL | SQL_DERIVED + LEADER_DECISION | 自由文本与删除范围待定 |
| observed_at | TEXT NULL | SQL_DERIVED | 观察时间 |
| recorded_at | TEXT NOT NULL DEFAULT UTC strftime | SQL_DERIVED | 记录时间 |
| verification_status | TEXT NOT NULL DEFAULT 'unverified' + CHECK | SQL_DERIVED + LEADER_DECISION | verified/unverified/disputed 为 K-3 建议 |
| notes | TEXT NULL | SQL_DERIVED + LEADER_DECISION | 自由文本与删除范围待定 |

### 2.7 outcomes — 决策结果

| 字段 | DDL 类型/约束 | 标签 | 说明 |
|---|---|---|---|
| outcome_id | TEXT NOT NULL PRIMARY KEY | SQL_DERIVED | 结果主键 |
| decision_id | TEXT NOT NULL FK decisions | SQL_DERIVED | 所属决策 |
| user_id | TEXT NOT NULL FK users | SQL_DERIVED | 归属账户 |
| actual_result | TEXT NULL | SQL_DERIVED + LEADER_DECISION | 可能含个人正文 |
| expected_vs_actual | TEXT NULL | SQL_DERIVED + LEADER_DECISION | 可能含个人正文 |
| contributing_factors | TEXT NULL | SQL_DERIVED + LEADER_DECISION | 可能含个人正文 |
| unexpected_events | TEXT NULL | SQL_DERIVED + LEADER_DECISION | 可能含个人正文 |
| user_assessment | TEXT NULL | SQL_DERIVED + LEADER_DECISION | 可能含个人正文 |
| recorded_at | TEXT NOT NULL DEFAULT UTC strftime | SQL_DERIVED | 记录时间 |
| source_id | TEXT NULL FK sources | SQL_DERIVED | 结果来源 |

### 2.8 access_logs — 读取与上下文生成审计

| 字段 | DDL 类型/约束 | 标签 | 说明 |
|---|---|---|---|
| access_id | TEXT NOT NULL PRIMARY KEY | SQL_DERIVED | 日志主键 |
| user_id | TEXT NOT NULL FK users | SQL_DERIVED | 归属账户 |
| requesting_app | TEXT NOT NULL | SQL_DERIVED | 请求应用 |
| purpose | TEXT NULL | SQL_DERIVED + LEADER_DECISION | 用途文本 |
| authorization_scope | TEXT NULL | SQL_DERIVED + LEADER_DECISION | 授权范围定义待补 |
| query_text | TEXT NULL | SQL_DERIVED + LEADER_DECISION | 可能含个人正文 |
| retrieved_memory_ids | TEXT NULL | SQL_DERIVED | JSON 数组字段；DDL 未含 JSON 校验 |
| retrieved_decision_ids | TEXT NULL | SQL_DERIVED | JSON 数组字段；DDL 未含 JSON 校验 |
| version_snapshot | TEXT NULL | SQL_DERIVED + LEADER_DECISION | 结构及隐私范围待定 |
| result_status | TEXT NOT NULL DEFAULT 'success' + CHECK | SQL_DERIVED + LEADER_DECISION | success/partial/failed/empty 为 K-3 建议 |
| created_at | TEXT NOT NULL DEFAULT UTC strftime | SQL_DERIVED | 日志时间 |

### 2.9 memory_sources — 记忆与来源多对多关系

| 字段 | DDL 类型/约束 | 标签 | 说明 |
|---|---|---|---|
| memory_id | TEXT NOT NULL PK 组成部分 FK memories | SQL_DERIVED | 记忆端 |
| source_id | TEXT NOT NULL PK 组成部分 FK sources | SQL_DERIVED | 来源端 |
| user_id | TEXT NOT NULL FK users | SQL_DERIVED（技术细化） | 实施稿明确说明为冗余隔离字段；触发器仅覆盖 INSERT |

### 2.10 decision_memories — 决策与记忆多对多关系

| 字段 | DDL 类型/约束 | 标签 | 说明 |
|---|---|---|---|
| decision_id | TEXT NOT NULL PK 组成部分 FK decisions | SQL_DERIVED | 决策端 |
| memory_id | TEXT NOT NULL PK 组成部分 FK memories | SQL_DERIVED | 记忆端 |
| user_id | TEXT NOT NULL FK users | SQL_DERIVED（技术细化） | 实施稿明确说明为冗余隔离字段；触发器仅覆盖 INSERT |

## 3. 四表到十表映射（只读建议，不是迁移方案批准）

| 旧表/字段 | 目标表/字段 | 初步映射 | 标签与限制 |
|---|---|---|---|
| `memories.id` INTEGER | `memories.memory_id` TEXT | 建议确定性映射，如 `legacy-memory:<id>` | PRODUCT_PROPOSAL；需确认 ID 命名/冲突策略 |
| 旧库无账户字段 | `users.user_id` | 不从记忆内容推断身份；如需单用户试点，显式创建标记为本地迁移账户 | LEADER_DECISION；不得伪造 email/password_hash |
| `memories.content` | `memories.content` | 原文迁移，删除/归档记录需单独分类 | SOURCE_SUPPORTED + LEADER_DECISION |
| `memories.category` | `memories.category` | 白名单映射；未知值保留原文或进入异常清单 | PRODUCT_PROPOSAL |
| `memories.source` | `sources.source_name` / `source_reference` / `memory_sources` | 仅作为来源候选原文；不自动拆分多来源 | PRODUCT_PROPOSAL；需来源类型和去重规则 |
| `memories.confidence` INTEGER | `memories.confidence` REAL | 只有确认旧值范围后才可换算（如百分制 70 → 0.70） | LEADER_DECISION；必须先做只读值域盘点 |
| `memories.status` | `memories.status` | active / archived 不得自动映射为 deleted；逐值建立映射表 | LEADER_DECISION |
| `memories.version` | `memories.version` | 保留数值，核对是否从 1 连续递增 | SOURCE_SUPPORTED + PRODUCT_PROPOSAL |
| `memory_versions` | `memory_revisions` | 旧 id 生成稳定 revision_id；映射 memory_id/version/content/category/source/confidence/tags/status/created_at | PRODUCT_PROPOSAL；缺失 change_reason/changed_by/content_hash 不得伪造 |
| `context_generations.task_text` | `access_logs.query_text` | 仅字段映射候选 | PRODUCT_PROPOSAL + LEADER_DECISION；需隐私/留存决策 |
| `context_generations.memory_ids` | `access_logs.retrieved_memory_ids` | 先解析旧逗号分隔格式，逐 ID 对账后转 JSON 数组 | PRODUCT_PROPOSAL；不得假设所有历史值格式一致 |
| `context_generations.created_at` | `access_logs.created_at` | 时间戳原样保留并验证时区 | SOURCE_SUPPORTED |
| `context_generations.generated_context` | 无直接等价目标字段 | 暂不迁移或另定受控归档策略 | LEADER_DECISION；可能包含个人正文 |
| `settings` | 不直接映射十表 | 逐键分类；密钥不得出现在日志、报告或测试输出 | LEADER_DECISION；密钥迁移/加密另案 |
| 无旧表 | `decisions` / `evidence` / `outcomes` / `decision_memories` | 空表起步，不从普通记忆推断决策、证据或结果 | PRODUCT_PROPOSAL |

## 4. 必须保持未决的产品决策

### K-1 — evidence 关系模型（LEADER_DECISION）
实施稿把多态 `related_id` 改为 `related_memory_id` 与 `related_decision_id`，并要求“有且只有一个”非空。但该方案在原实施稿中明确标为待批准；现有触发器仅 BEFORE INSERT，未保护 UPDATE。复合唯一键/复合外键、INSERT+UPDATE 双向约束、目标删除策略都需重新设计和隔离测试。**本提案不批准 K-1。**

### K-2 — 删除、销毁与审计保留（LEADER_DECISION）
实施稿建议清空 memories 与 memory_revisions 的部分正文，但现有字段还包括 sources.source_excerpt/notes、evidence.description/notes、decisions.context/reasons/options 等、outcomes 多个自由文本、access_logs.query_text/version_snapshot、旧 context_generations.generated_context、导出/缓存/外部 AI 副本。单条记忆删除与账户删除必须分开定义；共享来源不可因删除一条记忆而误清空。**本提案不批准 K-2，也不声称当前实现已满足不可恢复删除。**

### K-3 — 枚举与状态机（LEADER_DECISION）
所有 CHECK 枚举应先形成统一 API/数据字典，并定义合法状态迁移、终态、恢复规则和兼容策略。SQL 实施稿中的枚举只是技术建议。**本提案不批准 K-3。**

### 其他待决
1. 第一阶段是否仍坚持多用户/认证，还是先限定单用户本地试点；若多用户，认证主体和账户恢复流程必须先设计。
2. confidence 的真实语义与旧值域；不能仅凭默认值 70 推断所有历史记录均为 0–100。
3. source_type、category、evidence_type、JSON 字段结构和时间戳时区规则。
4. generated_context、日志、密钥、导出文件、备份/WAL 与外部 AI 副本的保留/删除策略。
5. 稳定 ID 生成、迁移幂等、失败回滚、重复运行保护。

## 5. 阻断项与推进顺序

1. 取得并核实原始 FN-DATA-001 V1.1 数据字典；如无法取得，由 leader 明确批准以本提案为新基线候选。
2. 逐项确认第 4 节决策；在此之前不冻结枚举、K-1/K-2/K-3 或删除流程。
3. 先形成字段级 API 契约与状态机，再修订十表关系设计；为所有关系补 INSERT/UPDATE 和跨用户测试规格。
4. 仅在隔离副本中制作迁移演练计划；先 schema-only 和只读值域盘点，不读取不必要的正文/密钥。
5. 由独立测试验证 ID 映射、记录数对账、来源/版本关联、跨用户隔离、删除不可恢复性、备份恢复、锁竞争和回滚。
6. 所有隔离演练通过后，另行提交正式变更审批。正式数据库、正式服务、真实用户数据和密钥在此之前保持冻结。

## 6. 明确未执行事项

- 未生成可执行 DDL 或迁移脚本。
- 未打开、读取或修改正式数据库。
- 未修改候选应用源码。
- 未执行迁移、删除或生产写入。
- 未批准 K-1、K-2、K-3。
- 未将本提案称为 FN-DATA-001 V1.1。
- 未将独立模型测试结果描述为真实应用或生产验收通过。

## 7. 参考材料清单

1. `FNIDO_MVP_源文件包_20261128.tar.gz`，来自 `FNIDO_20261128_交付包.zip`；实际读取 `backend/db.py`。
2. `FNIDO_MVP_P1-6_独立验收候选_20261128.zip`；读取 `FNIDO/backend/db.py`、README、功能可用性标注和独立验收记录。
3. `FN-SQL-001_V1.1_龙虾返工实施稿_原文.txt`；读取十表 DDL、字段、索引、触发器和 K-1/K-2/K-3 待批声明。
4. `FNIDO_四表到十表_只读兼容迁移设计审查_20261130.docx`；作为既有设计审查参考，不视为原始数据字典。
5. `SCHEMA_GAP_MATRIX.md`：本轮 ZIP 中未恢复，标记为 NOT VERIFIED。

---
**审批栏：** leader 尚未批准。本文件仅供审查和补充，不得据此执行数据库操作。
