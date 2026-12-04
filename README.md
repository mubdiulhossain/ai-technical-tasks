# AI Technical Tasks

A collection of six small, self-contained exercises covering NLP, embeddings and similarity search, classical machine learning, LLM prompting, system design, and a basic retrieval-augmented chatbot. All tasks are framed around an AI lead-generation scenario.

These are exploratory exercises built to learn and practice the tools, not production systems. Most use synthetic data, so the results are illustrative and are not benchmarks.

## Tasks

| # | Task | What it does | Main tools |
|---|---|---|---|
| 1 | [Mini ICP Matching Engine](<TASK 1 — “Mini ICP Matching Engine” (Core AI Matching)>) | Embeds company descriptions and an ideal customer profile, ranks companies by similarity, and outputs JSON with a score and an explanation. Includes notes on scaling to millions of companies. | Sentence-Transformers, PyTorch, scikit-learn, NumPy, Pandas, Matplotlib |
| 2 | [Intent Detection Classifier](<TASK 2 — “Intent Detection Classifier” (Job Posts & Social Signals)>) | Classifies job and social posts into high, medium, low, or no intent using a synthetic dataset and embeddings, evaluated with accuracy and ROC/AUC. | Sentence-Transformers (MiniLM), scikit-learn (logistic regression), Pandas, Matplotlib |
| 3 | [AI Outreach Generator](<TASK 3 — “AI Outreach Generator” (LLM Prompting & Personalization)>) | Generates personalized outreach emails from a company profile, persona, and product description, with tone variations and prompts designed to limit hallucination. | llama.cpp, Phi-3-mini (4-bit) |
| 4 | [Mini ML Lead Scoring Model](<TASK 4 — “Mini ML Lead Scoring Model” (Predictive AI)>) | Trains a lead-conversion model on synthetic lead data, with a classification report, confusion matrix, feature importance, and score distribution. | XGBoost, scikit-learn, Pandas, Seaborn, Matplotlib |
| 5 | [Scalable AI LeadGen Pipeline](<TASK 5 — “Design a Scalable AI LeadGen Pipeline” (System Design)>) | A system design for an end-to-end lead-generation pipeline, with an architecture diagram, data flow explanation, and tradeoff analysis. | Design document and diagram |
| 6 | [Website Conversation AI](<TASK 6 — “Website Conversation AI” (RAG LLM Chain)>) | A chatbot service that greets a visitor, asks three qualification questions, summarizes the answers, and returns a structured JSON lead object. | Flask, FAISS, Sentence-Transformers, llama.cpp, Phi-3-mini |

## Repository structure

```
ai-technical-tasks/
├── README.md
├── TASK 1 — Mini ICP Matching Engine
├── TASK 2 — Intent Detection Classifier
├── TASK 3 — AI Outreach Generator
├── TASK 4 — Mini ML Lead Scoring Model
├── TASK 5 — Design a Scalable AI LeadGen Pipeline
└── TASK 6 — Website Conversation AI
```

Each task folder has its own README with the task description, notes, and setup steps. Tasks 1 to 4 are Jupyter notebooks, Task 5 is a design document, and Task 6 is a small Flask app.

## Getting started

1. Clone the repository and open the task folder you want.
2. Install that task's dependencies where a `requirements.txt` is provided:
   ```bash
   pip install -r requirements.txt
   ```
3. Tasks 3 and 6 use a small local model. Download `Phi-3-mini-4k-instruct-q4.gguf` into the task's `models/` folder as described in that task's README. The model file is not included in the repository.
4. Run the notebook, or for Task 6 start the app with `python app.py`.

## Notes and limitations

- **Synthetic data:** Tasks 1, 2, and 4 use generated datasets, so scores reflect the generator and not real-world performance. Real data would be needed for meaningful evaluation.
- **Small local model:** A small 4-bit model was used for Tasks 3 and 6 because of hardware and API constraints. Larger models would give better output quality.
- **Scope:** Each task is intentionally small. Scaling notes and recommended next improvements are in the individual task READMEs.

## Author

Mubdiul Hossain
