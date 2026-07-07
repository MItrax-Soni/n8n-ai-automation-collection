# MongoDB RAG Chatbot

![Status](https://img.shields.io/badge/Status-Production%20Ready-brightgreen)
![n8n](https://img.shields.io/badge/n8n-Workflow-FF6D5A?logo=n8n&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-blue)

A retrieval-augmented generation (RAG) chatbot that uses MongoDB Atlas as a vector store for document embeddings, enabling contextual question-answering over custom knowledge bases. The system processes user queries, retrieves semantically relevant document chunks from MongoDB, and generates accurate responses grounded in the stored knowledge.

---

## Features

- MongoDB Atlas vector store for document embeddings
- Semantic search with OpenAI embeddings
- Retrieval-augmented generation for grounded responses
- Webhook-based API interface for integration
- Groq LLM support for fast inference

---

## Use Cases

- Companies building internal knowledge base chatbots
- Customer support systems grounded in product documentation
- Research teams querying large document collections
- SaaS platforms adding AI-powered help features

---

## Workflow Overview

The workflow exposes a webhook endpoint that receives user queries. The incoming question is embedded using OpenAI's embedding model and used to perform a vector similarity search against the MongoDB Atlas vector store. The most relevant document chunks are retrieved and passed alongside the original query to a Groq-powered LLM, which generates a contextually accurate response. The answer is returned through the webhook response.

---

## Workflow Architecture

```mermaid
flowchart LR
    A[Webhook Query] --> B[OpenAI Embeddings]
    B --> C[MongoDB Vector Search]
    C --> D[Retrieve Top Chunks]
    D --> E[Groq LLM]
    E --> F[Generated Response]
    F --> G[Webhook Response]
```

---

## Tech Stack

`n8n` `MongoDB Atlas` `OpenAI Embeddings` `Groq`

---

## APIs Used

| API | Purpose |
|-----|---------|
| MongoDB Atlas API | Vector store and document retrieval |
| OpenAI Embeddings API | Query and document vectorization |
| Groq API | Fast LLM inference for response generation |

---

## Required Credentials

- `MongoDB Atlas Connection String`
- `OpenAI API Key`
- `Groq API Key`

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
- `Vector index name`
- `Embedding dimensions`
- `Number of results to retrieve (top-k)`

---

## Example Input

```json
{
  "query": "What is the return policy for electronics?"
}
```

---

## Example Output

```json
{
  "answer": "Electronics purchased within the last 30 days can be returned for a full refund, provided they are in original packaging with all accessories. Items showing signs of damage are eligible for exchange only.",
  "sources": ["return_policy.pdf", "electronics_faq.md"]
}
```

---

## Status

🟢 Production Ready

---

## Future Improvements

- Add conversation history for multi-turn interactions
- Implement document ingestion pipeline within the same workflow
- Add source citation with page/section references
- Support multiple knowledge base collections
- Implement response confidence scoring

---

## License

This workflow is released under the [MIT License](../../LICENSE).
