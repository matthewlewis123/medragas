# MedRAGAS

A **medical domain-adapted** version of the [RAGAS](https://github.com/explodinggradients/ragas) (Retrieval Augmented Generation Assessment) framework for evaluating RAG pipelines in healthcare and medical applications.

## Overview

MedRAGAS extends the original RAGAS package with medical domain-specific modifications to the following core metrics:

- **Context Precision** - Evaluates whether retrieved contexts are relevant to the medical query
- **Context Recall** - Measures how well retrieved contexts cover the medical reference information
- **Faithfulness** - Assesses whether generated responses are grounded in retrieved medical contexts
- **Response Relevancy** - Evaluates the relevance of responses to medical questions

These metrics have been adapted with medical guideline examples, and domain-specific prompts to better evaluate RAG systems in healthcare settings.

## Installation

```bash
# Clone the repository
git clone <your-repo-url>
cd medragas

# Install dependencies
pip install -r requirements.txt
```

## Quick Start

### Basic Evaluation

```python
from ragas_modified import evaluate
from ragas_modified.metrics import (
    context_precision,
    context_recall,
    faithfulness,
    answer_relevancy
)

# Prepare your dataset
dataset = {
    'question': ['What are risk factors for ADHD?'],
    'contexts': [['People born preterm may have increased prevalence of ADHD...']],
    'answer': ['Children born preterm are at higher risk for ADHD.'],
    'ground_truth': ['Preterm birth is a risk factor for ADHD.']
}

# Run evaluation
result = evaluate(
    dataset=dataset,
    metrics=[context_precision, context_recall, faithfulness, answer_relevancy]
)

print(result)
```

## Medical Domain Adaptations

### Context Recall
Modified to use medical examples in prompts:

```python
# Example medical classification
question = "What are risk factors for ADHD?"
context = "People born preterm may have increased prevalence of ADHD..."
answer = "Children born preterm are at higher risk for ADHD."
```

The metric classifies whether statements in the answer can be attributed to medical contexts, using clinical terminology and medical reasoning patterns.

### Context Precision
Adapted to evaluate relevance of retrieved medical literature and clinical guidelines to medical queries.

### Faithfulness  
Modified to assess whether medical claims in responses are supported by retrieved medical evidence, preventing hallucination of clinical information.

### Response Relevancy
Tuned to evaluate the relevance of medical responses.

## Key Features

- **Medical Domain Examples**: All metrics use medical/clinical examples in few-shot prompts
- **Clinical Terminology**: Prompts adapted for medical language and healthcare contexts
- **Entity Recognition**: Specialized entity extraction for medical terms
- **Batch Processing**: Efficient evaluation with configurable batch sizes
- **Multi-turn Support**: Evaluation of conversational medical Q&A
- **LLM Flexibility**: Support for custom medical LLMs and embeddings

## Metrics

### Core Metrics

| Metric | Type | Description |
|--------|------|-------------|
| `LLMContextRecall` | LLM-based | Measures coverage of medical reference in retrieved contexts |
| `ContextPrecision` | LLM-based | Evaluates relevance of medical contexts |
| `Faithfulness` | LLM-based | Checks grounding of medical claims |
| `AnswerRelevancy` | LLM-based | Assesses medical response relevance |
| `ContextEntityRecall` | LLM-based | Entity-based recall for medical terms |

### Additional Metrics

- `AnswerCorrectness` - Medical answer accuracy
- `FactualCorrectness` - Medical fact verification
- `AspectCritic` - Domain-specific critique

## Configuration

### Custom LLM and Embeddings

```python
from ragas_modified import evaluate
from ragas_modified.llms import llm_factory
from ragas_modified.embeddings import embedding_factory

# Use custom medical LLM
medical_llm = llm_factory("gpt-4")  # or your medical-tuned model
medical_embeddings = embedding_factory("text-embedding-ada-002")

result = evaluate(
    dataset=dataset,
    metrics=metrics,
    llm=medical_llm,
    embeddings=medical_embeddings
)
```

### Evaluation Configuration

```python
from ragas_modified.run_config import RunConfig

run_config = RunConfig(
    max_workers=4,
    max_retries=3,
    timeout=120
)

result = evaluate(
    dataset=dataset,
    metrics=metrics,
    run_config=run_config,
    batch_size=10,
    show_progress=True
)
```

## Project Structure

```
medragas/
├── metrics/              # Medical-adapted evaluation metrics
├── prompt/              # Domain-specific prompts and templates
├── llms/                # LLM integrations
├── embeddings/          # Embedding model integrations
├── integrations/        # Framework integrations (LangSmith, LlamaIndex)
├── testset/            # Medical test set generation
├── evaluation.py       # Core evaluation logic
└── dataset_schema.py   # Dataset definitions
```

## Differences from Original RAGAS

1. **Medical Examples**: All prompts include clinical/medical examples
2. **Domain Vocabulary**: Adapted for medical terminology and concepts
3. **Entity Recognition**: Enhanced for medical entity extraction
4. **Clinical Reasoning**: Prompts designed for medical reasoning patterns

## Citation

This work builds upon the original RAGAS framework:

**Original RAGAS Repository**: https://github.com/explodinggradients/ragas

## License

Apache License 2.0

## Acknowledgments

- Original RAGAS framework by [Exploding Gradients](https://github.com/explodinggradients)
- Medical domain adaptations for healthcare RAG evaluation
