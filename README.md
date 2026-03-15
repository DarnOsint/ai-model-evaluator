## 💖 Support This Project — Donations Keep It Free!

If you find this project useful, please consider supporting its development with a donation.

**BTC:** `bc1pzwa89e05x3ym25729tdduc0t77ktpe2xf24mwlw6ryamx3dz6v9q478eul`

**SOL:** `DScse4Skd1JpW3sc7RrdMeJdZVkUpXw6X98B28Uv9Gmp`

---

# AI Model Evaluator

A comprehensive evaluation framework for LLMs and AI models. Benchmark, compare, score outputs, and generate leaderboards.

## Features

- **Benchmarking** — Run standardized benchmarks across multiple models and datasets.
- **Comparison** — Compare models head-to-head with Elo ratings and pairwise rankings.
- **Scoring** — Score model outputs on relevance, accuracy, coherence, and safety.
- **Metrics** — Compute accuracy, F1, BLEU, ROUGE, latency, cost, and throughput.
- **Reports** — Generate leaderboards, ASCII charts, and exportable Markdown/JSON reports.

## Installation

```bash
pip install -r requirements.txt
```

## Quick Start

```python
from ai_model_evaluator import ModelEvaluator, EvalDataset

# Load a dataset
dataset = EvalDataset()
dataset.add_example("What is Python?", "Python is a programming language.")

# Evaluate a model
evaluator = ModelEvaluator()
results = evaluator.evaluate(model_name="gpt-4", dataset=dataset)
report = evaluator.generate_report()
print(report.to_markdown())
```

## Comparing Models

```python
from ai_model_evaluator import ModelComparator

comparator = ModelComparator()
comparator.compare_pair("model_a", "model_b", dataset=dataset)
rankings = comparator.rank_models()
print(rankings)
```

## Project Structure

```
ai_model_evaluator/
    __init__.py        # Package exports
    evaluator.py       # ModelEvaluator: evaluate, compare, benchmark, get_scores, generate_report
    metrics.py         # Metrics: accuracy, f1_score, bleu, rouge, latency, cost_per_query, tokens_per_second
    dataset.py         # EvalDataset: load, add_example, get_batch, shuffle, split
    scorer.py          # OutputScorer: score_relevance, score_accuracy, score_coherence, score_safety, aggregate
    comparator.py      # ModelComparator: compare_pair, rank_models, elo_rating, head_to_head
    report.py          # EvalReport: summary, leaderboard, charts_ascii, detailed_scores, to_markdown, to_json
examples/
    evaluate_model.py  # Single model evaluation example
    compare_models.py  # Multi-model comparison example
```

## License

MIT License. See [LICENSE](LICENSE) for details.
