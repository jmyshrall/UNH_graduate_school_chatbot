# Model Training Documentation

## Overview

This directory contains scripts and data for fine-tuning the FLAN-T5-small model on UNH Graduate Catalog-specific question-answering tasks. Fine-tuning adapts the general-purpose model to understand catalog terminology, structure, and question patterns.

**Current Status**: Training infrastructure exists but fine-tuned model not actively used in production (`use_finetuned_model: false` in config).

---

## Directory Structure

```
train/
├── train.py                # Main training script
├── data/                   # Training data
│   ├── train_qa.json      # Q&A pairs for training
│   └── validation_qa.json # Validation set
├── models/                 # Saved models (gitignored)
│   └── flan-t5-small-finetuned/
│       ├── config.json
│       ├── pytorch_model.bin
│       └── tokenizer files
└── README.md              # This file
```

---

## Why Fine-Tune?

### Problems with Base FLAN-T5-Small

1. **Generic Answers**: "Students typically need good grades" instead of "3.0 GPA minimum"
2. **Missing Terminology**: Doesn't know "IA grade", "candidacy", "thesis option"
3. **Catalog Structure**: Unaware of UNH-specific organization (tiers, programs)
4. **Inconsistent Formatting**: Answers don't match catalog style

### Expected Improvements from Fine-Tuning

- **Specific Numbers**: "30 credits" instead of "around 30"
- **Catalog Terms**: Recognizes "IA", "CR/F", "probation"
- **Concise Style**: Matches catalog's direct, factual tone
- **Policy Awareness**: Understands what's a rule vs recommendation

---

## Training Data

### Format

Each training example consists of:
- **Context**: Retrieved catalog chunks
- **Question**: User's natural language query
- **Answer**: Reference answer from gold set

**Example**:
```json
{
  "context": "Academic Standards - Grading\n\nGraduate students must maintain a minimum cumulative GPA of 3.00. Students whose GPA falls below 3.00 are placed on academic probation.",
  "question": "What is the minimum GPA for graduate students?",
  "answer": "Graduate students must maintain a minimum cumulative GPA of 3.00."
}
```

### Data Sources

**Current**:
- `gold.jsonl` from automation_testing (150 verified Q&A pairs)
- Synthetic generation from catalog chunks (disabled)

**How to Generate Training Data**:

```bash
# From gold set
python generate_training_data.py --source gold --output data/train_qa.json

# With synthetic augmentation (if enabled)
python generate_training_data.py --source mixed --output data/train_qa.json --synthetic-ratio 0.3
```

### Train/Validation Split

- **80/20 split**: 80% training, 20% validation
- **Stratified by category**: Ensures each question type represented in both sets
- **No overlap**: Same question never in both train and validation

---

## Training Process

### Running Training

```bash
cd backend/train

# Basic training (default hyperparameters)
python train.py

# With custom settings
python train.py --epochs 5 --batch-size 8 --learning-rate 5e-5
```

### Hyperparameters

```python
# Default settings (in train.py)
epochs = 3
batch_size = 4
learning_rate = 3e-5
max_input_length = 512   # Context + question
max_output_length = 200  # Answer
```

**Why These Values**:

- **epochs: 3**: Sweet spot between underfitting (1-2) and overfitting (5+)
- **batch_size: 4**: Fits in 8GB GPU memory, stable gradients
- **learning_rate: 3e-5**: Standard for T5 fine-tuning (from Google's paper)
- **max_input_length: 512**: Balance context richness vs memory
- **max_output_length: 200**: Matches production `max_tokens` setting

### Training Time

**Hardware**:
- CPU-only: 4-6 hours
- Single GPU (RTX 3080): 30-45 minutes
- Multi-GPU: 15-20 minutes

**Memory Requirements**:
- CPU: 4GB RAM
- GPU: 6-8GB VRAM

---

## Training Script (`train.py`)

### Key Functions

```python
def load_data(path: str) -> List[Dict]:
    """Load training data from JSON file."""

def create_dataset(examples: List[Dict]) -> Dataset:
    """Convert to Hugging Face Dataset format."""

def train_model(
    model_name: str,
    train_dataset: Dataset,
    val_dataset: Dataset,
    output_dir: str,
    epochs: int,
    batch_size: int
):
    """Fine-tune model and save checkpoints."""
```

### Training Loop

```python
for epoch in range(epochs):
    # Training phase
    model.train()
    for batch in train_dataloader:
        outputs = model(**batch)
        loss = outputs.loss
        loss.backward()
        optimizer.step()
    
    # Validation phase
    model.eval()
    for batch in val_dataloader:
        with torch.no_grad():
            outputs = model(**batch)
            val_loss += outputs.loss.item()
    
    print(f"Epoch {epoch}: train_loss={train_loss:.4f}, val_loss={val_loss:.4f}")
```

### Checkpointing

- Saves model after each epoch
- Keeps best model (lowest validation loss)
- Final model saved to `models/flan-t5-small-finetuned/`

---

## Evaluating the Fine-Tuned Model

### Automatic Evaluation (During Training)

```python
# Metrics computed:
- Validation loss (lower is better)
- Perplexity (exp(loss))
- BLEU score (token overlap)
```

### Manual Evaluation (After Training)

```bash
# Compare base vs fine-tuned on gold set
python compare_models.py \
  --base google/flan-t5-small \
  --finetuned models/flan-t5-small-finetuned \
  --test-data ../automation_testing/gold.jsonl
```

**Output**:
```
Base Model:
  Nugget F1: 0.65
  SBERT Cosine: 0.68
  
Fine-Tuned Model:
  Nugget F1: 0.78  (+13%)
  SBERT Cosine: 0.74  (+6%)
```

### Production Testing

```bash
# Enable fine-tuned model
vim backend/config/retrieval.yaml
# Set: use_finetuned_model: true

# Restart server
docker restart goopy-app

# Run full test suite
cd automation_testing
python run_tests.py
```

---

## Deployment

### Enabling Fine-Tuned Model

**Step 1**: Verify model exists
```bash
ls -lh backend/train/models/flan-t5-small-finetuned/
# Should see: config.json, pytorch_model.bin, tokenizer files
```

**Step 2**: Update config
```yaml
# backend/config/retrieval.yaml
performance:
  use_finetuned_model: true  # Changed from false
```

**Step 3**: Restart application
```bash
docker restart goopy-app
```

**Step 4**: Verify loading
```bash
docker logs goopy-app | grep -i "model"
# Should see: "Using fine-tuned model: /app/backend/train/models/flan-t5-small-finetuned"
```

### Rolling Back

If fine-tuned model causes issues:

```yaml
# backend/config/retrieval.yaml
performance:
  use_finetuned_model: false  # Back to base model
```

---

## Common Issues

### Issue 1: Out of Memory During Training

**Symptoms**: `CUDA out of memory` or `RuntimeError: CUDA`

**Solutions**:
```python
# Reduce batch size
batch_size = 2  # Instead of 4

# Reduce sequence lengths
max_input_length = 384  # Instead of 512
max_output_length = 128  # Instead of 200

# Use gradient accumulation
accumulation_steps = 2
```

### Issue 2: Training Too Slow (CPU)

**Symptoms**: 4+ hours for 3 epochs

**Solutions**:
- Use GPU if available
- Reduce training data size (sample 50% of examples)
- Train for fewer epochs (2 instead of 3)
- Use smaller model (flan-t5-base instead of flan-t5-small)

### Issue 3: Model Overfitting

**Symptoms**: Training loss decreases but validation loss increases

**Solutions**:
```python
# Stop early
epochs = 2  # Instead of 3

# Add regularization
weight_decay = 0.01

# More training data
# (Generate more examples)
```

### Issue 4: Poor Results After Fine-Tuning

**Symptoms**: Fine-tuned model worse than base model

**Possible Causes**:
- Training data too small (<100 examples)
- Training data quality issues (wrong answers)
- Overfitting to gold set patterns
- Learning rate too high/low

**Diagnosis**:
```bash
# Check training data quality
python validate_training_data.py data/train_qa.json

# Test on subset
python train.py --train-size 0.5

# Adjust learning rate
python train.py --learning-rate 1e-5  # Lower
python train.py --learning-rate 5e-5  # Higher
```

---

## Training Data Quality

### Good Training Example

```json
{
  "context": "Time Limits - Master's Programs\n\nAll requirements for a master's degree must be completed within six years from the time of initial enrollment.",
  "question": "What is the time limit for completing a master's degree?",
  "answer": "All requirements must be completed within six years from initial enrollment."
}
```

**Why Good**:
- Context contains exact answer
- Question is natural/conversational
- Answer is concise and specific
- Uses catalog terminology

### Bad Training Example

```json
{
  "context": "The university offers many graduate programs...",
  "question": "What programs are available?",
  "answer": "Many programs are available."
}
```

**Why Bad**:
- Context too vague
- Question too broad
- Answer unhelpful
- No specific facts

### Validating Training Data

```bash
python validate_training_data.py data/train_qa.json
```

**Checks**:
- Context contains answer keywords
- Answer not too long (>500 chars)
- No empty fields
- Proper JSON format

---

## Advanced Training

### Multi-Task Training

Train on multiple related tasks simultaneously:

```python
tasks = {
    "qa": qa_examples,
    "summarization": summary_examples,
    "extraction": extraction_examples
}

# Model learns multiple skills
```

**Benefit**: Improves general understanding, reduces overfitting.

### Data Augmentation

Generate variations of training examples:

```python
# Paraphrase questions
"What is the GPA requirement?" 
→ "What GPA do I need?"
→ "What's the minimum GPA?"

# Simplify answers
"Students must maintain 3.0" 
→ "3.0 GPA required"
```

### Curriculum Learning

Train on easy examples first, then hard:

```python
# Epoch 1: Simple factual questions
# Epoch 2: Add complex questions
# Epoch 3: Add ambiguous questions
```

---

## Monitoring Training

### TensorBoard Integration

```python
from torch.utils.tensorboard import SummaryWriter

writer = SummaryWriter('runs/training')

# During training:
writer.add_scalar('Loss/train', train_loss, epoch)
writer.add_scalar('Loss/val', val_loss, epoch)
```

**View**:
```bash
tensorboard --logdir runs/
# Open browser: http://localhost:6006
```

### Weights & Biases

```python
import wandb

wandb.init(project="unh-chatbot")

# Automatic logging of:
# - Loss curves
# - Model parameters
# - System metrics
# - Training examples
```

---

## Model Versioning

### Naming Convention

```
models/
├── flan-t5-small-finetuned/          # Production model
├── flan-t5-small-v20240115/          # Date-based versions
├── flan-t5-small-policy-focused/     # Feature-specific variants
└── flan-t5-small-experimental/       # Testing new ideas
```

### Version Control

```bash
# Save model version
python train.py --output models/flan-t5-small-v$(date +%Y%m%d)

# Tag in git (model files gitignored, but config isn't)
git add backend/config/retrieval.yaml
git commit -m "Train new model v20240115"
git tag model-v20240115
```

---

## Best Practices

### Training Checklist

- [ ] Validate training data quality
- [ ] Set random seed for reproducibility
- [ ] Monitor validation loss (detect overfitting)
- [ ] Save checkpoints (recover from crashes)
- [ ] Test on held-out set before deployment
- [ ] Compare to base model (ensure improvement)
- [ ] Document hyperparameters used

### Reproducibility

```python
# Set seeds
import random
import numpy as np
import torch

random.seed(42)
np.random.seed(42)
torch.manual_seed(42)
if torch.cuda.is_available():
    torch.cuda.manual_seed_all(42)

# Save hyperparameters
config = {
    "model": "google/flan-t5-small",
    "epochs": 3,
    "batch_size": 4,
    "learning_rate": 3e-5,
    "seed": 42
}
json.dump(config, open("models/flan-t5-small-finetuned/training_config.json", "w"))
```

---

## Future Work

**Planned Improvements**:

1. **Larger Training Set**: Expand from 150 to 500+ examples
2. **Better Data Generation**: Use GPT-4 to generate training examples
3. **Multi-Stage Training**: Pre-train on general Q&A, then fine-tune on catalog
4. **Distillation**: Train smaller model using larger model as teacher
5. **Active Learning**: Identify uncertain predictions, add to training set

**Alternative Models to Explore**:
- FLAN-T5-base (3x larger, better quality)
- GPT-3.5 fine-tuning (via API)
- LLaMA-7B (open source, powerful)

---

## Summary

**Current Status**:
- Training infrastructure ready
- Gold set provides 150 training examples
- Fine-tuned model not currently used in production

**To Deploy Fine-Tuned Model**:
1. Run: `python train.py`
2. Evaluate: Compare metrics to base model
3. Enable: Set `use_finetuned_model: true` in config
4. Test: Run full automation test suite
5. Monitor: Watch chat logs for quality

**Key Principle**: Only deploy if fine-tuned model shows clear, consistent improvement over base model (>5% on key metrics).