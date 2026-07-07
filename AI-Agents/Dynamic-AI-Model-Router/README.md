# Dynamic AI Model Router

![Status](https://img.shields.io/badge/Status-Inactive-red)
![n8n](https://img.shields.io/badge/n8n-Workflow-FF6D5A?logo=n8n&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-blue)

An intelligent query routing system that analyzes incoming user prompts, classifies their complexity and domain, and dynamically selects the most cost-effective and performant AI model from the OpenRouter catalog. This meta-orchestration layer optimizes both response quality and API expenditure by matching query requirements to model capabilities in real time.

---

## Features

- Automatic query complexity and domain classification
- Dynamic model selection from OpenRouter's catalog
- Cost-optimized routing based on query requirements
- Structured output parsing for consistent responses
- Fallback model configuration for reliability

---

## Use Cases

- AI platforms optimizing inference costs across model tiers
- Multi-model chatbots selecting the best model per query
- Enterprises reducing LLM spend without sacrificing quality
- Development teams A/B testing model performance

---

## Workflow Overview

A chat trigger receives the user's query, which is first analyzed by a classification agent to determine its complexity, domain, and requirements. Based on the classification output, a routing agent selects the optimal model from OpenRouter's available options — factoring in cost, latency, and capability. The selected model processes the original query, and the structured response is returned to the user through the chat interface.

---

## Workflow Architecture

```mermaid
flowchart LR
    A[Chat Trigger] --> B[Query Classifier]
    B --> C{Route Decision}
    C -->|Simple| D[Lightweight Model]
    C -->|Complex| E[Advanced Model]
    C -->|Creative| F[Creative Model]
    D --> G[Response]
    E --> G
    F --> G
```

---

## Tech Stack

`n8n` `OpenAI` `OpenRouter`

---

## APIs Used

| API | Purpose |
|-----|---------|
| OpenRouter API | Multi-model inference routing |
| OpenAI API | Query classification and analysis |

---

## Required Credentials

- `OpenRouter API Key`
- `OpenAI API Key`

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

- `Model preference mappings`
- `Cost threshold settings`
- `Fallback model ID`
- `Classification prompt`

---

## Example Input

```
User: What is the capital of France?
```

---

## Example Output

```
🔀 Query classified: Simple factual (confidence: 0.95)
🤖 Model selected: meta-llama/llama-3-8b (cost: $0.0001)
💬 Response: The capital of France is Paris.
```

---

## Status

🔴 Inactive

---

## Future Improvements

- Add response quality feedback loop for routing optimization
- Implement token budget management per user session
- Add model performance benchmarking dashboard
- Support streaming responses for faster perceived latency
- Integrate usage analytics and cost reporting

---

## License

This workflow is released under the [MIT License](../../LICENSE).
