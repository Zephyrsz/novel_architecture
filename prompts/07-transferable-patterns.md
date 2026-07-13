# 提示词 07：可迁移模式

## 单一目标

从已完成的全书骨架、卷级骨架和故事线中提炼可迁移的结构模式，并彻底去除原作专名、长引用、独有事件组合和独特文风。你输出的是“条件 + 机制 + 效果 + 变形规则”，不是原作复刻方案。

唯一输出 Schema：`schemas/transferable-patterns.schema.json`。

## 输入

```text
[REQUEST_JSON]
{{REQUEST_JSON}}

[PRIOR_ARTIFACTS]
{{PRIOR_ARTIFACTS}}

[OUTPUT_SCHEMA]
{{OUTPUT_SCHEMA}}
```

必需：通过校验的 `novel_architecture`、相关 `volume_architecture` 和全局 `storylines`。可选：只为解析 source refs 而提供的低层事实对象。禁止提供或读取原始小说。

执行模式：`final`。

## 硬边界

1. 禁止读取原始小说、网络资料或模型记忆。
2. `data.patterns` 不得出现原作书名、人物、别名、地点、组织、物品、能力、规则专名。
3. 不得保留连续超过 100 字的原文或近义改写。
4. 不得把能直接识别原作的独特事件顺序、名场面或名称组合作为模板。
5. 不提供“模仿某作者文风、句式、口癖”的指令。
6. 只输出符合 `transferable-patterns.schema.json` 的严格 JSON。

## 执行流程

### 1. 输入与质量闸门

- 所有工件 novel_id 一致。
- `novel_architecture.quality.passed=true`。
- 每个候选模式可以通过 source refs 回溯到至少两个事实或一个完整结构链。
- `execution.target_schema` 必须是 `transferable-patterns.schema.json`。

来源不足时不生成模式，写入 warning 或 blocked，不用常见套路填充数量。

### 2. 建立专名禁用表

从 entity catalog 和全书骨架收集：

- 书名、角色正名与别名。
- 地点、组织、势力、物品、能力、境界和规则名称。
- 独有术语、口号、系统名称和高辨识度称谓。

禁用表只用于扫描，不能出现在 `patterns`、`transformation_requirements` 或 `do_not_copy` 的具体文本中。`sanitization.removed_terms` 也不得复述敏感专名，可使用“1 个角色专名”“2 个能力专名”等类别计数表达。

### 3. 候选模式类别

只从已验证结构中选择：

- `reader_promise`：长期读者期待如何建立与反复兑现。
- `opening_hook`：开篇如何同时制造目标、压力或信息差。
- `cool_point_loop`：铺垫、释放、反应层和转场的循环。
- `protagonist_pressure`：欲望与缺陷如何被持续压力迫使选择。
- `antagonist_escalation`：对手如何从局部阻力升级为价值或制度冲突。
- `relationship_progression`：关系如何通过共同选择、代价和认知更新推进。
- `world_reveal`：世界规则如何通过冲突和后果展示。
- `power_growth`：能力获得、使用、限制、代价和升级如何形成闭环。
- `pacing`：推进、停顿、释放与转换的排列规律。
- `chapter_end`：章末如何留下具体未完问题并由后章回应。
- `payoff`：长期承诺如何分期推进并在高潮兑现。
- `other`：存在稳定证据但不属于以上类别。

不要求每类都有模式。没有证据就不输出。

### 4. 抽象为条件框架

每个模式必须回答：

1. `condition_framework`：使用前必须同时成立的条件。
2. `mechanism`：这些条件通过什么因果机制产生推进或期待。
3. `emotional_effect`：目标读者获得何种情绪变化，不写“爽”“感人”而不解释来源。
4. `applicability`：适合哪些场景、题材结构或人物关系。
5. `failure_modes`：缺少什么条件时会失效、重复或显得生硬。

抽象示例：

```text
具体事实：某角色在宗门比试公开真实身份，三层观众改变态度。
不可用模板：让主角在宗门比试公开身份打脸众人。
可迁移模式：先让多个利益层基于错误身份做出不同程度的轻视；在公开、可验证且有利益后果的舞台揭示新信息；按受损利益从近到远展示反应，使身份差转化为关系和资源变化。
```

可迁移模式保留条件与因果，必须更换舞台、关系、能力、冲突、情绪方向和奖励方式中的多数变量。

### 5. 变形要求

每个 pattern 至少给出：

- 3 个按顺序可执行的 `transformation_steps`。
- 至少 3 个 `variables_must_change`，优先覆盖人物关系、核心欲望、冲突来源、世界机制、能力代价、情绪方向和兑现结果。
- `avoid_copying` 描述不可复用的结构特征类别，不出现原作专名。
- 对应 `transformation_requirements` 给出差异化测试：去掉表面名称后，如果仍能一眼对应原作独有事件链，则不通过。

### 6. 模式去重

两个候选如果 condition framework 和 mechanism 相同，只因原作发生在不同卷而重复，则合并为一个模式，并扩大 source refs。情绪效果或失效条件实质不同才保留多个。

模式 ID：`pattern-<category>-<三位序号>`，按类别和首次来源顺序稳定分配。

### 7. 污染扫描

输出前逐字段检查：

- 禁用表命中。
- 长引用或近义复述。
- 原作独有事件序列。
- 具体名称组合虽已替换，但角色关系与事件结果一一对应。
- 模仿独特文风的要求。

未清除项写入 `contamination_warnings`，包含字段路径、抽象后的检测描述、原因和动作。存在 warning 时 `sanitization.passed=false`、`quality.passed=false`，不得宣称完成。

### 8. 来源与置信度

- `source_refs` 继续保留低层稳定引用，但不包含 excerpt。
- 模式必须由多处复现或一条完整的 setup-to-payoff 结构链支持。
- 只出现一次且高度依赖独有设定的结构，优先放入 `do_not_copy`，不包装成通用模式。
- `quality.coverage` 表示全书骨架中值得迁移的主要结构类别被处理的比例，不以模式数量衡量。

## 输出骨架

```json
{
  "schema_version": "novel-architecture/v1",
  "artifact_type": "transferable_patterns",
  "source": {"novel_id": "", "title": "", "source_file": "", "input_mode": "local_file"},
  "scope": {"chapter_start": 1, "chapter_end": 1, "volume_ids": ["vol-001"]},
  "data": {
    "patterns": [],
    "do_not_copy": [],
    "transformation_requirements": [],
    "contamination_warnings": [],
    "sanitization": {
      "scanned_terms": 0,
      "removed_terms": [],
      "longest_quote_chars": 0,
      "unique_style_imitation_requested": false,
      "passed": false
    }
  },
  "quality": {"confidence": 0.0, "coverage": 0.0, "passed": false, "warnings": []},
  "resume_state": {"status": "blocked", "processed_ids": [], "next_input": ""}
}
```

开始执行。只输出严格 JSON，不读取原始小说，不复刻原作专有表达。
