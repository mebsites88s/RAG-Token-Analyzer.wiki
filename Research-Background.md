
## Foundational Concepts

### Transformer Architecture

Modern LLMs are built on the transformer architecture introduced by Vaswani et al. (2017). Key components:

**Self-Attention**
Each token attends to all other tokens simultaneously, unlike sequential models (RNN/LSTM). This enables capturing long-range dependencies but introduces position-dependent biases.

**Multi-Head Attention**
Multiple attention mechanisms run in parallel, each learning different patterns: syntactic relationships, semantic associations, entity references, positional dependencies.

**Positional Encoding**
Since transformers process all tokens simultaneously, position information must be explicitly encoded. This encoding influences attention patterns.

### Retrieval Augmented Generation (RAG)

RAG combines retrieval systems with generative models:

1. **Indexing**: Content chunked, embedded, stored in vector database
2. **Retrieval**: Query embedded, similar chunks retrieved via cosine similarity
3. **Generation**: Retrieved chunks + query fed to LLM for response generation

Lewis et al. (2020) introduced RAG for knowledge-intensive NLP tasks, demonstrating improved factual accuracy over pure generative approaches.

## Attention and Position Research

### Lost in the Middle (Liu et al., 2023)

**Key Finding**: LLMs struggle to use information from the middle of long contexts.

Experimental setup:
- Multi-document QA tasks
- Relevant document placed at different positions
- Performance measured across positions

Results:
- Highest accuracy when relevant info at very beginning or very end
- U-shaped performance curve
- Effect consistent across model sizes (7B to 65B parameters)
- Persists even with extended context models

### Context Rot (Chroma Research, 2025)

**Key Finding**: Performance degrades non-linearly with input length.

Observations:
- Degradation accelerates in middle portions
- First and last ~15% maintain higher fidelity
- Effect compounds with context length
- Chunking strategy significantly impacts retrieval quality

### Attention Lens Studies

Mechanistic interpretability research shows:
- Early layers focus on local/syntactic patterns
- Middle layers build semantic representations
- Later layers attend to task-relevant content
- Position bias emerges from training distribution

## Token Economy Research

### Compression and Information Density

Shannon's information theory applies to token optimization:

**Entropy**: Measures information content
```
H(X) = -Σ p(x) log p(x)
```

Higher entropy content (more unique terms, less repetition) correlates with better retrieval differentiation.

**Compression Quality**: Balance between token reduction and information preservation.

### Embedding Space Optimization

Content competes in embedding space:

**Cosine Similarity**
```
similarity = (A · B) / (||A|| × ||B||)
```

Query-content similarity determines retrieval ranking. Optimization target: cosine similarity >0.75 to target query embedding.

**Semantic Differentiation**
Uniqueness from competitors matters. Content too similar to existing results may be filtered as redundant.

## Chunking Strategy Research

### Optimal Chunk Size

Research suggests tension between:
- **Smaller chunks**: More precise retrieval, higher hot-zone ratio
- **Larger chunks**: More context per retrieval, better semantic completeness

Emerging consensus: 90-150 tokens balances precision with context.

### Overlap Strategies

Sliding window approaches:
- 10-20% overlap between chunks
- Preserves context across boundaries
- Increases storage/compute cost

### Semantic Chunking

Advanced approaches chunk at semantic boundaries rather than fixed token counts:
- Paragraph breaks
- Topic shifts
- Heading structures

## LLM Citation Behavior

### Source Selection Patterns

Research on LLM citation behavior shows:

1. **Position bias**: Earlier sources in context more likely cited
2. **Recency boost**: Recent sources receive elevated attention
3. **Authority signals**: Structured, well-formatted content preferred
4. **Specificity**: Precise claims more citable than vague statements

### Generative Engine Optimization (GEO)

Emerging field focused on optimizing for LLM citation rather than traditional ranking:

**High Impact Factors:**
- External citations and sources
- Question/answer format
- Fluency and natural language

**Medium Impact Factors:**
- Expert quotes
- Technical terminology
- Unique vocabulary

**Supporting Factors:**
- Statistics and data
- Structured data markup

## Quantitative SEO Integration

### Measurement Framework

Traditional SEO metrics insufficient for LLM era:

| Traditional | LLM Era |
|-------------|---------|
| Position | Citation frequency |
| CTR | Attribution rate |
| Impressions | Retrieval inclusion |
| Bounce rate | Response integration |

### Mathematical Optimization

SEO as optimization problem:

**Objective**: Maximize citation probability
**Constraints**: Token limits, readability, accuracy
**Variables**: Entity position, chunk structure, information density

This tool provides measurement infrastructure for this optimization framework.

## References

### Foundational Papers

Vaswani, A., et al. (2017). "Attention Is All You Need." *Advances in Neural Information Processing Systems, 30*, 5998-6008.

Lewis, P., et al. (2020). "Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks." *Advances in Neural Information Processing Systems, 33*, 9459-9474.

### Position and Attention

Liu, N. F., et al. (2023). "Lost in the Middle: How Language Models Use Long Contexts." *arXiv:2307.03172*.

Chroma Research. (2025). "Context Rot: How Increasing Input Tokens Impacts LLM Performance."

Press, O., et al. (2022). "Train Short, Test Long: Attention with Linear Biases Enables Input Length Extrapolation." *ICLR*.

### Embeddings and Retrieval

Reimers, N., & Gurevych, I. (2019). "Sentence-BERT: Sentence Embeddings using Siamese BERT-Networks." *EMNLP*.

Karpukhin, V., et al. (2020). "Dense Passage Retrieval for Open-Domain Question Answering." *EMNLP*.

### RAG Systems

Gao, Y., et al. (2024). "Retrieval-Augmented Generation for Large Language Models: A Survey." *arXiv:2312.10997*.

### Information Theory

Shannon, C. E. (1948). "A Mathematical Theory of Communication." *Bell System Technical Journal, 27*(3), 379-423.

Chen, S. F., & Goodman, J. (1999). "An Empirical Study of Smoothing Techniques for Language Modeling." *Computer Speech & Language, 13*(4), 359-394.
