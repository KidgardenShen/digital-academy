# 一坐两忘 · 经典研读室 2.0

经典数据库是唯一现行文献数据源。研读室经本地只读 API 读取经典目录、原文见证、当前修订、直接解释关系及确认显示组。未核定底本时允许临时浏览见证；待核关系不生成正式彩线，文献出处可追溯。

## 本机运行

已采用 Python 标准库、SQLite、Node.js 24 与 pnpm 11。先在经确认的 2.0 原型目录运行：

```sh
python3 db.py check corpus.sqlite3
python3 browser/service.py --port 8765
```

再在本仓库运行：

```sh
pnpm install --frozen-lockfile
pnpm build
python3 scripts/serve-corpus.py --port 4181 --api-port 8765
```

访问 http://127.0.0.1:4181/corpus/ 。默认读取文献工作库，可切换演示库。未核定《大学》节录 http://127.0.0.1:4181/corpus/?database=demo#work/daxue-example 。开发模式 pnpm dev 同样代理 /api/reader/ 至本地 8765。阅读器不直接访问或写入 SQLite 文件。

独立文献录入与管理入口为 http://127.0.0.1:8765/editor 和 http://127.0.0.1:8765/manage 。

## 规范与源码

- 上游 [jingzhu-duidu](https://github.com/KidgardenShen/jingzhu-duidu) 的 2.0 规范为权威依据；同工作区 docs/一坐两忘_经典数据库规范_v2.0.md 为当前本地开发标准，本分支仅同步规范；本地 2.0 阅读器实现尚未随本次规范提交入仓。
- [呈现规则 2.0](standards/READING_RULES.md)
- [阅读 API 契约 2.0](standards/DATA_CONTRACT.md)
- [注疏标注规范 2.0](standards/ANNOTATION_RULES.md)
- [文献制作入口](.agents/skills/jingzhu-duidu/SKILL.md) 和 [任务示例](docs/TASK_EXAMPLES.md)
- [开发约定](AGENTS.md)

src/corpus-reader.mjs 负责目录及见证阅读，src/corpus-lane.mjs 复核锚点，scripts/corpus_proxy.py 提供同源只读代理。接口标识 jingzhu-reader/2.0。

## 验收及边界

执行 pnpm test、pnpm build 以及数据库原型 Python 核心与接口测试。2026-12-01 已完成本地读接入及 39 项 JavaScript、50 项数据库与浏览服务自动化验收。

旧 JSON 书架 (/shelf/)、旧句库 (/library/)、历史 Schema、模板与验证代码仅作为旧资料兼容及迁移运行资产，不能作为现行标准或新文献导入验收。此次规范统一未迁移旧书架、用户数据或生产站点。

当前按整部经典各见证原文次序试读；正式底本、文献全文、完整阅读视图、分页、规模性能、通用迁移和生产发布尚待验收。
