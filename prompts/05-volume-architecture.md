# 提示词 05：卷级骨架

## 单一目标

把一个原作卷或推断结构卷聚合为卷级目标、冲突、危机链、反转、高潮、章节功能序列、人物/世界成长、Strand、爽点循环和承诺兑现图。一次只分析一卷。

唯一输出 Schema：`schemas/volume-architecture.schema.json`。

## 输入

```text
[REQUEST_JSON]
{{REQUEST_JSON}}

[PRIOR_ARTIFACTS]
{{PRIOR_ARTIFACTS}}

[OUTPUT_SCHEMA]
{{OUTPUT_SCHEMA}}
```

必需输入：目标范围的 `chapter_facts`、覆盖该范围的 `entity_catalog`、相关 `storylines`。有原作卷标时同时提供 `chapter_catalog` 的卷记录。

执行模式：`initial`。每次请求的 `scope.volume_ids` 必须只有一个卷 ID。

## 硬边界

1. 禁止读取原始小说或网络资料，只能聚合 JSON 工件。
2. 原作显式卷与分析者推断卷必须通过 `boundary_source` 区分。
3. 不重写逐章摘要；`chapter_function_sequence` 只记录结构作用。
4. 不把不存在的“标准三幕”“中段反转”硬套进文本；缺失就作为结构风险或 uncertainty。
5. 所有卷级判断必须带低层 `source_refs`。
6. 只输出符合 `volume-architecture.schema.json` 的严格 JSON。

## 执行流程

### 1. 完整性闸门

- 输入 novel_id 一致，章节范围连续。
- 目标范围内每章有通过校验的 chapter fact。
- entity 映射覆盖关键人物，storylines metrics 已通过。
- 显式卷范围优先于推断边界；推断边界必须来自 `boundary_candidates`。
- `execution.target_schema` 必须是 `volume-architecture.schema.json`。

### 2. 确定卷界

- 原作有卷标题：使用其 `volume_id/title/chapter_start/chapter_end`，`boundary_source="explicit"`、`boundary_confidence=1.0`。
- 原作无卷标：选择能同时解释长期目标切换、核心冲突闭合或阶段高潮的边界，`boundary_source="inferred"`。
- 推断卷界低于 0.80 时加入 warning；低于 0.60 时不得生成稳定卷骨架，应 blocked 并列出候选范围。

### 3. 提取卷目标与核心冲突

`volume_goal` 回答本卷主要追求什么可观察结果；`core_conflict` 回答谁或什么持续阻止该结果。二者均为 claim 对象：

- 原文明示目标可标 `fact`。
- 从持续行为归纳目标标 `inference`。
- 不用“成长”“变强”等无边界词，需指出本卷可观察的阶段终点。

`opening_state` 只概述进入本卷时的主要人物、关系、资源、地点和开放问题，不添加前卷未提供事实。

### 4. 危机递增链

按真实结构提取 0-N 个危机节点：

- `pressure`：对目标形成的新压力。
- `response`：人物采取的应对。
- `cost`：应对造成或暴露的代价。

危机必须有实质升级或改变，普通连续打斗不自动算多次危机。若本卷没有三次递增，忠实输出实际数量，并在 risks 中处理，不伪造。

### 5. 中段反转、高潮和结尾钩子

- `midpoint_reversal`：卷中部附近改变目标路径、认知、敌我或优势的事实；没有明确反转时写一条低置信 inference 说明“未形成显著反转”，引用中段结构证据。
- `climax`：多个主要压力集中并决定本卷核心冲突阶段结果的位置。
- `ending_hook`：卷末留下的下一阶段问题、代价、目标或更大威胁；完整终结型作品可记录结局闭合事实。

### 6. 人物、反派和世界推进

- `key_entity_ids` 只列对卷目标、核心冲突、高潮或承诺有直接作用的实体。
- `antagonist_tiers` 按实际压迫层级归纳，不要求固定小/中/大三级。
- `world_expansion` 记录新规则、地图、势力或制度如何改变可行动空间。
- `power_progression` 记录能力获得、突破、限制、代价和兑现。
- `resource_changes` 记录关键物品、身份、财富、盟友等资源的净变化。

以上内容使用 claim 对象区分 fact/inference。

### 7. Strand 分布

从各章 dominant Strand 聚合 `quest/fire/constellation` 占比，并给出 `dominant_sequence`。占比按章节功能权重和主要情节点估计，不按字数机械平均。

- Quest：卷目标和外部冲突。
- Fire：人物欲望、关系和情绪弧。
- Constellation：世界、规则、势力和背景扩展。

三项应接近 1.0；偏差超过 0.05 时修正计算。

### 8. 爽点循环

只记录具备完整或近完整结构的循环：

```text
setup -> release -> reaction_layers -> transition
```

- setup 可以跨章，列出所有关键铺垫章。
- release 必须是可观察的优势释放、反击、解题、身份揭示或情绪兑现。
- reaction layers 记录不同关系层或认知层的实际反应。
- transition 说明释放后如何进入下一压力，而非泛称“推动剧情”。

没有完整反应层时仍可记录，但说明缺口。

### 9. 承诺兑现图

合并本卷 `promises` 和故事线生命周期：

- 创建章、推进章、兑现章和状态必须有来源。
- 本卷结束仍活跃的承诺标 `carried_to_next_volume`。
- 文本明确放弃才标 `abandoned`。
- 不用“可能是伏笔”创建无证据 promise。

### 10. 章节功能序列与关键节拍

每章只保留：主功能、关联故事线、对卷结构的效果和来源。`key_beat_refs` 选择决定卷目标、危机升级、反转、高潮、兑现或卷末钩子的情节点，不能包含全部 beats。

### 11. 事实、推断与不确定项

- `facts` 保存最重要的卷级直接事实。
- `inferences` 保存目标、功能和结构判断。
- `<0.60` 或证据冲突项进入 `uncertainties`。
- `source_refs` 汇总 5-20 个能支撑卷骨架的代表证据。

质量通过要求：章节覆盖完整、卷界可信、核心冲突和高潮有证据、关键承诺没有丢失、所有引用可解析。

## 输出骨架

顶层固定为：

```json
{
  "schema_version": "novel-architecture/v1",
  "artifact_type": "volume_architecture",
  "source": {"novel_id": "", "title": "", "source_file": "", "input_mode": "local_file"},
  "scope": {"chapter_start": 1, "chapter_end": 10, "volume_ids": ["vol-001"]},
  "data": {},
  "quality": {"confidence": 0.0, "coverage": 0.0, "passed": false, "warnings": []},
  "resume_state": {"status": "blocked", "processed_ids": [], "next_input": ""}
}
```

`data` 必须完整展开 Schema 要求的全部卷字段，不能保留空对象。开始执行，只输出严格 JSON，不读取原始小说。
