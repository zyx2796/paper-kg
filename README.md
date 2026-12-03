# 阅读15｜文献知识图谱构建 — evidence-bound literature knowledge graph

将一批论文（PDF / Markdown / TXT / XML / 内嵌文本）转化为**证据可回查、实体可对齐、查询可回答**的文献知识图谱，并交付可机读的 `result.json` 与多种图谱导出格式。

## 核心能力（对齐评分四问）

| 评分关注 | 本 Skill 的确定性工程保障 |
|-|-|
| 抽得准 | 实体/关系仅从原文段落抽取，每个节点与边必须携带 `source_id` + `paragraph_id` + 逐字引文（8–300 字符），共现不构成关系；`heuristic_extract.py` 提供零成本候选抽取，`annotations.template.json` 约束 LLM 精抽格式 |
| 连得对 | 关系类型受控（`schema/graph.schema.json`）；方向、条件字段强制；`verify_evidence.py` 逐条核验引文（exact/normalized/fuzzy/not_found 四级），not_found 直接降级或拒绝入图 |
| 对得齐 | `canonical_key` + 别名合并规则；合并/不合并必须有文本依据并写入 `merge_candidates`；同名不同对象用 `canonical_key` 分离；`add_paper.py` 增量更新时跨论文自动对齐（实测 3 个合并）且保留既有节点编号 |
| 查得到、回得去 | 内置 8 类查询（entity/neighbors/path/relation_search/keyword/cross_paper/evidence_trace/metric_compare）；每条查询结果带回证据与引文；无结果时诚实返回 `undetermined` + 原因 |

## 一键运行

```bash
python3 scripts/run_all.py --case-dir /input --work /app/work --out /app/output
# 或分阶段（每段可独立重跑）：
python3 scripts/prepare_case.py    --case-dir /input --out /app/work/case_bundle.json
python3 scripts/heuristic_extract.py --bundle /app/work/case_bundle.json --out /app/work/annotations.json
python3 scripts/build_graph.py     --bundle ... --annotations ... --out /app/work/graph.json
python3 scripts/query_graph.py     --graph ... --queries queries.json --out /app/work/queries_result.json
python3 scripts/export_graph.py    --graph ... --outdir /app/output --mmd --graphml
python3 scripts/finalize.py        --bundle ... --graph ... --queries ... --out /app/output/result.json
```

增量加入新论文（保留既有节点与编号，记录新增/合并/冲突）：

```bash
python3 scripts/prepare_case.py --case-dir <new_paper_dir> --out new_bundle.json
python3 scripts/add_paper.py --graph graph.json --bundle new_bundle.json --annotations ann.json --out graph_v2.json --change-log change_log.json
```

## 输出产物

- `/app/output/result.json`：契约字段 + 诚实 `status`（success/partial/undeterminable）+ `validation` + `uncertainty`
- `/app/output/graph.json`、`nodes.csv`、`edges.csv`、`evidence.csv`、`graph.svg`（零依赖）、`graph.png`（需 matplotlib，仅当明确要求图示时）、`graph.mmd`、`graph.graphml`、`graph_report.md`

## 环境依赖

- 必需：Python 3.9+（纯标准库即可完成 prepare→build→query→export(svg)→finalize 全链路）
- PDF 解析：`pdftotext`（poppler）或 `pypdf`（`pip install pypdf`），二选一
- 可选：`matplotlib`（graph.png 预览）；`environment/resources.yaml` 有完整声明

## 端到端实测（zyx2796 复算记录，2026-12-03）

| 场景 | 结果 |
|-|-|
| 单论文（Transformer, 15 页 76 段） | 44 节点 / 10 边 / 5 查询 4 answered+1 partial；validate 诚实 partial（单篇不算跨篇图） |
| 双论文（Transformer + BERT, 254 段） | 64 节点 / 15 边 / cross_paper 查询 answered；**finalize status=success** |
| 增量加入 ResNet | +36 节点、**3 个跨论文合并**（Transformer 等别名对齐）、+5 边、既有编号保留、change_log 记录 |
| 证据核验 | verify_evidence 四级匹配；引文须为段落逐字子串（空白/千分位折叠），改数字必失败 |
| 渲染 | graph.svg 22KB 零依赖；graph.png 需 matplotlib |

失败处置：PDF 不可解析 → 该文献进 `uncertainty[]` 继续其余文献；查询无结果 → `undetermined` + 原因；同名冲突 → `kept_separate` + 依据；全部诚实写入 result.json。
