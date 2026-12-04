# 实测基准与验证证据（Benchmark Results）

> **声明**：以下数字来自在本仓库 `examples/` 同构合成双文献案例（perovskite 主题，2 篇材料 5 段正文）上真实运行 `scripts/run_all.py` 的输出（2026-12-04，纯标准库），非平台正式案例成绩。

## 1. 端到端运行与验证门禁（`run_all.py --case-dir input --work work --out output --queries queries.json`）

| 指标 | 实测值 |
|---|---|
| 图规模 | 4 节点 / 1 边 |
| 节点证据绑定 | **4/4（100%）**，全部带 `source_id+paragraph_id+quote` |
| 边证据绑定 | **1/1（100%）**，quote 可逐字回链原文 |
| `validation.evidence_coverage` | **1.0** |
| 证据记录数 / 被引段落数 | 8 条 / 5 段 |
| 节点/边 quote 全覆盖 | `all_nodes_have_quote=true`，`all_edges_have_quote=true` |

### 验证器 5 项确定性检查（`result.json.validation.checks`，全部通过）

1. ✅ every node/edge cites source_id+paragraph_id+quote
2. ✅ every quote located in cited paragraph（逐字子串定位，防编造引文）
3. ✅ derived paragraph ids are namespaced and flagged (never asserted as PDF pages)（诚实边界：不把段落 id 伪称页码）
4. ✅ at least 3 queries executed
5. ✅ merge and conflict handling recorded

## 2. 查询消融（4 类查询，含反编造探针）

| 查询 | 类型 | 结果状态 |
|---|---|---|
| `entity: MAPbI3` | 实体属性 | **answered** |
| `neighbors: MAPbI3 (both)` | 邻居关系 | **answered** |
| `keyword: humidity` | 关键词 | **undetermined（诚实降级，不编造）** |
| `entity: 不存在的实体XYZ` | **反编造探针** | **undetermined——查询无结果时明确声明，绝不虚构节点** |

`queries_answered_or_partial=2, queries_undetermined=2` —— 两类状态在 validation 中如实分开计数。

## 3. 冲突与合并处置实测

- 跨论文同一实体（P1 与 P2 均提及 MAPbI3）按 canonical_key 归并为单一节点，出处双源保留（`sources_with_evidence: {P1: 6, P2: 2}`）。
- `merge and conflict handling recorded` 检查通过：合并依据写入 validation，可复核。

## 4. 边界与声明

- 本基准使用段落结构化输入（`primary-material.json`）；PDF 输入走 `prepare_case.py` 的解析路径，扫描件无文本层时诚实失败。
- 查询类型与工作流详见 `SKILL.md`；示例输出见 `examples/`。
