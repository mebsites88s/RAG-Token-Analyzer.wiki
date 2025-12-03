
## General Questions

### What is this tool for?

RAG Token Analyzer helps content creators understand how their content will be processed by LLM-based systems (ChatGPT, Claude, Gemini, Perplexity, AI Overviews). It shows where content gets chunked and which parts receive high vs. low attention, enabling optimization for citation probability.

### Who should use this?

- SEO practitioners optimizing for AI Overviews and LLM citations
- Content marketers creating LLM-friendly content
- Technical writers structuring documentation
- Anyone publishing content they want LLMs to cite

### Is this free?

Yes. The tool is MIT licensed and free to use. No account required.

---

## Technical Questions

### How accurate are the token counts?

The tokenizers are approximations, not exact implementations:

- **GPT-4**: Heuristic based on cl100k_base patterns (~95% accuracy)
- **Claude**: Approximation of Anthropic's tokenizer (~90% accuracy)
- **Gemini**: SentencePiece-style approximation (~90% accuracy)

For exact counts, use the official tokenizer libraries (tiktoken, etc.).

### Why do token counts differ across models?

Each model uses different tokenization strategies:

- **BPE (GPT)**: Byte Pair Encoding, learns merge rules from training data
- **SentencePiece (Gemini)**: Unigram language model, includes whitespace
- **Anthropic**: Modified BPE with different vocabulary

The same content produces different token sequences, affecting context window usage and chunking.

### What chunk size should I use?

**Recommended: 90-120 tokens**

This range optimizes for:
- Higher proportion of content in attention hot zones
- Shorter murky middle per chunk
- Better retrieval precision

Larger sizes (256, 512) are useful for understanding how legacy RAG systems process your content.

### How is attention score calculated?

The tool uses a U-shaped curve based on primacy/recency bias research:

```
First 15%:  95% → 87.5% (primacy)
Middle 70%: 55% → 70%   (murky middle)
Last 15%:   70% → 92.5% (recency)
```

These are approximations. Actual attention varies by model, prompt, and context.

### What counts as an "entity"?

The tool detects:
- Capitalized words not at sentence start (proper nouns)
- Multi-word capitalized sequences (names, places)
- All-caps sequences (acronyms)

This is regex-based pattern matching, not true Named Entity Recognition (NER). Some entities may be missed; some non-entities may be flagged.

---

## Optimization Questions

### What's a good token efficiency score?

| Score | Rating |
|-------|--------|
| ≥0.75 | Optimal |
| 0.70-0.74 | Acceptable |
| 0.65-0.69 | Needs work |
| <0.65 | Verbose |

### How do I improve token efficiency?

1. Remove filler words (very, really, just, basically)
2. Use active voice
3. Replace phrases with single words
4. Cut redundant modifiers
5. Eliminate hedging language

See [[Optimization Strategies]] for detailed techniques.

### Why are my entities flagged as "low attention"?

Entities in the middle 70% of a chunk receive degraded attention (55-70%). The tool flags entities below 65% attention threshold.

**Fix**: Move important entities to the first or last 15% of their chunk, or restructure content so the entity lands in a different position.

### Should I make all paragraphs fit in one chunk?

Ideally, yes. When paragraphs span multiple chunks:
- Context fragments across chunk boundaries
- Semantic coherence breaks
- Retrieval may return partial information

Target: Paragraphs at 80-90% of chunk size for safety margin.

### Does this work for all languages?

The tool is optimized for English. Other languages may show:
- Different token efficiency benchmarks
- Less accurate entity detection
- Varying tokenizer accuracy

The attention model applies universally, but specific thresholds may need adjustment.

---

## Integration Questions

### Can I use this with my existing SEO workflow?

Yes. Suggested integration:

1. Write content normally
2. Analyze with this tool before publishing
3. Apply P0/P1 optimizations
4. Re-analyze to verify improvements
5. Publish

### Does this replace traditional SEO tools?

No. This tool complements traditional SEO by adding LLM-specific analysis. You still need:
- Keyword research tools
- Backlink analysis
- Technical SEO audits
- Rank tracking

This adds the citation optimization layer.

### Can I analyze URLs directly?

Not in v1. Current workflow:
1. Copy content from your page
2. Paste into the tool
3. Analyze

URL fetch is on the roadmap for v2.

### Is there an API?

Not currently. The tool runs entirely client-side. API access is being considered for v2.

---

## Troubleshooting

### The tool shows no entities

Entity detection requires:
- Capitalized words (not at sentence start)
- Or all-caps acronyms

If your content is all lowercase or lacks proper nouns, no entities will be detected. This isn't necessarily a problem if your content doesn't target entity-rich queries.

### Token counts seem wrong

Possible causes:
1. **Special characters**: Unicode, emojis, and non-ASCII text tokenize differently
2. **Code snippets**: Programming code has unusual tokenization
3. **Approximation limits**: The heuristics have edge cases

For critical accuracy, verify with official tokenizer libraries.

### Optimization hints don't appear

The tool only generates hints when issues are detected:
- Entities in low attention zones
- Buried value propositions
- Oversized paragraphs
- Suboptimal efficiency

No hints = no detected issues (though manual review is still valuable).

---

## Roadmap Questions

### What's coming in v2?

Planned features:
- Actual tiktoken integration via WASM
- Named Entity Recognition with compromise.js
- Local embedding similarity scoring
- Export optimization reports
- URL fetch for direct page analysis
- Batch analysis for multiple pages

### How can I contribute?

The project is open source on GitHub:
- Report bugs via Issues
- Submit feature requests
- Contribute code via Pull Requests

See CONTRIBUTING.md for guidelines.

### Where can I get help?

- [GitHub Issues](https://github.com/mebsites88s/RAG-Token-Analyzer/issues)
- [PixelOni.ai](https://pixeloni.ai)
