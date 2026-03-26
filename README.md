# 🍏 Apple Financial RAG Agent

![n8n](https://img.shields.io/badge/n8n-Automation-FF6D5A?style=for-the-badge&logo=n8n)
![LangChain](https://img.shields.io/badge/LangChain-AI-1C3C3C?style=for-the-badge)
![Ollama](https://img.shields.io/badge/Ollama-Local_LLM-black?style=for-the-badge)
![Pinecone](https://img.shields.io/badge/Pinecone-Vector_DB-000000?style=for-the-badge)

An advanced, fully-automated Retrieval-Augmented Generation (RAG) agent designed to ingest, process, and accurately answer complex queries regarding **Apple's Quarterly Financial Reports**. Built with **n8n**, this system orchestrates a sophisticated AI pipeline leveraging LangChain, Ollama (DeepSeek), Pinecone, and Google Workspace integrations.

## 🚀 Key Features

- **Automated Ingestion Pipeline**: Automatically schedules and downloads new financial reports (PDFs) from dedicated Google Drive folders.
- **Intelligent Chunking & Embedding**: Uses LangChain's Recursive Character Text Splitter and `nomic-embed-text` via Ollama to create high-quality vector embeddings.
- **Robust Vector Database**: Stores and indexes document embeddings in **Pinecone** for rapid similarity search and retrieval.
- **AI Agent Analysis**: Employs an n8n LLM Agent powered by `deepseek-v3.1` to synthesize context and precisely answer user queries regarding Apple's financials (margins, outlook, revenues).
- **State Management**: Syncs processed files tracking with Google Sheets to prevent redundant embedding operations.

## 🏗️ Architecture

1. **Trigger & Sync**: Scheduled or manual triggers pull new PDFs from Google Drive.
2. **Pre-Processing**: Compares newly fetched files against a Google Sheet of historically processed files.
3. **ETL & Vectorization**: Unprocessed documents are loaded, split, and embedded into Pinecone.
4. **Chat Interface**: A webhook-based chat trigger accepts user queries. The n8n AI Agent interprets the query, searches Pinecone for the most relevant Apple Q1 data slices, and generates a factual, concise response using DeepSeek.

## 🛠️ Prerequisites

To deploy this workflow, ensure you have the following credentials configured in your n8n instance:
- **Google Drive OAuth2 API**
- **Google Sheets OAuth2 API**
- **Pinecone API**
- **Ollama API** (running `nomic-embed-text:latest` and `deepseek-v3.1:671b-cloud` or similar models)

## 📦 Deployment

1. Download the `RAG_chatbot.json` workflow file.
2. Open your n8n workspace, click **Add Workflow**, and select **Import from File**.
3. Re-authenticate or remap your specific credentials for Google Workspace, Pinecone, and Ollama.
4. Update the Google Drive Folder IDs and Google Sheets Document IDs to match your personal workspace.
5. Activate the workflow and test via the chat interface!

## 📜 License
Distributed under the MIT License. See `LICENSE` for more information.

---
*Architected and automated by an AI Automation Engineer.*
