# MongoDB PDF RAG Pipeline

![Status](https://img.shields.io/badge/Status-Production%20Ready-brightgreen)
![n8n](https://img.shields.io/badge/n8n-Workflow-FF6D5A?logo=n8n&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-blue)

A document ingestion pipeline that processes uploaded PDF files, splits them into manageable chunks, generates embeddings using Google Gemini, and stores the vectorized documents in MongoDB Atlas — building a searchable knowledge base ready for retrieval-augmented generation queries.

---

## Features

- Form-based PDF document upload
- Recursive character text splitting for optimal chunking
- Google Gemini embedding generation
- MongoDB Atlas vector store integration
- Automated metadata tagging and document tracking

---

## Use Cases

- Organizations building searchable document archives
- Research teams indexing paper collections for AI querying
- Legal departments making contract libraries searchable
- Knowledge management teams digitizing PDF repositories

---

## Workflow Overview

The workflow provides a web form for PDF file uploads. Uploaded files are extracted and processed through a text extraction node. The extracted content is split into chunks using a recursive character text splitter, then each chunk is embedded using Google Gemini's embedding model. The embeddings, along with the original text and metadata, are stored in a MongoDB Atlas vector store — making the documents searchable through semantic similarity queries.

---

## Workflow Architecture

```mermaid
flowchart LR
    A[Form: Upload PDF] --> B[Extract Text]
    B --> C[Recursive Text Splitter]
    C --> D[Google Gemini Embeddings]
    D --> E[MongoDB Atlas Vector Store]
```

---

## Tech Stack

`n8n` `Google Gemini` `MongoDB Atlas`

---

## APIs Used

| API | Purpose |
|-----|---------|
| Google Gemini API | Embedding generation |
| MongoDB Atlas API | Vector storage |

---

## Required Credentials

- `Google Gemini API Key`
- `MongoDB Atlas Connection String`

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

- `MongoDB database and collection name`
- `Vector index configuration`
- `Chunk size and overlap`
- `Embedding model name`

---

## Example Input

```
Uploaded: company_policy_handbook.pdf (45 pages)
```

---

## Example Output

```
📄 PDF processed: company_policy_handbook.pdf
📝 Text extracted: 28,450 characters
✂️ Chunks created: 142
🧬 Embeddings generated: 142 vectors (768 dimensions)
💾 Stored in MongoDB Atlas: policy_docs.vectors
✅ Document ready for RAG queries
```

---

## Status

🟢 Production Ready

---

## Future Improvements

- Add OCR support for scanned PDF documents
- Implement batch upload for multiple files
- Support additional formats (DOCX, PPTX, TXT)
- Add document versioning and update detection
- Build a companion query workflow with chat interface

---

## License

This workflow is released under the [MIT License](../../LICENSE).
