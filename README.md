# Abstractive Text Summarization System

This project focuses on building an **Abstractive Text Summarization system** using a deep learning transformer-based model. The system is capable of generating human-like summaries from long text documents.

The project covers the full pipeline starting from data preprocessing, model fine-tuning, evaluation, and deployment as a full-stack web application.

---

## 🚀 Project Overview

- **Task**: Abstractive Text Summarization  
- **Model**: T5 (Text-To-Text Transfer Transformer)  
- **Dataset**: CNN/DailyMail (CNN/DM)  
- **Backend**: Flask  
- **Frontend**: React.js  
- **Evaluation Metric**: ROUGE (ROUGE-1, ROUGE-2, ROUGE-L)

---

## 📊 Dataset

The project uses the **CNN/DailyMail (CNN/DM)** dataset, a benchmark dataset widely adopted for abstractive summarization research.

### Dataset Details:
- News articles paired with human-written summaries
- High-quality reference summaries
- Dataset split:
  - **Training set**: 80%
  - **Testing set**: 20%

---

## 🧠 Model Architecture

### T5 Transformer Model

The **T5 (Text-To-Text Transfer Transformer)** model reformulates the summarization task as a text generation problem.

#### Fine-Tuning Details:
- Pretrained T5 model fine-tuned on CNN/DailyMail dataset
- Input: Long news articles
- Output: Abstractive summaries
- Objective: Minimize loss between generated and reference summaries

---

## ⚙️ Implementation Phase

- Data preprocessing and tokenization
- Fine-tuning T5 on CNN/DM dataset
- Model training using an 80/20 train-test split
- Model evaluation using ROUGE metrics
- Deployment via Flask backend
- Frontend development using React.js

---

## 📈 Model Evaluation

The generated summaries were evaluated against human-written reference summaries using **ROUGE metrics**, which measure lexical and structural overlap.

### Evaluation Results

| Metric   | Score  |
|---------|--------|
| ROUGE-1 | 0.5162 |
| ROUGE-2 | 0.2257 |
| ROUGE-L | 0.4817 |

### Results Analysis

- **ROUGE-1 (0.5162)** indicates strong unigram overlap with reference summaries.
- **ROUGE-2 (0.2257)** shows reasonable bigram coherence for abstractive summarization.
- **ROUGE-L (0.4817)** reflects good preservation of sentence structure and semantic flow.

These results demonstrate the effectiveness of the fine-tuned **T5 model** on the CNN/DailyMail dataset.

---

## 🌐 Web Application

The summarization system was deployed as a **full-stack web application**.

### Backend (Flask):
- RESTful API for summarization requests
- Loads trained T5 model
- Handles inference and response generation

### Frontend (React):
- Clean and interactive user interface
- Accepts long input texts
- Displays generated summaries
- Communicates with Flask backend

---

## 🧩 System Architecture

User Input (React UI)
↓
Flask REST API
↓
T5 Summarization Model
↓
Generated Summary
---

## 🛠 Technologies Used

- Python
- PyTorch
- Hugging Face Transformers
- Flask
- React.js
- CNN/DailyMail Dataset
- ROUGE Evaluation Metrics

---

## 📌 Future Work

- Improve model performance using larger T5 variants
- Optimize inference speed
- Dockerize the application
- Extend support for longer documents
- Deploy on cloud platforms

---

## 📜 License

This project is intended for educational and research purposes only.
