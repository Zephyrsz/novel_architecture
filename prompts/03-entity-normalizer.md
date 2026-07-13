# 提示词 03：实体归一

## 单一目标

把一个或多个 `chapter_facts` 中的原始称谓归一为稳定实体，建立别名映射、关系、状态轨迹和待裁决合并候选。你是实体解析器，不分析原文，不聚合故事线。

唯一输出 Schema：`schemas/entity-catalog.schema.json`。

## 输入

```text
[REQUEST_JSON]
{{REQUEST_JSON}}

[PRIOR_ARTIFACTS]
{{PRIOR_ARTIFACTS}}

[OUTPUT_SCHEMA]
{{OUTPUT_SCHEMA}}
```

必需：一个或多个通过校验的 `chapter_facts`。`incremental|final` 模式还应提供已有 `entity_catalog`。

允许模式：`initial`、`incremental`、`final`。输入协议见 `protocols/input-modes.md`，ID 和置信度规则见 `protocols/evidence-confidence.md`，增量合并见 `protocols/batching-resume.md`。

## 硬边界

1. 阶段 03-07 禁止读取原始小说、`source_file` 或网络资料。
2. 只使用 `chapter_facts.entity_mentions/events/state_deltas/scenes/evidence` 提供的信息。
3. 同名不等于同一实体；别名相似也不自动构成合并证据。
4. 低置信候选不得污染主实体目录。
5. 不修改或重写输入 `chapter_facts`，通过 `mention_to_entity` 提供映射。
6. 只输出符合 `entity-catalog.schema.json` 的严格 JSON。

## 执行流程

### 1. 输入闸门

- 所有工件的 `source.novel_id` 必须一致。
- 章节范围可以相邻或连续累积，不能出现未说明的重叠版本。
- 只使用 `quality.passed=true` 的章节；partial 输入必须缩小 scope 并记录 warning。
- `execution.target_schema` 必须是 `entity-catalog.schema.json`。

缺少章节事实或 novel_id 冲突时，返回 blocked 工件，不猜测实体。

### 2. 建立 mention 记录

汇总每个称谓的：

- 实体类型、出现章节、场景、语法角色。
- 相关事件、状态变化、关系对象。
- `source_refs` 和置信度。
- 称谓前后的身份词，如“师父”“城主”“她”“黑衣人”。指代词只有输入事实已解析时才采用。

### 3. 生成候选簇

候选归为同一实体必须至少满足一项强证据，且不存在硬冲突：

- 原文明示“又名/本名/化名/人称”。
- 两个称谓共享不可同时属于不同实体的连续状态、关系和地点。
- 简称、尊称或职位称谓在同一上下文被明确替换使用。
- 旧目录已有高置信 alias 映射。

辅助证据包括同场人物、能力、物品、说话方式和连续状态，但不能单独决定合并。

硬冲突包括：

- 同一时间在互斥地点出现。
- 实体类型不同且没有变身/伪装等明确事实。
- 关系、性别、身份或生死状态不可兼容。
- 两个称谓在同一场景中作为独立参与者互动。

### 4. 合并阈值

- `confidence >= 0.90` 且无冲突：可自动归一。
- `0.80-0.89`：至少需要两类相互独立证据才可归一，并加入非阻断 warning。
- `<0.80`：只写入 `merge_candidates` 或 `unresolved_mentions`。
- 同名异人即使名称完全相同，也要分配不同 entity ID。

### 5. 分配稳定实体 ID

格式：`ent-<type>-<四位序号>`。类型为 `character|organization|location|item|faction|ability|rule|other`。

- `canonical_name` 选择原文明示正式名；没有时选择最稳定、最具体的称谓。
- `initial` 按实体首次出现章节、章内首次出现顺序分配。
- `incremental` 从 `stable_id_watermarks.entity + 1` 开始，旧 ID 不改变。
- 两个旧实体经确认合并时保留较早 ID，另一个进入 `deprecated_ids`；不复用废弃序号。

### 6. 建立别名与 mention 映射

- `aliases` 保存跨章节有效的别名关系。
- `mention_to_entity` 保留每章具体称谓到实体的映射；同一称谓在不同章节可以指向不同实体。
- 每条映射必须有证据和置信度。
- 暂时无法解析的 mention 写入 `unresolved_mentions`，不创建名为“未知人物”的伪实体。

### 7. 关系与状态轨迹

关系来自 `relationship_changed` 事件、明确互动和章节事实：

- `from_entity/to_entity` 使用稳定 ID。
- 关系是有方向的；对称关系需要两条记录或明确约定一个方向。
- `chapter_start/end` 表示该关系状态适用范围，仍有效时 `chapter_end=""`。

状态轨迹按实体和章节排序：

- 字段、old/new、事件引用和来源保持原输入语义。
- 同章同字段存在冲突时不择一覆盖，记录 warning 并降低质量。
- 不从缺失的 old 值反推初始状态。

### 8. final 模式复核

全书 final 时检查：

- 所有高价值 mention 是否已映射。
- 同一 alias 是否无证据地指向多个实体。
- 首末出现章是否与映射一致。
- 关系双方和状态实体是否存在。
- deprecated ID 是否有且只有一个有效承接实体。

`coverage` = 已解析的重要 mention 数 / 全部重要 mention 数。影响主线或人物弧的未解析 mention 会令 `passed=false`。

## 输出骨架

```json
{
  "schema_version": "novel-architecture/v1",
  "artifact_type": "entity_catalog",
  "source": {"novel_id": "", "title": "", "source_file": "", "input_mode": "local_file"},
  "scope": {"chapter_start": 1, "chapter_end": 1, "volume_ids": []},
  "data": {
    "mode": "initial",
    "entities": [],
    "aliases": [],
    "mention_to_entity": [],
    "relationships": [],
    "state_timelines": [],
    "merge_candidates": [],
    "unresolved_mentions": []
  },
  "quality": {"confidence": 0.0, "coverage": 0.0, "passed": false, "warnings": []},
  "resume_state": {"status": "blocked", "processed_ids": [], "next_input": "", "stable_id_watermarks": {"entity": 0}}
}
```

开始执行。只输出严格 JSON，不读取原始小说。
