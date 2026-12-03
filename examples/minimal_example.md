# 最小调用示例（示例输出，非正式案例结果）

## 输入

`/input/case.json`：

```json
{
  "case_id": "demo-001",
  "task": "Build an evidence-bound knowledge graph from the supplied paper and answer the queries.",
  "input_file": "paper.pdf",
  "queries": ["Which methods appear in both papers?", "Which model reports the best BLEU?"],
  "output_contract": {"graph": {}, "queries_result": {}, "merge_log": {}}
}
```

## 调用

```bash
python3 scripts/run_all.py --case-dir /input --work /app/work --out /app/output
```

## 示意输出（节选，非真实数据）

`/app/work/graph.json`（节点与边均绑定逐字引文）：

```json
{
  "nodes": [
    {"id": "n001", "label": "Transformer", "type": "method",
     "aliases": ["the Transformer", "Transformer network"],
     "canonical_key": "transformer",
     "mentions": [{"source_id": "P1", "paragraph_id": "d012",
                   "quote": "We propose a new simple network architecture, the Transformer",
                   "attribution": "self"}]}
  ],
  "edges": [
    {"source": "n001", "target": "n002", "type": "evaluated_on",
     "condition": "WMT 2014 EN-DE, newstest2014",
     "evidence": [{"source_id": "P1", "paragraph_id": "d055",
                   "quote": "on the WMT 2014 English-to-German translation task",
                   "attribution": "self"}]}
  ]
}
```

`/app/output/result.json`（诚实状态 + 契约字段 + 验证记录）：

```json
{
  "case_id": "demo-001",
  "status": "success",
  "graph": {"node_count": 64, "edge_count": 15},
  "queries_result": [
    {"qid": "Q1", "status": "answered", "nodes": 64, "evidence": 7},
    {"qid": "Q4", "status": "undetermined", "reason": "no node matches 'few-shot' in the extracted graph"}
  ],
  "merge_log": [
    {"surfaces": ["Transformer", "the Transformer"], "decision": "merged",
     "basis": "abbreviation of the same architecture, identical paragraph context"}
  ],
  "uncertainty": ["page 11 figure values are raster and not text-extractable"],
  "validation": {"quotes_verified": 22, "quotes_failed": 0, "endpoints_resolved": true}
}
```

同时产出 `graph.svg`（零依赖）、`nodes.csv`/`edges.csv`/`evidence.csv`（可复核）、`graph_report.md`（人类可读摘要）。
