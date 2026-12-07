# Agent Memory Papers

Research papers by Baofeng Zhao on long-running agent memory systems. Preprints on Zenodo (CC BY 4.0); workshop submissions in preparation.

| Paper | Status | Preprint (concept DOI) |
|---|---|---|
| **Salience, Ranking, and Metabolism** — three conflated signals; production failure evidence (~7 months live) | TMLR #12919 desk rejected (2026-10) · Preprint v1.9 | [10.5281/zenodo.23068930](https://doi.org/10.5281/zenodo.23068930) |
| **Stopping as a Database Property** — reason-bearing termination for long-running LLM agents | TMLR #12935 desk rejected (2026-10) · Preprint v1.3 | [10.5281/zenodo.23144013](https://doi.org/10.5281/zenodo.23144013) |
| **Cold-Start Ranking** — architectural semantic labels predict memory use where graph methods go blind | TMLR #12955 desk rejected (2026-10) · Preprint v1.5 | [10.5281/zenodo.23160455](https://doi.org/10.5281/zenodo.23160455) |
| **An Evidenced Account** — field notes from running a personal agent system (essay) | Independent essay · Published v1.4 | [10.5281/zenodo.23187419](https://doi.org/10.5281/zenodo.23187419) |
| **Fifty-Two Minutes at Critical Density?** — a quantitative dissection of one night of memory emergence | Preprint v1.3 | [10.5281/zenodo.23228767](https://doi.org/10.5281/zenodo.23228767) |
| **Which Surfaces Obey?** — registration of an explicit address instruction across the layers of a deployed personal agent system | Preprint v1.4 | [10.5281/zenodo.23497771](https://doi.org/10.5281/zenodo.23497771) |
| **Initiative Emergence** — a two-window record and a safety spectrum from a personal agent system | Preprint v1.2 | [10.5281/zenodo.24640139](https://doi.org/10.5281/zenodo.24640139) |
| **Grown, Not Designed** — architecture as a learned property of a long-running personal agent system | Preprint v1.0 | [10.5281/zenodo.24915141](https://doi.org/10.5281/zenodo.24915141) |

---

# Salience, Ranking, and Metabolism

**Three Conflated Signals in Long-Running Agent Memory Systems**

[![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.23068930-blue)](https://doi.org/10.5281/zenodo.23068930)
[![License: CC BY 4.0](https://img.shields.io/badge/Paper-CC%20BY%204.0-lightgrey)](https://creativecommons.org/licenses/by/4.0/)
[![License: MIT](https://img.shields.io/badge/Code-MIT-green)](https://opensource.org/licenses/MIT)

Baofeng Zhao · Independent Researcher · baofeng@hudiege.cn

> Preprint DOI: **[10.5281/zenodo.23068930](https://doi.org/10.5281/zenodo.23068930)** · Project page: **https://www.hudiege.cn/research/**

---

## What this is

Agent memory systems routinely treat "importance" as a single signal. We argue that it is **three conflated ones** — and that the conflation is not an implementation detail but a structural category error:

| Signal | Domain | What it is | What it must *not* be |
|---|---|---|---|
| **Salience** σ | data | how much derived content converges on this item (intrinsic, structural) | decided by retrieval behavior |
| **Ranking** ρ | service | a query-time score (bounded, decaying, recomputable) | written back into the data |
| **Metabolism** μ | lifecycle | item-level cascade retirement | triggered by popularity |

The paper contributes a signal taxonomy with four invariants (I0–I3), seven design laws, and two audit tools — with production failure evidence from about **7 months** of a live conversational memory system.

## The three failures (production-measured)

| | Before | After | What it shows |
|---|---|---|---|
| Field semantics | **93×** span in one counter | **2.2×** | three semantics sharing one field (violates I3) |
| Quality metric | reported **0.999** | reads **0.101** | a *structure-blind* metric (a ratio over link types, never counting real structure) |
| Island share | **88%** → **73%** | | most load-bearing roots are "islands" invisible to any popularity metric |
| Access inequality | Gini **0.960** | | top 1% of nodes absorb 51.9% of all accesses |

## Repository layout

```
paper/
  salience_ranking_metabolism.pdf      # Paper 1 (EN, DOI version)
  salience_ranking_metabolism_zh.pdf   # Chinese
  db_metacognition_en.pdf / db_metacognition_zh.pdf      # Paper 2
  coldstart_ranking_en.pdf / coldstart_ranking_zh.pdf    # Paper 3
  essay_evidenced_account_en.pdf / essay_evidenced_account_zh.pdf   # Paper 4 (essay)
  emergence_night_en.pdf / emergence_night_zh.pdf          # Paper 5 (B)
  address_uptake_en.pdf / address_uptake_zh.pdf            # Paper 6 (D)
  initiative_emergence_en.pdf / initiative_emergence_zh.pdf # Paper 7 (two-window)
  figures/                             # all 7 figures (PNG, 2x)
tools/
  silence_test.md                      # The Silence Test — audit protocol
  rag_test.md                          # The RAG Test — audit protocol
  sigma_access_check.py                # σ vs. access correlation check (self-contained)
CITATION.cff                           # machine-readable citation
```

## Audit tools

The paper claims two audits anyone can run today. Their protocols are in `tools/`:

- **The Silence Test** — suspend retrieval for T days (or replay history while intercepting writes), then recompute your "importance/quality" metrics. If they don't move, you measured data; if they drift, you measured behavior.
- **The RAG Test** — fix a workload and an outcome criterion in advance; replace your "memory layer" with a good-enough search engine. If behavior is unchanged on that criterion, the layer was retrieval only.

`tools/sigma_access_check.py` measures the correlation between a salience signal and an access counter in **any** SQLite table — pointing it at your own database:

```bash
python3 tools/sigma_access_check.py --db path/to/your.db --table nodes \
    --salience-col cv_diversity --access-col recall_count
```

**Honest note from our own run:** the correlation is *not* zero (Pearson ≈ 0.24). That is a shared-structural-cause artifact, not a write path — invariant I1 constrains the **write path** (which edges compute salience), not correlation. See §5 of the paper.

## Reproducibility & data availability

- All aggregate statistics appear as anonymized distribution plots in the paper and in `paper/figures/`.
- The **raw corpus is never released**, for privacy.
- The Silence-Test protocol is a public artifact — free to reuse and cite without permission.

## Citation

```bibtex
@misc{zhao2026salience,
  title  = {Salience, Ranking, and Metabolism: Three Conflated Signals in Long-Running Agent Memory Systems},
  author = {Zhao, Baofeng},
  year   = {2026},
  doi    = {10.5281/zenodo.23068930},
  url    = {https://www.hudiege.cn/research/salience-ranking.html},
  note   = {Preprint}
}
```

## License

- **Paper text & figures**: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) — reuse with attribution.
- **Code** (`tools/`): [MIT](LICENSE).

## 中文说明

本文论证：智能体记忆把"重要性"当成一个信号，但它其实是三个被混用的信号——**浓度（σ，数据固有）、排序（ρ，查询时服务）、代谢（μ，生命周期）**。混用不是实现瑕疵，是结构性类别错误。论文用约 7 个月（自 2026-03 起）的真实生产数据记录三类故障，并给出四条不变量、七条设计法则和两个当天可执行的自查工具（见 `tools/`）。

- 预印本 DOI：[10.5281/zenodo.23068930](https://doi.org/10.5281/zenodo.23068930)
- 项目页：https://www.hudiege.cn/research/
- 论文文本 CC BY 4.0，代码 MIT。

---

# Grown, Not Designed

**Architecture as a Learned Property of a Long-Running Personal Agent System**

[![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.24915141-blue)](https://doi.org/10.5281/zenodo.24915141)
[![License: CC BY 4.0](https://img.shields.io/badge/Paper-CC%20BY%204.0-lightgrey)](https://creativecommons.org/licenses/by/4.0/)

Baofeng Zhao · Independent Researcher · baofeng@hudiege.cn

> Preprint DOI: **[10.5281/zenodo.24915141](https://doi.org/10.5281/zenodo.24915141)** · Project page: **https://www.hudiege.cn/research/**

A single-system practice report: over roughly seven months, a single operator with no programming background grew a long-running personal agent system entirely through natural language. Growth rings (two self-reversed over-expansions), governance-as-development (recurring error classes converted into machine-checked gates), a longitudinal repair-recovery arc, three internal ablations, and a practitioner's safety spectrum with its own withdrawal. Bilingual (EN/ZH).

- [English PDF](paper/grown_not_designed_en.pdf) · [中文 PDF](paper/grown_not_designed_zh.pdf)
