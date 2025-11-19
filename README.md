# RAG End-to-End Pipeline (Lab Assignment)

This repository contains the completed lab for the **LLM and Generative AI Course**. It demonstrates the implementation of a full Retrieval-Augmented Generation (RAG) pipeline.

## Project Overview

The goal of this project is to build a system that can ingest external PDF documents, index them, and allow a Large Language Model (LLM) to answer questions based on that specific data.

**Key Components Implemented:**
1.  **Ingestion:** Loading PDF documents (e.g., "Attention Is All You Need", BART paper).
2.  **Splitting:** Chunking text using `RecursiveCharacterTextSplitter`.
3.  **Embedding:** Converting text to vectors using `sentence-transformers/all-MiniLM-L6-v2`.
4.  **Indexing:** Storing vectors using a local **FAISS** index.
5.  **Retrieval:** Performing semantic search to find relevant context.
6.  **Generation:** grounding LLM responses using the retrieved context.

## Technologies Used

* **Language:** Python 3.10+
* **Orchestration:** LangChain
* **Vector Store:** FAISS (Facebook AI Similarity Search)
* **LLM Backends:**
    * **Option A (Local):** Ollama (running Mistral/Llama3)
    * **Option B (Cloud):** Google Gemini API

## Setup & Installation

1.  **Install Dependencies:**
    The notebook installs required packages automatically:
    `langchain`, `faiss-cpu`, `sentence-transformers`, `ollama`, `google-generativeai`.

2.  **Environment Configuration:**
    * **For Ollama:** Ensure the Ollama desktop app is running and the model is pulled (`ollama pull mistral`).
    * **For Gemini:** Set the `GEMINI_API_KEY` environment variable.

## How to Run

1.  Open `RAG_Lab_Student.ipynb` in Jupyter Notebook or Google Colab.
2.  Run the cells sequentially to download the data and build the index.
3.  Choose your backend in the configuration cell (`LLM_BACKEND = 'ollama'` or `'gemini'`).
4.  Execute the final cells to query the documents (e.g., *"What is the main idea behind the Transformer architecture?"*).

## Author

**Name:** Sethulakshmi K B
**Course:** LLM and Generative AI
