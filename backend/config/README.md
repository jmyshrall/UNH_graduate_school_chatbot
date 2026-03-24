# Configuration System Documentation

## Overview

The configuration system controls all aspects of the RAG chatbot's behavior through a centralized YAML file and Python settings module. This architecture ensures that behavior changes don't require code modifications - just edit the config and restart.

---

## Directory Structure

```
config/
├── retrieval.yaml          # Main configuration file (all settings)
├── query_rewrite.json      # Domain-specific term expansions
├── settings.py             # Configuration loader and global access
└── README.md              # This file
```

---

## Core Files

### `retrieval.yaml` - Main Configuration

**Purpose**: Single source of truth for all system settings. Changes here immediately affect the entire application after restart.

**Why YAML**: Human-readable, supports comments, easy to edit without programming knowledge.

**Current Philosophy**: Conservative defaults optimized for accuracy over speed. Settings prioritize returning correct answers from authoritative sources (academic regulations) over experimental features.

---

## Configuration Sections Explained

### 1. Policy Terms

```yaml
policy_terms:
  - grade
  - grading
  - policy
  # ... etc
```

**Purpose**: Keywords that trigger tier boosting for academic regulations content.

**Why These Terms**: Students asking about grades, requirements, regulations need official policy answers, not course descriptions.

**Current Settings**: 24 policy-related terms including GRE, TOEFL, transfer credit, probation, dismissal.

**Tuning Guide**: 
- Add terms if policy pages aren't ranking high enough for certain queries
- Remove terms if they're too broad and boost irrelevant content
- Test with: "What is academic probation?" - should return Tier 1 (academic regulations)

---

### 2. Tier Boosts

```yaml
tier_boosts:
  0: 3.0    # Gold set (verified Q&A)
  1: 1.5    # Academic regulations
  2: 1.2    # General information
  3: 1.0    # Course descriptions
  4: 1.0    # Program pages
```

**Purpose**: Multiply semantic similarity scores based on content authority.

**Why These Values**:
- **Tier 0 (3.0x)**: Gold set answers are verified correct, deserve highest priority
- **Tier 1 (1.5x)**: Academic regulations are official policy, more authoritative than course listings
- **Tier 2 (1.2x)**: General grad info (admissions, deadlines) is important but not policy-level
- **Tier 3/4 (1.0x)**: Course and program specifics are neutral baseline

**When to Adjust**:
- If policy questions return course descriptions → increase Tier 1 boost
- If general questions miss important info → increase Tier 2 boost
- If gold answers aren't appearing → check gold_set.enabled first, then increase boost

**Example Impact**:
```
Query: "What GPA do I need?"
Without boosts: Course description (3.0 GPA for COMP 801) ranks first
With boosts: Academic regulation (3.0 minimum for all grad students) ranks first
```

---

### 3. Intent Detection

```yaml
intent:
  course_keywords: ["course descriptions", "show courses", "prerequisite"]
  degree_keywords: ["ms", "phd", "program requirements", "curriculum"]
  course_code_regex: "\\b[A-Z]{3,5}\\s?\\d{3}[A-Z]?\\b"
```

**Purpose**: Detect query type to apply specialized handling.

**Current Status**: **Largely disabled** - these lists exist but are not actively used in current retrieval logic.

**Why Disabled**: Original intent detection was too brittle, caused more problems than it solved:
- False positives: "What is the MS program time limit?" detected as course query
- False negatives: "Tell me about COMP 801" didn't detect as course query
- Maintenance burden: Required constant tuning for edge cases

**Future Work**: Could be re-enabled if:
1. Better NLP-based intent classification is implemented
2. Each intent type has clear, non-overlapping behavior
3. Extensive testing shows improvement over current semantic-only approach

---

### 4. Nudges (Fine-Tuning Retrieval)

```yaml
nudges:
  policy_acadreg_url: 1.07         # Small boost for academic regulations URLs
  same_program_bonus: 2.00         # Same program family pages rank together
  course_url_bonus: 1.80           # Course description pages
  course_title_bonus: 1.40         # Course titles matching query
  other_program_tier34_penalty: 0.25  # Penalize off-topic programs
```

**Purpose**: Micro-adjustments to ranking beyond tier boosts.

**Current Usage**: **Partially active** - some nudges are applied, others are legacy code.

**Active Nudges**:
- `policy_acadreg_url`: Applied when URL contains `/academic-regulations-degree-requirements/`
- `gold_url_boost`: Applied to chunks from gold set URLs (1.5x in gold_set config)

**Inactive/Legacy**:
- `same_program_bonus`: Requires program matching which is currently disabled
- `course_url_bonus`: Course-specific logic not in current retrieval path
- `other_program_tier34_penalty`: Program filtering not active

**Why Small Values**: Nudges are subtle hints, not major re-rankings. They break ties when semantic scores are similar.

---

### 5. Guarantees

```yaml
guarantees:
  ensure_tier1_on_policy: true
  ensure_tier4_on_program: true
```

**Purpose**: Force certain content types to appear in results.

**Current Status**: **Disabled in current retrieval logic**.

**Original Intent**:
- `ensure_tier1_on_policy`: If query contains policy terms, guarantee at least one Tier 1 result
- `ensure_tier4_on_program`: If query mentions a program, guarantee that program's page appears

**Why Disabled**: 
- Forced injection felt unnatural when semantic match was poor
- Tier boosts already prioritize these content types effectively
- Over-engineering: simpler boost system works better

**Future Use**: Could re-enable if testing shows users are missing critical policy/program pages.

---

### 6. Tier 4 Gating

```yaml
tier4_gate:
  use_embedding: true
  min_title_sim: 0.35
  min_alt_sim: 0.32
```

**Purpose**: Prevent off-topic program pages from appearing in results.

**Why Needed**: Without gating, "What is academic probation?" could return the Computer Science program page just because it mentions probation in passing.

**How It Works**:
1. For each Tier 4 (program) candidate
2. Compute semantic similarity between query and program title
3. Only include if similarity > `min_title_sim` (0.35)

**Current Settings**:
- `min_title_sim: 0.35`: Strict threshold, prevents most off-topic programs
- `min_alt_sim: 0.32`: Slightly looser for alternative ranking (not currently used)

**When to Adjust**:
- If legitimate program queries don't return the program page → lower threshold to 0.30
- If policy queries still return program pages → raise threshold to 0.40
- Test with: "What is the IT program?" (should pass gate) vs "What is probation?" (should fail gate)

---

### 7. Retrieval Sizes

```yaml
retrieval_sizes:
  topn_default: 120    # Initial candidate pool
  k: 5                 # Final results to return
```

**Purpose**: Control search scope and result count.

**Why 120 Initial Candidates**:
- Wide net ensures we don't miss relevant content
- Tier boosts and filtering happen on this pool
- Cost: Slightly slower retrieval (~100ms extra)
- Benefit: Higher recall (find all relevant chunks)

**Why 5 Final Results**:
- Optimal for LLM context window (FLAN-T5-small)
- More than 5 → model gets confused, answers get generic
- Fewer than 5 → insufficient context for complete answers

**When to Adjust**:
- **Slow responses**: Lower `topn_default` to 80 (risk: lower recall)
- **Incomplete answers**: Increase `k` to 7 (risk: noise in context)
- **Empty results**: Check if `topn_default` is too low

**Performance Impact**:
```
topn_default: 40  →  ~50ms retrieval
topn_default: 120 → ~150ms retrieval
topn_default: 200 → ~250ms retrieval
```

---

### 8. Chunking Strategy

```yaml
chunking:
  enable_contextual_headers: true
  enable_overlap: true
  text_chunk_size: 2           # sentences per chunk
  text_overlap: 1              # sentences overlap
  list_chunk_size: 5           # list items per chunk
  list_overlap: 2              # list items overlap
```

**Purpose**: Control how catalog content is split into searchable chunks.

**Current Settings Explained**:

**`enable_contextual_headers: true`**
- Prepends section title to each chunk
- Example: Instead of "Students must maintain 3.0 GPA", chunk becomes:
  ```
  Academic Regulations - Grading Policy
  
  Students must maintain 3.0 GPA
  ```
- **Why**: Improves retrieval by providing context. Query "grading policy GPA" matches better with explicit header.

**`enable_overlap: true`**
- Chunks share content at boundaries
- Example with text_chunk_size=2, overlap=1:
  ```
  Chunk 1: [Sentence A] [Sentence B]
  Chunk 2: [Sentence B] [Sentence C]
  Chunk 3: [Sentence C] [Sentence D]
  ```
- **Why**: Prevents splitting related content across chunk boundaries. Ensures complete context.

**`text_chunk_size: 2`**
- Each text chunk = ~2 sentences (~100-150 words)
- **Why 2**: Balance between:
  - Too small (1 sentence): Loses context
  - Too large (5+ sentences): Dilutes semantic signal
- **Current reasoning**: 2 sentences usually form complete thoughts

**`list_chunk_size: 5, overlap: 2`**
- List items chunked in groups of 5, with 2-item overlap
- Example (degree requirements list):
  ```
  Chunk 1: [Req 1, Req 2, Req 3, Req 4, Req 5]
  Chunk 2: [Req 4, Req 5, Req 6, Req 7, Req 8]
  ```
- **Why**: Lists are denser than prose, need more items per chunk for context

**When to Adjust**:
- **Chunks too generic**: Decrease `text_chunk_size` to 1 (more specific, but may lose context)
- **Missing related content**: Increase `text_overlap` to 2 (more redundancy)
- **Performance concerns**: Disable `enable_overlap` (fewer chunks, faster indexing, but may split related content)

---

### 9. Follow-up Detection

```yaml
followups:
  hints:
    - "for "
    - "now "
    - "do it for"
    # ... etc
```

**Purpose**: Detect when user is asking a follow-up question in the same session.

**Current Status**: **Not actively used in current implementation**.

**Original Intent**: Detect queries like "Now do it for the PhD program" after asking about MS programs.

**Why Unused**: Session context management proved more reliable than keyword detection.

---

### 10. Beam Search

```yaml
beam_search:
  enabled: false           # DISABLED - deterministic generation instead
  beam_width: 5
  num_candidates: 3
  diversity_penalty: 0.3
```

**Purpose**: Explore multiple answer candidates and choose the best one.

**Why DISABLED**:
- Beam search is non-deterministic → same question gets different answers
- Users expect consistency: same question should give same answer
- Quality improvement was minimal (~2% better by subjective eval)
- Performance cost: 3-5x slower (300ms → 1.5s per answer)

**Current Approach**: Low-temperature deterministic generation
```python
temperature=0.1  # Very low for consistency
do_sample=True   # Minimal sampling
```

**When to Enable**:
- If answer quality drops significantly
- If you're willing to sacrifice consistency for quality
- For offline evaluation (not production)

**Legacy Code**: Kept in codebase for potential future experiments.

---

### 11. Gold Set (Verified Q&A)

```yaml
gold_set:
  enabled: true
  gold_file_path: "../automation_testing/gold.jsonl"
  
  # Direct answer feature
  enable_direct_answer: true
  direct_answer_threshold: 0.85
  
  # Dual answer mode
  enable_dual_answers: true
  
  # Boost settings
  tier_boost: 3.0
  gold_chunk_boost: 2.5
  gold_url_boost: 1.5
  gold_answer_boost: 1.8
  ensure_gold_in_results: true
  min_gold_score: 0.3
```

**Purpose**: Integrate verified Q&A pairs for guaranteed accuracy on common questions.

**Key Features**:

**`enabled: true`**
- Master switch for entire gold set system
- Set to `false` to disable all gold features
- **Current setting**: Enabled because gold answers provide best quality

**`enable_direct_answer: true`**
- Bypass retrieval if query closely matches a gold question
- Threshold: 0.85 cosine similarity (very high match required)
- **Why enabled**: Instant answers for exact-match questions
- **Example**: User asks "What is the minimum GPA?" → Direct gold answer, no retrieval

**`direct_answer_threshold: 0.85`**
- How similar query must be to gold question
- Range: 0.0 (loose) to 1.0 (exact match)
- **Current value (0.85)**: Conservative - only nearly exact matches
- **Lower (0.70)**: More false positives, wrong answers
- **Higher (0.95)**: More retrieval, slower responses

**`enable_dual_answers: true`**
- Show both gold answer AND retrieval-based answer
- User chooses which answer is more helpful
- **Why enabled**: 
  - A/B testing: Learn which answer type users prefer
  - Safety net: If gold is outdated, retrieval provides fresh info
  - User empowerment: Let users decide
- **Logging**: Tracks which answer version users select (`answer_selections.csv`)

**`tier_boost: 3.0`**
- Gold chunks ranked 3x higher than base similarity
- Strongest boost in entire system
- **Why 3.0**: Gold answers are verified correct, deserve top priority

**`gold_chunk_boost: 2.5`**
- Additional boost for chunks from gold-referenced pages
- Applied on top of tier boost
- **Example**: Policy page mentioned in gold set gets extra relevance

**`ensure_gold_in_results: true`**
- Guarantee at least one gold chunk in top-k if any gold chunk scored > `min_gold_score`
- **Why enabled**: Prevents retrieval from completely ignoring gold content
- **Safety**: Only injects if `min_gold_score: 0.3` threshold met (somewhat relevant)

**Tuning Guide**:
```yaml
# Maximum gold emphasis (current production settings)
enable_direct_answer: true
direct_answer_threshold: 0.85
tier_boost: 3.0
ensure_gold_in_results: true

# Balanced approach (more retrieval)
enable_direct_answer: true
direct_answer_threshold: 0.90
tier_boost: 2.0
ensure_gold_in_results: false

# Minimal gold (testing retrieval quality)
enable_direct_answer: false
tier_boost: 1.5
ensure_gold_in_results: false
```

---

### 12. Enhancements (Experimental Features)

```yaml
enhancements:
  enabled: false              # MASTER SWITCH - currently disabled
  
  query_enhancement:
    enabled: false
    expand_acronyms: true
    boost_key_terms: true
    policy_rewriting: true
  
  reranking:
    enabled: false
    use_cross_encoder: true
    use_tfidf: true
    use_metadata: true
    max_candidates_for_cross_encoder: 20
    diversity_threshold: 0.7
    weights:
      semantic: 0.25
      cross_encoder: 0.45
      tfidf: 0.15
      metadata: 0.15
  
  compression:
    enabled: false
    deduplicate: true
    aggressive: false
    min_chunk_length: 200
```

**Purpose**: Experimental features to improve retrieval quality.

**Why ALL DISABLED**:
- These features are research experiments, not production-ready
- Testing showed minimal quality improvement
- Significant performance and complexity costs
- Risk of introducing bugs outweighed benefits

**What Each Enhancement Does**:

#### Query Enhancement
- **Expand acronyms**: "MS program" → "master of science masters program"
- **Boost key terms**: Repeat important words for emphasis in embedding
- **Policy rewriting**: "Can I..." → "Student policy for..."

**Why Disabled**:
- Acronym expansion helped ~5% of queries, hurt ~3% (net: minimal gain)
- Term boosting made embeddings noisy
- Policy rewriting too aggressive, changed query meaning

#### Reranking
- **Cross-encoder**: Deep semantic comparison (slow but accurate)
- **TF-IDF**: Keyword overlap scoring (fast, good for exact terms)
- **Metadata**: Title/URL relevance signals

**Why Disabled**:
- **Performance**: 2x slower (200ms → 400ms per query)
- **Quality**: Improved ~8% of queries, made worse ~4% (net: +4%)
- **Complexity**: Extra dependency (cross-encoder model), more code to maintain
- **Cost-benefit**: +4% accuracy not worth 2x latency for educational chatbot

**When to Enable**: If you have:
1. GPU available (makes cross-encoder fast)
2. Larger evaluation set showing clear improvement
3. User complaints about retrieval quality

#### Compression
- **Deduplicate**: Remove similar chunks
- **Extract key info**: Credits, GPAs, prerequisites, course codes
- **Remove boilerplate**: "For more information visit..."

**Why Disabled**:
- Catalog content already concise, little to compress
- Deduplication occasionally removed important nuances
- Key info extraction missed domain-specific patterns

---

### 13. Performance Settings

```yaml
performance:
  lazy_load_models: true
  cache_size: 128
  max_tokens: 200
  use_finetuned_model: false
```

**Current Settings Explained**:

**`lazy_load_models: true`**
- Load ML models on first use, not at startup
- **Benefit**: Faster container startup (2s → 0.5s)
- **Cost**: First query slower (adds ~1.5s for model loading)
- **Why enabled**: Better developer experience, doesn't affect steady-state performance

**`cache_size: 128`**
- LRU cache for `cached_answer_with_path()` function
- Stores 128 most recent query→answer mappings
- **Why 128**: Balance between memory (each entry ~5KB) and hit rate
- **Current hit rate**: ~15% (1 in 7 queries is repeated)
- **Memory cost**: ~640KB for cache

**`max_tokens: 200`**
- Maximum tokens for generated answers
- ~2-3 sentences at current setting
- **Why 200**: 
  - Concise answers preferred by users
  - Longer answers tend to ramble or hallucinate
  - Catalog content supports short, factual responses
- **When to increase**: Complex policy questions needing longer explanations
- **When to decrease**: Answers too verbose

**`use_finetuned_model: false`**
- Use base FLAN-T5-small instead of fine-tuned version
- **Why disabled currently**:
  - Fine-tuned model not yet trained (see `backend/train/README.md`)
  - Base model works well enough for production
  - Avoiding dependency on custom model file
- **When to enable**:
  - After training model (see training section)
  - Testing shows clear improvement over base model
  - Custom model file is available in `backend/train/models/flan-t5-small-finetuned/`

---

### 14. Synthetic Q&A Generation

```yaml
synthetic_qa:
  enabled: false
  boost_synthetic_qa: 1.3
  min_chunk_length: 50
  question_model: "google/flan-t5-large"
  temperature: 0.5
  max_question_length: 60
  force_cpu: true
  generate_for_tiers: [1, 2]
```

**Purpose**: Automatically generate question-answer pairs from catalog chunks to improve semantic matching.

**Why DISABLED**:
- **Generation time**: 6-15 hours to process ~11,000 chunks
- **Quality inconsistent**: ~40% of generated questions were generic or off-topic
- **Maintenance burden**: Need to regenerate when catalog updates
- **Unclear benefit**: Initial testing showed mixed results (+10% on some queries, -5% on others)

**How It Works**:
1. For each catalog chunk, use FLAN-T5-large to generate a natural question
2. Format as "Question: X\n\nAnswer: [original chunk]"
3. Add Q&A chunk to search index alongside original
4. User questions match Q&A chunks better than raw catalog text

**Current Settings If Enabled**:
- `generate_for_tiers: [1, 2]`: Only academic regulations and general info (~2,000 chunks)
- `force_cpu: true`: Don't require GPU (slower but more portable)
- `boost_synthetic_qa: 1.3`: Slight boost for synthetic chunks

**When to Enable**:
- If users complain "chatbot doesn't understand my question"
- When you have 6+ hours to regenerate index
- After improving question generation prompts (see `synthetic_qa_service.py`)

**Future Work**:
- Use better question generation model
- Filter low-quality questions automatically
- Incremental generation (only new chunks)

---

## Configuration Files

### `query_rewrite.json`

**Purpose**: Map informal terms to catalog-specific language.

**Example**:
```json
{
  "failing": "failing grade",
  "transfer": "transfer credit",
  "masters": "master's program"
}
```

**When Applied**: In `query_transform_service.py` during query preprocessing.

**Why Separate File**: 
- Easy to edit without touching Python code
- Can be updated by non-programmers
- Fast to reload without restarting server (future feature)

**Current Usage**: **Partially active** - rules applied but LLM rewriting disabled.

---

### `settings.py`

**Purpose**: Loads YAML config and provides global access.

**Key Functions**:

```python
load_retrieval_config()     # Called at startup
get_config()                # Access config anywhere
get_policy_terms()          # Quick access to policy keywords
```

**Global Variables**:
```python
EMBED_MODEL_NAME            # Embedding model (sentence-transformers)
ENABLE_QUERY_REWRITER       # LLM query rewriting (currently disabled)
```

**Why Global Config**: 
- Single source of truth
- No config passing through every function
- Easy to change behavior system-wide

---

## Configuration Best Practices

### Making Changes

1. **Always test locally first**
```bash
# Edit config
vim backend/config/retrieval.yaml

# Restart server
docker restart goopy-app

# Test with automation suite
cd automation_testing
python run_tests.py
```

2. **Document your changes**
```yaml
tier_boosts:
  1: 1.5  # Increased from 1.25 on 2024-03-15 to prioritize policy pages
```

3. **Monitor impact**
- Check dashboard metrics before/after
- Run full test suite
- Watch chat logs for degraded answers

### Common Tuning Scenarios

**Scenario 1: Policy questions returning course descriptions**
```yaml
# Increase policy emphasis
tier_boosts:
  1: 1.8  # Was 1.5

policy_terms:
  - grade      # Add missing policy keywords
  - grading
  - [your new term]
```

**Scenario 2: Slow responses**
```yaml
# Reduce candidate pool
retrieval_sizes:
  topn_default: 80  # Was 120

# Disable expensive features
enhancements:
  enabled: false
```

**Scenario 3: Incomplete answers**
```yaml
# More context for model
retrieval_sizes:
  k: 7  # Was 5

performance:
  max_tokens: 250  # Was 200
```

---

## Environment Variables

**`PUBLIC_URL`**
- CORS allowed origin
- Default: `http://localhost:8003/`
- Production: `https://your-domain.com/`

**`EMBED_MODEL_NAME`** (optional)
- Override default embedding model
- Default: `sentence-transformers/all-MiniLM-L6-v2`
- Alternative: `sentence-transformers/all-mpnet-base-v2` (slower, more accurate)

---

## Troubleshooting

### Config not loading
```bash
# Check YAML syntax
python -c "import yaml; yaml.safe_load(open('backend/config/retrieval.yaml'))"

# Check logs
docker logs goopy-app | grep -i config
```

### Changes not taking effect
```bash
# Restart container
docker restart goopy-app

# Verify config loaded
curl http://localhost:8003/chat -X POST \
  -H "Content-Type: application/json" \
  -H "X-Session-Id: test" \
  -d '{"message": "test"}' \
  | jq '.retrieval_path[0].tier'
```

### Testing specific settings
```python
# Test tier boosts
from config.settings import get_config
cfg = get_config()
print(cfg['tier_boosts'])

# Test gold set
print(cfg['gold_set']['enabled'])
```

---

## Future Configuration Needs

As the system evolves, you may need to add:

1. **Model selection**
```yaml
models:
  embedding: "sentence-transformers/all-MiniLM-L6-v2"
  qa_model: "google/flan-t5-small"
  reranker: "cross-encoder/ms-marco-MiniLM-L-6-v2"
```

2. **Multi-tenant support**
```yaml
tenants:
  graduate_school:
    tier_boosts: {...}
  undergraduate:
    tier_boosts: {...}
```

3. **A/B testing**
```yaml
experiments:
  enable_new_ranker:
    enabled: true
    traffic_percentage: 0.1
```

---

## Summary

**Current Philosophy**: Conservative, accuracy-focused configuration.
- Gold set enabled for best answers on common questions
- High tier boosts for academic regulations (authoritative sources)
- Experimental features disabled (not proven beneficial)
- Small candidate pool (120) for balance between recall and speed

**Key Principle**: Every setting has a documented reason. If you can't explain why a setting exists, it probably shouldn't be there.

**When in Doubt**: 
1. Check test results (`automation_testing/reports/`)
2. Review chat logs (`chat_logs.csv`)
3. Ask: "Does this setting improve answers for students?"