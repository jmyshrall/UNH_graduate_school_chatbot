# Services Layer Documentation

## Overview

The services layer contains the core business logic of the RAG system. Each service is a self-contained module responsible for a specific aspect of the chatbot pipeline.

**Design Philosophy**: Services are pure functions where possible - given the same input, they return the same output. This makes testing, debugging, and reasoning about the system easier.

---

## Service Interaction Flow

```
User Query
    ↓
query_pipeline.py (orchestration)
    ↓
    ├→ query_transform_service.py (preprocessing)
    ├→ gold_set_service.py (check for verified answers)
    ├→ retrieval_service.py (semantic search)
    ├→ qa_service.py (answer generation)
    └→ session_service.py (state management)
```

---

## Core Services

### `query_pipeline.py` - Orchestration

**Purpose**: End-to-end query processing coordinator.

**Key Function**: `process_question_for_retrieval(incoming_message)`

**Responsibilities**:
1. Transform query (expand terms, normalize)
2. Check gold set for direct match
3. Generate answers (gold, retrieval, or both)
4. Return structured response

**Dual Answer Mode**:
```python
if gold_match and dual_mode_enabled:
    return {
        "answer": gold_answer,              # Verified answer
        "alternative_answer": retrieval_answer,  # Fresh answer
        "has_alternative": True,
        "answer_mode": "dual"
    }
```

**Why This Architecture**: Single entry point makes it easy to add new features (caching, rate limiting, logging) in one place.

**When to Edit**: 
- Adding new answer modes (e.g., summarization, citations-only)
- Implementing query preprocessing steps
- Changing response structure

---

### `retrieval_service.py` - Semantic Search

**Purpose**: Find relevant catalog chunks using vector similarity.

**Key Function**: `search_chunks(query, topn, k)`

**Algorithm**:
```
1. Encode query → embedding vector
2. Compute cosine similarity: chunks_embeddings @ query_vec
3. Apply tier boosts: score *= tier_boost[tier]
4. Apply gold boosts if enabled
5. Sort by final score
6. Return top-k results
```

**Critical Optimizations**:
- Precomputed chunk norms for faster similarity
- Vectorized operations (NumPy) instead of loops
- Early filtering to reduce candidates

**Current Simplifications**:
- Intent detection disabled (was too error-prone)
- Program matching disabled (caused off-topic results)
- Uses only: semantic similarity + tier boosts + gold boosting

**Performance**:
```
Average retrieval time: ~150ms for 11,000 chunks
Memory usage: ~50MB for embeddings
```

**When to Edit**:
- Adding new ranking signals (e.g., recency, view count)
- Implementing different similarity metrics
- Changing tier boost logic

**Testing**:
```python
# Test tier boosting
from services.retrieval_service import search_chunks
indices, path = search_chunks("What is academic probation?", topn=10, k=5)

# Should see Tier 1 results ranked high
for p in path:
    print(f"Tier {p['tier']}: {p['title']}")
```

---

### `qa_service.py` - Answer Generation

**Purpose**: Generate natural language answers from retrieved context.

**Key Function**: `cached_answer_with_path(message)`

**Pipeline**:
```
Query → Retrieve chunks → Build context → Generate with FLAN-T5 → Apply fallbacks → Format citations
```

**Context Building**:
- Extracts Q&A pairs first (more direct)
- For Q&A chunks, only uses Answer portion (removes verbosity)
- Formats as numbered sources: `[Source 1] Title\nContent`
- Limits to top-k chunks to fit model context window

**Generation Strategy**:
```python
# Deterministic low-temperature generation
temperature=0.1   # Very low for consistency
do_sample=True    # Minimal sampling
top_p=0.9
repetition_penalty=1.2
```

**Why Low Temperature**: Same question should give same answer. Users expect consistency.

**Fallback Handlers**:
1. **Course codes**: Extract credits, prerequisites, grade mode from chunks
2. **Credit requirements**: Parse numbers like "30 credits required"
3. **Calendar queries**: Link to registrar calendar for dates

**Citation System**:
- Uses text fragments (Chrome feature) to highlight exact source text
- Format: `https://page.com#:~:text=exact%20quote`
- Falls back to regular URLs for PDFs

**Answer Quality Controls**:
- Cleans source markers like `[Source 1]`
- Limits to 2-3 sentences (removes verbosity)
- Applies calendar fallback for date queries

**When to Edit**:
- Changing answer length/format
- Adding new fallback handlers
- Modifying prompt template

---

### `gold_set_service.py` - Verified Q&A Management

**Purpose**: Manage verified question-answer pairs from SQLite database.

**Key Class**: `GoldSetManager`

**Core Features**:

**1. Direct Answer Matching**
```python
def get_direct_answer_with_similarity(query, threshold=0.85):
    # Compute similarity to all gold questions
    # If max_similarity > threshold, return gold answer
```

**2. Document Generation**
```python
def get_gold_documents():
    # Convert gold Q&A pairs to searchable chunks
    # Format: "Question: X\n\nAnswer: Y"
```

**3. Retrieval Boosting**
```python
def get_gold_boost_for_chunk(chunk_text, chunk_metadata, query):
    # Boost chunks from gold-referenced URLs
    # Boost chunks containing gold answers
```

**Database Integration**:
- SQLite database at `backend/data/gold_set.db`
- Embeddings stored in database for fast similarity search
- Structured storage: questions, nuggets, gold_passages tables

**Similarity Thresholds**:
- `0.85`: Direct answer (skip retrieval entirely)
- `0.70`: Gold chunk boosting (include in results)
- Below 0.70: Normal retrieval

**When to Edit**:
- Adjusting similarity thresholds
- Adding new gold boosting strategies
- Changing Q&A format

---

### `chunk_service.py` - Document Management

**Purpose**: Load, chunk, and index catalog content.

**Key Function**: `load_initial_data()`

**Chunking Strategy**:

**Text Chunks**:
```python
text_chunk_size: 2     # ~2 sentences per chunk
text_overlap: 1        # 1 sentence overlap
```

**Example**:
```
Original: "Sent A. Sent B. Sent C. Sent D."
Chunk 1: "Sent A. Sent B."
Chunk 2: "Sent B. Sent C."
Chunk 3: "Sent C. Sent D."
```

**List Chunks**:
```python
list_chunk_size: 5     # 5 items per chunk
list_overlap: 2        # 2 items overlap
```

**Contextual Headers** (when enabled):
```
Before: "Students must maintain 3.0 GPA"
After:  "Academic Regulations - Grading Policy\n\nStudents must maintain 3.0 GPA"
```

**Why Overlap**: Prevents splitting related content. Sentence B appears in both chunks, ensuring context isn't lost.

**Caching**:
- Embeddings cached in `scraper/chunks_cache.pkl`
- Cache rebuilt only when:
  - Source files change
  - Gold set enabled/disabled
  - Configuration changes

**Cache Structure**:
```python
{
    "texts": [chunk1, chunk2, ...],
    "sources": [src1, src2, ...],
    "embeddings": numpy_array,
    "meta": [meta1, meta2, ...],
    "norms": precomputed_norms
}
```

**When to Edit**:
- Changing chunking strategy
- Adding new data sources
- Modifying caching logic

---

### `query_transform_service.py` - Query Preprocessing

**Purpose**: Improve query quality through expansion and normalization.

**Transformations**:

**1. Domain Rules** (active):
```python
# Applied via query_rewrite.json
"failing" → "failing grade"
"masters" → "master's program"
"gpa" → "minimum GPA requirement"
```

**2. LLM Rewriting** (disabled):
```python
# Would use FLAN-T5 to rewrite query
# Example: "what is failing" → "What is a failing grade in UNH graduate programs?"
# Disabled because: model too small, often confuses terms
```

**Why LLM Rewriting Disabled**:
- FLAN-T5-small confuses similar terms (e.g., "graduation" vs "graduate admission")
- Deterministic rules more reliable
- Saves ~200ms per query

**Validation**:
```python
def validate_rewrite(original, rewritten):
    # Must preserve course codes
    # Must not introduce new numbers
    # Must be meaningful (>3 words)
```

**When to Enable LLM Rewriting**:
- Upgrade to larger model (FLAN-T5-large, GPT-3.5)
- Testing shows clear improvement
- Validation catches common errors

---

### `session_service.py` - User State

**Purpose**: Track conversation context across requests.

**Stored Per Session**:
```python
{
    "last_question": "What is the GPA requirement?",
    "last_answer": "Students must maintain 3.0 GPA",
    "history": [...]  # Last 5 exchanges
}
```

**Why In-Memory**: 
- Fast access (no database queries)
- Sessions are ephemeral (cleared on new conversation)
- No persistence needed

**Session ID**: Generated by frontend, passed in `X-Session-Id` header.

**When to Edit**:
- Adding session persistence (Redis, database)
- Implementing conversation summarization
- Tracking user preferences

---

## Optional/Experimental Services

### `reranking_service.py`

**Status**: Disabled (enhancements.reranking.enabled: false)

**Purpose**: Re-rank initial retrieval results using multiple signals.

**Signals**:
- Cross-encoder: Deep semantic comparison
- TF-IDF: Keyword overlap
- Metadata: Title/URL relevance
- Position bias: Slight preference for earlier results

**Why Disabled**: 2x slower, only 4% accuracy improvement.

---

### `compression_service.py`

**Status**: Disabled (enhancements.compression.enabled: false)

**Purpose**: Reduce context size while preserving key information.

**Methods**:
- Extract query-relevant sentences (TF-IDF)
- Remove boilerplate text
- Extract patterns (credits, GPAs, course codes)
- Deduplicate similar content

**Why Disabled**: Catalog content already concise, little to compress.

---

### `synthetic_qa_service.py`

**Status**: Disabled (synthetic_qa.enabled: false)

**Purpose**: Generate question-answer pairs from catalog chunks.

**Process**:
```
Catalog chunk → FLAN-T5-large generates question → "Q: ... A: ..." format → Add to index
```

**Why Disabled**:
- 6-15 hours generation time
- Quality inconsistent (~40% usable)
- Unclear benefit vs maintenance cost

---

### `query_enhancement.py`

**Status**: Disabled (enhancements.query_enhancement.enabled: false)

**Purpose**: Expand query with synonyms, acronyms, and key terms.

**Methods**:
- Acronym expansion: "MS" → "master of science masters"
- Key term extraction: Remove stopwords, add bigrams
- Policy rewriting: "Can I..." → "Student policy for..."

**Why Disabled**: Made queries noisy, minimal improvement.

---

### `calendar_fallback.py`

**Status**: Active (used in qa_service.py)

**Purpose**: Detect date/deadline queries and provide registrar calendar link.

**Triggers**:
```python
- Keywords: deadline, due date, J-term, finals, registration
- Answer doesn't contain specific dates
- Not policy questions (those have static rules)
```

**Response**:
```
"Dates vary by year. For current dates, see:
https://www.unh.edu/registrar/registration-resources/calendars-important-deadlines"
```

**Why Needed**: Catalog doesn't contain current year dates (they change annually).

---

### `intent_service.py`

**Status**: Legacy code, not actively used

**Purpose**: Detect query intent (course, program, policy).

**Why Unused**: Intent detection was too brittle, caused more problems than it solved.

---

### `beam_search.py`

**Status**: Disabled (beam_search.enabled: false)

**Purpose**: Generate multiple answer candidates, choose best.

**Why Disabled**: Non-deterministic, 3-5x slower, minimal quality improvement.

---

## Service Dependencies

```
query_pipeline.py
├── query_transform_service.py
├── gold_set_service.py
│   └── models.ml_models (for embeddings)
├── qa_service.py
│   ├── retrieval_service.py
│   │   └── chunk_service.py
│   ├── beam_search.py (if enabled)
│   └── calendar_fallback.py
└── session_service.py
```

---

## Testing Services

### Unit Testing Example

```python
# Test retrieval
from services.retrieval_service import search_chunks
from services.chunk_service import load_initial_data

load_initial_data()
indices, path = search_chunks("What is probation?", topn=40, k=5)

assert len(indices) == 5
assert path[0]['tier'] == 1  # Should return Tier 1 (policy)
```

### Integration Testing

See `automation_testing/run_tests.py` for full pipeline testing.

---

## Common Debugging Scenarios

### Problem: Wrong chunks retrieved

**Debug Steps**:
1. Check `retrieval_path` in response
2. Verify tier classification: `python -c "from hierarchy import compute_tier; print(compute_tier(url, title))"`
3. Test similarity directly:
```python
from models.ml_models import get_embed_model
model = get_embed_model()
q = model.encode(["query"])
c = model.encode(["chunk"])
sim = (q @ c.T)[0][0]
print(f"Similarity: {sim}")
```

### Problem: Answers too generic

**Solutions**:
- Increase context: `k: 7` in config
- Check if relevant chunks exist: Review `retrieval_path`
- Improve prompt in `get_prompt()` function

### Problem: Slow responses

**Profile**:
```python
import time

t0 = time.time()
indices, path = search_chunks(query, topn=120, k=5)
print(f"Retrieval: {time.time() - t0:.3f}s")

t0 = time.time()
answer = qa_pipeline(prompt)
print(f"Generation: {time.time() - t0:.3f}s")
```

---

## Adding a New Service

**Template**:
```python
# backend/services/my_new_service.py

from typing import List, Dict
from config.settings import get_config

class MyService:
    def __init__(self):
        self.cfg = get_config()
        # Initialize resources
    
    def process(self, input_data: str) -> Dict:
        # Core logic here
        return {"result": processed_data}

# Global instance (lazy loading)
_service_instance = None

def get_my_service():
    global _service_instance
    if _service_instance is None:
        _service_instance = MyService()
    return _service_instance
```

**Integration**:
1. Add config section in `retrieval.yaml`
2. Import in `query_pipeline.py`
3. Call at appropriate pipeline stage
4. Add tests in `automation_testing/`

---

## Performance Guidelines

**Target Latencies**:
- Query transformation: <50ms
- Retrieval: <200ms
- Answer generation: <500ms
- **Total**: <750ms (p95)

**Memory Limits**:
- Embedding cache: ~50MB
- Models: ~500MB (FLAN-T5-small)
- **Total**: <1GB per worker

**Optimization Checklist**:
- [ ] Use NumPy for vector operations
- [ ] Cache expensive computations
- [ ] Lazy-load models and resources
- [ ] Profile before optimizing
- [ ] Test with full dataset (11,000 chunks)

---

## Future Service Ideas

1. **Answer Confidence Scorer**: Estimate answer quality
2. **Multi-Query Retrieval**: Split complex questions
3. **Citation Validator**: Verify sources still relevant
4. **User Feedback Loop**: Learn from thumbs up/down
5. **Conversation Summarizer**: Maintain long-term context

---

## Summary

**Active Services** (production):
- query_pipeline, retrieval_service, qa_service, gold_set_service, chunk_service, query_transform_service, session_service, calendar_fallback

**Disabled Services** (experimental):
- reranking_service, compression_service, synthetic_qa_service, query_enhancement, beam_search, intent_service

**Key Principle**: Services should be **simple, testable, and composable**. Complex interactions belong in the pipeline orchestrator, not individual services.