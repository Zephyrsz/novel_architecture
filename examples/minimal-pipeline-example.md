# 三章最小流水线示例

本示例使用虚构小说《雾港灯火》说明阶段 01-07 的 ID 和证据如何传递。为控制篇幅，原文只保留分析所需事实：

```text
第一卷 失明的灯
第1章 熄灭的塔
林澈回到雾港，发现灯塔熄灭。老守塔人留下的日志写明三日内若不复灯，雾中航道将彻底封闭。林澈决定接手修复。

第2章 缺失的镜片
林澈拆开灯室，发现核心镜片被人取走。港务会拒绝开放仓库，他只得用父亲留下的旧镜片试验，但旧镜片承受不了满功率。

第3章 第一次复灯
浓雾提前压港。林澈降低灯塔功率，以旧镜片点亮窄幅航道，救回一艘渔船。灯塔重燃后，外海传来另一座灯塔的回应。
```

本地模式把原文放在 `/books/雾港灯火.md`；聊天模式把上述内容作为 `TEXT_BATCH`。两种模式产生相同结构的 JSON。

## 01 章节目录

```json schema=chapter-catalog.schema.json
{
  "schema_version": "novel-architecture/v1",
  "artifact_type": "chapter_catalog",
  "source": {
    "novel_id": "fog-harbor-lamp",
    "title": "雾港灯火",
    "source_file": "/books/雾港灯火.md",
    "input_mode": "local_file"
  },
  "scope": {
    "chapter_start": 1,
    "chapter_end": 3,
    "volume_ids": ["vol-001"]
  },
  "data": {
    "catalog_mode": "initial",
    "chapters": [
      {"chapter_id": "ch0001", "ordinal": 1, "title": "熄灭的塔", "heading": "第1章 熄灭的塔", "volume_id": "vol-001", "source_range": {"kind": "line", "start": 2, "end": 4}, "word_count": 55, "parse_status": "complete"},
      {"chapter_id": "ch0002", "ordinal": 2, "title": "缺失的镜片", "heading": "第2章 缺失的镜片", "volume_id": "vol-001", "source_range": {"kind": "line", "start": 5, "end": 7}, "word_count": 60, "parse_status": "complete"},
      {"chapter_id": "ch0003", "ordinal": 3, "title": "第一次复灯", "heading": "第3章 第一次复灯", "volume_id": "vol-001", "source_range": {"kind": "line", "start": 8, "end": 10}, "word_count": 58, "parse_status": "complete"}
    ],
    "volumes": [
      {"volume_id": "vol-001", "title": "失明的灯", "chapter_start": 1, "chapter_end": 3, "boundary_source": "explicit", "source_ref": "src-ch0001-L0001-L0001"}
    ],
    "anomalies": [],
    "recommended_batches": [
      {"batch_id": "batch-0001-0003", "chapter_ids": ["ch0001", "ch0002", "ch0003"], "chapter_start": 1, "chapter_end": 3, "estimated_chars": 173, "continuity_context": {"previous_chapter_ids": [], "next_chapter_ids": []}}
    ]
  },
  "quality": {"confidence": 1.0, "coverage": 1.0, "passed": true, "warnings": []},
  "resume_state": {"status": "complete", "processed_ids": ["ch0001", "ch0002", "ch0003"], "next_input": ""}
}
```

## 02 章节事实

```json schema=chapter-facts.schema.json
{
  "schema_version": "novel-architecture/v1",
  "artifact_type": "chapter_facts",
  "source": {"novel_id": "fog-harbor-lamp", "title": "雾港灯火", "source_file": "/books/雾港灯火.md", "input_mode": "local_file"},
  "scope": {"chapter_start": 1, "chapter_end": 3, "volume_ids": ["vol-001"]},
  "data": {
    "batch_id": "batch-0001-0003",
    "chapters": [
      {
        "chapter_id": "ch0001",
        "ordinal": 1,
        "title": "熄灭的塔",
        "summary": "林澈回到雾港，发现灯塔熄灭，并从老守塔人的日志得知三日内必须复灯，否则航道将封闭。他决定接手修复。",
        "plot_beats": [
          {"beat_id": "beat-ch0001-001", "sequence": 1, "beat_type": "decision", "description": "林澈得知三日复灯期限后决定接手修复灯塔。", "participants": ["林澈"], "causal_predecessors": [], "source_refs": ["src-ch0001-L0003-L0004"], "confidence": 0.99}
        ],
        "inferred_structure": {
          "cbn": {"node_id": "cbn-ch0001", "statement": "灯塔熄灭 | 威胁 | 雾港航道", "source_refs": ["src-ch0001-L0003-L0003"], "confidence": 0.96},
          "cpns": [{"node_id": "cpn-ch0001-001", "statement": "日志 | 给出 | 三日复灯期限", "source_refs": ["src-ch0001-L0003-L0004"], "confidence": 0.97}],
          "cen": {"node_id": "cen-ch0001", "statement": "林澈 | 决定接手 | 灯塔修复", "source_refs": ["src-ch0001-L0004-L0004"], "confidence": 0.98},
          "inference_confidence": 0.97
        },
        "chapter_functions": {"primary": "introduction", "secondary": ["setup"], "rationale": "本章引入灯塔危机、三日期限和主角目标。", "source_refs": ["src-ch0001-L0003-L0004"], "confidence": 0.96},
        "events": [
          {"event_id": "evt-ch0001-001", "event_type": "promise_created", "subject_mention": "林澈", "object_mentions": ["灯塔"], "description": "三日内修复灯塔的目标成立。", "payload": {"deadline": "三日"}, "source_refs": ["src-ch0001-L0003-L0004"], "confidence": 0.98}
        ],
        "state_deltas": [],
        "entity_mentions": [{"mention": "林澈", "entity_type": "character", "role": "subject", "source_refs": ["src-ch0001-L0003-L0004"], "confidence": 1.0}],
        "scenes": [{"scene_id": "scene-ch0001-001", "sequence": 1, "location_mention": "雾港灯塔", "character_mentions": ["林澈"], "summary": "林澈确认灯塔危机并承担修复任务。", "time_anchor": "三日期限开始", "source_refs": ["src-ch0001-L0003-L0004"]}],
        "hooks": [{"position": "ending", "hook_type": "goal", "question": "林澈能否在三日内修复灯塔？", "strength": "strong", "status": "opened", "source_refs": ["src-ch0001-L0004-L0004"]}],
        "promises": [{"promise_id": "promise-lighthouse-signal-001", "action": "created", "description": "在期限内恢复航道灯光。", "expected_payoff": "灯塔重新照亮可航行水道", "source_refs": ["src-ch0001-L0003-L0004"], "confidence": 0.98}],
        "strand": {"dominant": "Quest", "quest": 0.8, "fire": 0.0, "constellation": 0.2, "rationale": "主要篇幅建立修复任务，同时揭示雾港航道规则。", "source_refs": ["src-ch0001-L0003-L0004"]},
        "evidence": [{"source_ref": "src-ch0001-L0003-L0004", "chapter_id": "ch0001", "locator": {"kind": "line", "start": 3, "end": 4}, "excerpt": "日志写明三日内若不复灯，雾中航道将彻底封闭。林澈决定接手修复。", "supports": ["beat-ch0001-001", "evt-ch0001-001", "cbn-ch0001", "cen-ch0001"]}],
        "uncertainties": []
      },
      {
        "chapter_id": "ch0002",
        "ordinal": 2,
        "title": "缺失的镜片",
        "summary": "林澈发现灯塔核心镜片被取走，港务会又拒绝开放仓库。他只能尝试父亲留下的旧镜片，却确认旧镜片无法承受满功率。",
        "plot_beats": [{"beat_id": "beat-ch0002-001", "sequence": 1, "beat_type": "revelation", "description": "林澈发现核心镜片失踪，旧镜片又无法承担满功率。", "participants": ["林澈", "港务会"], "causal_predecessors": ["beat-ch0001-001"], "source_refs": ["src-ch0002-L0006-L0007"], "confidence": 0.99}],
        "inferred_structure": {
          "cbn": {"node_id": "cbn-ch0002", "statement": "林澈 | 拆检 | 灯塔灯室", "source_refs": ["src-ch0002-L0006-L0006"], "confidence": 0.95},
          "cpns": [{"node_id": "cpn-ch0002-001", "statement": "核心镜片 | 已被取走 | 修复受阻", "source_refs": ["src-ch0002-L0006-L0006"], "confidence": 0.99}],
          "cen": {"node_id": "cen-ch0002", "statement": "旧镜片 | 无法承受 | 满功率复灯", "source_refs": ["src-ch0002-L0007-L0007"], "confidence": 0.99},
          "inference_confidence": 0.97
        },
        "chapter_functions": {"primary": "escalation", "secondary": ["revelation"], "rationale": "修复任务同时遭遇核心部件失踪和替代品性能不足。", "source_refs": ["src-ch0002-L0006-L0007"], "confidence": 0.97},
        "events": [{"event_id": "evt-ch0002-001", "event_type": "promise_advanced", "subject_mention": "林澈", "object_mentions": ["旧镜片"], "description": "修复方案缩小为使用无法满功率运行的旧镜片。", "payload": {"limitation": "无法承受满功率"}, "source_refs": ["src-ch0002-L0007-L0007"], "confidence": 0.96}],
        "state_deltas": [{"subject_mention": "灯塔修复", "field": "available_power", "old": "未知", "new": "低于满功率", "reason": "只能使用旧镜片", "source_refs": ["src-ch0002-L0007-L0007"], "confidence": 0.94}],
        "entity_mentions": [{"mention": "林澈", "entity_type": "character", "role": "subject", "source_refs": ["src-ch0002-L0006-L0007"], "confidence": 1.0}],
        "scenes": [{"scene_id": "scene-ch0002-001", "sequence": 1, "location_mention": "灯塔灯室", "character_mentions": ["林澈"], "summary": "林澈确认关键部件失踪，并测试受限替代品。", "time_anchor": "三日期限内", "source_refs": ["src-ch0002-L0006-L0007"]}],
        "hooks": [{"position": "ending", "hook_type": "crisis", "question": "无法满功率的旧镜片能否让航道恢复？", "strength": "strong", "status": "opened", "source_refs": ["src-ch0002-L0007-L0007"]}],
        "promises": [{"promise_id": "promise-lighthouse-signal-001", "action": "advanced", "description": "找到受限但可试验的复灯方案。", "expected_payoff": "灯塔重新照亮可航行水道", "source_refs": ["src-ch0002-L0007-L0007"], "confidence": 0.96}],
        "strand": {"dominant": "Quest", "quest": 0.9, "fire": 0.0, "constellation": 0.1, "rationale": "本章集中升级修复阻力。", "source_refs": ["src-ch0002-L0006-L0007"]},
        "evidence": [{"source_ref": "src-ch0002-L0006-L0007", "chapter_id": "ch0002", "locator": {"kind": "line", "start": 6, "end": 7}, "excerpt": "核心镜片被人取走，旧镜片承受不了满功率。", "supports": ["beat-ch0002-001", "evt-ch0002-001", "cpn-ch0002-001", "cen-ch0002"]}],
        "uncertainties": []
      },
      {
        "chapter_id": "ch0003",
        "ordinal": 3,
        "title": "第一次复灯",
        "summary": "浓雾提前压港，林澈以降低功率的旧镜片点亮窄幅航道并救回渔船，完成第一次复灯。灯塔亮起后，外海另一座灯塔作出回应。",
        "plot_beats": [{"beat_id": "beat-ch0003-001", "sequence": 1, "beat_type": "payoff", "description": "林澈降低功率点亮窄幅航道，救回渔船并收到外海灯塔回应。", "participants": ["林澈"], "causal_predecessors": ["beat-ch0002-001"], "source_refs": ["src-ch0003-L0009-L0010"], "confidence": 0.99}],
        "inferred_structure": {
          "cbn": {"node_id": "cbn-ch0003", "statement": "浓雾 | 提前压近 | 雾港", "source_refs": ["src-ch0003-L0009-L0009"], "confidence": 0.99},
          "cpns": [{"node_id": "cpn-ch0003-001", "statement": "林澈 | 降低功率点亮 | 窄幅航道", "source_refs": ["src-ch0003-L0009-L0010"], "confidence": 0.99}],
          "cen": {"node_id": "cen-ch0003", "statement": "外海灯塔 | 回应 | 雾港复灯信号", "source_refs": ["src-ch0003-L0010-L0010"], "confidence": 0.98},
          "inference_confidence": 0.99
        },
        "chapter_functions": {"primary": "payoff", "secondary": ["climax", "setup"], "rationale": "本章兑现复灯任务，同时用外海回应打开更大问题。", "source_refs": ["src-ch0003-L0009-L0010"], "confidence": 0.98},
        "events": [{"event_id": "evt-ch0003-001", "event_type": "promise_paid_off", "subject_mention": "林澈", "object_mentions": ["灯塔", "航道"], "description": "林澈完成首次复灯并恢复窄幅航道。", "payload": {"result": "救回一艘渔船"}, "source_refs": ["src-ch0003-L0009-L0010"], "confidence": 0.99}],
        "state_deltas": [{"subject_mention": "雾港航道", "field": "status", "old": "封闭风险", "new": "窄幅开放", "reason": "灯塔以低功率重燃", "source_refs": ["src-ch0003-L0009-L0010"], "confidence": 0.98}],
        "entity_mentions": [{"mention": "林澈", "entity_type": "character", "role": "subject", "source_refs": ["src-ch0003-L0009-L0010"], "confidence": 1.0}],
        "scenes": [{"scene_id": "scene-ch0003-001", "sequence": 1, "location_mention": "雾港灯塔", "character_mentions": ["林澈"], "summary": "林澈在浓雾逼近时以受限方案完成复灯。", "time_anchor": "浓雾提前压港", "source_refs": ["src-ch0003-L0009-L0010"]}],
        "hooks": [{"position": "ending", "hook_type": "mystery", "question": "外海回应信号来自谁，意味着什么？", "strength": "medium", "status": "opened", "source_refs": ["src-ch0003-L0010-L0010"]}],
        "promises": [{"promise_id": "promise-lighthouse-signal-001", "action": "paid_off", "description": "灯塔恢复并重新形成可用航道。", "expected_payoff": "灯塔重新照亮可航行水道", "source_refs": ["src-ch0003-L0009-L0010"], "confidence": 0.99}],
        "strand": {"dominant": "Quest", "quest": 0.8, "fire": 0.0, "constellation": 0.2, "rationale": "主要任务兑现，外海信号扩展世界范围。", "source_refs": ["src-ch0003-L0009-L0010"]},
        "evidence": [{"source_ref": "src-ch0003-L0009-L0010", "chapter_id": "ch0003", "locator": {"kind": "line", "start": 9, "end": 10}, "excerpt": "林澈降低功率点亮窄幅航道，救回渔船，外海传来另一座灯塔回应。", "supports": ["beat-ch0003-001", "evt-ch0003-001", "cpn-ch0003-001", "cen-ch0003"]}],
        "uncertainties": []
      }
    ]
  },
  "quality": {"confidence": 0.98, "coverage": 1.0, "passed": true, "warnings": []},
  "resume_state": {"status": "complete", "processed_ids": ["ch0001", "ch0002", "ch0003"], "next_input": ""}
}
```

## 03 实体目录

```json schema=entity-catalog.schema.json
{
  "schema_version": "novel-architecture/v1",
  "artifact_type": "entity_catalog",
  "source": {"novel_id": "fog-harbor-lamp", "title": "雾港灯火", "source_file": "/books/雾港灯火.md", "input_mode": "local_file"},
  "scope": {"chapter_start": 1, "chapter_end": 3, "volume_ids": ["vol-001"]},
  "data": {
    "mode": "final",
    "entities": [
      {"entity_id": "ent-character-0001", "entity_type": "character", "canonical_name": "林澈", "aliases": [], "first_chapter": "ch0001", "last_chapter": "ch0003", "attributes": {"role": "protagonist"}, "status": "active", "source_refs": ["src-ch0001-L0003-L0004", "src-ch0003-L0009-L0010"], "deprecated_ids": []}
    ],
    "aliases": [],
    "mention_to_entity": [
      {"mention": "林澈", "chapter_id": "ch0001", "entity_id": "ent-character-0001", "confidence": 1.0, "source_refs": ["src-ch0001-L0003-L0004"]},
      {"mention": "林澈", "chapter_id": "ch0002", "entity_id": "ent-character-0001", "confidence": 1.0, "source_refs": ["src-ch0002-L0006-L0007"]},
      {"mention": "林澈", "chapter_id": "ch0003", "entity_id": "ent-character-0001", "confidence": 1.0, "source_refs": ["src-ch0003-L0009-L0010"]}
    ],
    "relationships": [],
    "state_timelines": [],
    "merge_candidates": [],
    "unresolved_mentions": []
  },
  "quality": {"confidence": 1.0, "coverage": 1.0, "passed": true, "warnings": []},
  "resume_state": {"status": "complete", "processed_ids": ["ent-character-0001"], "next_input": "", "stable_id_watermarks": {"entity": 1}}
}
```

## 04 故事线

```json schema=storylines.schema.json
{
  "schema_version": "novel-architecture/v1",
  "artifact_type": "storylines",
  "source": {"novel_id": "fog-harbor-lamp", "title": "雾港灯火", "source_file": "/books/雾港灯火.md", "input_mode": "local_file"},
  "scope": {"chapter_start": 1, "chapter_end": 3, "volume_ids": ["vol-001"]},
  "data": {
    "mode": "merge",
    "lines": [
      {
        "line_id": "line-main-001",
        "line_type": "main",
        "title": "恢复雾港灯塔",
        "summary": "主角承担复灯任务，在关键部件缺失和替代品受限的压力下，以低功率方案恢复航道。",
        "core_question": "能否在航道封闭前恢复灯塔？",
        "goals": ["恢复灯塔", "保持航道可用"],
        "participant_ids": ["ent-character-0001"],
        "chapter_start": "ch0001",
        "chapter_end": "ch0003",
        "beat_refs": ["beat-ch0001-001", "beat-ch0002-001", "beat-ch0003-001"],
        "lifecycle": [
          {"stage": "open", "chapter_id": "ch0001", "description": "三日内复灯的目标成立。", "beat_refs": ["beat-ch0001-001"], "source_refs": ["src-ch0001-L0003-L0004"]},
          {"stage": "escalate", "chapter_id": "ch0002", "description": "核心镜片失踪且替代品受限。", "beat_refs": ["beat-ch0002-001"], "source_refs": ["src-ch0002-L0006-L0007"]},
          {"stage": "payoff", "chapter_id": "ch0003", "description": "低功率方案恢复航道。", "beat_refs": ["beat-ch0003-001"], "source_refs": ["src-ch0003-L0009-L0010"]}
        ],
        "status": "resolved",
        "source_refs": ["src-ch0001-L0003-L0004", "src-ch0002-L0006-L0007", "src-ch0003-L0009-L0010"],
        "confidence": 0.99
      }
    ],
    "cross_line_interactions": [],
    "boundary_candidates": [
      {"boundary_id": "boundary-001", "after_chapter": "ch0003", "signals": ["conflict_closed", "stage_climax", "explicit_volume"], "suggested_boundary_type": "volume", "confidence": 1.0, "source_refs": ["src-ch0003-L0009-L0010"]}
    ],
    "orphan_beats": [],
    "metrics": {"total_beats": 3, "assigned_beats": 3, "multi_assigned_beats": 0, "coverage": 1.0, "overlap": 0.0}
  },
  "quality": {"confidence": 0.99, "coverage": 1.0, "passed": true, "warnings": []},
  "resume_state": {"status": "complete", "processed_ids": ["line-main-001"], "next_input": "", "stable_id_watermarks": {"storyline": 1}}
}
```

## 05 卷级骨架

```json schema=volume-architecture.schema.json
{
  "schema_version": "novel-architecture/v1",
  "artifact_type": "volume_architecture",
  "source": {"novel_id": "fog-harbor-lamp", "title": "雾港灯火", "source_file": "/books/雾港灯火.md", "input_mode": "local_file"},
  "scope": {"chapter_start": 1, "chapter_end": 3, "volume_ids": ["vol-001"]},
  "data": {
    "volume_id": "vol-001",
    "title": "失明的灯",
    "chapter_start": "ch0001",
    "chapter_end": "ch0003",
    "boundary_source": "explicit",
    "boundary_confidence": 1.0,
    "volume_goal": {"claim": "在航道封闭前恢复灯塔", "claim_type": "inference", "confidence": 0.98, "source_refs": ["src-ch0001-L0003-L0004"], "reasoning": "三日期限和主角决定共同形成可观察目标"},
    "core_conflict": {"claim": "缺失部件与受限替代品阻碍复灯", "claim_type": "fact", "confidence": 0.99, "source_refs": ["src-ch0002-L0006-L0007"], "reasoning": "第二章直接确认两项修复障碍"},
    "opening_state": "灯塔熄灭，航道面临封闭，主角刚承担修复任务。",
    "crisis_chain": [
      {"sequence": 1, "chapter_id": "ch0002", "pressure": "核心镜片失踪且仓库拒绝开放", "response": "改用旧镜片试验", "cost": "只能低功率运行", "source_refs": ["src-ch0002-L0006-L0007"]}
    ],
    "midpoint_reversal": {"claim": "完整复灯方案转为低功率应急方案", "claim_type": "inference", "confidence": 0.94, "source_refs": ["src-ch0002-L0006-L0007"], "reasoning": "关键部件缺失使原计划无法执行"},
    "climax": {"claim": "浓雾压港时以低功率灯光救回渔船", "claim_type": "fact", "confidence": 0.99, "source_refs": ["src-ch0003-L0009-L0010"], "reasoning": "危机、方案和结果在第三章集中"},
    "ending_hook": {"claim": "外海另一座灯塔回应复灯信号", "claim_type": "fact", "confidence": 0.98, "source_refs": ["src-ch0003-L0010-L0010"], "reasoning": "卷末直接出现新的外部信号"},
    "key_entity_ids": ["ent-character-0001"],
    "antagonist_tiers": [],
    "world_expansion": [{"claim": "雾港之外存在可回应的灯塔网络", "claim_type": "inference", "confidence": 0.82, "source_refs": ["src-ch0003-L0010-L0010"], "reasoning": "外海回应表明灯塔并非孤立设施"}],
    "power_progression": [],
    "resource_changes": [{"claim": "旧镜片从遗留物转为可用的低功率修复资源", "claim_type": "fact", "confidence": 0.96, "source_refs": ["src-ch0002-L0007-L0007", "src-ch0003-L0009-L0010"], "reasoning": "旧镜片经过测试并实际完成复灯"}],
    "strand_distribution": {"quest": 0.84, "fire": 0.0, "constellation": 0.16, "dominant_sequence": ["Quest", "Quest", "Quest"]},
    "cool_point_loops": [
      {"loop_id": "cool-loop-001", "setup_chapters": ["ch0001", "ch0002"], "release_chapter": "ch0003", "setup": "建立复灯期限并连续削弱可用修复条件", "release": "用受限资源完成应急复灯", "reaction_layers": ["渔船获救", "外海灯塔回应"], "transition": "从本地修复任务转向外海信号谜题", "source_refs": ["src-ch0001-L0003-L0004", "src-ch0002-L0006-L0007", "src-ch0003-L0009-L0010"]}
    ],
    "promise_payoff_map": [
      {"promise_id": "promise-lighthouse-signal-001", "description": "在期限内恢复航道灯光", "created_chapter": "ch0001", "advance_chapters": ["ch0002"], "payoff_chapter": "ch0003", "status": "paid_off", "source_refs": ["src-ch0001-L0003-L0004", "src-ch0002-L0007-L0007", "src-ch0003-L0009-L0010"]}
    ],
    "chapter_function_sequence": [
      {"chapter_id": "ch0001", "primary_function": "introduction", "storyline_refs": ["line-main-001"], "structural_effect": "建立目标和期限", "source_refs": ["src-ch0001-L0003-L0004"]},
      {"chapter_id": "ch0002", "primary_function": "escalation", "storyline_refs": ["line-main-001"], "structural_effect": "削弱修复条件并改变方案", "source_refs": ["src-ch0002-L0006-L0007"]},
      {"chapter_id": "ch0003", "primary_function": "payoff", "storyline_refs": ["line-main-001"], "structural_effect": "兑现复灯并开启新谜题", "source_refs": ["src-ch0003-L0009-L0010"]}
    ],
    "key_beat_refs": ["beat-ch0001-001", "beat-ch0002-001", "beat-ch0003-001"],
    "facts": [{"claim": "第三章恢复窄幅航道", "claim_type": "fact", "confidence": 0.99, "source_refs": ["src-ch0003-L0009-L0010"], "reasoning": "原文直接陈述复灯和救船结果"}],
    "inferences": [{"claim": "本卷采用目标建立、条件削弱、受限兑现的递进结构", "claim_type": "inference", "confidence": 0.94, "source_refs": ["src-ch0001-L0003-L0004", "src-ch0002-L0006-L0007", "src-ch0003-L0009-L0010"], "reasoning": "三章主功能依次为引入、升级和兑现"}],
    "uncertainties": [],
    "source_refs": ["src-ch0001-L0003-L0004", "src-ch0002-L0006-L0007", "src-ch0003-L0009-L0010"]
  },
  "quality": {"confidence": 0.97, "coverage": 1.0, "passed": true, "warnings": []},
  "resume_state": {"status": "complete", "processed_ids": ["vol-001"], "next_input": ""}
}
```

## 06 全书骨架

```json schema=novel-architecture.schema.json
{
  "schema_version": "novel-architecture/v1",
  "artifact_type": "novel_architecture",
  "source": {"novel_id": "fog-harbor-lamp", "title": "雾港灯火", "source_file": "/books/雾港灯火.md", "input_mode": "local_file"},
  "scope": {"chapter_start": 1, "chapter_end": 3, "volume_ids": ["vol-001"]},
  "data": {
    "story_core": {
      "genre_tags": ["奇幻", "悬疑"],
      "reader_promise": {"claim": "用有限资源解决不断扩大的公共危机", "claim_type": "inference", "confidence": 0.9, "source_refs": ["src-ch0001-L0003-L0004", "src-ch0003-L0009-L0010"], "reasoning": "任务以公共航道风险建立，并由受限资源兑现"},
      "one_line_story": {"claim": "一名返乡者在关键部件失踪的情况下，用受限旧设备恢复被浓雾威胁的航道。", "claim_type": "inference", "confidence": 0.95, "source_refs": ["src-ch0001-L0003-L0004", "src-ch0002-L0006-L0007", "src-ch0003-L0009-L0010"], "reasoning": "概括主角、目标、阻力和结果"},
      "core_conflict": {"claim": "复灯期限与修复资源不足之间的冲突", "claim_type": "inference", "confidence": 0.94, "source_refs": ["src-ch0001-L0003-L0004", "src-ch0002-L0006-L0007"], "reasoning": "期限和资源限制贯穿三章"},
      "ending_delivery": {"claim": "灯塔以低功率重燃并恢复窄幅航道", "claim_type": "fact", "confidence": 0.99, "source_refs": ["src-ch0003-L0009-L0010"], "reasoning": "结尾直接完成初始任务"}
    },
    "macro_structure": [
      {"phase_id": "phase-01", "title": "应急复灯", "volume_ids": ["vol-001"], "chapter_start": "ch0001", "chapter_end": "ch0003", "goal": "恢复灯塔", "conflict": "期限逼近且修复资源不足", "turning_point": "旧镜片只能低功率运行", "outcome": "窄幅航道恢复", "source_refs": ["src-ch0001-L0003-L0004", "src-ch0002-L0006-L0007", "src-ch0003-L0009-L0010"]}
    ],
    "volume_progression": [
      {"volume_id": "vol-001", "goal_shift": "从完整复灯转为应急恢复航道", "conflict_level": "本地公共安全危机", "protagonist_change": "从返乡者转为实际守塔人", "world_expansion": "外海灯塔网络首次显现", "ending_effect": "旧任务闭合并打开外海信号谜题", "source_refs": ["src-ch0002-L0006-L0007", "src-ch0003-L0009-L0010"]}
    ],
    "character_arcs": [
      {"entity_id": "ent-character-0001", "initial_desire": "恢复灯塔并避免航道封闭", "initial_flaw": "依赖完整修复条件", "pressure_chain": ["三日期限", "核心镜片失踪", "浓雾提前压港"], "turning_points": [{"chapter_id": "ch0002", "change": "接受低功率应急方案", "source_refs": ["src-ch0002-L0006-L0007"]}], "final_state": "以受限资源完成第一次复灯", "arc_type": "positive", "source_refs": ["src-ch0001-L0003-L0004", "src-ch0002-L0006-L0007", "src-ch0003-L0009-L0010"], "confidence": 0.88}
    ],
    "antagonist_mirrors": [],
    "world_systems": {
      "world_scale": {"claim": "故事当前覆盖港口及相连外海航道", "claim_type": "inference", "confidence": 0.84, "source_refs": ["src-ch0001-L0003-L0004", "src-ch0003-L0010-L0010"], "reasoning": "地点和回应信号限定当前可见范围"},
      "rules": [{"claim": "浓雾航道依赖灯塔信号维持通行", "claim_type": "fact", "confidence": 0.97, "source_refs": ["src-ch0001-L0003-L0004", "src-ch0003-L0009-L0010"], "reasoning": "期限威胁和复灯结果共同验证"}],
      "power_system": [],
      "faction_structure": [],
      "resource_distribution": [{"claim": "关键修复部件受港务仓库控制", "claim_type": "fact", "confidence": 0.92, "source_refs": ["src-ch0002-L0006-L0007"], "reasoning": "港务会拒绝开放仓库"}],
      "expansion_sequence": ["雾港灯塔", "本地航道", "外海灯塔网络"]
    },
    "pacing_model": {
      "strand_distribution": {"quest": 0.84, "fire": 0.0, "constellation": 0.16},
      "information_density": "每章引入一个新的修复约束或结果。",
      "cool_point_cycles": ["目标与期限建立 -> 条件削弱 -> 受限方案兑现 -> 新信号转场"],
      "chapter_end_strategy": ["目标疑问", "方案风险", "世界扩展谜题"],
      "slow_zones": [],
      "climax_spacing": "三章短弧在末章集中兑现。"
    },
    "promise_payoff_map": [
      {"promise_id": "promise-lighthouse-signal-001", "description": "恢复航道灯光", "created_chapter": "ch0001", "payoff_chapter": "ch0003", "status": "paid_off", "source_refs": ["src-ch0001-L0003-L0004", "src-ch0003-L0009-L0010"]}
    ],
    "strengths_and_risks": {
      "structural_strengths": [{"claim": "目标、条件削弱和兑现形成清晰短弧", "claim_type": "inference", "confidence": 0.96, "source_refs": ["src-ch0001-L0003-L0004", "src-ch0002-L0006-L0007", "src-ch0003-L0009-L0010"], "reasoning": "三章主功能连续递进"}],
      "structural_risks": []
    },
    "facts": [{"claim": "灯塔在第三章恢复低功率运行", "claim_type": "fact", "confidence": 0.99, "source_refs": ["src-ch0003-L0009-L0010"], "reasoning": "原文直接陈述"}],
    "inferences": [{"claim": "全书当前构成一条完整的应急修复短弧", "claim_type": "inference", "confidence": 0.96, "source_refs": ["src-ch0001-L0003-L0004", "src-ch0002-L0006-L0007", "src-ch0003-L0009-L0010"], "reasoning": "目标建立、升级和兑现完整"}],
    "uncertainties": [],
    "source_refs": ["src-ch0001-L0003-L0004", "src-ch0002-L0006-L0007", "src-ch0003-L0009-L0010"]
  },
  "quality": {"confidence": 0.95, "coverage": 1.0, "passed": true, "warnings": []},
  "resume_state": {"status": "complete", "processed_ids": ["phase-01", "vol-001"], "next_input": ""}
}
```

## 07 可迁移模式

```json schema=transferable-patterns.schema.json
{
  "schema_version": "novel-architecture/v1",
  "artifact_type": "transferable_patterns",
  "source": {"novel_id": "fog-harbor-lamp", "title": "雾港灯火", "source_file": "/books/雾港灯火.md", "input_mode": "local_file"},
  "scope": {"chapter_start": 1, "chapter_end": 3, "volume_ids": ["vol-001"]},
  "data": {
    "patterns": [
      {
        "pattern_id": "pattern-payoff-001",
        "category": "payoff",
        "title": "受限资源下的阶段兑现",
        "condition_framework": ["存在明确期限和可观察的公共后果", "完整解决方案在中段失效", "主角仍掌握一个有硬限制的替代资源"],
        "mechanism": "先建立完整目标，再削弱可用条件，迫使角色把成功标准改写为可验证的阶段结果；兑现同时保留替代方案的代价。",
        "emotional_effect": "读者先因条件持续恶化产生压力，再因角色用有限手段获得真实但不完美的结果而释放期待。",
        "applicability": ["灾难应对", "技术解题", "经营建设", "任务型冒险"],
        "failure_modes": ["替代资源没有前置来源", "限制没有影响结果", "阶段成功等同无代价的完整胜利"],
        "transformation_steps": ["换成与新题材核心资源相关的公共或关系后果", "让完整方案因人物选择或制度约束而失效", "设计能解决主要危机但留下新代价的替代方案"],
        "variables_must_change": ["舞台与危机类型", "主角和受影响群体的关系", "资源机制及其代价", "阶段成功后的新问题"],
        "avoid_copying": ["具体公共设施", "原作部件缺失方式", "原作信号回应式结尾"],
        "source_refs": ["src-ch0001-L0003-L0004", "src-ch0002-L0006-L0007", "src-ch0003-L0009-L0010"],
        "confidence": 0.94
      }
    ],
    "do_not_copy": ["专有设施名称和部件组合", "三章事件的一一对应顺序", "以远方同类设施回应作为相同结尾"],
    "transformation_requirements": [
      {"pattern_id": "pattern-payoff-001", "required_changes": ["更换核心欲望与公共后果", "更换完整方案失效原因", "更换受限资源的运行机制", "更换兑现后的情绪方向"], "differentiation_test": "移除表面名称后，人物关系、资源规则、危机解决动作和结尾后果中至少三项不能与来源结构一一对应。"}
    ],
    "contamination_warnings": [],
    "sanitization": {"scanned_terms": 8, "removed_terms": ["1个角色专名", "3个地点或设施专名", "2个部件专名"], "longest_quote_chars": 0, "unique_style_imitation_requested": false, "passed": true}
  },
  "quality": {"confidence": 0.94, "coverage": 1.0, "passed": true, "warnings": []},
  "resume_state": {"status": "complete", "processed_ids": ["pattern-payoff-001"], "next_input": ""}
}
```

## 验证本示例

在仓库根目录运行：

```bash
python - <<'PY'
import json
import re
from pathlib import Path
from jsonschema import Draft202012Validator

text = Path("examples/minimal-pipeline-example.md").read_text(encoding="utf-8")
blocks = re.findall(r"```json schema=([^\s]+)\n(.*?)\n```", text, re.S)
assert len(blocks) == 7
for schema_name, raw in blocks:
    schema = json.loads((Path("schemas") / schema_name).read_text(encoding="utf-8"))
    Draft202012Validator(schema).validate(json.loads(raw))
print("7 examples valid")
PY
```
