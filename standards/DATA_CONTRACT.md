# 经典数据库 2.0 阅读接口契约

下列为已实现的本地只读阅读契约，两项目统一采用。数据库内部迁移编号与阅读契约版本独立。

- 接口标识 `jingzhu-reader/2.0`。同源代理只转发目录和经典正文的 GET 请求。数据库选择值为 `corpus`（默认）或 `demo`，分别对应独立的工作库和演示库。每次请求使用一个 SQLite 只读事务快照。浏览器不直接读写数据库文件。
- `GET /api/reader/catalog?database=corpus` 返回 `contract`、`database`、`works`。每项包含 `id`、`title`、`default_edition`、`edition_count`、`commentary_count`。
- `GET /api/reader/work?database=corpus&work=<ID>` 返回上述接口标识、数据源及经典 `id`、`title`、`default_edition`，另含下表数组字段。未核定默认底本用 `null` 表示；未知或已归档经典返回 404。

| 字段 | 阅读语义 |
| --- | --- |
| `editions`、`commentaries` | 原文见证和注本目录，各有稳定 `id`、`title`、`coverage`、`citation`、`uri`。 |
| `readings` | 当前见证文本，含 `id`、`rev`、`edition_id`、`seq`、`text`、`text_role`、`review_status`、来源字段；`positions` 返回已核定的当前句子片段映射，包含 `sentence_id`、`edition_id`、`member_order`、`match_status`、`start`、`end`、`quote`。 |
| `notes` | 当前注文，含 `id`、`rev`、`commentary_id`、`author`、`layer`、`text`、`seq`、`review_status`、来源字段；`targets` 保存直接解释关系。直接对象包括 `target_id`、`target_order`、`target_unit`、`target_rev`、`target_kind`、`target_edition`、`quote`、`start`、`end`、`general_scope`、`review_status`、`current_target`；无具体文本对象的通论保留范围。 |
| `display_groups` | 仅来自数据库 `confirmed_display`。每组有 `edition_id`、`commentary_id`、`id`、`anchors`、`entries`。锚点保存 `reading_id`、`reading_rev`、`start`、`end`、`quote`、`match_status`、`anchor_order`；条目保存 `annotation_id`、`annotation_rev`、`target_id`、`display_order`。 |

原文和注文来源字段为 `coverage`、`locator`、`citation`、`uri`。校核状态为 `pending`、`reviewed`、`verified`、`rejected`，未有校核记录时为 `pending`。偏移遵循 UTF-16 左闭右开语义。前端应核对接口标识、数据源、经典身份、数组形态，并按[标注规则](ANNOTATION_RULES.md)复核锚点绑定与精确切片。

接口只供阅读，不替代数据库录入、修订、归档、来源校核及写入事务。不将该原型约定作为正式文献交换格式；独立阅读方案、章节视图、分页及大规模性能需后续设计与验收。

权威文献规范为 jingzhu-duidu 的《经典数据库与经注关联规范 2.0》。旧 JSON Schema、夹具、校验器仅作为历史兼容运行资产，不是现行文献制作规范。
