# Legal Judgments Knowledge Graph

**4,462 nodes. 8,363 edges. 589 Indian Supreme Court judgments (2016) — cases, judges, parties, cited acts (with sections) and topics.**

> Part of the **Samyama** ecosystem — loaded into and queried via the graph engine at [samyama-ai/samyama-graph](https://github.com/samyama-ai/samyama-graph).
> This repo holds the loader and source-data specifics for the KG.

<a href="LICENSE"><img src="https://img.shields.io/badge/license-Apache_2.0-blue" alt="License"></a>
<a href="https://huggingface.co/datasets/VaidhyaMegha/legal-judgments-kg"><img src="https://img.shields.io/badge/%F0%9F%A4%97%20dataset-VaidhyaMegha%2Flegal--judgments--kg-yellow" alt="HuggingFace dataset"></a>

**The built graph is published as a dataset** — you do not have to run the ETL to get it:
**[huggingface.co/datasets/VaidhyaMegha/legal-judgments-kg](https://huggingface.co/datasets/VaidhyaMegha/legal-judgments-kg)**
(`v1.0`, CC-BY-4.0). The 9 node/edge CSVs plus `legal-judgments.sgsnap`. This repository holds
the **code**; that dataset holds the **data**; the snapshot is the **graph**.

```python
from datasets import load_dataset
cases = load_dataset("VaidhyaMegha/legal-judgments-kg", "case", revision="v1.0")
```

> **Using the data means crediting the source.** CC-BY-4.0 makes attribution a condition of
> use, and it travels to anything you redistribute or build on top of.

---

We loaded 589 Supreme Court of India judgments (their judges, parties, cited legal sections and topics) into one graph, then asked:

> *"Which legal sections are cited across the most judgments?"*

```cypher
MATCH (c:Case)-[r:CITES]->(a:Act)
RETURN a.name AS act, r.section AS section, count(DISTINCT c) AS cases
ORDER BY cases DESC LIMIT 5
```

| Act | Section | Cases |
|-----|---------|-----------|
| **Indian Penal Code** | **302** (murder) | **57** |
| Constitution of India | Article 32 | 36 |
| Indian Penal Code | 34 | 35 |
| Constitution of India | Article 14 | 31 |
| Constitution of India | Article 136 | 24 |

**A flat table gives you a leaderboard. A graph gives you connections** — which judges sit together, which laws are cited side by side, which statutes span the widest range of subjects. Powered by [Samyama Graph](https://github.com/samyama-ai/samyama-graph).

---

## Documentation

New here? Start with the guides:

| Guide | What it covers |
|-------|----------------|
| **[GETTING_STARTED.md](GETTING_STARTED.md)** | prerequisites (Python ≥ 3.10) · install · run the engine (Docker) · load the graph · first query |
| **[docs/QUERYING.md](docs/QUERYING.md)** | ask questions via **MCP (Claude)**, the **HTTP API**, or the **Samyama CLI** |
| [docs/schema.md](docs/schema.md) | node & edge model |
| [docs/100-queries.md](docs/100-queries.md) | 100 example Cypher queries |

---

## Schema

<!-- schema:begin -->
<!-- samyama schema legal-judgments.sgsnap | Samyama Graph v1.20.0 | sha256 b93e77666a87683f0fb84b68eeedbba21f03ec3f5fd725dbd3ed6d4979633190 | 2026-12-24 -->
```mermaid
graph LR
    Act["Act<br/>446"]
    Case["Case<br/>589"]
    Judge["Judge<br/>34"]
    Party["Party<br/>1102"]
    Topic["Topic<br/>2291"]
    Case -->|"ABOUT (3041)"| Topic
    Case -->|"CITES (2749)"| Act
    Judge -->|"DECIDED (1264)"| Case
    Party -->|"PARTY_IN (1309)"| Case
```
<!-- schema:end -->

**5 node labels** — Topic (2,291), Party (1,102), Case (589), Act (446), Judge (34)

**4 edge types** — DECIDED, PARTY_IN, CITES, ABOUT

| Node label | Key properties |
|------------|----------------|
| Case | id, title, year, month |
| Judge | name |
| Party | name |
| Act | name |
| Topic | text, category |

| Relationship | Pattern | Count |
|---|---|---|
| `ABOUT` | Case → Topic | 3,041 |
| `CITES` | Case → Act (property: `section`) | 2,749 |
| `PARTY_IN` | Party → Case (property: `role`) | 1,309 |
| `DECIDED` | Judge → Case | 1,264 |

The cited **`section` lives on the `CITES` edge**, so section-level questions ("how many judgments cite IPC §302?") are answerable directly. See [`docs/schema.md`](docs/schema.md).

**Data source** — [`Shreyasrao/Indian-law-supreme-court-judgements-2016`](https://huggingface.co/datasets/Shreyasrao/Indian-law-supreme-court-judgements-2016) (revision `e928c72019d6`), originally from the Indian Supreme Court Judgments registry on AWS Open Data (Dattam Labs). **License: CC-BY-4.0.**

## Quick Start

**Full walkthrough → [GETTING_STARTED.md](GETTING_STARTED.md)** (prerequisites, Docker, loading, querying).

Fastest path — build the graph locally (**Python ≥ 3.10**):

```bash
python -m venv .venv && source .venv/bin/activate     # Python >= 3.10
pip install -r requirements.txt
python -m etl.download_data           # 589 judgments → 9 CSVs in ./data
python -m etl.loader --data-dir data  # build + load: 4,462 nodes / 8,363 edges (embedded, no engine)
```

To query it from **Claude / HTTP / CLI**, serve it on a running engine — see
[GETTING_STARTED.md](GETTING_STARTED.md) §4 and [docs/QUERYING.md](docs/QUERYING.md).

## Example Queries

Each was run on Samyama Graph v1.20.0 against the published `v1.0`
`legal-judgments.sgsnap` (4,462 nodes, 8,363 edges). Every `ORDER BY` ends on a
name, so tied rows always print in the same order.

**Most productive judges**

```cypher
MATCH (j:Judge)-[:DECIDED]->(c:Case)
RETURN j.name AS judge, count(DISTINCT c) AS cases
ORDER BY cases DESC, judge
LIMIT 5
```

| judge | cases |
|---|---|
| Dipak Misra | 104 |
| T. S. Thakur | 81 |
| A. K. Sikri | 74 |
| Rohinton F. Nariman | 74 |
| Kurian Joseph | 68 |

**Judges who most often sit together**

```cypher
MATCH (j1:Judge)-[:DECIDED]->(c:Case)<-[:DECIDED]-(j2:Judge)
WHERE j1.name < j2.name
RETURN j1.name AS judge, j2.name AS with_judge, count(DISTINCT c) AS cases_together
ORDER BY cases_together DESC, judge, with_judge
LIMIT 5
```

| judge | with_judge | cases_together |
|---|---|---|
| Kurian Joseph | Rohinton F. Nariman | 55 |
| Dipak Misra | Shiva Kirti Singh | 46 |
| Prafulla C. Pant | Ranjan Gogoi | 33 |
| R. Banumathi | T. S. Thakur | 33 |
| Abhay Manohar Sapre | J. Chelameswar | 32 |

**Laws spanning the widest range of topics (two hops)**

```cypher
MATCH (a:Act)<-[:CITES]-(c:Case)-[:ABOUT]->(t:Topic)
RETURN a.name AS act, count(DISTINCT t.category) AS topic_breadth, count(DISTINCT c) AS cases
ORDER BY topic_breadth DESC, act
LIMIT 5
```

| act | topic_breadth | cases |
|---|---|---|
| Constitution of India | 11 | 173 |
| Code of Civil Procedure, 1908 | 10 | 34 |
| Code of Criminal Procedure, 1973 | 10 | 42 |
| Indian Penal Code | 9 | 122 |
| Mines and Minerals (Development and Regulation) Act, 1957 | 9 | 6 |

The Constitution of India is cited in cases across all 11 topic categories.

**Which topic categories cover the most judgments?**

```cypher
MATCH (c:Case)-[:ABOUT]->(t:Topic)
RETURN t.category AS category, count(DISTINCT c) AS cases, count(DISTINCT t) AS topics
ORDER BY cases DESC, category
LIMIT 6
```

| category | cases | topics |
|---|---|---|
| procedural | 467 | 584 |
| administrative | 269 | 422 |
| civil | 192 | 231 |
| criminal | 174 | 297 |
| constitutional | 169 | 262 |
| property | 114 | 143 |

A judgment can carry topics in several categories, so the case counts add up to
more than 589.

See the full **[100-query showcase](docs/100-queries.md)** — from single-table aggregations to network intelligence that SQL cannot express.

## MCP Server

```bash
python -m mcp_server.server --data-dir data              # embedded
python -m mcp_server.server --url http://localhost:8080  # against a running Samyama server
python -m mcp_server.server --data-dir data --list-tools # see all auto-generated + custom tools
```

Custom tools include `top_judges`, `most_cited_sections`, `co_sitting_judges`, `laws_cited_together`, `laws_by_topic_breadth`, `docket_by_category`, `cases_by_judge`, `cases_citing_section`, `parties_in_case`, `judge_topic_focus` (see [`mcp_server/config.yaml`](mcp_server/config.yaml)).

## Benchmark

Samyama reproduces a public reference demo (Postgres + Apache AGE + pgvector) in a **single engine**, and on the same graph runs the analytical queries **8–36× faster** than Apache AGE (aggregation-heavy queries; 1.5× on the 2-hop join). Full head-to-head and method: [engine-repo case study](https://github.com/samyama-ai/samyama-graph/tree/main/case_studies/legal-judgments).

## Structure
```
etl/          # HuggingFace downloader + graph loader
mcp_server/   # MCP server exposing the KG (custom + auto-generated tools)
scripts/      # run_queries / verify_queries against a loaded graph
docs/         # schema + design notes
tests/        # pytest
pyproject.toml
```

## Links

| | |
|---|---|
| **Published graph dataset** | **[huggingface.co/datasets/VaidhyaMegha/legal-judgments-kg](https://huggingface.co/datasets/VaidhyaMegha/legal-judgments-kg)** |
| Samyama Graph | [github.com/samyama-ai/samyama-graph](https://github.com/samyama-ai/samyama-graph) |
| Case study (engine repo) | [case_studies/legal-judgments](https://github.com/samyama-ai/samyama-graph/tree/main/case_studies/legal-judgments) |
| Source dataset (input to the ETL) | [huggingface.co/datasets/Shreyasrao/…-2016](https://huggingface.co/datasets/Shreyasrao/Indian-law-supreme-court-judgements-2016) |
| Original source | [registry.opendata.aws/indian-supreme-court-judgments](https://registry.opendata.aws/indian-supreme-court-judgments/) |
| Contact | [samyama.dev/contact](https://samyama.dev/contact) |

## How to cite

If you use this knowledge graph, cite the release you used. This is release v1.0, published
on Hugging Face at a pinned revision. [`CITATION.cff`](CITATION.cff) carries the same metadata in
machine-readable form, and GitHub's "Cite this repository" button reads it.

```bibtex
@misc{legal_judgments_graph_kg_2026,
  title        = {{Legal Judgments Knowledge Graph: Indian Supreme Court judgments (2016)}},
  author       = {Kuduka, Raghu Varma},
  year         = {2026},
  version      = {1.0},
  publisher    = {Hugging Face},
  howpublished = {\url{https://huggingface.co/datasets/VaidhyaMegha/legal-judgments-kg/tree/e3d1cbf2bd9342cdfdf7be4ea5bab73058d94440}},
  note         = {Loader: \url{https://github.com/samyama-ai/legal-judgments-graph-kg}}
}
```

**DOI: to be added once minted.** Release v1.0 is being deposited on Zenodo with its data
files and a SHA-256 manifest. The DOI goes into this section and into `CITATION.cff` once the
deposit is published; until then, cite the pinned revision above.

Credit the upstream data as well. Indian Supreme Court Judgments, curated by Dattam Labs,
accessed from the AWS Open Data Registry. Licensed CC BY 4.0.

## License

Apache 2.0 covers the **code** in this repository. The **data** is a separate matter: the
Indian Supreme Court Judgments corpus is **[CC-BY-4.0](https://creativecommons.org/licenses/by/4.0/)**
(curated by Dattam Labs, via the [AWS Open Data Registry](https://registry.opendata.aws/indian-supreme-court-judgments/)),
and CC-BY-4.0 — not Apache 2.0 — governs the
[published dataset](https://huggingface.co/datasets/VaidhyaMegha/legal-judgments-kg) and any
redistribution of it.

**Attribution is required.** Anything built on this data must carry:

> Indian Supreme Court Judgments, curated by Dattam Labs, accessed from the
> [AWS Open Data Registry](https://registry.opendata.aws/indian-supreme-court-judgments/).
> Licensed [CC-BY-4.0](https://creativecommons.org/licenses/by/4.0/).
