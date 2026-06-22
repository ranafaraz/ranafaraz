# Hi, I'm Rana Faraz 👋

**Applied AI / ML engineer.** I build systems for the messy parts of machine learning —
retrieval, agents, safety, finance, interpretability, ensembles — and I make each one
**measurable**. Every project below ships with a real evaluation against *known ground truth*,
a quality gate that fails CI if the result regresses, and green CI on Python 3.10–3.12.

> **The through-line: reproducible, offline, ground-truth benchmarks.** Instead of a leaderboard
> screenshot, each repo isolates a mechanism and proves *why* it works with an ablation that
> collapses it — free/offline-first, numpy-only cores, no API keys and no model downloads, so
> the numbers reproduce bit-for-bit on any machine.

## 🔬 Portfolio — 10 reproducible AI/ML projects

### Retrieval, agents & LLM safety
- **[InsightRAG](https://github.com/ranafaraz/InsightRAG)** — production-grade agentic RAG over
  your own docs: hybrid retrieval (BM25 + dense), cross-encoder reranking, citations, RAGAS-style
  evals, safety guardrails. Free/offline-first.
- **[GuardrAIl](https://github.com/ranafaraz/GuardrAIl)** — pip-installable LLM safety + eval
  library: prompt-injection / PII / toxicity guards, FERPA/COPPA/GDPR policy presets, red-team
  suite, FastAPI middleware. Offline-first.
- **[PathwAI](https://github.com/ranafaraz/PathwAI)** — offline LLM planning agent benchmarked
  against optimal: verifier-guided search over deterministic planning domains with ground-truth
  A* baselines.

### Applied ML & evaluation rigor
- **[FinSight](https://github.com/ranafaraz/FinSight)** — news-sentiment alpha with
  overfitting-aware backtesting: Deflated Sharpe Ratio, purged walk-forward CV, transaction costs,
  event studies.
- **[DocuMind](https://github.com/ranafaraz/DocuMind)** — layout-aware document key-information
  extraction (invoices/forms/receipts): layout geometry buys field-association accuracy, a schema
  verifier buys arithmetic validity — scored against ground-truth records.
- **[MLForge](https://github.com/ranafaraz/MLForge)** — leakage-safe model selection: pipelining
  buys a preprocessing-leakage correction, nested CV buys a selection-bias correction — measured
  against a held-out oracle with a random-label null.
- **[TuneForge](https://github.com/ranafaraz/TuneForge)** — black-box hyperparameter-optimizer
  benchmark vs known optima: model-based search buys sample-efficiency, multi-fidelity buys
  budget-efficiency — each proven by an ablation that collapses it.

### Interpretability, speech & ensembles
- **[NeuroTrace](https://github.com/ranafaraz/NeuroTrace)** — causal-tracing benchmark for
  neural-net interpretability: activation patching recovers the ground-truth circuit where
  correlational and gradient attribution collapse — proven by controls that toggle confounding
  and saturation.
- **[VoxTutor](https://github.com/ranafaraz/VoxTutor)** — offline pronunciation-assessment
  benchmark: forced alignment + Goodness-of-Pronunciation recover mispronunciations where naive
  scorers collapse under time-warp and channel noise — a 2×2 dissociation.
- **[EnsembleKit](https://github.com/ranafaraz/EnsembleKit)** — ensemble-combiner benchmark:
  competence weighting and robust aggregation recover a known Bayes signal where naive averaging
  collapses — a 2×2 dissociation plus a diversity control.

## 🛠️ How I work

- **Ground truth or it didn't happen.** Synthetic data with a known mechanism, or a known optimum
  to score against — so an eval table means something.
- **Ablations, not leaderboards.** Each result names the ingredient that matters and shows the
  control where removing it collapses the metric.
- **Offline-first & deterministic.** Every heavy component has a free/offline backend; salted
  `np.random.default_rng` and thread-pinned BLAS make CI reproduce the numbers exactly.
- **Shipped, not sketched.** pytest + green GitHub Actions (3.10–3.12), Dockerfile + one-command
  run, eval quality gate, architecture & decisions docs.

**Stack:** Python · NumPy · PyTorch · scikit-learn · FastAPI · RAG / LLMs · pytest · GitHub Actions · Docker

<sub>📌 Pinned repos are a representative slice — all ten projects are public above.</sub>
