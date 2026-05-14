LLM-Powered Resume Screener

LLM-Powered Resume Screener is an AI-driven resume ranking and ATS screening system that fine-tunes chat-based Large Language Models using LoRA/QLoRA to evaluate candidate resumes against job descriptions. The project generates structured fit_score predictions (0–100) with concise AI-generated rationales, enabling intelligent resume screening, candidate ranking, and recruiter-style evaluation at scale.

Built using FastAPI, TRL, PEFT LoRA, Hugging Face Transformers, and a modern HTML/CSS/JS frontend, the system supports resume parsing, semantic matching, batch candidate ranking, synthetic dataset generation, and scalable LLM inference workflows.

Features
LLM-Based Resume Screening
AI Generated Fit Score (0–100)
Resume vs Job Description Semantic Matching
PDF / DOCX / TXT / HTML Resume Parsing
Batch Resume Ranking
LoRA / QLoRA Fine-Tuning
Structured JSON Output
FastAPI Backend
Modern HTML/CSS/JS Frontend
Model Caching for Faster Inference
Multi-Resume Upload Support
AI-Generated Candidate Rationale
Synthetic Dataset Generator
TinyLlama + Llama 3 8B Support
Tech Stack
Frontend
HTML
CSS
JavaScript
Backend
FastAPI
Uvicorn
AI / LLM
Hugging Face Transformers
TRL SFTTrainer
PEFT LoRA / QLoRA
TinyLlama
Meta Llama 3 8B
Sentence Transformers
Training
PyTorch
bitsandbytes
Accelerate
Project Structure
LLM-Powered-Resume-Screener/
│
├── configs/
│   ├── default.yaml
│   └── llama3_8b_qlora.yaml
│
├── scripts/
│   ├── synthetic_dataset.py
│   ├── train_lora.py
│   └── rank_resumes.py
│
├── server/
│   └── app.py
│
├── web/
│   ├── index.html
│   ├── css/
│   └── js/
│
├── data/
├── outputs/
└── README.md

How It Works

Upload resumes and job descriptions
Parse resume content from PDF/DOCX/TXT/HTML
Generate embeddings and semantic comparisons
Fine-tuned LLM evaluates candidate fit
Produce structured fit_score and rationale
Rank resumes from highest to lowest match
Export ranked candidate results in JSONL
