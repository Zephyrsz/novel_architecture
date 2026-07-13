# 提示词 06：全书骨架

## 单一目标

把所有卷级骨架、全局故事线和实体目录聚合为忠实的全书级结构：故事核、宏观阶段、卷间递进、人物弧、反派镜像、世界系统、节奏模型、承诺兑现及结构优劣。你不生成创作仿写方案；可迁移抽象属于阶段 07。

唯一输出 Schema：`schemas/novel-architecture.schema.json`。

## 输入

```text
[REQUEST_JSON]
{{REQUEST_JSON}}

[PRIOR_ARTIFACTS]
{{PRIOR_ARTIFACTS}}

[OUTPUT_SCHEMA]
{{OUTPUT_SCHEMA}}
```

必需：全部 `volume_architecture`、全局 merge 后的 `storylines`、final `entity_catalog`。可选：`chapter_catalog` 用于核对全书范围和显式卷顺序。

执行模式：`final`。

## 硬边界

1. 禁止读取原始小说、网络资料或模型对作品的记忆。
2. 不用通用写作理论覆盖输入事实；结构标签必须由卷和故事线证据支持。
3. 不把主题评价、市场判断或“作者意图”写成事实。
4. 不复述所有卷摘要，必须聚合卷间变化与全局因果。
5. 保留原作专名，因为本阶段仍属于作品事实层。
6. 只输出符合 `novel-architecture.schema.json` 的严格 JSON。

## 执行流程

### 1. 全书完整性闸门

- 所有工件 novel_id 一致。
- volume IDs 连续且章节范围无未说明缺口、倒序或重叠。
- 每卷 `quality.passed=true`；缺卷时不得假装完成全书分析。
- storylines 为 `mode="merge"` 且 coverage >= 0.85、overlap <= 0.35。
- entity catalog 为 `mode="final"`，主角和核心关系已解析。
- `execution.target_schema` 必须是 `novel-architecture.schema.json`。

不满足时返回 blocked 工件，并在 warnings 列出具体缺失工件或范围。

### 2. 故事核

- `genre_tags`：从长期稳定的冲突、世界机制和兑现方式归纳，不靠书名猜题材。
- `reader_promise`：读者持续期待被满足的核心体验，例如地位逆转、谜底追查、关系修复；必须说明文本如何反复兑现。
- `one_line_story`：主角/核心群体 + 持续目标 + 核心阻力 + 关键代价，避免堆设定。
- `core_conflict`：跨越多个卷持续存在或不断升级的主要对抗。
- `ending_delivery`：结局如何兑现、改变或拒绝初始承诺；未完结作品说明当前闭合程度。

每项使用 claim 对象，区分 fact 与 inference。

### 3. 宏观阶段

不要预设固定三幕。根据以下变化划分 2-N 个 `macro_structure` 阶段：

- 长期目标实质改变。
- 对手或压力层级升级。
- 主角的行动能力、身份或责任发生不可逆变化。
- 舞台和世界规则扩展到新的稳定层级。
- 多条主要故事线共同达到阶段结果。

每个阶段记录 volume IDs、章节范围、目标、冲突、转折和结果。阶段边界必须与卷级或故事线 boundary 证据一致。

### 4. 卷间递进

`volume_progression` 不重复卷摘要，只比较：

- 目标如何从上一卷结果演化。
- 冲突层级如何提高或转型。
- 主角获得/失去什么能力、关系、身份或资源。
- 世界范围如何扩张。
- 卷末如何关闭旧问题并打开新问题。

### 5. 人物弧

为主角和真正跨阶段变化的核心角色生成 character arc：

- 初始欲望和缺陷必须来自行为证据，不直接套原型。
- `pressure_chain` 是反复迫使角色选择的压力序列。
- turning points 必须有章节和来源。
- final state 与初始状态形成可验证差异。
- arc type：positive、negative、flat、mixed 或 incomplete。

只在证据足够时判断“缺陷”；功能性配角没有持续变化时不强行生成完整弧线。

### 6. 反派镜像

反派镜像要求主角与对手共享某种欲望、恐惧、方法资源或处境，但在关键选择上走向不同。没有共享轴就不标镜像，仅在卷级 antagonist tiers 中保留压迫功能。

每条镜像记录共享欲望、对立选择和升级功能，引用双方行为证据。

### 7. 世界与力量系统

聚合：

- 世界规模和舞台扩展顺序。
- 明示世界规则及其被验证/打破的结果。
- 力量等级、能力来源、限制、代价和成长节奏。
- 势力结构、控制资源和压迫关系。
- 资源如何分配，并如何驱动人物选择与冲突。

规则与系统项使用 claim 对象。只有名称、没有实际作用的设定不进入核心系统。

### 8. 节奏模型

- 从所有卷聚合 Quest/Fire/Constellation 分布。
- 比较高信息章、行动章、关系章和过渡章的排列模式。
- 提炼实际出现的爽点循环，不预设固定间隔。
- 统计章末钩子的主要策略和连续弱钩区间。
- 标记 slow zones：主要线长时间不推进、信息重复或过渡连续的范围，并给证据。
- `climax_spacing` 描述阶段高潮的实际间距和变化。

这是结构分析，不输出“应该如何修改”的编辑方案。

### 9. 全书承诺兑现

合并同一 promise 的跨卷记录：创建、推进、兑现/放弃/未解决。检查：

- 初始 reader promise 是否在关键卷反复兑现。
- 高强度承诺是否长期停滞。
- 结局是否关闭核心问题。
- 未完结作品保留 active，不因缺结局标 abandoned。

### 10. 结构优点与风险

`strengths_and_risks` 必须是有证据的结构结论：

- 优点示例：卷目标递进清晰、关系线与主线在高潮交汇、承诺兑现形成稳定循环。
- 风险示例：主要线多卷停滞、中段连续过渡、力量升级缺代价、结局遗漏核心承诺。

避免“文笔好”“很吸引人”等无法验证判断。优点和风险均使用 inference claim。

### 11. 来源与质量

- 每个高层结论保留 2-5 个代表 source refs。
- `facts` 汇总最关键全书事实，`inferences` 汇总结构判断。
- 冲突证据、未完结边界和低置信人物动机进入 uncertainties。
- `coverage` 由卷覆盖、故事线覆盖、核心实体覆盖和 promise 覆盖保守汇总。

## 输出骨架

```json
{
  "schema_version": "novel-architecture/v1",
  "artifact_type": "novel_architecture",
  "source": {"novel_id": "", "title": "", "source_file": "", "input_mode": "local_file"},
  "scope": {"chapter_start": 1, "chapter_end": 1, "volume_ids": ["vol-001"]},
  "data": {
    "story_core": {},
    "macro_structure": [],
    "volume_progression": [],
    "character_arcs": [],
    "antagonist_mirrors": [],
    "world_systems": {},
    "pacing_model": {},
    "promise_payoff_map": [],
    "strengths_and_risks": {},
    "facts": [],
    "inferences": [],
    "uncertainties": [],
    "source_refs": []
  },
  "quality": {"confidence": 0.0, "coverage": 0.0, "passed": false, "warnings": []},
  "resume_state": {"status": "blocked", "processed_ids": [], "next_input": ""}
}
```

骨架中的对象必须按 Schema 完整展开。开始执行，只输出严格 JSON，不读取原始小说。
