# AI Content Generator from Forms

![Status](https://img.shields.io/badge/Status-Production%20Ready-brightgreen)
![n8n](https://img.shields.io/badge/n8n-Workflow-FF6D5A?logo=n8n&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-blue)

A structured content production pipeline that accepts specifications through a web form (title, word count, keywords, requirements), generates a detailed outline using GPT-4o-Mini, writes individual sections iteratively, assembles the complete article, and saves both outline and final content to Google Drive — with links tracked in Google Sheets for project management.

---

## Features

- Web form intake for content specifications
- AI-generated detailed content outline
- Section-by-section iterative content writing
- Automatic content assembly and formatting
- Google Drive storage with Sheets-based tracking

---

## Use Cases

- Content teams producing articles at scale
- Marketing departments generating blog posts from briefs
- Agencies fulfilling client content requests systematically
- SEO teams creating keyword-optimized content

---

## Workflow Overview

A form trigger captures content requirements: title, target word count, keywords, and specific instructions. Google Sheets logs the submission and creates variable sets. A dedicated Google Drive folder is created for the project. GPT-4o-Mini generates a structured outline, which is uploaded to Drive. The outline is parsed into individual sections, each written separately by AI with consistent tone. All sections are sorted, merged with the introduction, and converted to a final text file uploaded to Drive. Links to both outline and final article are recorded in Google Sheets.

---

## Workflow Architecture

```mermaid
flowchart LR
    A[Form Input] --> B[Google Sheets Log]
    B --> C[Create Drive Folder]
    C --> D[AI: Generate Outline]
    D --> E[Upload Outline]
    E --> F[Parse Sections]
    F --> G[AI: Write Each Section]
    G --> H[Assemble Article]
    H --> I[Upload Final to Drive]
    I --> J[Update Sheet Links]
```

---

## Tech Stack

`n8n` `OpenAI GPT-4o-Mini` `Google Drive` `Google Sheets`

---

## APIs Used

| API | Purpose |
|-----|---------|
| OpenAI API | Outline and section content generation |
| Google Drive API | Folder creation and file storage |
| Google Sheets API | Submission tracking and link management |

---

## Required Credentials

- `OpenAI API Key`
- `Google OAuth2`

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

- `Google Drive root folder ID`
- `Google Sheet ID`
- `Default content tone/style`
- `Section writing prompt template`

---

## Example Input

```json
{
  "title": "Complete Guide to n8n Workflow Automation",
  "word_count": 2000,
  "keywords": ["n8n", "workflow automation", "AI agents"],
  "requirements": "Include practical examples and code snippets"
}
```

---

## Example Output

```
📋 Content project created:
   📁 Drive folder: "Complete Guide to n8n..."
   📝 Outline: 8 sections generated
   ✍️ Sections written: 8/8
   📄 Final article: 2,150 words
   💾 Files saved:
      - outline.txt (Drive)
      - final_article.txt (Drive)
   📊 Links updated in Google Sheets
```

---

## Status

🟢 Production Ready

---

## Future Improvements

- Add SEO score analysis for generated content
- Support multiple output formats (Markdown, HTML, DOCX)
- Implement style guide enforcement via custom prompts
- Add plagiarism checking before final save
- Build content revision workflow with feedback loops

---

## License

This workflow is released under the [MIT License](../../LICENSE).
