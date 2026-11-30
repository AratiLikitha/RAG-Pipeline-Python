# RAG Pipeline in Python

A Retrieval-Augmented Generation (RAG) pipeline that answers questions from your own PDF documents.

## What I Built

1. **Ingestion:** Loaded PDFs using PyPDFLoader
2. **Chunks:** Split documents into chunks (chunk_size=500, chunk_overlap=50) using RecursiveCharacterTextSplitter - Total 320 chunks
3. **Embedding:** Converted chunks into vectors using all-MiniLM-L6-v2 model
4. **Vector Store:** Stored embeddings in ChromaDB
5. **Retrieval:** Retrieved the top 3 relevant documents using Cosine Similarity
6. **Generation:** Created Prompt = Context + Query and sent it to LLM using API Key

## LLMs Used

- OpenAI GPT-4o - `ChatOpenAI`
- Groq Llama-3.3-70b - `ChatGroq` (Free & Fast, used for final answer)

## How It Works

My code finds documents -> My code makes a prompt -> I send the prompt to the LLM using an API Key -> The LLM sends back an answer -> My code shows the answer

## Tech Stack

Python, LangChain, ChromaDB, Sentence-Transformers, Groq, OpenAI

## Example

**Question:** What is RAG?
**Answer:** RAG stands for Retrieval-Augmented Generation. It is a method that integrates information retrieval with generation...
