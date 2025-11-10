# 🧠 Text Summarization using Deep Learning (T5 + BERT)

### 🔍 Overview

This mini-project demonstrates the **application of Deep Learning techniques in Natural Language Processing (NLP)** for **automatic text summarization**.
The project uses a **hybrid approach** — combining **extractive summarization (BERT)** and **abstractive summarization (T5 Transformer)** — to generate concise, coherent summaries from PDF documents.

---

## 🎯 Objectives

* Apply **Deep Learning** techniques to an NLP task.
* Design and implement an end-to-end **text summarization application**.
* Combine **extractive (BERT)** and **abstractive (T5)** methods for improved summaries.

---

## 🧩 Project Structure

```
t5-text-summarizer/
├── data/
│   ├── pdf/
│   │   ├── sample.pdf               # Example test PDF
│   │   └── README.md                # Info about dataset
│   ├── output/                      # Summarized text files (auto-generated)
│   └── Text.db                      # SQLite database (auto-generated)
│
├── models/
│   └── summarization.py             # Main summarization logic
│
├── data/
│   └── extract_data.py              # Extracts text from PDF to DB
│
├── requirements_new.txt             # Dependencies (Python 3.12 compatible)
├── .gitignore                       # Ignored files & folders
├── README.md                        # Project documentation
└── main.py (optional entry script)
```

---

## ⚙️ Installation and Setup

### 1️⃣ Clone the repository

```bash
git clone https://github.com/your-username/t5-text-summarizer.git
cd t5-text-summarizer
```

### 2️⃣ Create a virtual environment

```bash
python -m venv venv
venv\Scripts\activate
```

### 3️⃣ Install dependencies

```bash
pip install -r requirements_new.txt
```

---

## 📂 Data Preparation

1. Place your **PDF documents** inside the `data/pdf/` folder.
   Example:

   ```
   data/pdf/
   ├── sample.pdf
   ├── example1.pdf
   └── example2.pdf
   ```

2. Extract text and store it in the SQLite database:

   ```bash
   python data/extract_data.py data/pdf data/Text.db
   ```

This will create a database file `data/Text.db` containing the raw text from all PDFs.

---

## 🚀 Run Summarization

### 🔹 Abstractive Summarization (T5 only)

```bash
python models/summarization.py data/Text.db t5-base data/output 1.0 80 150 15
```

### 🔹 Hybrid Summarization (Extractive + Abstractive)

```bash
python models/summarization.py data/Text.db t5-base data/output 0.5 80 150 15
```

| Parameter        | Description                                                                |
| ---------------- | -------------------------------------------------------------------------- |
| `data/Text.db`   | Input database containing extracted text                                   |
| `t5-base`        | Model name (can use `t5-small` for faster runs)                            |
| `data/output`    | Folder to store summaries                                                  |
| `ext_ratio`      | Ratio for extractive summarization (1.0 = skip BERT, 0.5 = 50% extraction) |
| `min_length`     | Minimum summary length                                                     |
| `max_length`     | Maximum summary length                                                     |
| `length_penalty` | Controls verbosity of output                                               |

---

## 📊 Output

After running the summarizer:

* Summaries are saved as text files in `data/output/`
* The SQLite DB (`data/Text.db`) is updated with a new `summary` column.

Example output file:

```
data/output/sample_summary.txt
```

Example terminal output:

```
Summarized 'data/pdf/sample.pdf' [time: 47.52s]
Summary saved to database
```

---

## 🧠 Deep Learning Models Used

| Type                       | Model                              | Description                                                        |
| -------------------------- | ---------------------------------- | ------------------------------------------------------------------ |
| **Abstractive Summarizer** | `t5-base`                          | Generates natural language summaries using a text-to-text approach |
| **Extractive Summarizer**  | `bert-large-uncased`               | Selects most relevant sentences before abstractive summarization   |
| **Frameworks**             | PyTorch, Hugging Face Transformers | Used for model loading and text generation                         |

---

## 🧹 Text Preprocessing

* Text extraction from PDFs (`pdfminer.six`)
* Sentence segmentation
* Stopword removal and cleanup
* Word chunking to prevent token overflow
* Tokenization for transformer input

---

## 🧱 Architecture / Workflow

```
          ┌──────────────────────┐
          │   Input PDF Files    │
          └──────────┬───────────┘
                     │
                     ▼
          ┌──────────────────────┐
          │  Text Extraction     │
          │ (pdfminer.six)       │
          └──────────┬───────────┘
                     │
                     ▼
          ┌──────────────────────┐
          │  Preprocessing       │
          │ (clean + tokenize)   │
          └──────────┬───────────┘
                     │
                     ▼
      ┌──────────────────────────────┐
      │ Extractive Summarization     │
      │ (BERT - optional)            │
      └──────────┬───────────────────┘
                 │
                 ▼
      ┌──────────────────────────────┐
      │ Abstractive Summarization    │
      │ (T5 Transformer)             │
      └──────────┬───────────────────┘
                 │
                 ▼
      ┌──────────────────────────────┐
      │ Output Summary (Text + DB)   │
      └──────────────────────────────┘
```

---

## 📦 Example Results

| File                       | Model     | Summary Type | Time Taken |
| -------------------------- | --------- | ------------ | ---------- |
| circle-of-life-hospice.pdf | T5        | Abstractive  | 52.3s      |
| Concord Regional VNA.pdf   | BERT + T5 | Hybrid       | 36.3s      |
| willow-health.pdf          | T5        | Abstractive  | 49.7s      |

---

## 🧰 Tools and Libraries Used

| Tool / Library                 | Purpose                                |
| ------------------------------ | -------------------------------------- |
| **Python 3.12**                | Programming language                   |
| **PyTorch**                    | Deep learning framework                |
| **Hugging Face Transformers**  | Pre-trained NLP models                 |
| **BERT Extractive Summarizer** | Extractive summarization               |
| **PDFMiner.six**               | PDF text extraction                    |
| **spaCy**                      | Tokenization and NLP preprocessing     |
| **pandas + SQLite**            | Data storage and manipulation          |
| **VS Code / ChatGPT**          | Development & documentation assistance |

---

## 📚 References

* [T5: Exploring the Limits of Transfer Learning with a Unified Text-to-Text Transformer](https://arxiv.org/abs/1910.10683)
* [BERT: Pre-training of Deep Bidirectional Transformers](https://arxiv.org/abs/1810.04805)
* [Hugging Face Transformers Documentation](https://huggingface.co/docs/transformers)
* [PDFMiner.six Documentation](https://pdfminersix.readthedocs.io)
* [YouTube: Abstractive Summarization using T5](https://www.youtube.com/watch?v=H7s77j3xB6Y)

---

## 🌐 GitHub Repository

🖇️ [https://github.com/Vivek-1499/NLP_t5-text-summarizer](https://github.com/Vivek-1499/NLP_t5-text-summarizer)

---

## 🏁 Conclusion

This project demonstrates the successful application of **Deep Learning for NLP**, combining both **extractive (BERT)** and **abstractive (T5)** summarization methods.
It efficiently condenses lengthy PDF documents into meaningful summaries and serves as a practical implementation of transformer-based NLP pipelines.

---