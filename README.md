Semantic AI Search Engine

An AI-powered semantic search engine built from scratch using vector embeddings, a custom indexing system, and cosine similarity to retrieve documents based on meaning rather than keywords.

----------------------------------------------------------------

Overview

Traditional search engines rely on keyword matching, which often fails when users phrase queries differently from the original text.
This project solves that problem by implementing semantic search, allowing the system to understand context and intent.

Instead of matching words, documents and queries are converted into numerical vectors (embeddings). The most relevant documents are retrieved by comparing vector similarity.

----------------------------------------------------------------

Key Features

- Semantic (meaning-based) search
- Custom-built vector index (mini vector database)
- Cosine similarity ranking
- Lightweight and modular system design
- Simple web interface for search
- Built entirely during a hackathon

----------------------------------------------------------------

System Architecture

Documents → Text Cleaning → Embedding Model → Vector Index  
User Query → Query Embedding → Similarity Search → Ranked Results

----------------------------------------------------------------

Tech Stack

- Language: Python
- AI / ML: Sentence Transformers (Hugging Face)
- Math & Vectors: NumPy
- Backend API: Flask / FastAPI
- Frontend: HTML, CSS, JavaScript
- Storage: Custom vector store (JSON / NumPy-based)

----------------------------------------------------------------

Project Structure

semantic-ai-search-engine/

ai/
embedding.py

index/
vector_store.py

engine/
similarity.py
ranker.py

api/
app.py

frontend/
index.html
style.css
script.js

data/
raw/

docs/
architecture.md

tests/
test_search.py

requirements.txt
README.md

----------------------------------------------------------------

How It Works

1. Documents are collected and cleaned.
2. Each document is converted into a numerical embedding vector.
3. Embeddings and metadata are stored in a custom-built vector index.
4. User queries are converted into embeddings.
5. Cosine similarity is used to compare the query with stored vectors.
6. Documents are ranked and returned based on relevance.

----------------------------------------------------------------

Installation & Setup

Clone the repository

git clone https://github.com/your-username/semantic-ai-search-engine.git  
cd semantic-ai-search-engine

Install dependencies

pip install -r requirements.txt

Run the backend server

python api/app.py

Open the frontend

Open frontend/index.html in a browser.

----------------------------------------------------------------

Demo

Demo video link will be added.

Sample queries:
- effects of climate change
- ways to reduce carbon emissions
- AI applications in education

----------------------------------------------------------------

Future Improvements

- Support for PDF and image OCR search
- Faster indexing using FAISS
- Query re-ranking using neural models
- Cloud deployment
- Multi-language semantic search

----------------------------------------------------------------
