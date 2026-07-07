# Exponential Backoff Error Handler

![Status](https://img.shields.io/badge/Status-Production%20Ready-brightgreen)
![n8n](https://img.shields.io/badge/n8n-Workflow-FF6D5A?logo=n8n&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-blue)

A resilient API error handling utility that implements the exponential backoff retry pattern for Google API calls. When an API request fails, the workflow automatically retries with progressively increasing wait times, up to a configurable maximum number of attempts — preventing temporary failures from breaking production workflows.

---

## Features

- Exponential backoff retry logic
- Configurable maximum retry attempts
- Progressive wait time calculation
- Google Sheets integration for live API data
- Graceful error reporting after max retries

---

## Use Cases

- Production workflows handling rate-limited APIs
- Systems requiring resilience against temporary outages
- Batch processing jobs with unreliable API dependencies
- Data pipelines needing fault-tolerant API calls

---

## Workflow Overview

The workflow wraps API calls in a retry loop implemented using Split In Batches and Wait nodes. On each API call failure, a code node calculates the next wait time using exponential backoff (2^n seconds). An If node checks whether the maximum retry count has been reached. If retries remain, the workflow waits the calculated interval and retries. If all retries are exhausted, a Stop and Error node reports the failure gracefully.

---

## Workflow Architecture

```mermaid
flowchart LR
    A[API Call] --> B{Success?}
    B -->|Yes| C[Continue]
    B -->|No| D[Calculate Wait Time]
    D --> E{Max Retries?}
    E -->|No| F[Wait 2^n seconds]
    F --> A
    E -->|Yes| G[Stop and Error]
```

---

## Tech Stack

`n8n` `Google Sheets`

---

## APIs Used

| API | Purpose |
|-----|---------|
| Google Sheets API | Example API with rate limiting |

---

## Required Credentials

- `Google Sheets OAuth2`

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

- `Maximum retry attempts`
- `Initial wait time (seconds)`
- `Backoff multiplier`
- `Google Sheet ID for testing`

---

## Example Input

```
API Call: Google Sheets read operation
Scenario: API returns 429 (Rate Limited)
```

---

## Example Output

```
⚠️ Attempt 1: Failed (429 Rate Limited)
   ⏳ Waiting 2 seconds...
⚠️ Attempt 2: Failed (429 Rate Limited)
   ⏳ Waiting 4 seconds...
⚠️ Attempt 3: Failed (429 Rate Limited)
   ⏳ Waiting 8 seconds...
✅ Attempt 4: Success!
   📊 Data retrieved from Google Sheets
```

---

## Status

🟢 Production Ready

---

## Future Improvements

- Add jitter to prevent thundering herd problems
- Support configurable backoff strategies (linear, polynomial)
- Implement circuit breaker pattern for persistent failures
- Add retry analytics and failure pattern detection
- Support webhook notifications on retry exhaustion

---

## License

This workflow is released under the [MIT License](../../LICENSE).
