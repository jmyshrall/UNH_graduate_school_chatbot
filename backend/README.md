# Backend - RAG System Core

## Purpose

The backend is the heart of the RAG (Retrieval-Augmented Generation) chatbot. It handles:
- API endpoints for chat and dashboard
- Semantic search over catalog content
- Query processing and transformation
- Answer generation using fine-tuned models
- Session management
- Evaluation and testing integration

## Directory Structure

```
backend/
├── config/              # Configuration files and settings
├── data/               # Gold set database and data files
├── models/             # API and ML model management
├── routers/            # FastAPI route handlers
├── services/           # Core business logic (search, QA, etc.)
├── train/              # Model training scripts and data
├── utils/              # Helper utilities
├── general_responses.py # Greeting/farewell handlers
├── hierarchy.py        # Content tier classification
├── main.py            # Application entry point
└── text_fragments.py  # URL fragment generation for citations
```

---

## Core Components

### main.py - Application Entry Point

**Purpose**: Initializes and starts the FastAPI application.

**Key Functions**:
- `startup()`: Loads configuration, initializes models, loads catalog data
- `create_app()`: Sets up FastAPI app with CORS, routes, static files
- Mounts frontend static files at root path

**Startup Sequence**:
1. Load `retrieval.yaml` configuration
2. Initialize ML models (embeddings, QA pipeline)
3. Ensure chat log file exists
4. Load catalog data (or rebuild cache if needed)
5. Start uvicorn server on port 8003

**Environment Variables**:
- `PUBLIC_URL`: CORS allowed origin (default: http://localhost:8003/)

---

### hierarchy.py - Content Tier System

**Purpose**: Classifies catalog pages into tiers based on URL and title.

**Tier System**:
- **Tier 0**: Gold set (verified Q&A pairs) - highest priority
- **Tier 1**: Academic regulations and degree requirements - official policies
- **Tier 2**: General graduate information - important context
- **Tier 3**: Course descriptions - specific course details
- **Tier 4**: Program-specific pages - program requirements

**Why Tiers Matter**: Higher tiers get score boosts during retrieval, ensuring authoritative sources (policies) rank above specific details (courses).

**Function**: `compute_tier(page_url, title)` returns tier classification

---

### general_responses.py - Quick Responses

**Purpose**: Handles common conversational inputs without calling the full RAG pipeline.

**Handles**:
- Greetings: "hello", "hi", "good morning"
- Farewells: "bye", "goodbye"
- Gratitude: "thank you", "thanks"
- Small talk: "how are you", "who are you"

**Why**: Saves computational resources and provides instant responses for non-informational queries.

---

### text_fragments.py - Smart Citations

**Purpose**: Generates Chrome-compatible Text Fragment URLs that highlight specific text on catalog pages.

**Format**: `https://page.com#:~:text=exact%20quote`

**Key Functions**:
- `build_text_fragment_url()`: Creates fragment URL from snippet
- `choose_snippet()`: Extracts best snippet from passage (max 140 chars)
- `is_synthetic_label()`: Detects generated content that shouldn't have fragments

**Why**: Improves user experience by linking directly to the exact sentence on the source page.

---

## Subdirectories

### `/config` - Configuration Management

See `backend/config/README.md` for detailed configuration documentation.

**Files**:
- `retrieval.yaml`: Main configuration file (all settings)
- `query_rewrite.json`: Domain-specific term expansions
- `settings.py`: Configuration loader and global access

---

### `/data` - Data Storage

**Purpose**: Stores the gold set database and related data files.

**Files**:
- `gold_set.db`: SQLite database with test questions, answers, and metadata
- `gold_db.py`: Database access layer
- `migrate_gold_db.py`: Used to regenerate the DB from the goldset; use after updating the goldset

**Why SQLite**: Fast, serverless, zero-configuration. Perfect for read-heavy workloads.

---

### `/models` - Model Management

**Purpose**: Defines API request/response models and manages ML model initialization.

**Files**:
- `api_models.py`: Pydantic models for API (ChatRequest, ChatResponse)
- `ml_models.py`: Loads and manages ML models (embeddings, QA)

**Key Models Loaded**:
- **Embedding Model**: `sentence-transformers/all-MiniLM-L6-v2` (semantic search)
- **QA Model**: `google/flan-t5-small` or fine-tuned version (answer generation)

**Why These Models**:
- MiniLM-L6: Fast, accurate, good balance for semantic search
- FLAN-T5-small: Efficient, can run on CPU, fine-tunable for domain

---

### `/routers` - API Endpoints

**Purpose**: Defines HTTP endpoints for the application.

#### `chat.py` - Chat API

**Endpoints**:
- `POST /chat`: Main chatbot endpoint
  - Accepts: question, history, session_id
  - Returns: answer, sources, retrieval_path
  
- `POST /log-answer-selection`: Logs which answer version user selected (dual mode)

- `POST /reset-session`: Clears specific user session

- `POST /reset`: Clears all sessions (admin function)

**Key Features**:
- Session management via X-Session-Id header
- Generic response detection (greetings, etc.)
- Dual answer mode support (gold + retrieval)
- Comprehensive logging

#### `dashboard.py` - Testing Dashboard

**Endpoints**:
- `GET /reports`: Returns all test run results with detailed metrics
- `POST /run-tests`: Triggers new test run
- `GET /dashboard`: Serves dashboard HTML

**Dashboard Features**:
- Compare multiple test runs
- Per-question breakdown
- Category analysis
- Metric visualizations

---

### `/services` - Core Business Logic

This is where the RAG magic happens. Each service handles a specific part of the pipeline.

#### `chunk_service.py` - Document Management

**Purpose**: Loads, chunks, and indexes catalog content.

**Key Functions**:
- `load_initial_data()`: Main entry point, loads all catalog data
- `load_json_file()`: Parses catalog JSON into chunks
- `save_chunks_cache()` / `load_chunks_cache()`: Cache management
- `get_chunks_data()`: Returns indexed data for search

**Chunking Strategy**:
- Text paragraphs: 2-sentence chunks with 1-sentence overlap
- Lists: 5-item chunks with 2-item overlap
- Contextual headers: Prepends section title to each chunk

**Why Overlapping Chunks**: Ensures sentences aren't split across chunk boundaries, preserving context.

**Cache File**: `scraper/chunks_cache.pkl` (stores embeddings + metadata)

---

#### `retrieval_service.py` - Semantic Search

**Purpose**: Finds relevant chunks using vector similarity search.

**Algorithm**:
1. Encode query to embedding vector
2. Compute cosine similarity with all chunk vectors
3. Apply tier boosts to scores
4. Filter by relevance thresholds
5. Return top-k ranked chunks

**Tier Boosting**: Multiplies similarity scores by tier-specific factors:
- Tier 0 (gold): 3.0x
- Tier 1 (policies): 1.5x
- Tier 2 (general): 1.2x
- Tier 3/4 (specific): 1.0x

**Why Boost**: Ensures authoritative sources rank higher even with slightly lower semantic similarity.

---

#### `qa_service.py` - Answer Generation

**Purpose**: Generates natural language answers from retrieved context.

**Pipeline**:
1. Retrieve top chunks via `search_chunks()`
2. Build context string from chunks
3. Create prompt for QA model
4. Generate answer using FLAN-T5
5. Apply fallbacks for specific query types
6. Build citations with text fragments

**Prompt Template**:
```
Using ONLY the provided context, write a concise explanation in 2-3 sentences.
Mention requirements, deadlines, or procedures if present.
If insufficient context, output: "I don't have that information."

Context: [chunks]
Question: [query]
```

**Fallback Handlers**:
- Course codes: Extract credits, prerequisites, grade mode
- Credit requirements: Parse credit numbers from text
- Calendar queries: Link to registrar calendar

**Why This Prompt**: Constrains model to factual content, prevents hallucination, keeps answers concise.

---

#### `query_pipeline.py` - End-to-End Processing

**Purpose**: Orchestrates the complete query-to-answer flow.

**Main Function**: `process_question_for_retrieval()`

**Flow**:
1. Transform query (expand terms, rewrite)
2. Check for gold set match (>85% similarity)
3. If gold match + dual mode: Generate both gold and retrieval answers
4. If no match: Standard retrieval pipeline
5. Return structured response with sources

**Dual Answer Mode**: When enabled, provides both verified (gold) and retrieved answers, letting users choose which is more helpful.

---

#### `query_transform_service.py` - Query Preprocessing

**Purpose**: Improves query quality through expansion and rewriting.

**Transformations**:
1. **Domain Rules**: Expand abbreviations (MS → master of science)
2. **LLM Rewrite**: Optional rephrasing for clarity (currently disabled)
3. **Validation**: Preserve entities (course codes, numbers)

**Example**:
- Input: "failing"
- Output: "failing grade in UNH graduate programs"

**Why Transform**: Improves retrieval by matching catalog terminology.

**Note**: LLM rewriting currently disabled due to FLAN-T5-small limitations (can confuse terms).

---

#### `gold_set_service.py` - Test Data Integration

**Purpose**: Manages the gold standard Q&A dataset for evaluation and direct answers.

**Key Features**:
- Loads verified Q&A pairs from SQLite database
- Computes embeddings for semantic matching
- Provides direct answers for high-similarity matches
- Boosts retrieval scores for gold-referenced content

**Direct Answer Flow**:
1. Encode incoming query
2. Compare to all gold questions (cosine similarity)
3. If similarity > threshold (0.85): Return gold answer immediately
4. Else: Proceed with normal retrieval

**Why Direct Answers**: Ensures perfect accuracy for known questions, instant responses.

---

#### `reranking_service.py` - Result Refinement

**Purpose**: Improves initial retrieval results through additional scoring.

**Methods**:
1. **Cross-Encoder**: Deep semantic comparison (query vs chunk)
2. **TF-IDF**: Keyword overlap scoring
3. **Metadata**: Title/URL relevance
4. **Position Bias**: Slight preference for earlier results

**Combined Scoring**:
```
final_score = 0.25*semantic + 0.45*cross_encoder + 0.15*tfidf + 0.15*metadata
```

**Why Rerank**: Catches cases where initial embedding similarity misses important keyword matches.

**Currently**: Disabled in config (overhead vs benefit trade-off for this domain)

---

#### `compression_service.py` - Context Optimization

**Purpose**: Reduces context length while preserving key information.

**Methods**:
- Extract query-relevant sentences using TF-IDF
- Remove boilerplate text
- Extract key patterns (credits, GPAs, course codes)
- Deduplicate similar content

**Why Compress**: Fits more information in model's context window, reduces noise.

**Currently**: Disabled (testing showed minimal benefit for catalog content)

---

#### `synthetic_qa_service.py` - Training Data Generation

**Purpose**: Automatically generates question-answer pairs from catalog chunks.

**Process**:
1. For each catalog chunk
2. Use FLAN-T5-large to generate a question
3. Pair question with original chunk as answer
4. Add to search index as synthetic Q&A

**Example**:
- Chunk: "Master's students must maintain a 3.0 GPA"
- Generated Q: "What GPA do master's students need?"

**Why Generate**: Improves retrieval by adding question-formatted content to index.

**Currently**: Disabled (performance/quality trade-offs being evaluated)

---

#### `calendar_fallback.py` - Date Query Handler

**Purpose**: Detects calendar/date queries and provides registrar calendar link.

**Triggers**:
- Keywords: deadline, due date, start date, J-term, finals, registration
- Doesn't trigger if answer contains specific dates

**Why**: Catalog doesn't contain current year-specific dates, which change annually.

**Response**: Points users to official registrar calendar instead of outdated info.

---

#### `session_service.py` - User State Management

**Purpose**: Maintains conversation state across requests.

**Stored Per Session**:
- Last question/answer
- Conversation history (last 5 exchanges)
- Intent/program context
- Timestamp of last update

**Why In-Memory**: Fast access, simple, no persistence needed (chat is stateless)

---

### `/train` - Model Training

**Purpose**: Fine-tunes FLAN-T5 model on catalog-specific Q&A data.

**Files**:
- `train.py`: Training script
- `data/*.json`: Training Q&A pairs
- `models/flan-t5-small-finetuned/`: Saved fine-tuned model

**Training Process**:
1. Load Q&A pairs from JSON
2. Generate examples using retrieval pipeline
3. Split 80/20 train/validation
4. Fine-tune FLAN-T5-small
5. Save to `models/flan-t5-small-finetuned/`

**Why Fine-Tune**: Adapts model to catalog domain, improves answer quality and terminology.

---

### `/utils` - Helper Utilities

#### `logging_utils.py` - Logging System

**Purpose**: Logs chat interactions and user selections to CSV files.

**Log Files**:
- `chat_logs.csv`: All questions, answers, sources
- `answer_selections.csv`: Which answer version users selected (dual mode)

**Why Log**: Track system usage, identify common questions, evaluate dual answer mode.

---

#### `course_utils.py` - Course Code Processing

**Purpose**: Detects and parses course codes (e.g., COMP 801).

**Functions**:
- `detect_course_code()`: Finds course codes in text
- `extract_course_fallbacks()`: Parses credits, prerequisites from chunks

**Why Separate**: Course queries have specific patterns requiring specialized extraction.

---

#### `program_utils.py` - Program Matching

**Purpose**: Matches user queries to specific graduate programs.

**Algorithm**:
1. Build index of all program pages
2. Embed program titles
3. Compare query to titles (semantic + keyword)
4. Return best match if confidence threshold met

**Why**: Improves retrieval by identifying target program from vague queries.

---

## Configuration Deep Dive

### Key Settings in `retrieval.yaml`

**Retrieval Sizes**:
```yaml
retrieval_sizes:
  topn_default: 120  # Initial candidates
  k: 5               # Final results returned
```
- 120 candidates: Broad initial net to avoid missing relevant content
- 5 final: Manageable context size for model

**Tier Boosts**:
```yaml
tier_boosts:
  0: 3.0   # Gold set
  1: 1.5   # Policies
  2: 1.2   # General
  3: 1.0   # Courses
  4: 1.0   # Programs
```
- Higher boost = appears earlier in results
- Gold set 3x: Verified answers prioritized

**Gold Set**:
```yaml
gold_set:
  enabled: true
  enable_direct_answer: true
  direct_answer_threshold: 0.85
  enable_dual_answers: true
```
- Direct answers: Skip retrieval if similarity > 85%
- Dual answers: Show both gold and retrieval options

**Performance**:
```yaml
performance:
  max_tokens: 200
  use_finetuned_model: false
  lazy_load_models: true
```
- 200 tokens: ~2-3 sentences (concise answers)
- Fine-tuned off: Use base model (stable, faster startup)
- Lazy load: Load models on first use (faster startup)

---

## Database Schema

```mermaid
erDiagram
    questions ||--o{ nuggets : "has many"
    questions ||--o{ gold_passages : "has many"
    questions ||--o| embeddings : "has one"
    
    questions {
        TEXT id PK "Primary key"
        TEXT query "User question"
        TEXT reference_answer "Gold standard answer"
        TEXT url "Source URL"
        TEXT category "Question category"
        TIMESTAMP created_at "Creation timestamp"
        TIMESTAMP updated_at "Last update timestamp"
    }
    
    nuggets {
        INTEGER id PK "Auto-increment ID"
        TEXT question_id FK "References questions(id)"
        TEXT nugget "Answer component/fact"
    }
    
    gold_passages {
        INTEGER id PK "Auto-increment ID"
        TEXT question_id FK "References questions(id)"
        TEXT passage_id "Reference passage identifier"
    }
    
    embeddings {
        TEXT question_id FK "Primary and foreign key to questions(id)"
        BLOB embedding "Vector embedding data"
        TEXT model_name "Embedding model used"
        TIMESTAMP created_at "Creation timestamp"
    }
```

---

## API Usage Examples

### Basic Chat Query

```bash
curl -X POST http://localhost:8003/chat \
  -H "Content-Type: application/json" \
  -H "X-Session-Id: user123" \
  -d '{
    "message": "What is the minimum GPA for graduate students?"
  }'
```

Response:
```json
{
  "answer": "Graduate students must maintain a minimum 3.0 GPA...",
  "sources": [
    "- Academic Regulations (https://catalog.unh.edu/...)"
  ],
  "retrieval_path": [...],
  "answer_mode": "retrieval_only"
}
```

---

### With Dual Answers

When a gold set match exists:

```json
{
  "answer": "Graduate students must maintain a 3.0 GPA.",
  "sources": ["- Graduate Catalog (url)"],
  "has_alternative": true,
  "alternative_answer": "According to the regulations...",
  "alternative_sources": ["- Academic Regulations (url)"],
  "answer_mode": "dual",
  "gold_similarity": 0.92
}
```

Frontend shows both, user selects preferred version.

---

## Development Workflow

### Adding a New Feature

Example: Add support for program comparison queries

1. **Service Layer** (`services/comparison_service.py`):
```python
def compare_programs(program1: str, program2: str) -> Dict:
    # Retrieve chunks for both programs
    # Compare requirements
    # Return structured comparison
    pass
```

2. **Router** (`routers/chat.py`):
```python
# Detect comparison intent
if "vs" in message or "compare" in message:
    result = comparison_service.compare_programs(prog1, prog2)
```

3. **Testing** (`automation_testing/gold.jsonl`):
```json
{"id": "comparison:1", "query": "Compare MS CS vs MS IT", ...}
```

4. **Configuration** (if needed):
```yaml
comparison:
  enabled: true
  max_programs: 2
```

---

### Debugging Common Issues

**Issue**: Search returns wrong chunks

**Debug**:
1. Check `retrieval_path` in response to see what was retrieved
2. Verify tier classification: `python -c "from hierarchy import compute_tier; print(compute_tier(url, title))"`
3. Check query transformation: Add print in `query_transform_service.py`
4. Test similarity directly:
```python
from models.ml_models import get_embed_model
model = get_embed_model()
q_emb = model.encode(["query"])
c_emb = model.encode(["chunk"])
similarity = (q_emb @ c_emb.T)[0][0]
```

---

## Performance Optimization

### Current Optimizations

1. **Caching**: Embeddings cached in `chunks_cache.pkl` (rebuilt only when data changes)
2. **Precomputed Norms**: Vector norms calculated once, stored for faster similarity
3. **Lazy Loading**: Models loaded on first request
4. **CPU-Only**: No GPU dependency (more deployable)

### Future Optimization Opportunities

1. **Quantization**: 8-bit or 4-bit model quantization (smaller, faster)
2. **FAISS Index**: Replace numpy similarity with FAISS for large-scale search
3. **Async Embeddings**: Batch encode queries for parallel processing
4. **Response Streaming**: Stream answers token-by-token (better UX)

---

## Testing

### Unit Tests

Currently limited. Areas for expansion:
- `test_tier_classification()`: Verify hierarchy logic
- `test_query_transformation()`: Validate rewrites
- `test_fallback_handlers()`: Ensure fallbacks trigger correctly

### Integration Tests

See `automation_testing/` directory for full test suite.

---

## Deployment

### Production Checklist

- [ ] Set `PUBLIC_URL` environment variable
- [ ] Configure email alerts in `monitor.sh`
- [ ] Set `use_finetuned_model: true` after training
- [ ] Review tier boosts for your deployment
- [ ] Test gold set integration
- [ ] Verify all routes return 200 OK
- [ ] Check logs: `docker logs goopy-app`

### Environment Variables

Required:
- `PUBLIC_URL`: Base URL for CORS (e.g., https://your-domain.com/)

Optional:
- `EMBED_MODEL_NAME`: Override default embedding model

---

## Troubleshooting

### Server won't start

1. Check port 8003 not in use: `lsof -i :8003`
2. Verify Python version: `python --version` (need 3.9+)
3. Check dependencies: `pip list | grep -E "fastapi|torch|transformers"`
4. Review logs for errors

### Slow responses

1. Check `topn_default` in config (lower = faster)
2. Disable enhancements (reranking, compression)
3. Monitor with `time curl ...` to identify bottleneck
4. Check if cache file exists: `ls scraper/chunks_cache.pkl`

### Poor answer quality

1. Review retrieved chunks in `retrieval_path`
2. Check if relevant content exists in catalog
3. Consider adding training data
4. Verify tier boosts are appropriate
5. Test with gold set questions first

---

## Future Enhancements

Potential improvements:
1. Caching layer for common queries
2. Multi-turn conversation support
3. User feedback integration
4. A/B testing framework
5. Automatic retraining pipeline
6. RAG citation confidence scores