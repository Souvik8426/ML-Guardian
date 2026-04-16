# ML-Guardian

ML-Guardian is a hallucination detection system for Large Language Models (LLMs).  
It classifies a model response as likely factual or likely hallucinated, even in black-box settings where model internals are not accessible.

## Why This Project Matters

LLMs can produce fluent but incorrect answers. ML-Guardian adds a verification layer so teams can:
- reduce risky AI responses before users see them,
- improve trust in AI-assisted products,
- and monitor answer quality at scale.

## Quick HR-Friendly Summary

This project builds an end-to-end pipeline that checks whether AI-generated answers are reliable. It combines structured claim analysis, feature engineering, and machine learning (classical + BERT-based) to score response credibility in real time.

## End-to-End Workflow

1. **Input**  
   A prompt-response pair (or response text) is submitted to the system.

2. **Claim Decomposition**  
   The response is split into atomic claims to isolate checkable facts.

3. **Feature Extraction**  
   The pipeline generates statistical, semantic, and behavioral signals from the text.

4. **Model Inference**  
   Multiple model options can be used:
   - classical ML classifiers,
   - BERT embedding + XGBoost pipeline,
   - BERT embedding + MLP pipeline.

5. **Output**  
   The system returns a hallucination/factual prediction (with components for analysis and explainability).

## Core Components

- `core/` - Feature extraction and training utilities  
- `inference/` - Real-time prediction flow  
- `neural/` - Transformer/embedding-related pieces  
- `explain/` - Explainability support modules  
- `agents/` - Agent wrappers and text utilities  
- `tests/` - Unit tests

## Project Structure

```text
ML-Guardian/
├── agents/
├── configs/
├── core/
├── data/
├── explain/
├── inference/
├── neural/
├── notebooks/
├── scripts/
├── tests/
├── train.py
├── predict.py
├── main.py
├── run_bert_pipeline.py
└── README.md
```

## Setup

```bash
git clone https://github.com/Souvik8426/ML-Guardian.git
cd ML-Guardian
pip install -r requirements.txt
```

## Data Preparation

Place data in `data/`, then optionally balance/preprocess:

```bash
python data_balanced.py
```

## Training

### Classical ML Training
```bash
python train.py
```

### BERT Pipeline Training
```bash
python run_bert_pipeline.py
```

## Prediction

Predict from direct text:

```bash
python predict.py --input "Your text here"
```

Predict from file:

```bash
python predict.py --file sample.txt
```

## Documentation Map

- `BERT_PIPELINE_GUIDE.md` - Detailed BERT pipeline setup and tuning
- `RUN_BERT_SYSTEM.md` - Practical runbook for complete BERT execution
- `BERT_COMMANDS.md` - Quick command reference for day-to-day usage

## Typical Use Cases

- Guardrail for chatbot/assistant outputs
- Pre-validation before showing AI answers to users
- Quality monitoring in AI product pipelines
- Research on hallucination patterns

## Testing

```bash
pytest tests/
```

## License

MIT License.
