# 📖 QuranGPT - AI-Powered Islamic Guidance Assistant

[![Python](https://img.shields.io/badge/Python-3.13%2B-blue.svg)](https://www.python.org/)
[![Chainlit](https://img.shields.io/badge/Framework-Chainlit-red.svg)](https://chainlit.io/)
[![Model](https://img.shields.io/badge/Model-Gemini%202.0%20Flash-orange.svg)](https://ai.google.dev/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

**QuranGPT** is an intelligent, context-aware Islamic guidance assistant designed to provide answers rooted in authentic Quranic text. Built using **Chainlit**, the **OpenAI Agents SDK** (configured with Google Gemini 2.0 Flash via OpenAI-compatible endpoints), and **Tavily Search**, QuranGPT helps users discover relevant Quranic verses, English translations, and detailed Tafseer (interpretations).

---

## ✨ Features

- 📖 **Authentic Quranic Verses:** Returns relevant verses in original **Arabic** text.
- 🌐 **Translation & Tafseer:** Provides clear English translations alongside authentic commentaries.
- 🧠 **Context-Aware Memory:** Retains short-term conversational history across multi-turn interactions.
- 🔍 **Real-Time Quran Search:** Uses Tavily API as an agentic tool to retrieve accurate verse references and scholarly contexts.
- 💻 **Modern Interactive Web UI:** Clean, responsive chat interface powered by **Chainlit**.

---

## 🛠️ Tech Stack

- **Core Logic:** Python 3.13
- **Agentic Framework:** `openai-agents` SDK
- **LLM Engine:** Google Gemini 2.0 Flash (via AsyncOpenAI integration)
- **Web Search Tool:** Tavily API (`tavily-python`)
- **Frontend / UI:** Chainlit
- **Package Manager:** `uv` or `pip`

---

## 📁 Repository Structure

```text
QuranGPT/
├── .chainlit/          # Chainlit UI configuration & translations
├── .env.example        # Environment variable template
├── .gitignore          # Git ignore configuration
├── .python-version     # Python version specifier
├── chainlit.md         # Welcome screen for Chainlit UI
├── LICENSE             # MIT License
├── main.py             # Main application entry point & agent setup
├── pyproject.toml      # Package dependencies & configuration
├── README.md           # Main project documentation
├── requirements.txt    # Standard pip dependencies
└── uv.lock             # Lockfile for reproducible builds
```

---

## 🚀 Quick Start Guide

### 1. Prerequisites

- **Python 3.13+** installed on your machine.
- API Keys for:
  - **Google Gemini API** ([Get Key Here](https://aistudio.google.com/))
  - **Tavily Search API** ([Get Key Here](https://tavily.com/))

### 2. Installation

Clone the repository and navigate into the project folder:

```bash
git clone https://github.com/your-username/QuranGPT.git
cd QuranGPT
```

#### Option A: Using `uv` (Recommended)

```bash
uv sync
```

#### Option B: Using Standard `pip` & Virtual Environment

```bash
# Create virtual environment
python -m venv .venv

# Activate virtual environment
# On Windows:
.venv\Scripts\activate
# On macOS/Linux:
source .venv/bin/activate

# Install dependencies
pip install -r requirements.txt
```

---

## 🔑 Environment Setup

1. Copy the example environment file:
   ```bash
   cp .env.example .env
   ```
2. Open `.env` and fill in your API keys:
   ```env
   GEMINI_API_KEY=your_actual_gemini_api_key
   TAVILY_API_KEY=your_actual_tavily_api_key
   ```

---

## 🏃 Running the Application

Launch the Chainlit web interface by running:

```bash
chainlit run main.py -w
```

The application will open automatically in your browser at `http://localhost:8000`.

---

## 📄 Project Documentation

- 📊 **Presentation Slides:** [QuranGPT.pptx](QuranGPT.pptx)
- 📝 **Project Report:** [QuranGPT Report.pdf](QuranGPT%20Report.pdf)

---

## 📜 License

This project is licensed under the [MIT License](LICENSE).
