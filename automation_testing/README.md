# Automation Testing Documentation

## Overview

The automation testing framework provides comprehensive evaluation of the RAG chatbot using a gold standard dataset. It measures both answer quality (semantic similarity, nugget coverage) and retrieval effectiveness (recall, nDCG).

**Philosophy**: What gets measured gets improved. This framework ensures that changes to the system improve (or at least don't degrade) answer quality.

---

## Directory Structure

```
automation_testing/
├── gold.jsonl                    # Gold standard Q&A dataset
├── run_tests.py                  # Main test runner
├── evaluator.py                  # Metrics computation
├── test_time.py                  # Performance benchmarking
├── manual_transform_smoke.py     # Query transformation testing
├── manual_transform_inputs.jsonl # Transform test cases
├── requirements.txt              # Testing dependencies (empty - uses main)
└── reports/                      # Test results (timestamped)
    └── YYYYMMDD_HHMMSS/
        ├── gold.jsonl            # Copy of test data
        ├── preds.jsonl           # System predictions
        └── report.json           # Evaluation metrics
```

---

## Gold Standard Dataset (`gold.jsonl`)

**Purpose**: Verified question-answer pairs representing common user queries.

**Format**:
```json
{
  "id": "academic-standards:q0001",
  "query": "What is the minimum GPA for graduate students?",
  "reference_answer": "Graduate students must maintain a minimum cumulative GPA of 3.00.",
  "nuggets": [
    "minimum cumulative GPA",
    "3.00",
    "graduate students"
  ],
  "gold_passages": [
    "academic-regulations#section-1"
  ],
  "url": "https://catalog.unh.edu/graduate/academic-regulations/",
  "category": "academic-standards"
}
```

**Field Descriptions**:

- **`id`**: Unique identifier (format: `category:qNNNN`)
- **`query`**: Natural language question as user would ask
- **`reference_answer`**: Verified correct answer (gold standard)
- **`nuggets`**: Key information pieces that must appear in answer
- **`gold_passages`**: Catalog chunks that contain the answer
- **`url`**: Source URL for reference
- **`category`**: Question type for analysis

**Categories**:
- `academic-standards`: GPA, probation, dismissal, grading
- `degree-requirements`: Credits, thesis, time limits
- `admissions`: Application, test scores, prerequisites
- `program-specific`: Individual program requirements
- `courses`: Course descriptions, prerequisites

**Current Size**: ~150 questions covering major topics

---

## Running Tests

### Basic Usage

```bash
cd automation_testing
python run_tests.py
```

**What Happens**:
1. Loads gold standard questions
2. Sends each to chatbot API (`/chat` endpoint)
3. Saves predictions to `reports/YYYYMMDD_HHMMSS/preds.jsonl`
4. Runs evaluation metrics
5. Generates `report.json` with results

### Using Custom Gold Set

```bash
python run_tests.py --goldset path/to/custom_gold.jsonl
```

**Use Case**: Testing specific question subsets (e.g., only admissions questions).

### Viewing Results

**Dashboard** (recommended):
```bash
# Open browser
http://localhost:8003/dashboard
```

**Command Line**:
```bash
# View latest report
cat reports/$(ls -t reports/ | head -1)/report.json | jq '.summary'

# Compare runs
./compare_runs.sh reports/20240115_140000 reports/20240115_150000
```

---

## Evaluation Metrics

### Answer Quality Metrics

#### 1. **Nugget Coverage** (F1: 0-1)

**Purpose**: Measure how well the answer covers key information points.

**How It Works**:
```python
for nugget in reference_nuggets:
    if semantic_similarity(nugget, generated_answer) > 0.70:
        nugget_is_covered = True
```

**Calculation**:
- **Precision**: Covered nuggets / Total nuggets
- **Recall**: Same as precision (no false positives in this metric)
- **F1**: Harmonic mean

**Example**:
```
Reference nuggets: ["3.0 GPA", "cumulative", "graduate students"]
Generated answer: "Students must maintain 3.0 cumulative GPA"

Covered: ["3.0 GPA", "cumulative"]
Missing: ["graduate students"]

Nugget F1 = 2/3 = 0.67
```

**Target**: >0.75 (75% nugget coverage)

#### 2. **SBERT Cosine Similarity** (0-1)

**Purpose**: Semantic similarity between generated and reference answer.

**How It Works**:
```python
ref_embedding = model.encode(reference_answer)
gen_embedding = model.encode(generated_answer)
similarity = cosine_similarity(ref_embedding, gen_embedding)
```

**Interpretation**:
- 0.90+: Nearly identical meaning
- 0.75-0.89: Same information, different wording
- 0.60-0.74: Related but incomplete
- <0.60: Different or wrong

**Target**: >0.70

#### 3. **SBERT Cosine (Chunk)** (0-1)

**Purpose**: How well the best retrieved chunk matches the reference.

**Why Useful**: Diagnoses retrieval vs generation problems.
- High chunk similarity + low answer similarity → Generation problem
- Low chunk similarity → Retrieval problem

**Calculation**: Best similarity among top-3 retrieved chunks.

**Target**: >0.75

#### 4. **BERTScore F1** (0-1)

**Purpose**: Token-level alignment between generated and reference.

**How It Works**:
- Aligns each token in generated answer to best matching token in reference
- Considers semantic similarity (not just exact match)
- Computes precision, recall, F1

**More Strict Than**: SBERT cosine (catches missing details)

**Target**: >0.65

### Retrieval Metrics

#### 5. **Recall@k** (0-1)

**Purpose**: Fraction of relevant documents retrieved in top-k results.

**Calculation**:
```
Recall@k = (Relevant docs in top-k) / (Total relevant docs)
```

**Example**:
```
Gold passages: [doc_A, doc_B]
Retrieved top-5: [doc_X, doc_A, doc_Y, doc_Z, doc_W]

Recall@5 = 1/2 = 0.50  (only doc_A retrieved)
```

**Target Values**:
- Recall@1: >0.40
- Recall@3: >0.60
- Recall@5: >0.75

#### 6. **nDCG@k** (0-1)

**Purpose**: Discounted cumulative gain - rewards ranking relevant docs higher.

**How It Works**:
```
DCG = sum(relevance[i] / log2(i+2) for i in positions)
nDCG = DCG / ideal_DCG
```

**Example**:
```
Retrieved: [relevant, irrelevant, relevant, irrelevant, irrelevant]
Positions:  1          2           3         4           5

DCG = 1/log(3) + 0/log(4) + 1/log(5) + 0/log(6) + 0/log(7)
    = 0.631 + 0 + 0.430 + 0 + 0
    = 1.061

Ideal: [relevant, relevant, irrelevant, irrelevant, irrelevant]
Ideal_DCG = 1/log(3) + 1/log(4) + 0 + 0 + 0
          = 0.631 + 0.500
          = 1.131

nDCG@5 = 1.061 / 1.131 = 0.938
```

**Target Values**:
- nDCG@1: >0.40
- nDCG@3: >0.55
- nDCG@5: >0.65

---

## Understanding Results

### Reading `report.json`

```json
{
  "summary": {
    "count": 150,
    "nugget_f1": 0.78,
    "sbert_cosine": 0.72,
    "sbert_cosine_chunk": 0.80,
    "bertscore_f1": 0.68,
    "recall@1": 0.45,
    "recall@3": 0.65,
    "recall@5": 0.80,
    "ndcg@1": 0.45,
    "ndcg@3": 0.60,
    "ndcg@5": 0.72
  },
  "per_question": [
    {
      "id": "academic-standards:q0001",
      "nugget_precision": 1.0,
      "nugget_recall": 0.67,
      "nugget_f1": 0.80,
      ...
    }
  ]
}
```

### Good vs Bad Performance

**Good Run** (production-ready):
```json
{
  "nugget_f1": 0.78,        // ✓ 78% key info coverage
  "sbert_cosine": 0.72,     // ✓ Good semantic match
  "sbert_cosine_chunk": 0.80, // ✓ Retrieval working well
  "bertscore_f1": 0.68,     // ✓ Token-level alignment good
  "recall@5": 0.80          // ✓ Finding 80% of relevant docs
}
```

**Bad Run** (needs debugging):
```json
{
  "nugget_f1": 0.45,        // ✗ Missing key information
  "sbert_cosine": 0.55,     // ✗ Answers semantically off
  "sbert_cosine_chunk": 0.40, // ✗ RETRIEVAL PROBLEM
  "bertscore_f1": 0.40,     // ✗ Poor token alignment
  "recall@5": 0.50          // ✗ Missing half of relevant docs
}
```

**Diagnosis**:
- Low `sbert_cosine_chunk` + Low `recall@5` → **Retrieval broken** (fix search, tier boosts)
- High `sbert_cosine_chunk` + Low `sbert_cosine` → **Generation broken** (fix prompt, model)
- Low `nugget_f1` only → **Missing details** (need more context, increase k)

---

## Dashboard Usage

### Accessing Dashboard

```
http://localhost:8003/dashboard
```

### Features

**1. Test Run Comparison**
- View multiple test runs side-by-side
- Compare metrics before/after changes
- Identify regressions

**2. Per-Question Breakdown**
- See all questions and predicted answers
- Compare prediction vs reference
- Identify problematic question types

**3. Category Analysis**
- Group by question category
- Find weak areas (e.g., "admissions questions performing poorly")

**4. Retrieval Path Inspection**
- View which chunks were retrieved
- Check if gold passages appeared
- Verify tier classifications

---

## Performance Testing

### Latency Benchmarking

```bash
python test_time.py --runs 20
```

**Output**:
```json
{
  "runs": 20,
  "p50": 0.45,  // Median: 450ms
  "p95": 0.82,  // 95th percentile: 820ms
  "p99": 1.20   // 99th percentile: 1.2s
}
```

**Target Latencies**:
- p50: <500ms
- p95: <1000ms
- p99: <2000ms

**Common Bottlenecks**:
1. Retrieval: ~150ms (reduce `topn_default` if too slow)
2. Generation: ~300ms (use smaller model if too slow)
3. Reranking: ~200ms (disable if enabled)

---

## Query Transform Testing

### Smoke Testing Transformations

```bash
python manual_transform_smoke.py
```

**Purpose**: Test query transformation without running full pipeline.

**Input** (`manual_transform_inputs.jsonl`):
```json
{"id": 1, "query": "what is failing"}
{"id": 2, "query": "pass/fail allowed?"}
```

**Output**:
```
what is failing                           -> failing grade in UNH graduate programs
pass/fail allowed?                        -> pass/fail option for graduate courses
```

**Results Saved To**:
- `reports/manual_transform_results.json`

**Use Case**: Verify query rewrites before deploying changes to `query_rewrite.json`.

---

## Adding New Test Cases

### Creating Gold Standard Questions

**Step 1**: Identify common user query
```
User asked: "How many credits for master's?"
```

**Step 2**: Find verified answer in catalog
```
Page: Academic Regulations - Degree Requirements
Text: "Master's degree programs require a minimum of 30 credit hours"
```

**Step 3**: Extract nuggets (key info)
```
- "30 credit hours"
- "minimum"
- "master's degree"
```

**Step 4**: Find gold passages
```
- "academic-regulations#degree-requirements-masters"
```

**Step 5**: Format as JSON
```json
{
  "id": "degree-requirements:q0042",
  "query": "How many credits are required for a master's degree?",
  "reference_answer": "Master's degree programs require a minimum of 30 credit hours.",
  "nuggets": [
    "30 credit hours",
    "minimum",
    "master's degree"
  ],
  "gold_passages": [
    "academic-regulations#degree-requirements-masters"
  ],
  "url": "https://catalog.unh.edu/graduate/academic-regulations-degree-requirements/degree-requirements/",
  "category": "degree-requirements"
}
```

**Step 6**: Append to `gold.jsonl`

**Step 7**: Run tests
```bash
python run_tests.py
```

---

## Common Testing Scenarios

### Scenario 1: Testing Configuration Change

```bash
# Before: Record baseline
python run_tests.py
mv reports/$(ls -t reports/ | head -1) reports/baseline

# Change config
vim backend/config/retrieval.yaml
# (e.g., increase tier_boosts.1 from 1.5 to 1.8)

# Restart server
docker restart goopy-app

# After: Compare
python run_tests.py
./compare_results.sh reports/baseline reports/$(ls -t reports/ | head -1)
```

### Scenario 2: Testing New Feature

```bash
# Create feature-specific test set
cat gold.jsonl | grep "academic-standards" > gold_academic.jsonl

# Test with feature OFF
python run_tests.py --goldset gold_academic.jsonl

# Enable feature in config
# Restart server

# Test with feature ON
python run_tests.py --goldset gold_academic.jsonl

# Compare results
```

### Scenario 3: Regression Testing

```bash
# Before merging code changes:
git stash  # Save uncommitted changes
python run_tests.py  # Baseline

git stash pop  # Apply changes
docker restart goopy-app
python run_tests.py  # Test changes

# Verify no regressions:
# - All metrics within 5% of baseline
# - No category dropped >10%
```

---

## Interpreting Metric Drops

### Nugget F1 Dropped

**Possible Causes**:
- Model generating shorter answers (`max_tokens` too low)
- Context doesn't contain key info (retrieval problem)
- Prompt changed to de-emphasize details

**Fix**:
1. Check `max_tokens` setting
2. Verify retrieval includes relevant chunks
3. Review prompt template

### SBERT Cosine Dropped

**Possible Causes**:
- Model hallucinating or going off-topic
- Retrieval returning wrong chunks
- Prompt too generic

**Fix**:
1. Check `retrieval_path` for off-topic chunks
2. Test with direct gold chunks (bypass retrieval)
3. Adjust prompt for specificity

### Recall@5 Dropped

**Possible Causes**:
- Tier boosts changed (wrong priorities)
- Embedding model changed
- Gold passages not in index

**Fix**:
1. Verify tier boost settings
2. Rebuild index (`rm scraper/chunks_cache.pkl`)
3. Check gold set integration

---

## Best Practices

### Test Coverage

**Required**:
- At least 10 questions per major category
- Edge cases (long questions, abbreviations, ambiguous)
- Common user queries (from chat logs)

**Good Coverage**:
- 100-200 total questions
- Balanced across categories
- Includes both easy and hard questions

### Test Maintenance

**Monthly**:
- Review new chat log queries
- Add popular questions to gold set
- Remove outdated questions

**After Catalog Updates**:
- Update reference answers if policy changed
- Add new programs/courses to test coverage
- Verify gold passages still exist

### Continuous Integration

**Ideal Setup**:
```bash
# In CI/CD pipeline
python run_tests.py
python check_metrics.py --threshold 0.70

# Fail build if metrics below threshold
```

---

## Troubleshooting

### Tests Taking Too Long

**Cause**: Testing 150 questions × 500ms each = 75 seconds

**Solutions**:
- Test subset: `--goldset gold_subset.jsonl`
- Parallel execution (future work)
- Cache predictions (future work)

### Metrics Seem Wrong

**Check**:
1. Gold set has correct format (all required fields)
2. Predictions saved correctly (`preds.jsonl`)
3. Evaluator using same gold set

**Debug**:
```bash
python -c "
import json
from pathlib import Path

gold = list(Path('gold.jsonl').open())
preds = list(Path('reports/latest/preds.jsonl').open())

print(f'Gold: {len(gold)} lines')
print(f'Preds: {len(preds)} lines')
print('First gold:', json.loads(gold[0]))
print('First pred:', json.loads(preds[0]))
"
```

### Dashboard Not Showing Results

**Check**:
1. Reports directory exists: `ls automation_testing/reports/`
2. Latest run has all files: `ls -la automation_testing/reports/$(ls -t automation_testing/reports/ | head -1)/`
3. Backend restarted: `docker restart goopy-app`

---

## Future Enhancements

**Planned**:
1. **Parallel testing**: Run tests on multiple threads
2. **Regression alerts**: Auto-detect metric drops >10%
3. **A/B testing**: Compare two models side-by-side
4. **User feedback integration**: Add thumbs up/down to gold set
5. **Automatic gold set expansion**: Generate candidates from chat logs

---

## Summary

**Testing Workflow**:
```
1. Add questions to gold.jsonl
2. Run: python run_tests.py
3. View: http://localhost:8003/dashboard
4. Iterate on config/code based on results
5. Repeat until metrics meet targets
```

**Target Metrics** (Production):
- Nugget F1: >0.75
- SBERT Cosine: >0.70
- BERTScore F1: >0.65
- Recall@5: >0.75

**Key Principle**: Measure before and after every change. Never deploy without running the test suite.