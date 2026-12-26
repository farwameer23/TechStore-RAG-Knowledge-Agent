# TechStore – Grounded RAG Knowledge Agent

An AI-powered customer support agent built with n8n, OpenAI, and Supabase using Retrieval-Augmented Generation (RAG).

## Project Overview

TechStore is a document-based AI customer support solution that answers customer questions using information retrieved from a structured knowledge base.

The system processes PDF documents, generates embeddings, stores them in Supabase Vector Store, and retrieves relevant information to generate grounded responses.

It also includes Gmail integration for human support handover.

## Key Features

- PDF-based knowledge ingestion.
- Semantic search using vector embeddings.
- AI-powered customer support.
- Product and FAQ information retrieval.
- Grounded responses to reduce AI hallucinations.
- Handling of unavailable product queries.
- Gmail integration for human support handover.

## Technologies Used

- n8n – Workflow automation and AI agent development.
- OpenAI – Chat model and text-embedding-3-small.
- Supabase – Vector database.
- Gmail – Human support email integration.
- Microsoft Word – Project documentation.

## Project Architecture

### 1. Knowledge Base Ingestion

PDF Documents → Document Processing → OpenAI Embeddings → Supabase Vector Store

### 2. Customer Support Agent

Customer Query → Chat Trigger → AI Agent → Supabase Retrieval → Grounded Response

### 3. Human Handover

AI Agent → Gmail Tool → Human Support Email

## Project Structure

```text
TechStore-RAG-Knowledge-Agent/
│
├── README.md
├── Documentation/
├── Workflows/
│   ├── knowledge-base-ingestion.json
│   └── customer-support-agent.json
├── Screenshots/
└── Resources/
```

## Testing

The project was tested for:

- Product information retrieval.
- Unavailable product handling.
- Grounded responses using the knowledge base.
- Human support handover through Gmail.

## Documentation

Detailed project documentation, including architecture, testing, screenshots, challenges, and future improvements, is available in the Documentation folder.

## Future Improvements

- Website chatbot integration.
- Advanced order tracking.
- Multilingual customer support.
- Support ticket management.
- Cloud deployment.

## Developer

**Farwa Meer**

BS Information Technology Student

Interested in AI Agents, RAG Systems, and AI Automation.

---

*This project was developed as a practical portfolio project to demonstrate RAG-based AI agent development and workflow automation.*