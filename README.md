# NEXUS AI: RAG Document Assistant

Ask questions about your documents and get answers with source references.

## Features
- Upload PDF, DOCX, ODT and TXT files
- Semantic search with FAISS and OpenAI embeddings
- Answers with source and page references
- Duplicate file detection (SHA-256)
- Streamlit chat interface

## Tech Stack
Python, Streamlit, OpenAI, LangChain, FAISS, SQLite

## Setup
1. `pip install -r requirements.txt`
2. Create a `.env` file containing `OPENAI_API_KEY=your_key`
3. `streamlit run app.py`
