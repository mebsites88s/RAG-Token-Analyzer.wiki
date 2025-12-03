
## Token Count Panel

### Multi-Model Tokenization

Different LLMs use different tokenization strategies. The same content produces varying token counts:

**GPT-4/GPT-4o (cl100k_base)**
- Byte Pair Encoding (BPE)
- Optimized for English text
- Common words often single tokens
- Rare/technical terms split into subwords

**Claude (Anthropic)**
- Modified BPE approach
- Slightly different merge patterns
- Tends to produce marginally different counts

**Gemini (SentencePiece)**
- Unigram language model tokenization
- Includes whitespace in tokens (▁ prefix)
- Different granularity for subword splits

### Variance Percentage

The variance metric shows the spread across tokenizers:

```
Variance = (Max - Min) / GPT_Count × 100
```

High variance (>15%) indicates content with unusual patterns: technical jargon, code snippets, or non-English text.

## Efficiency Metrics

### Words Per Token

Calculated as:
```
Efficiency = Word_Count / Token_Count
```

**Benchmarks:**
- 0.80+ = Highly efficient (dense, direct language)
- 0.75-0.79 = Optimal range
- 0.70-0.74 = Acceptable
- <0.70 = Verbose (filler words, passive voice)

### What Affects Efficiency

**Decreases efficiency:**
- Filler words: "very", "really", "just", "basically"
- Passive voice: "was performed by" vs "performed"
- Hedging: "It could be argued that" vs direct statements
- Redundancy: "completely eliminate" vs "eliminate"

**Increases efficiency:**
- Active voice
- Concrete nouns
- Direct statements
- Technical precision

## Chunk Analysis

### Chunk Boundaries

The tool simulates how RAG systems split your content:

```
Content: [----Chunk 1----][----Chunk 2----][----Chunk 3----]
Tokens:  0-99             100-199          200-299
```

### Hot Zones

Chunks 1 and the final chunk receive special treatment:

- **Chunk 1**: Highest retrieval probability. Front-loaded claims have ~95% attention at the start.
- **Final Chunk**: Recency bias provides elevated attention (~92% at end).
- **Middle Chunks**: Degraded attention (55-70% range).

### Attention Heat Map

Each chunk displays an attention gradient:

```
[████████░░░░░░░░████████]
 ↑                      ↑
 High (95%)    Low     High (92%)
               (55%)
```

## Entity Analysis

### Detection Method

The tool identifies entities using pattern matching:

1. **Capitalized sequences**: `[A-Z][a-z]+` not at sentence start
2. **Multi-word names**: `John Smith`, `New York`
3. **Acronyms**: `[A-Z]{2,}` (SEO, LLM, RAG)

### Position Metrics

For each entity:

| Metric | Meaning |
|--------|---------|
| Chunk | Which chunk contains this entity |
| Token | Absolute token position |
| Position | Token offset within its chunk |
| Attention | Estimated attention score (0-100%) |

### Low Attention Warnings

Entities with attention <65% receive warnings. These are buried in the murky middle and less likely to be retrieved/cited.

## Paragraph Breakdown

### Token Distribution

Each paragraph shows:
- Total token count
- Whether it exceeds chunk size
- How many chunks it will span

### Optimal Paragraph Length

**Target**: Paragraphs smaller than chunk size

When a paragraph spans multiple chunks:
- Context gets fragmented
- Semantic coherence splits
- Retrieval may return partial information

### Multi-Chunk Indicator

Paragraphs exceeding chunk size show split count:

```
Paragraph 3: 247 tokens → 3 chunks
```

This means the paragraph will be artificially divided, potentially separating related claims.

## Next Steps

- [[Attention Decay Model]] - The research behind attention scoring
- [[Optimization Strategies]] - How to fix identified issues

