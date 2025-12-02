A lightweight, fully local Retrieval-Augmented Generation (RAG) system built using FAISS, all-MiniLM-L6-v2 embeddings, and Phi-3-mini-4k-instruct / Gemma-2B-it for grounded answer generation. Includes PDF ingestion, recursive chunking, vector indexing, and query-time retrieval.

Features

📄 PDF → clean text extraction

✂️ Recursive semantic chunking

🔎 SBERT (MiniLM) embeddings

⚡ Fast vector search with FAISS

🤖 Local inference using Phi-3 or Gemma

🔐 Fully offline & privacy-preserving

How It Works

Extract text from a PDF

Chunk the text recursively

Generate embeddings for each chunk

Store embeddings in FAISS

Embed the user query

Retrieve top-k relevant chunks

Generate an answer using a local LLM

Models Used

Embedding: all-MiniLM-L6-v2

Vector DB: FAISS (IndexFlatL2)

LLMs: Phi-3-mini-4k-instruct / Gemma-2B-it


Full theoretical explanation ([here](https://habib.bearblog.dev/engineering-fully-local-retrieval-augmented-generation-systems/))