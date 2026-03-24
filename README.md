# UNH Graduate Catalog RAG Chatbot - Developer Documentation

[Confluence Space](https://goopy.atlassian.net/wiki/spaces/SD/overview)

## Repository Structure Overview

This repository contains a complete Retrieval-Augmented Generation (RAG) chatbot system for the UNH Graduate Catalog. It was created for the UNH Graduate School to help students easily navigate the catalog and answer frequently asked questions. The system uses semantic search, custom-trained models, and a tiered content hierarchy to answer questions about graduate programs, policies, and requirements.

---

## Directory Structure

```
.
├── backend/                    # Python FastAPI backend (core RAG system)
├── frontend/                   # Next.js React frontend (chat interface)
├── scraper/                    # Web scraper for catalog data
├── automation_testing/         # Evaluation framework and gold standard tests
├── .dockerignore              # Files excluded from Docker build
├── .gitignore                 # Files excluded from git
├── Dockerfile                 # Container build instructions
├── requirements.txt           # Python dependencies
├── monitor.sh                 # Production monitoring script
├── setup-monitor.sh           # Monitor installation script
└── README.md                  # Main documentation (you are here)
```

---

## Directory Details

### `/backend` - Core RAG System
**Purpose**: Contains all server-side logic for the RAG chatbot including API endpoints, semantic search, answer generation, and model management.

**Key Technologies**: FastAPI, PyTorch, Transformers, Sentence-Transformers

**See**: `backend/README.md` for detailed documentation

---

### `/frontend` - User Interface
**Purpose**: Next.js-based chat interface where users interact with the chatbot.

**Key Technologies**: Next.js 15, React 19, Tailwind CSS

**See**: `frontend/README.md` for detailed documentation

---

### `/scraper` - Data Collection
**Purpose**: Web scraper that extracts and structures content from the UNH Graduate Catalog website.

**Key Technologies**: Python, BeautifulSoup4, Requests

**See**: `scraper/README.md` for detailed documentation

---

### `/automation_testing` - Quality Assurance
**Purpose**: Automated testing framework with gold standard questions, evaluation metrics, and performance tracking.

**Key Technologies**: Python, BERTScore, SBERT, pytest

**See**: `automation_testing/README.md` for detailed documentation

---

## Quick Start for New Developers

### 1. Understanding the System Flow

```
User Question
    ↓
Frontend (Next.js)
    ↓
Backend API (/chat endpoint)
    ↓
Query Processing
    ↓
Semantic Search (retrieve relevant chunks)
    ↓
Re-ranking (optional)
    ↓
Answer Generation (FLAN-T5 model)
    ↓
Response with sources
    ↓
Frontend displays answer
```

### 2. Local Development Setup

```bash
# Clone repository
git clone <repository-url>
cd UNH_chatbot

# Backend setup
cd backend
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate
pip install -r ../requirements.txt
python main.py

# Frontend setup (separate terminal)
cd frontend
npm install
npm run build
```

# 3. Access the Application

- **Chat Interface**: http://localhost:8003
- **Dashboard**: http://localhost:8003/dashboard

**Run Containerized (Optional)**
```bash
docker system prune -a --volumes # Free space before building (optional)
docker build -t goopy-app .
docker run -p 8003:8003 --name goopy-app -e PUBLIC_URL=http://localhost:8003/ goopy-app
```

# Deploy on Server

```bash
git clone https://github.com/UNHM-TEAM-PROJECT/Fall2025-Team-Goopy.git
cd Fall2025-Team-Goopy
docker system prune -a --volumes
docker build -t goopy-app .
docker run -d \
  --name goopy-app \
  -p 8003:8003 \
  -v $(pwd)/backend/train/models:/app/backend/train/models \
  goopy-app
```

### 3. Key Files to Understand First

1. **`backend/main.py`** - Application entry point
2. **`backend/services/query_pipeline.py`** - End-to-end query processing
3. **`backend/config/retrieval.yaml`** - All system settings
4. **`frontend/app/page.tsx`** - Main chat interface

---

## Configuration Files

### `requirements.txt`
Python dependencies for the entire project. Pinned versions ensure reproducibility.

**Key Dependencies**:
- `fastapi>=0.115.0` - Web framework for API
- `sentence-transformers>=3.0.0` - Semantic embeddings
- `torch>=2.8.0` - Deep learning framework
- `transformers` - Hugging Face models (FLAN-T5)
- `bert-score>=0.3.13` - Evaluation metrics
- `langchain==0.0.335` - Document processing utilities

**Why these versions**: Pinned to prevent breaking changes while allowing minor updates (>=).

---

### `Dockerfile`
Multi-stage Docker build that creates a production container with:
1. Node.js for frontend build
2. Python backend
3. All dependencies pre-installed
4. Optimized for minimal image size

**Key Build Steps**:
1. Install Python dependencies (cached layer)
2. Copy application code
3. Build frontend
4. Expose port 8003
5. Run backend server

**Environment Variables**:
- `PUBLIC_URL`: Base URL for the application (default: https://whitemount-t3.sr.unh.edu/)
- `PIP_NO_CACHE_DIR=1`: Reduce image size
- `PYTHONUNBUFFERED=1`: Real-time log output

---

### `.dockerignore`
Excludes unnecessary files from Docker build context to speed up builds and reduce image size.

**Excluded**:
- Python cache files (`__pycache__/`)
- Virtual environments (`venv/`, `.venv/`)
- Node modules (`node_modules/`)
- IDE files (`.vscode/`, `.idea/`)
- Git files (`.git/`)
- Test artifacts (`.pytest_cache/`, `.coverage`)
- Large model files (`backend/train/models/`)

---

### `.gitignore`
Prevents committing generated files, credentials, and system files.

**Key Exclusions**:
- Virtual environments
- Python cache
- macOS system files (`.DS_Store`)
- Trained model files (large binaries)
- Model cache directory

---

## Monitoring and Deployment

### `monitor.sh`
Production monitoring script that:
- Checks container health every 60 seconds
- Sends email/webhook alerts on failures
- Logs downtime events
- Generates crash reports with diagnostics

**Configuration Required**:
- Set `ALERT_EMAIL` variable
- Set `ALERT_WEBHOOK` for Teams/Slack notifications

**See**: Script comments for detailed configuration instructions

---

### `setup-monitor.sh`
One-time setup script that:
- Installs monitoring as systemd service
- Creates helper scripts for common tasks
- Enables automatic restart on server reboot
- Configures logging

**Usage**: Run once on deployment server

---

## Development Workflow

### Adding New Features

1. **Backend Changes**:
   - Add/modify service in `backend/services/`
   - Update configuration in `backend/config/retrieval.yaml`
   - Add tests in `automation_testing/`
   - Update API models if needed (`backend/models/`)

2. **Frontend Changes**:
   - Modify `frontend/app/page.tsx` for UI
   - Update styles in `frontend/app/globals.css`
   - Build and test: `npm run build`

3. **Testing**:
   - Add test cases to `automation_testing/gold.jsonl`
   - Run: `cd automation_testing && python run_tests.py`
   - Check dashboard: `http://localhost:8003/dashboard`

### Making Configuration Changes

1. Edit `backend/config/retrieval.yaml`
2. Review affected services (search for `get_config()` calls)
3. Test with `automation_testing/run_tests.py`
4. Document changes in this README

---

## Common Tasks

### Rebuild Search Index
```bash
cd backend
rm -f ../scraper/chunks_cache.pkl
python main.py  # Will rebuild on startup
```

### Retrain Answer Model
```bash
cd backend/train
python train.py --seed 42
```

### Run Evaluation Tests
```bash
cd automation_testing
python run_tests.py
# View results: http://localhost:8003/dashboard
```

### Update Frontend Questions
```bash
cd frontend
python gen_questions.py  # Regenerates from gold set
npm run build
```

---

## Architecture Principles

### Why This Design?

1. **Tiered Content Hierarchy**: Academic regulations (Tier 1) ranked higher than course descriptions (Tier 3) because policies apply universally while courses are program-specific.

2. **Semantic Search First**: Vector similarity captures meaning better than keyword matching for natural language questions.

3. **Fine-Tuned Model**: FLAN-T5 small fine-tuned on catalog-specific Q&A provides better answers than large general-purpose models while being faster.

4. **Text Fragment URLs**: Direct links to specific page sections improve user experience by highlighting exact source content.

5. **Gold Set Integration**: Verified Q&A pairs ensure high-quality answers for common questions.

### Performance Considerations

- **Caching**: Embeddings cached in `chunks_cache.pkl` to avoid recomputation
- **Lazy Loading**: Models loaded on-demand to reduce startup time
- **CPU-Only**: Runs on CPU to avoid GPU dependency in production
- **Batch Processing**: Multiple retrievals processed together for efficiency

---

## Troubleshooting Guide

### Common Issues

**Issue**: "Cache not found, rebuilding index"
- **Cause**: `chunks_cache.pkl` deleted or first run
- **Solution**: Wait for rebuild (30-60 seconds), cache will persist

**Issue**: "Model not found" error
- **Cause**: Fine-tuned model not trained yet
- **Solution**: Set `use_finetuned_model: false` in `retrieval.yaml` or run `backend/train/train.py`

**Issue**: Slow response times
- **Cause**: Too many chunks retrieved, reranking enabled
- **Solution**: Reduce `topn_default` in `retrieval.yaml`, disable enhancements

**Issue**: Poor answer quality
- **Cause**: Insufficient context or wrong chunks retrieved
- **Solution**: Check tier boosts, add more training data, review gold set

---

## Contributing

### Code Style
- Python: Follow PEP 8
- TypeScript/React: Follow Next.js conventions
- Comments: Explain "why" not "what"
- Docstrings: Use for all public functions

### Testing Requirements
- Add test cases to `automation_testing/gold.jsonl` for new features
- Ensure existing tests pass before merging
- Target: >70% accuracy on all metrics

### Documentation Requirements
- Update relevant README files
- Document configuration changes in `retrieval.yaml` comments
- Add inline comments for complex logic

---

## Next Steps

The system is operational and deployed, but there are ongoing opportunities to improve accuracy:

### Suggested Roadmap

1. **Improve Test Metrics**
   - Research and implement advanced retrieval techniques (i.e. agentic AI)
   - Experiment with different reranking algorithms and scoring methods
   - Refine tier weights and ranking parameters

2. **Enhance Current Systems**
   - Fine-tune answer generation model with additional training data
   - Expand gold standard test set with more edge cases and question types
   - Optimize chunk sizes, overlap, and other configurations for better context retrieval
   - **Very Important**: Ensure the chat bot has quality data by improving scraping and data pre-processing

3. **Monitor & Iterate**
   - Analyze dashboard metrics to identify patterns in low-scoring responses
   - Collect user feedback and chat logs to find common failure cases
   - Continuously update `automation_testing/gold.jsonl` with new examples
   - Track performance trends across test runs to validate improvements

**Current Target**: Maintain >70% accuracy across all evaluation metrics while exploring techniques to push performance higher.

### Technical Debt
- All chunks are curenty loaded into memory; this works for the dataset size, but may need changes if the dataset is expanded in any way
- Configuration is scattered across a couple files and hard-coded paths are used
- Fine-tuned models are stored locally instead of online (e.g. on HuggigFace for shared usage)

### Known Issues

- Partially functional contextual awareness
- "Start Test Run" in dashboard halts with large goldset
- Training with current dataset does not improve test scores, nor does using tested publicly available datasets
- False positives for calendar fallback (i.e. shows link to academic calendar when an answer should've been generated)
- Irrelevant program pages may be retrieved when asking about a specific program (embedding model / search issue)

---

## Additional Resources

- **Hugging Face Models**: https://huggingface.co/models
- **Sentence Transformers**: https://www.sbert.net/
- **FastAPI Docs**: https://fastapi.tiangolo.com/
- **Next.js Docs**: https://nextjs.org/docs

---

## Contact

For questions about this codebase:
1. Check directory-specific READMEs first
2. Review inline code comments
3. Contact UNH Graduate School IT team
