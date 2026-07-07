# WhatsApp Telegram RAG Chatbot

![Status](https://img.shields.io/badge/Status-Production%20Ready-brightgreen)
![n8n](https://img.shields.io/badge/n8n-Workflow-FF6D5A?logo=n8n&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-blue)

A multi-channel document Q&A chatbot that processes PDF documents into an in-memory vector store and enables users to query the content through both WhatsApp and Telegram. The AI agent retrieves relevant document sections and provides contextual answers, creating a mobile-first knowledge access system.

---

## Features

- Dual-channel support (WhatsApp + Telegram)
- PDF document processing and vectorization
- In-memory vector store with OpenAI embeddings
- Conversational memory for context-aware follow-ups
- Recursive character text splitting for optimal chunks

---

## Use Cases

- Businesses providing product info via WhatsApp/Telegram
- Customer support bots grounded in policy documents
- Internal teams accessing knowledge bases via mobile
- Events/conferences offering document-based Q&A bots

---

## Workflow Overview

The ingestion phase extracts text from uploaded PDF files, splits content using recursive character text splitting, generates OpenAI embeddings, and stores vectors in an in-memory store. The query phase accepts messages from either WhatsApp or Telegram triggers, routes them through an AI agent with buffer memory, and retrieves relevant document chunks from the vector store to generate accurate responses delivered back through the originating channel.

---

## Workflow Architecture

```mermaid
flowchart TB
    subgraph Ingestion
        A[PDF Upload] --> B[Extract Text]
        B --> C[Text Splitter]
        C --> D[OpenAI Embeddings]
        D --> E[In-Memory Vector Store]
    end
    subgraph Query
        F[WhatsApp/Telegram] --> G[AI Agent + Memory]
        G --> H[Vector Store Retrieval]
        H --> E
        H --> I[Generate Response]
        I --> J[Reply to User]
    end
```

---

## Tech Stack

`n8n` `OpenAI` `WhatsApp Business API` `Telegram`

---

## APIs Used

| API | Purpose |
|-----|---------|
| OpenAI API | Embeddings and response generation |
| WhatsApp Business API | WhatsApp messaging |
| Telegram Bot API | Telegram messaging |

---

## Required Credentials

- `OpenAI API Key`
- `WhatsApp Business API credentials`
- `Telegram Bot Token`

---

## Installation

1. Download the `workflow.json` file from this directory
2. Open your n8n instance
3. Navigate to **Workflows** → **Import from File**
4. Select the downloaded JSON file
5. Configure the required credentials (see below)
6. Activate the workflow

---

## Configuration

Before running this workflow, update the following variables:

- `PDF file path`
- `Chunk size and overlap settings`
- `Embedding model`
- `WhatsApp phone number ID`
- `Telegram bot username`

---

## Example Input

```
User (Telegram): What are the check-in hours at the resort?
```

---

## Example Output

```
📄 Retrieved from: resort_brochure.pdf (Section: Guest Policies)

🤖 Check-in is available from 3:00 PM to 11:00 PM daily.
Early check-in may be available upon request, subject to
availability. Please contact the front desk at least 24 hours
in advance for early check-in arrangements.
```

---

## Status

🟢 Production Ready

---

## Future Improvements

- Migrate to persistent vector store (Pinecone, Supabase)
- Add multi-document support with source attribution
- Implement conversation analytics and FAQ extraction
- Support image and audio responses
- Add admin panel for document management

---

## License

This workflow is released under the [MIT License](../../LICENSE).
