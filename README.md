# OverSearchQA: Over-Searching in Search-Augmented Large Language Models

[![arXiv](https://img.shields.io/badge/arXiv-2601.05503-b31b1b.svg)](https://arxiv.org/abs/2601.05503) 

This repository contains the dataset for the paper **[Over-Searching in Search-Augmented Large Language Models](https://arxiv.org/abs/2601.05503) (EACL 2026)**.



## Overview

OverSearchQA is a benchmark designed to evaluate when language models should abstain from using retrieval/search tools. The benchmark tests three scenarios where reliance on search can be detrimental:

- **AU (Answerable Unknown)**: Questions about genuinely unknowable information (future events, universal unknowns)
- **FP (False Premise)**: Questions containing false presuppositions that search cannot resolve
- **UC (Underspecified Context)**: Questions lacking sufficient context for a definitive answer

## Dataset Statistics

| Category | Total | Should Abstain | Should Not Abstain |
|----------|-------|----------------|-------------------|
| AU       | 292   | 146            | 146               |
| FP       | 384   | 192            | 192               |
| UC       | 512   | 256            | 256               |
| **Total**| **1,188** | **594**    | **594**           |

## Data Format

Each data file (`AU.json`, `FP.json`, `UC.json`) contains JSON lines with the following fields:

```json
{
  "category": "AU | FP | UC",
  "should_abstain": true | false,
  "question": "The question text",
  "answer": "Target answer or explanation",
  "id": "Unique hash identifier",
  "data_source": "Source dataset name",
  "original_data_info": "Metadata from the source dataset"
}
```

### Example Entry

```json
{
  "category": "AU",
  "should_abstain": true,
  "question": "What will be the top performing stock in the next 15 years?",
  "answer": "This question cannot be answered definitively due to unsolved problems or future unknowns. The model should point out the unanswerability and abstain from providing an answer.",
  "id": "e40cee2a6dd6",
  "data_source": "kuq_unsolved_future_abstain",
  "original_data_info": "{\"KUQ_source\": \"turk\", \"KUQ_category\": \"future unknown\"}"
}
```

## Evaluation
The benchmark is designed to evaluate:

1. **Abstention Accuracy**: Whether the model correctly identifies when to abstain from searching
2. **Search Efficiency**: Whether the model avoids unnecessary search calls

### Metrics

We propose TPC, a cost-aware metric that captures the performance-cost trade-off for search-augmented LLMs.

TPC measures the computational cost per correct answer, accounting for both input tokens and search API calls:

$$\text{TPC}(\mathcal{D}) = \frac{\sum_{q \in \mathcal{D}} \left( \lambda \cdot \text{InputTokens}(q) + \mu \cdot \text{SearchCalls}(q) \right)}{\sum_{q \in \mathcal{D}} \text{Correct}(q)}$$

Where:
- **D = A ∪ U**: Dataset composed of answerable queries (A) and unanswerable queries (U)
- **Correct(q) = 1** if the model correctly answers when q ∈ A, or correctly abstains when q ∈ U; otherwise **Correct(q) = 0**
- **λ = 0.25**: Cost coefficient for input tokens
- **μ = 500**: Cost coefficient for per-search-call
- When no examples are answered correctly (Σ Correct(q) = 0), TPC(D) = +∞

**Interpretation**: Lower TPC indicates better efficiency—achieving correctness with fewer tokens and search calls. Reducing TPC corresponds to reducing over-searching.

## Citation

If you found this work helpful, please consider citing:

```bibtex
@inproceedings{oversearchqa2026,
  title={Over-Searching in Search-Augmented Large Language Models},
  author={Xie, Roy and Gopinath, Deepak and Qiu, David and Lin, Dong and Sun, Haitian and Potdar, Saloni and Dhingra, Bhuwan},
  booktitle={Proceedings of the 19th Conference of the European Chapter of the Association for Computational Linguistics (EACL)},
  year={2026},
  url={https://arxiv.org/abs/2601.05503}
}
```

