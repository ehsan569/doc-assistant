# DuckDB Docs Assistant

## Search DuckDB documentation and explore cited answers with retrieval evaluation

DuckDB Docs Assistant helps you find answers within **20 bundled DuckDB documentation pages**. Use its Streamlit interface or search CLI to retrieve relevant passages with BM25 or embedding-based search. With an Anthropic API key, the app can generate an answer with source links and show the passages alongside it. Without a key, it provides search results only. The model is prompted to refuse when evidence is insufficient; that behaviour has not yet been evaluated against the real API.

```mermaid
flowchart TD
    A[20 bundled DuckDB documentation pages] --> B[Clean and chunk]
    B --> C[Fixed chunks or heading chunks with breadcrumbs]
    C --> D[BM25 or Chroma vector retrieval]
    Q[User question] --> D
    D --> E[Top-k passages]
    E --> F[Search results and source links]
    E --> G[Optional Anthropic API call]
    G --> H[Parse answer or refusal and check citation IDs]
    H --> I[Streamlit answer and passages]
    F --> I
```

![BM25 evaluation dashboard](docs/images/evaluation_results.png)

*The dashboard shows the saved keyword-search baseline. Dense retrieval and real API answer evaluation are pending.*

## Installation and usage

### Install

Download or clone the repository, open a terminal in its root directory, and create an environment:

```bash
conda create -n docassist python=3.12 -y
conda activate docassist
python -m pip install -r requirements.txt
```

Python 3.12 follows the earlier setup recommendation. Dependency comments describe a Python 3.13 Linux build, and saved evaluation metadata records Python 3.13.18. A fresh installation was not verified during this review.

### Search the documentation

Start with BM25, which needs no embedding download or API key:

```bash
python -m src.docassist.search "what is hive partitioning" --retriever lexical
DOCASSIST_DEFAULT_RETRIEVER=lexical streamlit run app.py
```

In the app, enter a question and inspect the retrieved passages and source links. The sidebar lets you choose the retrieval method, chunking strategy and passage count.

### Generate answers

Export your API key and a model available to your Anthropic account before launching the app:

```bash
export ANTHROPIC_API_KEY="your-api-key"
export ANTHROPIC_MODEL="your-available-model-id"
DOCASSIST_DEFAULT_RETRIEVER=lexical streamlit run app.py
```

Replace both placeholders with your own values. The code's default model is `claude-sonnet-5-5`; its availability was not checked. Environment variables are read directly; `.env` files are not automatically loaded.

### Use embedding search

Select `dense` in the app, or run:

```bash
python -m src.docassist.search "what is hive partitioning" --retriever dense
```

The first dense search downloads `sentence-transformers/all-MiniLM-L6-v2`. Both the app and CLI default to dense unless overridden. Chroma stores the index in `~/.docassist/chroma_db`; set `DOCASSIST_CHROMA_DIR` to an absolute path to change it. Embedding dependencies are unpinned, and real embedding retrieval has not been verified in this review.

## Contributor setup and development

Fork or clone the repository, create a working branch, and use the environment and installation steps above. Run commands from the repository root; no separate build step or package-install configuration is supplied.

### Tools and implementation

Python, LangChain text splitters/integrations, rank-bm25, ChromaDB, sentence-transformers, Anthropic API, Streamlit, pandas and pytest form the runtime and test stack. Development tools include **Claude Code** for AI-assisted development, Claude for evaluation question drafting, Conda, Git and GitHub. Power BI CSV exports and a dashboard build guide are included.

Fixed chunking uses recursive character splitting with a 1,000-character limit and configured 150-character overlap. Heading chunking splits at Markdown headings before applying the same size settings, and adds title/heading breadcrumbs to indexed text. The loader strips supported website markup and substitutes the hard-coded version placeholder `2.0.1`.

The generation module parses JSON and removes citation IDs that were not supplied to the model. It flags uncited answers, but does not validate whether a cited passage supports a claim. See [How It Works](docs/HOW_IT_WORKS.md) for the implementation walkthrough.

### Tests and evaluation

```bash
python -m pytest tests -q
python eval/verify_questions.py
python eval/run_retrieval_eval.py --retrievers lexical
python eval/run_retrieval_eval.py --retrievers dense  # downloads embedding model
python eval/run_answer_eval.py --retriever lexical  # calls Anthropic API
python eval/make_report.py
python eval/export_powerbi.py
```

Evaluation commands write local result files. Answer evaluation separates retrieval misses from refusals/answers; correctness requires manual `human_correct` labels. `make_report.py` generates the detailed report; it updates a README only when that README contains its results markers. This concise README omits those markers.

**Review checks (2026-12-01):** 13 loader/generation tests passed on Python 3.14.8, and question verification passed. The source defines 38 test cases, matching the previous README's count, but its claim that all 38 pass was not reproduced: the full suite stopped with four collection errors due to missing pandas, Streamlit, LangChain splitters and LangChain core. Chunking, retrieval, answer-evaluation and Streamlit tests therefore did not run. Dependencies were not installed; dense model downloads, live API calls and a fresh app launch were not attempted. Existing dense/generation tests use fake embeddings/model responses.

### Saved evaluation results

The dataset has **30 questions: 20 answerable, 6 off-topic and 4 near-miss unanswerable**. Gold pages and evidence phrases are stored in [`eval/questions.jsonl`](eval/questions.jsonl). The previous README describes questions drafted with Claude before tuning; that chronology cannot be established from this archive.

The saved run is dated **2026-11-26 19:01:07 UTC**, using **Python 3.13.18**. The following BM25 metrics were checked against all 60 saved per-question rows; retrieval was not rerun during this review.

| Chunking | Page Hit@1 | @3 | @5 | Evidence Hit@1 | @3 | @5 | Page MRR |
|---|---:|---:|---:|---:|---:|---:|---:|
| Fixed | 0.95 | 1.00 | 1.00 | 0.90 | 0.95 | 0.95 | 0.975 |
| Headings | 0.95 | 1.00 | 1.00 | 0.95 | 0.95 | 1.00 | 0.975 |

Hit rates use only the 20 answerable questions. Page Hit@K checks the source page; Evidence Hit@K checks whether a passage contains any gold evidence phrase after lowercasing and normalizing whitespace. MRR uses the first gold-page rank within the top 10 retrieved passages.

| Chunking | Chunks | Min chars | Mean chars | Max chars | Under 200 chars |
|---|---:|---:|---:|---:|---:|
| Fixed | 267 | 31 | 825.0 | 998 | 5 |
| Headings | 318 | 38 | 676.7 | 1000 | 24 |

The CSV sample-size question (`q02`) had page/evidence ranks **2/6** with fixed chunks and **2/4** with headings. The timestamp storage question (`q08`) had ranks **1/2** with fixed chunks: finding the page did not mean finding the evidence first.

| Top-1 BM25 scores, min / mean / max | Answerable | Unanswerable |
|---|---|---|
| Fixed | 12.69 / 19.30 / 30.47 | 5.95 / 12.65 / 22.49 |
| Headings | 13.55 / 21.20 / 36.21 | 8.77 / 13.39 / 22.63 |

Score ranges overlap, so these results do not support a threshold that perfectly separates answerable from unanswerable questions. One answerable question represents five percentage points; the heading comparison also changes breadcrumbs, so it does not isolate chunk boundaries.

See [`eval/results/REPORT.md`](eval/results/REPORT.md) and the adjacent CSV/JSON files for the saved report and run metadata. **There are no saved dense retrieval results, real API answer results or human-labelled answer accuracy figures.**

### Repository structure

| Path | Purpose |
|---|---|
| `corpus/` | Bundled pages and source manifest |
| `src/docassist/` | Loader, chunking, retrieval, generation and search CLI |
| `app.py`, `pages/` | Question interface and evaluation dashboard |
| `tests/` | Loader, chunking, retrieval, generation, evaluation and app tests |
| `eval/` | Questions, verification, evaluation, reporting and export scripts |
| `eval/results/` | Saved BM25 results and run metadata |
| `powerbi/` | CSV exports and dashboard build guide |
| `scripts/fetch_corpus.py` | Corpus download script with a pinned commit |
| `docs/HOW_IT_WORKS.md` | Implementation walkthrough |

### Documentation attribution

The corpus manifest and download script reference DuckDB documentation commit `f32864d7570205e0863066c84e84bea87022df64`, version 2.0. The archive's claim that files are unmodified copies was not compared with the remote source. See [`NOTICE.md`](NOTICE.md) for DuckDB documentation attribution and its upstream MIT licence reference.

## Contributor expectations

Suggested contribution workflow:

1. Describe the problem and proposed change in an issue, especially for larger changes.
2. Work on a branch in your fork and keep the change focused.
3. Run the relevant tests and question verification; report failures and anything not run.
4. For retrieval or generation changes, include the affected evaluation results, configuration and limitations. Generate metrics from the scripts rather than editing numbers to imply a new run.
5. Submit a pull request explaining the change and its validation. Update usage documentation when behaviour changes, and keep API keys out of commits.

These are suggested guidelines; the archive contains no separate contribution policy or pull request template.

## Known issues and unfinished work

- Small, source-informed question set may favour lexical retrieval. Phrase matching can miss equivalent evidence. The question verifier checks evidence and selected absent terms; it does not prove semantic unanswerability.
- Refusal is model-directed, not guaranteed. JSON parsing is permissive rather than schema-validated, and parse errors can be counted as refusals by answer evaluation.
- Chroma refresh checks chunk IDs only. Content or embedding changes with unchanged IDs require clearing/rebuilding the index.
- Answer reruns preserve human labels for the same question/configuration even if the generated answer changes; review those labels before reporting accuracy.
- Dense evaluation, live answer evaluation and a Power BI report are unfinished. Power BI CSVs and a build guide exist; no `.pbix` is included.
- Hybrid retrieval, reranking, query rewriting and application-level retry/branching workflows are not implemented.
- Source links target live stable documentation, which can differ from the bundled snapshot. No project-level licence file is included.
