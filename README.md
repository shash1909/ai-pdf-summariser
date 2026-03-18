# 📌 AI PDF Summarizer + MCQ Generator

**An AI-powered system that:**
✔ **Extracts text** from PDF
✔ **Generates summaries**
✔ **Creates MCQs** with distractors
✔ **Supports** English ⇄ Hindi ⇄ Hinglish
✔ **Exports results** to Word files

---

## 📁 Project Overview
This project takes a **PDF**, extracts text, generates summaries, creates MCQs, translates content between languages, and exports final reports — all using **AI and NLP models**.

---

## 🚀 Features
* **📄 PDF Text Extraction**
* **🧾 Text Summarization** (using BART CNN)
* **❓ MCQ Generation** (using fine-tuned T5)
* **🌐 Multi-language support:**
    * English → Hindi
    * Hindi → English
    * English → Hinglish
    * Hinglish → Hindi
* **📂 Word export** (`.docx`)

---

## 🧠 Models Used

| Component | Model / Library Used |
| :--- | :--- |
| **🔹 Summarization** | `facebook/bart-large-cnn` |
| **🔹 Question Generation** | `T5-small` (fine-tuned on SQuAD) |
| **🔹 Dataset** | **SQuAD** (subset selected for training + testing) |
| **🔹 Distractor Generation** | **KeyBERT** + **SentenceTransformer** |
| **🔹 Translation** | **MarianMT** (Helsinki-NLP models) |
| **🔹 Transliteration** | `indic_transliteration` |

---

## 📊 Model Evaluation Metrics
The quality of question generation was evaluated using **BLEU** and **ROUGE** metrics. Results show significant improvement after fine-tuning:

| Model | BLEU | ROUGE-1 | ROUGE-2 | ROUGE-L |
| :--- | :--- | :--- | :--- | :--- |
| **Base T5-small** | 0.0057 | 0.0288 | 0.0102 | 0.0246 |
| **Fine-Tuned T5-small** | **0.1308** | **0.3902** | **0.1898** | **0.3607** |

> **Interpretation:** Fine-tuning dramatically improved question relevance and accuracy across all metrics.

---

## 📦 Installation
To run this project, install the required dependencies:

Bash

-
- pip install pdfplumber
- pip install transformers
- pip install keybert
- pip install sentence-transformers
- pip install indic-transliteration
- pip install python-docx
- pip install torch
- pip install evaluate

---

## ▶️ How to Run
1️⃣ Open the notebook: Code.ipynb

2️⃣ Upload PDF file into the environment.

3️⃣ Run all cells sequentially.

4️⃣ Get Results: The system will generate:

- Summary

- MCQs

- Translations

- .docx export file

---

## ⚠️ Known Issues

❌ Hinglish grammar inconsistencies

❌ Hindi spacing and matra alignment issues

⚠️ Distractor quality may vary

🚫 Project not deployed (local execution only)

---

## 📌 Planned Enhancements

- [ ] Streamlit/Gradio UI
- [ ] Online deployment
- [ ] Improved Hinglish conversions
- [ ] Smarter distractors
- [ ] Larger training dataset

---

## 🎯 Use Cases

- **Teachers:** Generating tests automatically.
- **Students:** Summarizing notes quickly.
- **Exam Prep:** Automation of study materials.
- **Multilingual Learning:** Understanding content in local languages.

---

## 👤 Author

**Dhruv Sethi**

📍 *India*
