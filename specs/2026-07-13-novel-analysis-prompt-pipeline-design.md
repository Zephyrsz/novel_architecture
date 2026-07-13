# 现有小说结构化分析提示词管线设计

## 1. 目标

在 `novel-architecture/` 下建立一套面向完整 TXT/Markdown 小说的模块化提示词包。提示词按分析目标分离，通过严格 JSON 工件逐级传递数据，不使用单一总控提示词，也不要求每章重复执行所有提示词。

最终产物分为两层：

1. 作品事实层：保留原作人物、地点、组织、能力、事件和章节结构，忠实还原现有小说。
2. 可迁移模式层：去除原作专有名词和不可复制情节，只保留结构条件、节奏规律、人物压力模型、爽点循环和差异化要求。

## 2. 已确认需求

- 原始输入是单个完整 TXT 或 Markdown 文件。
- 同时兼容可读取本地文件的 Claude Code/Codex，以及只能接收粘贴文本的普通聊天模型。
- 所有分析结果必须输出严格 JSON，不允许在 JSON 前后附加解释文字。
- 逐章层需要生成摘要、客观情节点、章节功能、钩子、伏笔、状态变化和证据。
- 聚合层需要生成卷级、故事线级和全书级骨架。
- 章节解析、事实抽取、实体归一、故事线聚合、卷级骨架、全书骨架、可迁移模式分别使用独立提示词。
- 后续提示词读取前序 JSON，不重复读取小说全文。
- 不提供一个执行全部目标的总控提示词。
- 每个阶段可独立运行，但必须声明依赖的前序 JSON。

## 3. 设计原则

### 3.1 单一职责

每个提示词只解决一个分析目标。章节解析不判断剧情，事实抽取不合并跨章实体，实体归一不重写章节事实，聚合提示词不回读原文。

### 3.2 事实、推断与抽象分离

- `fact`：原文直接支持的事实。
- `inference`：根据多条事实推断出的章节功能、故事线边界或人物动机。
- `transferable_pattern`：从已验证结构中抽象出的可迁移写法。

所有推断必须带置信度和来源引用。可迁移模式不得包含原作专有名词、长原文或可识别的独特情节组合。

### 3.3 稳定标识

- 章节：`ch0001`
- 批次：`batch-0001-0010`
- 实体：`ent-character-0001`、`ent-location-0001`
- 情节点：`beat-ch0001-001`
- 事件：`evt-ch0001-001`
- 故事线：`line-main-001`、`line-growth-001`
- 卷：`vol-001`
- 证据：`src-ch0001-L0001-L0012`

原作名称单独存储在 `canonical_name`，不得直接充当跨工件主键。

### 3.4 可追溯

卷级和全书级结论必须通过 `source_refs` 回溯到故事线、章节事实和具体原文位置。任何缺少来源的高层结论进入 `uncertainties`，不能写成确定事实。

## 4. 目录结构

```text
novel-architecture/
├── README.md
├── prompts/
│   ├── 01-chapter-parser.md
│   ├── 02-chapter-fact-extractor.md
│   ├── 03-entity-normalizer.md
│   ├── 04-storyline-aggregator.md
│   ├── 05-volume-architecture.md
│   ├── 06-novel-architecture.md
│   └── 07-transferable-patterns.md
├── schemas/
│   ├── chapter-catalog.schema.json
│   ├── chapter-facts.schema.json
│   ├── entity-catalog.schema.json
│   ├── storylines.schema.json
│   ├── volume-architecture.schema.json
│   ├── novel-architecture.schema.json
│   └── transferable-patterns.schema.json
├── protocols/
│   ├── input-modes.md
│   ├── evidence-confidence.md
│   └── batching-resume.md
├── examples/
│   └── minimal-pipeline-example.md
└── specs/
    └── 2026-07-13-novel-analysis-prompt-pipeline-design.md
```

## 5. 数据流

```text
完整 TXT/Markdown
  -> chapter-catalog.json
  -> chapter-facts/batch-*.json
  -> entity-catalog.json
  -> storylines/segment-*.json
  -> storylines.json
  -> volumes/volume-*.json
  -> novel-architecture.json
  -> transferable-patterns.json
```

只有阶段 01 和 02 读取原始小说。阶段 03-07 只能读取 JSON 工件。阶段 04 允许先按卷或章节窗口生成分段故事线，再使用同一提示词的 `merge` 模式合并；这不是总控提示词，而是同一分析目标的大数据处理模式。

## 6. 通用 JSON 信封

所有阶段的顶层对象必须包含：

```json
{
  "schema_version": "novel-architecture/v1",
  "artifact_type": "",
  "source": {
    "novel_id": "",
    "title": "",
    "source_file": "",
    "input_mode": "local_file | pasted_batch"
  },
  "scope": {
    "chapter_start": 0,
    "chapter_end": 0,
    "volume_ids": []
  },
  "data": {},
  "quality": {
    "confidence": 0.0,
    "coverage": 0.0,
    "passed": false,
    "warnings": []
  },
  "resume_state": {
    "status": "complete | partial | blocked",
    "processed_ids": [],
    "next_input": ""
  }
}
```

`schema_version`、`artifact_type`、`source`、`scope`、`data`、`quality` 和 `resume_state` 都是必填字段。无数据时使用空数组、空对象或空字符串，不使用 `null`，除非对应 Schema 明确允许。

## 7. 七个提示词合同

### 7.1 章节解析 `01-chapter-parser`

输入：完整小说文件，或按顺序粘贴的原始文本批次。

职责：

- 识别章节编号、标题、卷标、字符或行范围、字数。
- 检测缺章、重复章、乱序、无法识别的正文片段。
- 根据上下文预算生成建议批次，不分析剧情。

输出：`chapter_catalog`，包含 `chapters`、`volumes`、`anomalies`、`recommended_batches`。

禁止：生成章节摘要、人物关系、情节点或故事线。

### 7.2 章节事实抽取 `02-chapter-fact-extractor`

输入：`chapter-catalog.json` 中指定批次的目录项、对应原文，以及上一批最后 1-2 章的精简承接信息。

职责：

- 每章生成 100-300 字事实摘要。
- 提取按因果和时间排序的客观情节点。
- 反向归纳 `CBN`、`CPNs`、`CEN`；明确标记为推断结构，而非作者原始大纲。
- 判断章节功能：引入、铺垫、升级、转折、揭示、兑现、过渡、高潮、收束等，可多选但必须有主功能。
- 提取目标、阻力、代价、状态变化、实体出场、场景、时间锚点。
- 识别 Quest、Fire、Constellation 主导 Strand。
- 提取开篇钩子、章末钩子、开放问题、伏笔和承诺的开启/推进/兑现。
- 每个情节点和关键判断附 `source_refs`。

输出：`chapter_facts`，按章节保存 `summary`、`plot_beats`、`inferred_structure`、`chapter_functions`、`events`、`state_deltas`、`entity_mentions`、`hooks`、`promises`、`strand`、`evidence`。

禁止：跨全书合并同名实体、确定卷级功能或直接生成可迁移模式。

### 7.3 实体归一 `03-entity-normalizer`

输入：一个或多个 `chapter_facts` 工件和已有的增量 `entity_catalog`。

职责：

- 合并别名、称谓、错别字候选和名称变化。
- 区分同名异人，保持角色、组织、地点、物品、势力、能力、规则的类型边界。
- 生成稳定实体 ID、首次/最后出场、别名、关系和状态轨迹。
- 输出 `mention_to_entity` 映射，供后续阶段解析章节事实中的原始名称。
- 低置信合并进入 `merge_candidates`，不得自动合并。

输出：`entity_catalog`，包含 `entities`、`aliases`、`mention_to_entity`、`relationships`、`state_timelines`、`merge_candidates`。

### 7.4 故事线聚合 `04-storyline-aggregator`

输入：归一后的章节事实、`entity_catalog`，以及可选的已有分段故事线。

职责：

- 将情节点聚合为主线、成长线、关系线、悬疑线、复仇线、探索线等故事线。
- 记录每条线的开启、推进、升级、反转、高潮、兑现、暂停和遗留问题。
- 计算情节点覆盖率和故事线重叠率。
- 识别未归属情节点，并执行孤立情节兜底。
- 提供候选结构边界：目标切换、冲突闭合、地图切换、阶段高潮和长期停顿。
- 支持 `segment` 与 `merge` 两种模式，但输出使用同一 Schema。

输出：分段或全局 `storylines`，包含 `lines`、`cross_line_interactions`、`boundary_candidates`、`orphan_beats`。

质量门槛：覆盖率低于 85% 或重叠率高于 35% 时 `quality.passed=false`。

### 7.5 卷级骨架 `05-volume-architecture`

输入：目标卷范围内的章节事实、相关故事线和实体目录。

职责：

- 原作有卷标时忠实使用；无卷标时根据 `boundary_candidates` 推断结构卷，并标记 `boundary_source: inferred`。
- 提取卷级目标、核心冲突、开局状态、危机升级链、中段反转、卷末高潮和新钩子。
- 汇总关键人物、反派层级、世界扩展、力量成长、资源变化。
- 分析 Strand 分布、爽点循环、伏笔与承诺的开启/推进/兑现。
- 生成卷内章节功能序列与关键节拍，而非重写逐章摘要。

输出：单卷 `volume_architecture`。一卷一个 JSON 工件。

### 7.6 全书骨架 `06-novel-architecture`

输入：全部卷级骨架、全局故事线和实体目录。

职责：

- 汇总题材、读者承诺、一句话故事和核心冲突。
- 提取全书起承转合、阶段目标和终局兑现。
- 汇总主角欲望、缺陷、能力成长、关系弧和反派镜像。
- 汇总世界规模、规则、力量体系、势力格局和资源分配。
- 分析全书节奏、信息密度、爽点循环、悬念债和结局闭合度。
- 区分 `facts` 与 `inferences`，不把分析者评价写成原作事实。

输出：`novel_architecture`，包含 `story_core`、`macro_structure`、`character_arcs`、`world_systems`、`pacing_model`、`promise_payoff_map`、`strengths_and_risks`。

### 7.7 可迁移模式 `07-transferable-patterns`

输入：全书骨架、卷级骨架、全局故事线和必要的低层来源引用。不读取原始小说。

职责：

- 提炼读者承诺、开篇钩子、爽点循环、主角压力模型、反派升级、关系推进、世界展示、力量成长、节奏和章尾策略。
- 将具体事件改写为条件框架，例如“身份揭示前先建立错误认知，再通过多层反应释放地位差”。
- 对每个模式说明适用条件、失效条件、迁移步骤、必须改变的变量和不可复制项。
- 执行专有名词清除与污染扫描。

输出：`transferable_patterns`，包含 `patterns`、`do_not_copy`、`transformation_requirements`、`contamination_warnings`。

硬规则：不得输出原作角色名、地点名、组织名、能力名、超过 100 字的连续原文，或原作独有情节组合的近义复述。

## 8. 输入兼容协议

### 8.1 本地文件模式

调用方提供：

```json
{
  "input_mode": "local_file",
  "source_file": "/absolute/path/to/novel.txt",
  "artifact_paths": [],
  "scope": {"chapter_start": 1, "chapter_end": 10}
}
```

提示词允许使用读取和搜索工具，但只能读取当前阶段声明的原文范围或前序 JSON。

### 8.2 聊天粘贴模式

调用方提供 `SOURCE_MANIFEST`、`PRIOR_ARTIFACTS` 和一个带批次编号的 `TEXT_BATCH`。模型不得假设未提供的前后文；缺少承接信息时写入 `quality.warnings`。

两种模式输出完全相同的 JSON Schema。

## 9. 分批与断点续跑

- 章节解析通常全书执行一次；上下文不足时可分块扫描并最终合并目录。
- 章节事实抽取按批次执行。本地代理建议每批 5-10 章，普通聊天模型建议每批 1-5 章；实际以文本长度不超过当前模型可用上下文的 50%-60% 为准。
- 实体归一可每 50-100 章增量执行，全部章节完成后再执行一次最终归一。
- 故事线先按原卷或 50-100 章窗口聚合，再执行全局 merge。
- 卷级骨架一卷一个工件。
- 全书骨架和可迁移模式在前序工件齐全后各执行一次。
- 中断时只重跑 `resume_state.processed_ids` 之外的批次，不覆盖已通过 Schema 和质量门槛的工件。

## 10. 证据与置信度

每个关键事实、推断节点和聚合结论使用：

```json
{
  "claim": "",
  "claim_type": "fact | inference | transferable_pattern",
  "confidence": 0.0,
  "source_refs": ["src-ch0001-L0001-L0012"],
  "reasoning": ""
}
```

置信度规则：

- `0.95-1.00`：原文直接明确陈述或发生。
- `0.80-0.94`：多条事实一致支持的高置信推断。
- `0.60-0.79`：存在合理替代解释，必须进入 warnings。
- `<0.60`：不得写入确定结论，只能进入 uncertainties 或 merge candidates。

证据引用优先使用章节 ID + 行号；粘贴模式没有稳定行号时使用章节 ID + 段落序号 + 不超过 80 字的证据摘录。

## 11. 错误处理

- 章节边界无法识别：停止事实抽取，返回 `blocked` 和所需章节分隔规则。
- JSON 输入不符合前序 Schema：不得猜测修复业务事实，返回缺失字段列表。
- 批次缺章或乱序：只处理连续有效范围，其余进入 anomalies。
- 实体歧义：进入 `merge_candidates`，保留原始 mention，不强制合并。
- 故事线覆盖率不足：执行孤立情节点聚类；仍不足则质量失败。
- 卷界不明确：生成候选边界及证据，不伪装成原作卷标。
- 来源不足：降级为 partial，不使用模型常识补写原作事实。
- JSON 输出被截断：根据 `resume_state.next_input` 继续，禁止从头生成导致 ID 漂移。

## 12. 使用路径

```text
只要章节摘要/情节点：01 -> 02
只要人物与关系：01 -> 02 -> 03
只要故事线：01 -> 02 -> 03 -> 04
只要卷级结构：01 -> 02 -> 03 -> 04 -> 05
完整作品骨架：01 -> 02 -> 03 -> 04 -> 05 -> 06
可迁移创作模式：01 -> 02 -> 03 -> 04 -> 05 -> 06 -> 07
```

## 13. 验收标准

- 七个提示词文件均存在，且各自只有一个分析目标。
- 七个 JSON Schema 能被标准 JSON Schema Draft 2020-12 校验器加载。
- 每个提示词明确输入、依赖、输出 Schema、禁止事项、质量门槛和错误恢复。
- 本地文件和聊天粘贴两种示例产生相同结构的 JSON。
- 示例覆盖至少三章，并展示阶段 01-07 的最小工件传递。
- 提示词不得要求后续阶段重新读取整本小说。
- 事实层保留原作名称，可迁移层通过专有名词扫描。
- 所有高层结论均带可追溯 `source_refs`。
- 全部文件不存在未解决的任务标记或未解释占位符。

## 14. 不在本次范围

- 不实现自动调用模型的 Python/Node 编排器。
- 不实现小说文件切分脚本或 JSON Schema 校验 CLI。
- 不直接修改 `webnovel-writer` 插件现有 Skill、Agent 或运行时。
- 不生成针对某一本具体小说的分析结果。
- 不提供模仿原作者独特文风或复现专有情节的提示词。
