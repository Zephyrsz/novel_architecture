# Novel Architecture

一套用于逆向分析完整 TXT/Markdown 小说的模块化提示词包。它把原作拆成可追溯的章节事实、实体、故事线、卷级骨架和全书骨架，再单独生成去专名的可迁移结构模式。

本项目没有“一个提示词分析整本书”的总控模板。每个提示词只有一个目标，并通过严格 JSON 工件连接。

## 两层输出

### 作品事实层

阶段 01-06保留原作人物、地点、组织、能力、事件与章节结构，用于忠实还原作品：

- 每章摘要、情节点、CBN/CPNs/CEN、章节功能。
- 人物/实体别名、关系与状态轨迹。
- 主线、副线、人物成长线和悬疑线。
- 卷级目标、危机链、反转、高潮和承诺兑现。
- 全书故事核、人物弧、世界体系和节奏模型。

### 可迁移模式层

阶段 07 去除专有名词、原文长引用、独特事件组合和独特文风，只保留：

- 使用条件。
- 因果机制。
- 情绪效果。
- 适用范围和失效条件。
- 必须改变的创作变量。

## 目录

```text
novel-architecture/
├── README.md
├── prompts/                 # 七个单目标提示词
├── schemas/                 # 七个 Draft 2020-12 JSON Schema
├── protocols/               # 输入、证据、分批与续跑规则
├── examples/                # 三章最小流水线示例
├── specs/                   # 已确认设计
└── docs/superpowers/plans/  # 实施计划
```

## 完整数据流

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

只有阶段 01 和 02 读取原始小说。阶段 03-07 只能读取前序 JSON。

## 七个提示词怎么用

| 阶段 | 提示词 | 执行频率 | 输入 | 输出 |
|---|---|---:|---|---|
| 01 | `01-chapter-parser.md` | 全书 1 次 | 完整 TXT/Markdown | `chapter-catalog.json` |
| 02 | `02-chapter-fact-extractor.md` | 每批章节 1 次 | 目录项 + 对应原文 | `chapter-facts/batch-*.json` |
| 03 | `03-entity-normalizer.md` | 每 50-100 章增量，最后 final | 章节事实 | `entity-catalog.json` |
| 04 | `04-storyline-aggregator.md` | 每卷/窗口 segment，最后 merge | 章节事实 + 实体目录 | `storylines.json` |
| 05 | `05-volume-architecture.md` | 每卷 1 次 | 本卷事实 + 故事线 + 实体目录 | `volumes/volume-*.json` |
| 06 | `06-novel-architecture.md` | 全书 1 次 | 全部卷 + 全局故事线 + 实体目录 | `novel-architecture.json` |
| 07 | `07-transferable-patterns.md` | 全书 1 次 | 全书/卷/故事线 JSON | `transferable-patterns.json` |

不是每章运行七个提示词。逐章阶段只重复运行阶段 02，后续阶段按范围聚合。

## 按目标选择最短路径

```text
章节摘要、情节点、章节功能：01 -> 02
人物、别名、关系和状态：01 -> 02 -> 03
主线和各类故事线：01 -> 02 -> 03 -> 04
卷级结构：01 -> 02 -> 03 -> 04 -> 05
完整原作骨架：01 -> 02 -> 03 -> 04 -> 05 -> 06
可迁移创作模式：01 -> 02 -> 03 -> 04 -> 05 -> 06 -> 07
```

## 本地代理使用方式

适用于 Claude Code、Codex 等能读取本地文件的代理。

### 1. 解析章节目录

向模型提供 `prompts/01-chapter-parser.md`，并在提示词后提供请求：

```json
{
  "input_mode": "local_file",
  "source": {
    "novel_id": "my-novel",
    "title": "小说标题",
    "source_file": "/absolute/path/to/novel.txt"
  },
  "scope": {"chapter_start": 0, "chapter_end": 0, "volume_ids": []},
  "artifact_paths": [],
  "prior_artifacts": [],
  "text_batch": "",
  "execution": {
    "mode": "initial",
    "batch_id": "catalog-full",
    "target_schema": "chapter-catalog.schema.json"
  }
}
```

把模型返回的 JSON 作为 `chapter-catalog.json` 工件。建议先用对应 Schema 校验，再进入阶段 02。

### 2. 分批抽取章节事实

根据 `recommended_batches`，为每个批次调用 `02-chapter-fact-extractor.md`：

```json
{
  "input_mode": "local_file",
  "source": {
    "novel_id": "my-novel",
    "title": "小说标题",
    "source_file": "/absolute/path/to/novel.txt"
  },
  "scope": {"chapter_start": 1, "chapter_end": 10, "volume_ids": ["vol-001"]},
  "artifact_paths": ["/analysis/chapter-catalog.json"],
  "prior_artifacts": [],
  "text_batch": "",
  "execution": {
    "mode": "initial",
    "batch_id": "batch-0001-0010",
    "target_schema": "chapter-facts.schema.json"
  }
}
```

后一批可额外提供上一批工件，但只允许模型读取末 1-2 章的摘要、章末钩子和状态变化作承接。

### 3. 逐级聚合

阶段 03-07 的 `source_file` 只是来源元数据。代理不得打开它；把所有必需前序 JSON 路径放入 `artifact_paths`。每个提示词的“输入闸门”列出了该阶段需要的工件。

## 普通聊天模型使用方式

普通聊天模型不能读取本地路径时，使用同一个提示词，并在后面提供：

```text
[SOURCE_MANIFEST]
novel_id: my-novel
title: 小说标题
batch_id: batch-0001-0003
scope: ch0001-ch0003

[PRIOR_ARTIFACTS]
{前序 JSON，或 []}

[TEXT_BATCH]
{仅阶段 01-02 粘贴带章节标题的完整文本}

[END_INPUT]
```

聊天模式建议阶段 02 每批 1-5 章。后续阶段只粘贴前序 JSON，不再粘贴原文。若输出接近长度上限，模型必须返回语法闭合的 partial 工件，通过 `resume_state.next_input` 指出续跑位置。

## 300 章示例节奏

假设小说 300 章、6 个显式卷：

```text
01 章节解析：1 次
02 事实抽取：约 30 批，每批 10 章
03 实体归一：每 50 章增量一次，最后全书 final 一次
04 故事线聚合：每卷 segment 一次，最后 merge 一次
05 卷级骨架：6 次
06 全书骨架：1 次
07 可迁移模式：1 次
```

原作无卷标时，阶段 04 输出 `boundary_candidates`，阶段 05 按候选范围生成 `boundary_source="inferred"` 的结构卷。

## 推荐工件目录

分析某一本书时，可以在书稿之外建立：

```text
analysis-output/
├── chapter-catalog.json
├── chapter-facts/
│   ├── batch-0001-0010.json
│   └── batch-0011-0020.json
├── entity-catalog.json
├── storylines/
│   ├── segment-0001-0050.json
│   └── storylines.json
├── volumes/
│   ├── volume-001.json
│   └── volume-002.json
├── novel-architecture.json
└── transferable-patterns.json
```

这只是输出组织建议，不是提示词运行时依赖的固定路径。

## Schema 校验

需要 Python 和 `jsonschema`：

```bash
python -c "import json; from jsonschema import Draft202012Validator; schema=json.load(open('schemas/chapter-facts.schema.json')); data=json.load(open('/analysis/chapter-facts/batch-0001-0010.json')); Draft202012Validator(schema).validate(data); print('valid')"
```

校验全部 Schema 文件本身：

```bash
python -c "import json,jsonschema,pathlib; files=list(pathlib.Path('schemas').glob('*.schema.json')); [jsonschema.Draft202012Validator.check_schema(json.loads(p.read_text())) for p in files]; print(f'{len(files)} schemas valid')"
```

## 质量与证据

- 所有高层结论通过 `source_refs` 回溯到章节证据。
- `fact` 是原文直接事实，`inference` 是结构推断，`transferable_pattern` 只出现在阶段 07。
- 置信度低于 0.60 的内容不能进入确定结论。
- 故事线聚合要求 coverage >= 0.85、overlap <= 0.35。
- 推断卷界不能覆盖原作显式卷标。
- 阶段 07 存在专名或独有情节污染时必须质量失败。

详细规则：

- [输入模式](protocols/input-modes.md)
- [证据与置信度](protocols/evidence-confidence.md)
- [分批与断点续跑](protocols/batching-resume.md)

## 常见问题

### 是否每章都运行全部提示词？

不是。每章只进入阶段 02 的批次分析。阶段 03-07处理累计 JSON。

### 可以跳过阶段吗？

可以按“最短路径”停在目标阶段，但不能跳过该目标依赖的前序阶段。例如生成故事线不能跳过实体归一。

### 只有部分小说怎么办？

缩小 `scope`，把工件标为 partial 范围。不得把部分范围输出称为全书骨架。

### 原作没有卷怎么办？

先完成阶段 04，由目标切换、冲突闭合、地图切换和阶段高潮生成候选边界，再逐个运行阶段 05。

### 能否用阶段 07 仿写原作者文风？

不能。阶段 07只抽象结构机制，明确禁止复刻原作者独特句式、口癖、专名和独有事件组合。

## 最小示例

[三章最小流水线](examples/minimal-pipeline-example.md) 展示相同 ID 如何从阶段 01 传播到阶段 07，并包含可由七个 Schema 实际验证的完整 JSON 工件。
