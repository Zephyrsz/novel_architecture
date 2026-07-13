# 输入模式协议

本协议定义七个提示词共同使用的输入方式。无论采用哪种方式，阶段输出都必须符合对应 JSON Schema，不能因为输入方式不同而改变字段名或数据语义。

## 通用请求信封

调用提示词时，先提供一个请求对象：

```json
{
  "input_mode": "local_file",
  "source": {
    "novel_id": "novel-example",
    "title": "示例小说",
    "source_file": "/absolute/path/to/novel.txt"
  },
  "scope": {
    "chapter_start": 1,
    "chapter_end": 10,
    "volume_ids": []
  },
  "artifact_paths": [],
  "prior_artifacts": [],
  "text_batch": "",
  "execution": {
    "mode": "initial",
    "batch_id": "batch-0001-0010",
    "target_schema": "chapter-facts.schema.json"
  }
}
```

字段规则：

- `input_mode`：只能是 `local_file` 或 `pasted_batch`。
- `source.novel_id`：同一本书在所有阶段保持不变，建议使用小写字母、数字和短横线。
- `source.title`：原作书名。事实层可以保留；可迁移模式层不得在 `data.patterns` 中泄漏。
- `source.source_file`：本地模式使用绝对路径；粘贴模式使用空字符串。
- `scope`：本次处理范围。全书聚合时填写实际首尾章，不用 `0` 代替已知范围。
- `artifact_paths`：本地模式下的前序 JSON 绝对路径数组。
- `prior_artifacts`：粘贴模式下直接提供的前序 JSON 对象数组。
- `text_batch`：粘贴模式下的原文；本地模式留空。
- `execution.mode`：按各提示词允许值填写，例如 `initial`、`incremental`、`segment`、`merge`、`final`。
- `execution.batch_id`：处理批次的稳定 ID。
- `execution.target_schema`：必须与当前提示词唯一输出 Schema 文件名一致。

请求对象未提供的可选数组使用 `[]`，字符串使用 `""`。不得凭空补全未提供的前序工件。

## 本地文件模式

适用于 Claude Code、Codex 或其他具备文件读取工具的代理。

```json
{
  "input_mode": "local_file",
  "source": {
    "novel_id": "mountain-sea-record",
    "title": "山海录",
    "source_file": "/books/山海录.md"
  },
  "scope": {
    "chapter_start": 21,
    "chapter_end": 30,
    "volume_ids": ["vol-001"]
  },
  "artifact_paths": [
    "/analysis/chapter-catalog.json",
    "/analysis/chapter-facts/batch-0011-0020.json"
  ],
  "prior_artifacts": [],
  "text_batch": "",
  "execution": {
    "mode": "incremental",
    "batch_id": "batch-0021-0030",
    "target_schema": "chapter-facts.schema.json"
  }
}
```

执行约束：

1. 阶段 01 可以读取完整 `source_file`，但只识别章节边界和目录信息。
2. 阶段 02 只读取 `scope` 覆盖的原文，以及用于承接的前 1-2 章摘要；不得扫描全书寻找答案。
3. 阶段 03-07 禁止读取 `source_file`，只能读取 `artifact_paths` 中声明的 JSON。
4. 不递归扫描未声明目录，不搜索同名小说的网络资料，不使用模型记忆补充原作事实。
5. 文件不可读时返回对应 Schema 的 `resume_state.status="blocked"`，并在 `quality.warnings` 写明路径与原因。

## 聊天粘贴模式

适用于只能接收消息文本的普通聊天模型。请求对象后依次提供以下区块：

```text
[SOURCE_MANIFEST]
书名、novel_id、章节范围、批次 ID、原始文件是否有卷标。

[PRIOR_ARTIFACTS]
当前阶段依赖的前序 JSON。没有则提供空数组 []。

[TEXT_BATCH]
仅阶段 01-02允许出现。保留章节标题和章节顺序。

[END_INPUT]
```

粘贴模式约束：

1. 每个批次必须重复提供 `SOURCE_MANIFEST`，避免长对话压缩后丢失作品身份。
2. 阶段 02 的 `TEXT_BATCH` 必须对应 `chapter-catalog` 中连续的章节范围。
3. 原文没有稳定行号时，模型先按章节内自然段从 `P0001` 编号；证据使用 `src-ch0001-P0001-P0003`。
4. 输入被截断或章节不完整时不得分析残章，需记录 `partial_chapter` anomaly，并请求从该章标题重新提供。
5. 后续阶段只接收 `PRIOR_ARTIFACTS`，不应再次粘贴原文。

## 阶段输入矩阵

| 阶段 | 原文 | 必需前序 JSON | 可选前序 JSON |
|---|---|---|---|
| 01 章节解析 | 完整文件或目录扫描批次 | 无 | 已有 `chapter_catalog`（合并模式） |
| 02 事实抽取 | 指定章节批次 | `chapter_catalog` | 上一批 `chapter_facts` 的末章承接信息 |
| 03 实体归一 | 禁止 | `chapter_facts` | 已有 `entity_catalog` |
| 04 故事线聚合 | 禁止 | `chapter_facts`、`entity_catalog` | 分段 `storylines` |
| 05 卷级骨架 | 禁止 | 目标卷 `chapter_facts`、`storylines`、`entity_catalog` | `chapter_catalog` 的原作卷标 |
| 06 全书骨架 | 禁止 | 全部 `volume_architecture`、全局 `storylines`、`entity_catalog` | `chapter_catalog` |
| 07 可迁移模式 | 禁止 | `novel_architecture`、相关卷与故事线工件 | 低层 `source_refs` 对应的事实对象 |

## 提示词占位符

七个提示词使用以下占位符；调用时必须替换或紧接提示词提供同名区块：

- `{{REQUEST_JSON}}`：上述通用请求信封。
- `{{SOURCE_MANIFEST}}`：作品和批次元数据，主要供粘贴模式使用。
- `{{TEXT_BATCH}}`：阶段 01-02 的原文批次。
- `{{PRIOR_ARTIFACTS}}`：前序 JSON 对象或本地路径清单。
- `{{OUTPUT_SCHEMA}}`：当前提示词对应 Schema 的内容或可读路径。

未替换的占位符意味着输入不完整。模型必须返回 `blocked`，不得把占位符当作小说内容。

## 输出纪律

- 只输出一个 JSON object。
- JSON 前后不得出现 Markdown 围栏、解释、问候或执行日志。
- 字段必须符合请求中的 `target_schema`。
- 无法完成时仍输出合法工件，使用 `quality.passed=false` 和 `resume_state.status="blocked"` 描述恢复条件。
