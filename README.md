# DocuMind AI – Qwen 2.5

An AI-powered document chatbot using Retrieval-Augmented Generation (RAG) to answer questions from uploaded documents using the Qwen 2.5 model and Ollama.

## Project Overview

DocuMind AI allows users to upload documents and ask questions about their content. It retrieves relevant information from the uploaded documents and uses an AI language model to generate answers.

## Features

- Upload and process documents.
- Extract text using PDF processing and OCR.
- Retrieve relevant information using RAG.
- Ask questions about uploaded documents.
- Generate responses using Qwen 2.5.
- Run the language model locally using Ollama.

## Technologies Used

- Python
- Streamlit
- Qwen 2.5 (0.5B)
- Ollama
- RAG (Retrieval-Augmented Generation)
- Nomic Embeddings
- Qdrant
- OCR
- PyPDFLoader

## Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/manyaagarwall/DocuMind-AI-Qwen-.git
cd DocuMind-AI-Qwen-
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Install Ollama

Download Ollama from:

https://ollama.com/

### 4. Download the required models

```bash
ollama pull qwen2.5:0.5b
ollama pull nomic-embed-text
```

### 5. Run the application

```bash
python -m streamlit run app.py
```

The application will open in your browser.

## Models Used

- **Generation Model:** Qwen 2.5 (0.5B)
- **Embedding Model:** Nomic Embed Text
- **Model Runtime:** Ollama

## Project Purpose

The goal of DocuMind AI is to make document understanding easier by allowing users to interact with their documents through natural-language questions.

## Author

Developed as an AI/ML project.
