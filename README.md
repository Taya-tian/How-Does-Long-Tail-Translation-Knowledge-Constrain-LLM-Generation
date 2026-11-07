# RAG Translation Experiments

Python scripts for Chinese-to-English academic translation using bilingual reference translations. The main workflow loads Excel translation pairs, retrieves relevant examples, and writes prompts for manual use or submission to an LLM. Experiments compare dense retrieval, BM25, hybrid retrieval, LLM reranking, and retrieval language choices.

## Setup

Use Python 3.10 or newer (the code uses modern type annotations). Run commands from the repository root.

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

On macOS/Linux, activate with `source .venv/bin/activate` instead.

Direct/runtime dependencies are pinned to versions installed in the local project environment. They include LlamaIndex components, sentence-transformers, pandas/openpyxl, jieba, rank-bm25, FAISS, plotting libraries, and API clients. PyTorch and Transformers are installed transitively by the embedding libraries. Some packages may need platform-specific installation. These pins do not constitute a complete lockfile of transitive dependencies.

Dense retrieval uses `BAAI/bge-m3`; the separate CSV experiment defaults to `sentence-transformers/LaBSE`. Initial model loading may download weights and requires network access and sufficient local storage/memory.

## Prepare inputs

Create `data/` and supply one or both workbooks:

| Workbook | Chinese column | English column |
| --- | --- | --- |
| `data/cn-en.xlsx` | 6 (index 5) | 7 (index 6) |
| `data/en-cn.xlsx` | 7 (index 6) | 6 (index 5) |

Workbooks are read with `header=None`, so every row is treated as data. Blank cells become empty strings; rows with at least one nonempty language cell are included. Missing workbooks are skipped, but dense indexing requires a nonempty document collection.

Put Chinese source text in UTF-8 `.txt` files, such as `data/text1.txt`. Prompt-generation commands accept multiple source filenames or paths. Existing relative paths are used as given; otherwise a relative argument resolves to its basename under `data/`. With no arguments, these commands use `data/text1.txt`. Missing and empty query files are skipped.

## Generate translation prompts

```powershell
python knowledge_base.py text1.txt
python knowledge_base.py text1.txt text2.txt
```

For each input stem, this writes:

- `data/<stem>_prompt.txt`: baseline academic translation prompt.
- `data/<stem>_rag_prompt.txt`: prompt containing retrieved bilingual references and scores.

Defaults in `knowledge_base.py` are `TOP_K = 30` and `SIMILARITY_CUTOFF = 0.4`. These are source constants, not command-line flags. Prompt generation does not call a translation model by default.

To retrieve using only one language's text while retaining bilingual references:

```powershell
python knowledge_base.py cn text1.txt
python knowledge_base.py en text1.txt
```

These write `<stem>_cn_rag_prompt.txt` or `<stem>_en_rag_prompt.txt` alongside the baseline prompt. Both modes still request Chinese-to-English translation; `cn`/`en` selects the indexed language. Generated files with matching names are overwritten.

## Retrieval methods and storage

- **Dense (`rag.py`)**: LlamaIndex `VectorStoreIndex` with BGE-M3 embeddings and a similarity cutoff. Each spreadsheet row becomes one node; node construction does not split rows using the configured chunk size/overlap.
- **BM25 (`bm25.py`)**: jieba tokenization, lowercase normalization, and `BM25Okapi` ranking. Its scores are lexical relevance scores, although reference output labels them as similarity.
- **Hybrid (`bm25_rag.py`)**: BM25 selects up to `top_k * 5` documents, then dense retrieval ranks and filters that subset.
- **Optional reranking**: `RagIndex.get_rag_indexing(True)` configures a Poe-backed LLM reranker. Dense retrieval requests `top_k * 3` candidates before reranking to `top_k` when the integrations are available.

Dense indexes persist under `rag_index_storage/<fingerprint>/`. The fingerprint hashes ordered document texts; matching text reuses an index. It does not include embedding configuration or metadata, so changes to those require rebuilding the affected cache. Hybrid retrieval can persist separate indexes for different candidate subsets.

## Experiments

These commands use the same Excel inputs and query-file handling as `knowledge_base.py`:

| Command | Conditions | Outputs |
| --- | --- | --- |
| `python generate_sensitive_test_prompt.py text1.txt` | Dense: top-k 10, 20, 40, 80, 100 × cutoffs 0.4, 0.5, 0.6 | 15 prompts per input in `result/sensitive_test_prompt_<timestamp>/` |
| `python generate_sensitive_test_prompt_bm25.py text1.txt` | BM25, top-k 100 | `data/<stem>_top_k100_bm25_prompt.txt` |
| `python retrieval_granularity.py text1.txt` | Chinese-only, English-only, bilingual indexing; top-k 100, cutoff 0.4 | Three prompts per input in `result/retrieval_granularity_<timestamp>/` |
| `python ablation_study.py text1.txt` | Baseline, dense, dense + rerank, BM25, hybrid, hybrid + rerank; retrieval top-k 100, dense cutoff 0.4 | Six prompts per input in `result/ablation_study_<timestamp>/` |

`ablation_study.py` includes LLM reranking calls and requires `POE_API_KEY`. The other commands above do not enable reranking. Tune experiment parameters in their source files.

### Standalone CSV experiment

Despite its filename, `generate_sensitive_test_prompt_bm25_rag.py` implements a separate **LaBSE + FAISS dense retrieval** experiment. It compares nine combinations of Chinese (`src`), English (`tgt`), or concatenated bilingual (`concat`) indexing with Chinese-to-English, English-to-Chinese, or merged corpus subsets.

The example entry point expects `kb_zh2en.csv` with `source_zh,target_en` columns and `kb_en2zh.csv` with `source_en,target_zh` columns in the working directory. Edit the example configuration or call `run_experiment(...)` to change paths, column names, test queries, model, top-k, cutoff, or output directory. It does not parse command-line options.

```powershell
python generate_sensitive_test_prompt_bm25_rag.py
```

Defaults are top-k 5 and cutoff 0.5. Outputs are `rag_results/full_results.csv`, `pivot_sim.csv`, `pivot_hits.csv`, and `pivot_zh2en_ratio.csv`. Translation defaults to `[LLM_PLACEHOLDER]`; supply an `llm_translate_func` callback for actual translations. Reference translations are recorded, but no translation-quality metrics are computed.

## Submit prompts to an LLM

The main client uses the OpenAI Python SDK against Poe. Configured values in `common.py` are `POE_API_BASE = "https://api.poe.com/v1"` and `GPT_MODEL = "gpt-5.5"`. Model availability depends on the service/account; change the constant as needed.

```powershell
$env:POE_API_KEY = "your-key"
python invoke_llm.py data/text1_prompt.txt data/text1_rag_prompt.txt
```

On macOS/Linux, use `export POE_API_KEY="your-key"`. The key loader strips surrounding whitespace and rejects non-ASCII characters. API calls submit prompt text to Poe and can consume account credits.

`invoke_llm.py` accepts explicit prompt paths and calls the Responses API once per file. It creates `result_<timestamp>/` beside each prompt and saves `<prompt_stem>_response.txt` plus `<prompt_stem>_metadata.json`. Metadata includes the full submitted prompt, request parameters, response identifiers, effective parameters, and usage.

`run_sensitive_test_on_llm.py` uses the same client but scans only `data/sensitive_test_top_k200similarity*prompt.txt`. Each run writes to `data/<prompt_stem>_<timestamp>/`. This fixed pattern does not match the current dense sweep's output location or top-k values; adapt it before using it with those prompts. Its entry point ignores command-line arguments.

## Evaluation and charts

`translation_quality_evaluation.py` builds comparison prompts; it does not call an evaluator or calculate scores. Its hard-coded root is `20260614 第一组概念翻译质量评价/`, containing:

- `instruction.txt`, `prompt.txt`, and `expert_translation.txt`.
- `Translation Inventory.csv`, read with a header: positional columns 1, 2, 4, and 5 supply run ID, model label, RAG flag (`no` for baseline), and text length.
- Matching translations at `baseline/<run>/<model>.txt` and `rag/<run>/<model>.txt`.

The template uses `{rag_file}`, `{rag_file_length}`, `{baseline_file}`, `{baseline_file_length}`, and `{expert_file}`. Generated `prompt_<run>_<filename>.txt` files go into the evaluation root.

`make-diagram.py` plots hard-coded expert/RAG/ChatGPT-only measurements, saves `图1_总扣分统计.png` in the working directory, and opens a plot window. Update its arrays for new measurements; Chinese labels require a suitable font.

## Python file map

| File | Responsibility |
| --- | --- |
| `common.py` | Shared paths, Poe configuration, key validation, text and response utilities |
| `rag_document_loader.py` | Excel loading and one-node-per-row conversion |
| `query_loader.py` | Resolve input paths and read nonempty UTF-8 queries |
| `prompt_generator.py` | Build/write baseline and reference-assisted prompts |
| `rag.py`, `bm25.py`, `bm25_rag.py` | Dense, lexical, and hybrid retrieval |
| `knowledge_base.py` | Main prompt-generation entry point |
| `generate_sensitive_test_prompt.py` | Dense retrieval parameter sweep |
| `generate_sensitive_test_prompt_bm25.py` | BM25 prompt generation |
| `generate_sensitive_test_prompt_bm25_rag.py` | Separate CSV/LaBSE/FAISS experiment |
| `retrieval_granularity.py` | Compare indexed languages |
| `ablation_study.py` | Compare six baseline/retrieval/reranking conditions |
| `invoke_llm.py` | Submit prompt files to Poe and save response metadata |
| `run_sensitive_test_on_llm.py` | Submit prompts selected by a fixed filename pattern |
| `create_llm_response.py` | Experimental Poe chat-completion helper with base64 attachments; writes `debug_content.json` and `response.json` |
| `create_claude_response.py` | Direct Anthropic helper using `ANTHROPIC_API_KEY`; reads attachments as UTF-8 text, marks unreadable files as skipped, writes `response.json` |
| `translation_quality_evaluation.py` | Compose baseline/RAG/expert comparison prompts |
| `make-diagram.py` | Plot fixed translation-quality measurements |

The two `create_*_response.py` files expose callable helpers without command-line entry points. Models are configured inside their functions. Their `response.json` files contain string representations of response objects rather than serialized JSON; the shared filename is overwritten between calls.

This README is based on Python source and the dependency list. Contents of `__pycache__`, `.venv`, `data`, `docs`, `rag_index_storage`, and `result` were excluded from analysis. Input/output paths above describe what the code expects or produces.
