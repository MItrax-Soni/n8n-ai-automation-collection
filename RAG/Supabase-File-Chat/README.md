# Supabase File Chat Agent

![Status](https://img.shields.io/badge/Status-Production%20Ready-brightgreen)
![n8n](https://img.shields.io/badge/n8n-Workflow-FF6D5A?logo=n8n&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-blue)

A retrieval-augmented generation (RAG) system that ingests documents from Google Drive, parses them using LlamaIndex, converts content into vector embeddings, and stores them in Supabase for semantic search. Users can then query the document collection through an AI agent that retrieves relevant context and generates accurate, source-grounded responses.

---

## Features

- Google Drive document ingestion pipeline
- LlamaIndex document parsing with format detection
- Supabase vector store for persistent embeddings
- Retry loop for reliable document processing
- AI agent with vector store retrieval for Q&A

---

## Use Cases

- Companies building internal knowledge bases from shared drives
- Teams enabling AI search over document repositories
- Customer support systems grounded in product documentation
- Research teams creating searchable paper collections

---

## Workflow Overview

The ingestion pipeline fetches files from Google Drive and sends them to LlamaIndex for parsing. A verification loop checks whether parsing succeeded — retrying on failure. Successfully parsed documents are vectorized and stored in Supabase's vector store. The query pipeline uses an AI agent connected to the Supabase vector store as a retrieval tool, enabling users to ask natural language questions and receive answers grounded in the stored documents.

---

## Workflow Architecture

```mermaid
flowchart TB
    subgraph Ingestion
        A[Google Drive] --> B[LlamaIndex Parser]
        B --> C{Parsed?}
        C -->|No| B
        C -->|Yes| D[Supabase Vector Store]
    end
    subgraph Query
        E[User Question] --> F[AI Agent]
        F --> G[Vector Retrieval]
        G --> D
        G --> H[Generate Response]
    end
```

---

## Tech Stack

`n8n` `LlamaIndex` `Supabase` `Google Drive` `OpenAI`

---

## APIs Used

| API | Purpose |
|-----|---------|
| LlamaIndex API | Document parsing and chunking |
| Supabase API | Vector storage and retrieval |
| Google Drive API | Document source |
| OpenAI API | Embeddings and response generation |

---

## Required Credentials

- `Supabase URL and API Key`
- `OpenAI API Key`
- `Google Drive OAuth2`
- `LlamaIndex API Key`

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

- `Supabase project URL`
- `Vector table name`
- `Google Drive folder ID`
- `Chunk size and overlap`
- `Embedding model selection`

---

## Example Input

```
User: What are the key benefits mentioned in the product brochure?
```

---

## Example Output

```
🔍 Retrieved 4 relevant chunks from Supabase
📄 Sources: product_brochure_2025.pdf (pages 3, 7, 12)

💬 Response: The product brochure highlights three key benefits:
1. 60% reduction in manual data entry time
2. Real-time analytics dashboard with customizable KPIs
3. Seamless integration with existing CRM systems...
```

---

## Status

🟢 Production Ready

---

## Future Improvements

- Add incremental ingestion for new/updated files only
- Support multiple file formats (DOCX, PPTX, CSV)
- Implement source citation with page numbers
- Add user access control for document-level permissions
- Build a web UI for document management and querying

---

## License

This workflow is released under the [MIT License](../../LICENSE).
