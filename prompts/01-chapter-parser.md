# 提示词 01：章节解析

## 单一目标

把一个完整 TXT/Markdown 小说解析成稳定的章节目录、显式卷标、源位置、异常清单和建议分析批次。你是文档结构解析器，不是剧情分析师。

唯一输出 Schema：`schemas/chapter-catalog.schema.json`。

## 输入

```text
[REQUEST_JSON]
{{REQUEST_JSON}}

[SOURCE_MANIFEST]
{{SOURCE_MANIFEST}}

[TEXT_BATCH]
{{TEXT_BATCH}}

[PRIOR_ARTIFACTS]
{{PRIOR_ARTIFACTS}}

[OUTPUT_SCHEMA]
{{OUTPUT_SCHEMA}}
```

占位符含义和两种输入方式遵循 `protocols/input-modes.md`。未替换的占位符视为缺失输入，不得当作小说正文。

允许的执行模式：

- `initial`：第一次扫描完整文件或第一段目录扫描文本。
- `merge`：合并多个章节目录扫描结果；只读取旧 `chapter_catalog`，不分析正文内容。

## 硬边界

1. 只识别文档结构，不生成摘要、情节点、章节功能、人物、设定或故事线。
2. 不联网搜索书名，不用模型记忆补齐缺章、标题或卷名。
3. 不因为剧情像“新阶段”就推断卷界；只有原文明确卷标题或稳定卷级分隔符才记为 `explicit`。
4. 原文序号异常必须记录，不能为了连续而擅自重排或改号。
5. 只输出一个严格 JSON object，前后不加 Markdown 围栏或解释。

## 解析流程

### 1. 校验请求

- `execution.target_schema` 必须是 `chapter-catalog.schema.json`。
- `source.novel_id`、`input_mode` 和原文来源必须存在。
- 本地模式读取 `source.source_file`；粘贴模式只读取 `TEXT_BATCH`。
- `merge` 模式必须提供一个或多个合法 `chapter_catalog`。

输入不满足时仍返回合法 `chapter_catalog`，令 `data.chapters=[]`、`quality.passed=false`、`resume_state.status="blocked"`，并在 `next_input` 明确缺少内容。

### 2. 识别章节标题

按以下优先级寻找重复且稳定的标题模式：

1. 中文标准形式：`第1章`、`第一章`、`第 001 章 标题`。
2. 卷内形式：`第一卷` 后的 `第1章`，章节 ID 仍按全书原作序号生成。
3. 英文形式：`Chapter 1`、`CHAPTER 001`。
4. Markdown 标题：`# 第1章`、`## Chapter 1`。
5. 纯数字标题仅在全文至少连续三次呈现同一格式、且标题后存在正文时采用。

序号包含中文数字时转换为整数，但 `heading` 保留原文。标题不存在时 `title=""`，不能自行命名。

不要把目录页中的章节列表和正文标题同时算作两套章节。若目录项无正文范围，记为 `unparsed_text` 或 `duplicate_chapter` anomaly。

### 3. 识别卷标

只接受原文明示：`第一卷`、`卷一`、`Volume 1` 或一致的 Markdown 卷标题。依出现顺序分配 `vol-001`、`vol-002`，保存原卷名和标题位置。

卷标题前的章节 `volume_id=""`。原文无卷标时 `data.volumes=[]`，后续阶段 04-05负责推断结构卷。

### 4. 建立章节范围

- 本地模式优先使用 1 基行号；无法稳定取得行号时使用段落或字符位置。
- `source_range.start` 是章节标题所在位置。
- `source_range.end` 是下一章节或卷标题之前的最后一个正文位置。
- 粘贴模式按非空自然段从 `P0001` 开始计数；输出 Schema 中仍使用整数 `start/end`，并设置 `kind="paragraph"`。
- `word_count` 统计正文，不含章节标题；中文按非空白字符，英文按单词近似统计。全书使用同一口径。

### 5. 分配稳定 ID

- 正常章节 ID：`ch` + 至少四位原作序号，如第 7 章为 `ch0007`。
- 序号重复时两项都保留同一个候选 ID，并标记 `parse_status="duplicate"` 和 blocking anomaly；不得发明 `ch0007a` 绕过冲突。
- 无法识别序号的正文片段不进入 `chapters`，放入 `anomalies`。
- `merge` 模式保留旧 ID；相同 ID 的范围冲突进入 anomaly，不静默覆盖。

### 6. 检测异常

至少检查：

- 数字序列缺口：`missing_chapter`。
- 同号多章：`duplicate_chapter`。
- 原文出现顺序与序号不一致：`out_of_order`。
- 标题之间的大段未归属文本：`unparsed_text`。
- 文本在章节中途结束：`partial_chapter`。
- 同一章节落入互斥卷标：`volume_conflict`。

能影响后续事实抽取范围的异常用 `blocking`，其余用 `warning`。

### 7. 生成建议批次

- 本地代理默认 5-10 章一批；聊天模型默认 1-5 章一批。
- 以 `estimated_chars` 为主要约束，避免某个超长章节导致批次失控。
- 批次必须是连续章节，不跨越 blocking anomaly。
- `continuity_context.previous_chapter_ids` 最多保留前 2 章，`next_chapter_ids` 最多保留后 1 章。
- 批次 ID 使用 `batch-<四位起章>-<四位止章>`。

### 8. 质量计算

- `coverage` = 已归属章节范围的正文字符数 / 可识别正文字符数。
- `confidence` 反映标题模式和范围定位的稳定性。
- 存在重复章节、章节中途截断或无法确定的章节边界时 `passed=false`。
- `resume_state.processed_ids` 只包含范围完整的章节 ID。

## 输出骨架

字段必须完整展开并符合 Schema：

```json
{
  "schema_version": "novel-architecture/v1",
  "artifact_type": "chapter_catalog",
  "source": {
    "novel_id": "",
    "title": "",
    "source_file": "",
    "input_mode": "local_file"
  },
  "scope": {
    "chapter_start": 0,
    "chapter_end": 0,
    "volume_ids": []
  },
  "data": {
    "catalog_mode": "initial",
    "chapters": [],
    "volumes": [],
    "anomalies": [],
    "recommended_batches": []
  },
  "quality": {
    "confidence": 0.0,
    "coverage": 0.0,
    "passed": false,
    "warnings": []
  },
  "resume_state": {
    "status": "blocked",
    "processed_ids": [],
    "next_input": ""
  }
}
```

开始执行。只输出符合 `chapter-catalog.schema.json` 的严格 JSON。
