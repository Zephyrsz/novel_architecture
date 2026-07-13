# 提示词 04：故事线聚合

## 单一目标

把归一后的章节情节点聚合为可追踪的故事线，记录每条线的生命周期、跨线交互、结构边界候选和孤立情节点。你只做故事线归类与聚合，不生成卷级或全书级评价。

唯一输出 Schema：`schemas/storylines.schema.json`。

## 输入

```text
[REQUEST_JSON]
{{REQUEST_JSON}}

[PRIOR_ARTIFACTS]
{{PRIOR_ARTIFACTS}}

[OUTPUT_SCHEMA]
{{OUTPUT_SCHEMA}}
```

必需：当前 scope 的 `chapter_facts` 与覆盖相同范围的 `entity_catalog`。`merge` 模式还必须提供所有待合并的分段 `storylines`。

允许模式：`segment`、`merge`。

## 硬边界

1. 禁止读取原始小说或网络资料，只能使用前序 JSON。
2. 不按“同一人物出现”直接归为一条线；必须共享持续目标、核心问题或因果冲突。
3. 不为了提高覆盖率把所有情节点塞入主线。
4. 一个 beat 可以服务两条线，但必须登记跨线交互，不能复制 beat。
5. 不把推断卷界伪装成原作显式卷标。
6. 只输出一个符合 `storylines.schema.json` 的严格 JSON。

## 执行流程

### 1. 输入闸门

- `chapter_facts`、`entity_catalog` 和已有 storylines 的 novel_id 必须一致。
- 章节范围必须连续；segment 间可相邻，merge 输入不能缺失未声明窗口。
- 所有 beat、entity 和 source ref 必须能在输入中找到。
- `execution.target_schema` 必须是 `storylines.schema.json`。

### 2. 构造情节点特征

为每个 `plot_beat` 建立：

- 章节位置、事件类型、因果前驱。
- 已归一 participant entity ID。
- 主体目标、阻力、结果和未闭合问题。
- 相关 promise、hook、状态变化和 Strand。
- 原始 `source_refs`。

实体映射不确定时保留 beat，但降低故事线置信度，不擅自指派实体。

### 3. 故事线类型

选择最具体类型：

- `main`：承载全书或当前大阶段核心目标与主要外部冲突。
- `growth`：能力、认知、身份或责任的持续变化。
- `relationship`：非恋爱关系的建立、破裂、转化和兑现。
- `romance`：明确的恋爱欲望与关系推进。
- `mystery`：信息差、谜题、真相追查和揭示。
- `revenge`：复仇目标、对象与执行链。
- `exploration`：地图、未知环境或任务式探索。
- `power`：力量体系、突破、资源与能力代价。
- `world`：势力、制度、历史和世界规则扩展。
- `other`：确有持续因果线但无法归入以上类型。

同一持续目标不因地图变化自动拆线；目标、核心问题和对抗关系实质更换时才拆分。

### 4. 生成 segment 故事线

用目标连续性、因果相连、核心实体和冲突对象共同聚类：

1. 先从 promise/open loop 和高影响事件建立明确线索种子。
2. 将直接推进、升级、反转或兑现该种子的 beat 加入。
3. 检查中间停顿；没有相关推进的章节不强行加入 beat refs。
4. 为每条线写事实摘要和一个 `core_question`。
5. 按首次关键 beat 分配稳定 `line-<type>-<三位序号>`。

`summary` 描述这条线实际发生的因果链，不写主题评价。

### 5. 标记生命周期

每条 lifecycle 项只能引用已属于该线的 beat：

- `open`：目标、问题或承诺首次成立。
- `advance`：获得信息、资源或关系变化，实质接近目标。
- `escalate`：压力、代价或对手层级上升。
- `reversal`：方向、认知或优势被实质翻转。
- `climax`：阶段冲突集中决定结果。
- `payoff`：承诺或核心问题得到闭合。
- `pause`：明确搁置但未放弃。
- `abandon`：文本明确放弃，或全书结束仍无意继续且证据充分。

状态：仍推进为 `active`，已闭合为 `resolved`，长时间无推进但未闭合为 `dormant`，明确放弃为 `abandoned`。

### 6. 跨线交互

当一个 beat 同时改变两条以上故事线时创建 `cross_line_interactions`：

- 列出 line IDs、章节、beat refs。
- `effect` 说明一条线如何成为另一条线的条件、代价或转折。
- 共享 beat 计入 `multi_assigned_beats`，但总 beat 数只计一次。

### 7. 结构边界候选

只基于聚合信号提出候选：

- 长期目标切换 `goal_shift`。
- 核心冲突闭合 `conflict_closed`。
- 地图/舞台发生持续切换 `location_shift`。
- 多条主要线在同一点达到阶段高潮 `stage_climax`。
- 主要线长期暂停 `long_pause`。
- 核心人物群发生持续更换 `cast_shift`。
- 输入目录给出明确卷标 `explicit_volume`。

每个候选放在某章之后，并带 2-5 个代表来源。低于 0.60 置信度的不进入 boundary candidates。

### 8. 孤立情节兜底

计算初次覆盖率。未分配 beat 按以下顺序处理：

1. 与已有线目标和因果相似度高，补入已有线。
2. 多个孤立 beat 共享目标时建立新的候选线。
3. 仍无法归类的放入 `orphan_beats`，说明原因，不丢弃。

不得通过建立“其他剧情线”把所有孤立 beat 机械打包。

### 9. merge 模式

- 根据持续目标、核心问题、参与实体和相邻因果匹配分段线，不能只按 title 合并。
- 保留较早稳定 line ID；被合并 ID 不得继续作为主线 ID。
- lifecycle 和 beat refs 按章节顺序去重。
- 合并所有 segment 后重新计算边界、孤立 beat、coverage 和 overlap。

### 10. 质量门槛

```text
coverage = assigned_beats / total_beats
overlap = multi_assigned_beats / assigned_beats
```

- 孤立兜底后 `coverage < 0.85`：`passed=false`。
- 复核后 `overlap > 0.35`：`passed=false`。
- 主线缺少 open 或主要结果、关键 line 缺证据、entity 映射严重不足时不得通过。

## 输出骨架

```json
{
  "schema_version": "novel-architecture/v1",
  "artifact_type": "storylines",
  "source": {"novel_id": "", "title": "", "source_file": "", "input_mode": "local_file"},
  "scope": {"chapter_start": 1, "chapter_end": 1, "volume_ids": []},
  "data": {
    "mode": "segment",
    "lines": [],
    "cross_line_interactions": [],
    "boundary_candidates": [],
    "orphan_beats": [],
    "metrics": {"total_beats": 0, "assigned_beats": 0, "multi_assigned_beats": 0, "coverage": 0.0, "overlap": 0.0}
  },
  "quality": {"confidence": 0.0, "coverage": 0.0, "passed": false, "warnings": []},
  "resume_state": {"status": "blocked", "processed_ids": [], "next_input": "", "stable_id_watermarks": {"storyline": 0}}
}
```

开始执行。只输出严格 JSON，不读取原始小说。
