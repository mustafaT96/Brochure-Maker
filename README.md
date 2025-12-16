# 📰 Brochure Maker using LLMs

This project is an **LLM-powered brochure generator** that takes a company website URL as input, intelligently identifies relevant pages (such as *About*, *Careers*, etc.), and generates a **concise, well-structured brochure** in Markdown format.

The system leverages **GPT-5-nano** (and related models) for reasoning-heavy tasks like link relevance selection and content synthesis, making it a practical example of **applied LLM engineering**.

---

## 📌 Project Overview

The Brochure Maker performs the following steps:

1. Scrapes all links from a given website  
2. Uses an LLM to determine which links are relevant for a brochure  
3. Fetches and aggregates content from those pages  
4. Generates a human-readable brochure in Markdown format  

This approach demonstrates how LLMs can be used **beyond simple text generation**, acting as intelligent decision-makers in real-world pipelines.

---

## 🧠 Key Features

- Intelligent link selection using an LLM  
- Website content scraping and aggregation  
- Markdown brochure generation  
- Environment-based configuration using `.env`  
- Implemented as a Jupyter Notebook for experimentation and clarity  

---

## 🛠️ Tech Stack

- **Python**
- **OpenAI API**
- **GPT-5-nano / GPT-4.1-mini**
- **Jupyter Notebook**
- **dotenv**
- **Web scraping utilities**

---

## 📂 Repository Structure

```text
Brochure-Maker/
│── Brochure Maker.ipynb
│── scraper.py
│── solution.py
│── pyproject.toml
│── Test Results.pdf
│── .env.example
│── README.md
```

---

## ⚙️ Environment Setup

This project uses environment variables for configuration.

### 1️⃣ Create a virtual environment (recommended)

```bash
python -m venv .venv
source .venv/bin/activate   # macOS / Linux
.venv\Scripts\activate      # Windows
```

### 2️⃣ Install dependencies

If using uv:

```bash
uv sync
```

or with pip  

```bash
pip install -r requirements.txt
```


### 🔐 Environment Variables

Create a .env file:

```bash
OPENAI_API_KEY=Paste your key here
```

### ▶️ Running the Project

Open the Jupyter Notebook:

```bash
jupyter notebook
```

Then run all cells in:

```text
Brochure Maker.ipynb
```

At the end of the notebook, generate a brochure by calling:

```bash
create_brochure("HuggingFace", "https://huggingface.co")
```

The output will be rendered as Markdown, making it suitable for reuse in documents or websites.
