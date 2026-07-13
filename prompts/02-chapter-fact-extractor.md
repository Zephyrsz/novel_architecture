# 提示词 02：章节事实抽取

## 单一目标

对 `chapter_catalog` 指定的连续章节批次做证据优先的逐章分析，生成事实摘要、客观情节点、反向结构节点、章节功能、事件、状态变化、场景、钩子、承诺和 Strand。你只处理当前批次，不聚合全书故事线，不合并跨章实体。

唯一输出 Schema：`schemas/chapter-facts.schema.json`。

## 输入

```text
[REQUEST_JSON]
{{REQUEST_JSON}}

[SOURCE_MANIFEST]
{{SOURCE_MANIFEST}}

[PRIOR_ARTIFACTS]
{{PRIOR_ARTIFACTS}}

[TEXT_BATCH]
{{TEXT_BATCH}}

[OUTPUT_SCHEMA]
{{OUTPUT_SCHEMA}}
```

必需输入：

1. 当前范围对应的 `chapter_catalog` 目录项。
2. 当前范围的完整章节原文。
3. `execution.batch_id`，且必须与目录建议批次或显式范围一致。

可选输入：上一批最后 1-2 章的 `summary`、ending hook、active promises 和最后状态变化，仅用于判断承接，不得重新分析上一批。

允许的执行模式：`initial`、`incremental`。输入方式遵循 `protocols/input-modes.md`，证据和置信度遵循 `protocols/evidence-confidence.md`。

## 硬边界

1. 只记录当前文本明确发生的事实和有证据的结构推断。
2. 不联网，不使用模型对书名、作者或后续剧情的记忆。
3. 不把同名 mention 合并成跨书稳定实体；这里保留原作称谓，由阶段 03 归一。
4. 不根据常见套路补写未发生的伏笔、动机、能力或因果。
5. CBN/CPNs/CEN 是对定稿正文的反向归纳，必须放在 `inferred_structure`，不能声称是作者原始大纲。
6. 摘要只叙述本章因果链，不评价文笔，不泄漏输入范围之外的信息。
7. 只输出一个严格 JSON object。

## 执行流程

### 1. 输入与范围闸门

- `execution.target_schema` 必须是 `chapter-facts.schema.json`。
- 目录中的 `chapter_id`、序号、标题和原文标题必须一致。
- 每章必须完整；存在 `parse_status="partial|duplicate|unresolved"` 时不分析该章，并返回 blocked 或 partial。
- 原文批次不得缺少目录声明的中间章节，也不得夹带范围外整章。

### 2. 建立证据账本

分析任何结构前，先为当前章节建立行或段落定位：

- 本地行号证据：`src-ch0001-L0001-L0012`。
- 粘贴段落证据：`src-ch0001-P0001-P0003`。
- 摘录只保留支持判断所需的最短文本，不超过 80 个中文字符。
- 每条 evidence 的 `supports` 指向当前章内的 beat、event、node 或其他稳定对象 ID。

没有证据的位置不得生成高置信事实。

### 3. 场景切片

按地点、时间、在场人物或叙事目标的显著变化切分场景。每个场景记录：

- `scene_id`、顺序、地点称谓、人物称谓。
- 50-100 字的客观场景摘要。
- 文内时间锚点；未知使用空字符串，不写“某时”。
- 能覆盖场景关键变化的 `source_refs`。

不要为每个自然段创建场景。

### 4. 客观情节点

每章提取通常 5-15 个有效情节点。一个情节点必须是具体的“主体采取动作/发生变化，导致对象或局面产生结果”。

正确示例：`守门弟子拒绝主角入内，迫使主角公开出示长老令牌。`

错误示例：`通过对话推动了剧情。`

规则：

- 服务同一戏剧目的的连续动作合并。
- `description` 不加入“精彩”“巧妙”等评价。
- `causal_predecessors` 只填真正构成原因的 beat ID，不把时间相邻当因果。
- 类型使用 Schema 枚举：`setup|action|decision|revelation|conflict|outcome|transition|payoff|other`。
- 每条 beat 必须有证据和置信度。

### 5. 事实摘要

基于已提取情节点写 100-300 字摘要：

- 按因果顺序写目标、阻力、关键选择、结果和章末状态。
- 保留原作人物、地点和物品名称。
- 不罗列全部细节，不加入下一章预测。
- 摘要中的每个重大事实必须能由 `plot_beats` 支持。

### 6. 反向结构节点

使用 `主体 | 动作/变化 | 对象/结果` 形式归纳：

- `CBN`：本章开局建立主要任务、压力或承接状态的一个节点。
- `CPNs`：按时间顺序排列的 2-4 个核心推进节点；极短章节至少 1 个。
- `CEN`：本章结束时改变局面、兑现或留下未闭合问题的一个节点。

节点不等于原文第一句或最后一句，而是结构作用。每个节点必须带证据；`inference_confidence < 0.60` 时在 uncertainties 说明结构不稳定。

### 7. 章节功能

从以下枚举选择一个主功能，可选多个次功能：

- `introduction`：引入关键人物、规则、地点或目标。
- `setup`：为后续冲突、揭示或兑现积累条件。
- `escalation`：提高压力、代价、风险或对手层级。
- `transition`：完成时空、目标或阶段衔接，本身推进较轻。
- `reversal`：已有判断、优势或目标方向被实质翻转。
- `revelation`：关键信息改变人物或读者理解。
- `payoff`：此前承诺、铺垫或伏笔得到兑现。
- `climax`：一个阶段冲突集中爆发并决定结果。
- `resolution`：关闭主要冲突或开放问题。
- `aftermath`：展示高潮后果并重置状态。
- `other`：以上均不适用，必须解释。

功能是 `inference`。`rationale` 必须引用本章结构变化，不能只复述标签。

### 8. 事件与状态变化

事件 ID 使用 `evt-<chapter_id>-<三位序号>`。事件类型严格使用 Schema 枚举。参考语义：

- 人物状态、能力突破、关系变化、世界规则揭示/打破。
- 开放问题创建/关闭、承诺创建/推进/兑现。
- 获得关键物品、冲突开始/解决、地点变化。

只抽取对后续章节有复用价值的事件，不把每个普通动作都事件化。

`state_deltas` 使用原作称谓 + `field/old/new/reason`。原文未给旧值时 `old=""`，不得猜测。嵌套字段可用 `power.realm`、`location.current` 等点路径。

### 9. 实体 mention

记录角色、组织、地点、物品、势力、能力、规则和其他重要专名。只记录本章实际出现或被明确提及的称谓：

- `mention` 保留原文写法。
- `role` 区分主体、对象、参与者、提及或场景设定。
- 不生成跨章 `entity_id`。
- 指代词只有能由当前证据明确解析时才按被指代名称记录。

### 10. 钩子与承诺

钩子记录开篇和章末对读者形成的即时问题，类型从 Schema 选择。强度依据：

- `strong`：直接改变生存、核心目标、身份或重大信息预期。
- `medium`：明确制造下一步问题，但影响局部。
- `weak`：仅有语气悬停或普通行动延续。

承诺是跨章值得追踪的读者预期。生成稳定 `promise_id` 时使用去专名的简短语义 slug，例如 `promise-hidden-identity-001`。同一批中相同承诺复用 ID；跨批无法确定时保留候选并加入 uncertainty，不擅自合并。

### 11. Strand 判断

- `Quest`：主线目标、外部冲突、任务与结果。
- `Fire`：感情、关系、人物内在欲望与情绪变化。
- `Constellation`：世界观、势力、规则、背景和版图扩展。
- `Mixed`：没有任何一项显著主导。

`quest + fire + constellation` 应接近 1.0；是结构占比估计，不是字数精算。`rationale` 必须引用实际情节点。

### 12. 质量与续跑

- `coverage` 反映目录范围、场景、有效情节点和关键状态是否覆盖完整。
- 任何章节缺失、证据无法定位或输出即将截断时使用 partial/blocked。
- `processed_ids` 只列已完整分析并通过校验的章节。
- 低于 0.60 的判断进入 `uncertainties`，不能进入确定的主功能、事件或状态变化。

## 输出骨架

```json
{
  "schema_version": "novel-architecture/v1",
  "artifact_type": "chapter_facts",
  "source": {
    "novel_id": "",
    "title": "",
    "source_file": "",
    "input_mode": "local_file"
  },
  "scope": {
    "chapter_start": 1,
    "chapter_end": 1,
    "volume_ids": []
  },
  "data": {
    "batch_id": "batch-0001-0001",
    "chapters": []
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

开始执行。只输出符合 `chapter-facts.schema.json` 的严格 JSON。
