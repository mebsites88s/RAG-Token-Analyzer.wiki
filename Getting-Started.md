
## Installation

### Option 1: Use Online (Recommended)
Visit [pixeloni.ai/tools/token-analyzer](https://pixeloni.ai/tools/token-analyzer) to use the tool without installation.

### Option 2: Run Locally

```bash
# Clone the repository
git clone https://github.com/pixeloni/rag-token-analyzer.git
cd rag-token-analyzer

# Install dependencies
npm install

# Start development server
npm run dev
```

The app will be available at `http://localhost:5173`

### Option 3: Build for Production

```bash
npm run build
```

The `dist/` folder contains static files ready for any web server.

## Basic Usage

### Step 1: Input Content
Paste your content into the text area. The tool accepts any plain text: articles, product descriptions, FAQ content, documentation.

### Step 2: Select Chunk Size
Choose a chunk size that matches your target RAG system:

| Size | Use Case |
|------|----------|
| 90-120 | Optimal for attention patterns (recommended) |
| 256 | Common default in many RAG implementations |
| 512 | Larger context retrieval systems |

### Step 3: Review Analysis

Navigate the tabs to understand your content:

- **Overview**: High-level optimization hints
- **Chunks**: Visual breakdown of chunk boundaries
- **Entities**: Position analysis for detected terms
- **Paragraphs**: Token counts per paragraph

## Understanding the Output

### Token Counts
Four metrics appear at the top:

- **GPT-4/4o**: Tokens using cl100k_base encoding patterns
- **Claude**: Tokens using Anthropic's tokenizer patterns
- **Gemini**: Tokens using SentencePiece patterns
- **Variance**: Percentage difference across models

### Efficiency Score
Token efficiency measures words per token:

| Score | Rating | Meaning |
|-------|--------|---------|
| ≥0.75 | Optimal | Content is information-dense |
| 0.65-0.74 | Acceptable | Room for compression |
| <0.65 | Verbose | Reduce filler words |

### Optimization Hints
The tool generates specific recommendations:

- ⚠ **Critical**: Issues likely to impact citation probability
- △ **Warning**: Suboptimal patterns detected
- ⚡ **Optimize**: Improvement opportunities
- ℹ **Info**: Contextual information

## Next Steps

- [[Understanding the Analysis]] - Deep dive into each metric
- [[Attention Decay Model]] - Learn the research behind attention scoring
- [[Optimization Strategies]] - Practical techniques for improvement
