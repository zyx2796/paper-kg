---
name: weekly-skill
description: "Build an evidence-bound literature knowledge graph from the actual papers supplied in /input: schema-stable paragraph bundle, verbatim-quote-verified entities and relations, alias merging with non-merge records, at least three real graph queries with evidence, and honest contract-complete result.json. Use for literature entity-relation extraction, cross-paper alignment, and traceable graph queries."
---

# Evidence-bound literature knowledge graph

Work from the supplied case, not from labels, memory, or prepared answers. Every substantive
node and edge must cite `source_id`, `paragraph_id`, and a short **verbatim** quote; the build
step verifies quotes against the cited paragraph (`exact` / `normalized` / `fuzzy` / `not_found`)
and downgrades or rejects anything it cannot locate. Co-occurrence alone is not a relation.
Missing or unreadable material is reported, never invented; cross-paper numerical results are
never averaged or combined.

## Six-step workflow (64 model requests / 900 seconds budget)

> One-command alternative when the case is straightforward (still read its stdout report and
> review the graph before finalizing):
>
> ```bash
> python3 "$SKILL_DIR/scripts/run_all.py" --case-dir /input --work /app/work --out /app/output
> ```
>
> It chains Steps 1→5 with the deterministic heuristic extractor. Pass `--annotations` and/or
> `--queries` to inject your own model annotations and task-derived queries; add `--diagrams`
> when an editable diagram is requested. For full control (and to inject model-quality
> annotations), use the step-by-step flow below.

> Resolve the skill directory once per command block (each bash call may be a fresh shell):

```bash
SKILL_DIR="/skills/weekly-skill"
[ -f "$SKILL_DIR/scripts/prepare_case.py" ] || SKILL_DIR="$(cd "$(dirname "$(find /skills /app -maxdepth 5 -name 'prepare_case.py' 2>/dev/null | head -n 1)")/.." && pwd)"
mkdir -p /app/work /app/output
```

### Step 1: Prepare the case bundle (≤ 2 requests)

```bash
python3 "$SKILL_DIR/scripts/prepare_case.py" --case-dir /input --out /app/work/case_bundle.json
```

Read `/app/work/case_bundle.json` (case_id, task text, output_contract, sources[], paragraphs[]).
`paragraph_id` is the provider id when exposed; otherwise a `DERIVED` id (`<source>:d0001`) is
generated and flagged, so it can never be mistaken for an original id. Warnings list anything
missing or ambiguous — carry them into `uncertainty`, do not silently drop them.

### Step 2: Extract candidate entities and relations (≤ 6 requests)

Two paths, use both when useful:

- **Deterministic pre-extraction** (always safe, zero cost):
  ```bash
  python3 "$SKILL_DIR/scripts/heuristic_extract.py" --bundle /app/work/case_bundle.json --out /app/work/annotations_heuristic.json
  ```
- **Model annotation**: fill `/app/work/annotations.json` following
  `$SKILL_DIR/templates/annotations.template.json` (`nodes[]` with label/type/aliases/mentions,
  `edges[]` with source/target/type/mentions, plus `merge_candidates`, `source_conflicts`,
  `uncertainty`). Every mention needs `{source_id, paragraph_id, quote}` where quote is a
  **verbatim 8–300 char substring** of that paragraph. When adding edges, prefer the controlled
  relation vocabulary already used by the heuristic pass (`reports`, `measures`, `evaluated_on`,
  `improves`, `compares`, ...) unless the task demands finer types.

### Step 3: Build the verified graph (≤ 3 requests)

```bash
python3 "$SKILL_DIR/scripts/build_graph.py" --bundle /app/work/case_bundle.json \
  --annotations /app/work/annotations.json --out /app/work/graph.json \
  --report /app/work/build_report.json
```

The builder re-verifies every quote, applies alias merges **only** when text and type support
identity, and keeps different samples/conditions/same-name objects separate. Check the report:
fix `not_found`/`rejected` evidence by correcting the quote (never by weakening the gate),
re-run Step 3. Merge and non-merge bases, and source conflicts, are recorded in the graph.

### Step 4: Execute at least three real queries (≤ 3 requests)

Write `/app/work/queries.json` as a JSON list. Query types:

| type | fields | meaning |
|---|---|---|
| `entity` | `name` | node card + attributes |
| `neighbors` | `name`, optional `relation`, `direction` (in/out/both) | subgraph around a node |
| `path` | `from`, `to`, optional `max_hops` | connecting path |
| `relation_search` | `relation`, optional `keyword` | who reports what |
| `keyword` | `keyword` | free-text over node/edge labels |
| `evidence_trace` | `id` | every quote behind one node/edge |
| `metric_compare` | `name` | same metric across papers (side-by-side, never merged) |
| `cross_paper` | — | alignment across sources |

```bash
python3 "$SKILL_DIR/scripts/query_graph.py" --graph /app/work/graph.json \
  --queries /app/work/queries.json --out /app/work/queries_result.json
```

Derive queries from the task text. If a relation or value is not reported, the result says
`undetermined` with a reason — that is a valid, expected answer, not a failure.

### Step 5: Finalize honest result.json + readable exports (≤ 3 requests)

```bash
python3 "$SKILL_DIR/scripts/finalize.py" --bundle /app/work/case_bundle.json \
  --graph /app/work/graph.json --queries /app/work/queries_result.json \
  --out /app/output/result.json --outdir /app/output
python3 "$SKILL_DIR/scripts/export_graph.py" --graph /app/work/graph.json \
  --queries /app/work/queries_result.json --outdir /app/output
```

`finalize` writes result.json with the original `case_id`, **every** original `output_contract`
field, honest `status` (partial when coverage is incomplete), sources, graph content, evidence,
executed queries, merge/change records, `uncertainty`, and a `validation` block. Exports include
`nodes.csv`, `edges.csv`, `evidence.csv`, `graph_report.md`. If an editable diagram is requested,
add `--mmd` (Mermaid) and render `graph.svg` + a real PNG/PDF preview. Save a valid partial
result early, then improve within budget.

### Step 6: Self-check before finishing (≤ 2 requests)

Re-read `/app/output/result.json` and confirm: every contract field present and non-empty (or
explicitly null with a reason), every cited quote occurs in its cited paragraph, at least three
queries executed with evidence, no unresolved endpoint or fabricated value presented as
established. State material absence, undetermined information, truncation, and runtime failure
**separately**. Fix what is cheap to fix and re-run Step 5; do not fake completion.

## Failure modes

| Situation | Action |
|---|---|
| No readable material in /input | still run Step 1; `prepare_case` reports empty bundle; write `status="unable"` result.json explaining what is missing; never invent papers |
| Unreadable/undecodable file | keep other sources; add a warning entry to `uncertainty` |
| Quote rejected as `not_found` | re-copy the quote verbatim from the paragraph text; do not paraphrase; do not loosen the gate |
| Same label, different objects | use `canonical_key` (e.g. `perovskite|MAPbI3` vs `perovskite|CsFAMA`) and keep both nodes |
| Cross-paper numeric conflict | record both values side-by-side under the metric node with their sources; never average |
| Task asks for a diagram | Mermaid/GraphML via `export_graph.py --mmd/--graphml` + rendered PNG preview alongside |

## Anti-fabrication rules (non-negotiable)

1. Every node/edge mention quote is checked against the cited paragraph; invented or paraphrased
   quotes are rejected by the build gate, and a final result containing them must be `partial`.
2. No value is averaged or combined across papers; comparisons stay side-by-side with sources.
3. `status="complete"` only when the task is fully covered, queries ran with evidence, and the
   final validation block has no blocking issue; otherwise `partial` with explicit limits.
4. The submitted package contains no prepared answers; runtime artifacts are generated afresh.
