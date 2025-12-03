
## Theoretical Foundation

### Transformer Attention Mechanism

LLMs use attention to determine which parts of input to focus on when generating output. The core formula:

```
Attention(Q, K, V) = softmax(QK^T / √d_k) × V
```

Where:
- **Q (Query)**: What the model is looking for
- **K (Key)**: Available information markers  
- **V (Value)**: Actual content to retrieve
- **d_k**: Scaling factor (typically 64)

### Position Matters

Despite the theoretical ability to attend to all positions equally, empirical research shows systematic biases:

1. **Primacy Bias**: Early content receives elevated attention
2. **Recency Bias**: Recent content receives elevated attention
3. **Murky Middle**: Central content receives degraded processing

## Research Evidence

### Context Rot Study (Chroma Research, 2025)

Key findings:
- Performance degrades non-linearly with context length
- Information in the middle 60-70% of context shows measurably lower retrieval accuracy
- First and last ~15% of content maintains high fidelity

### Lost in the Middle (Liu et al., 2023)

Demonstrated that:
- LLMs struggle to use information from the middle of long contexts
- Performance is highest when relevant information appears at the very beginning or very end
- The effect persists across model sizes and architectures

## Implementation in This Tool

### Attention Score Calculation

The tool uses a U-shaped curve to model attention:

```javascript
function getAttentionScore(positionInChunk, chunkSize) {
  const normalizedPos = positionInChunk / chunkSize;
  
  if (normalizedPos < 0.15) {
    // First 15%: 95% → 87.5%
    return 0.95 - (normalizedPos * 0.5);
  } else if (normalizedPos > 0.85) {
    // Last 15%: 70% → 92.5%
    return 0.7 + ((normalizedPos - 0.85) * 1.5);
  } else {
    // Middle: degraded (55% at center, 70% at edges)
    const midPoint = 0.5;
    const distFromMid = Math.abs(normalizedPos - midPoint);
    return 0.55 + (distFromMid * 0.3);
  }
}
```

### Visual Representation

```
Position:    0%    15%   35%   50%   65%   85%   100%
             |     |     |     |     |     |     |
Attention:  95%   87%   66%   55%   66%   70%   92%
             |_____|_____|_____|_____|_____|_____|
                    \_________↓_________/
                         Murky Middle
```

### Per-Chunk Application

Attention resets at chunk boundaries. Each chunk has its own primacy/recency zones:

```
Chunk 1:  [HIGH--low--HIGH]
Chunk 2:  [HIGH--low--HIGH]
Chunk 3:  [HIGH--low--HIGH]
```

This means content at the *end* of Chunk 1 and *beginning* of Chunk 2 both receive elevated attention, even though they're adjacent in the original content.

## Practical Implications

### Optimal Chunk Sizes

Smaller chunks (90-120 tokens) have advantages:

1. **Higher hot zone ratio**: More content falls in first/last 15%
2. **Less murky middle**: Shorter degraded zone per chunk
3. **Better retrieval granularity**: More precise matching

### Entity Positioning Strategy

Place high-value content in hot zones:

| Content Type | Optimal Position |
|--------------|------------------|
| Core value proposition | First 15% of Chunk 1 |
| Key entities/brands | First 15% of any chunk |
| Call to action | Last 15% of final chunk |
| Supporting details | Middle sections |

### Cross-Chunk Considerations

When content spans multiple chunks:

- **Chunk 1 advantage**: First chunk in retrieval results typically gets priority
- **Final chunk recency**: Last chunk benefits from recency bias in generation
- **Middle chunk penalty**: Chunks 2 through N-1 face compounded degradation

## Limitations

### Model-Specific Variation

Attention patterns vary by:
- Model architecture (GPT vs Claude vs Gemini)
- Context window size
- Fine-tuning objectives
- Specific prompt structure

### RAG System Variation

Different RAG implementations:
- Use different chunking strategies
- Apply different re-ranking algorithms
- May use overlap/sliding windows
- Post-process retrieved chunks differently

### Approximation Nature

The attention scores in this tool are approximations based on research patterns. Actual attention in any specific LLM inference is dynamic and context-dependent.

## References

1. Chroma Research. (2025). "Context Rot: How Increasing Input Tokens Impacts LLM Performance."

2. Liu, N. F., et al. (2023). "Lost in the Middle: How Language Models Use Long Contexts." arXiv:2307.03172.

3. Vaswani, A., et al. (2017). "Attention Is All You Need." NeurIPS.

4. Press, O., et al. (2022). "Train Short, Test Long: Attention with Linear Biases Enables Input Length Extrapolation." ICLR.
