<div align="center">

# 🤖 n8n AI Automation Collection

### Production-Ready Workflow Templates for Business Automation

![Workflows](https://img.shields.io/badge/Workflows-50-FF6D5A?style=for-the-badge&logo=n8n&logoColor=white)
![Categories](https://img.shields.io/badge/Categories-10-4A90D9?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Active-brightgreen?style=for-the-badge)
![Last Updated](https://img.shields.io/badge/Updated-July%202025-blue?style=for-the-badge)

A curated library of **50 production-ready n8n workflows** spanning AI agents, lead generation, marketing automation, voice AI, RAG systems, and more. Each workflow includes comprehensive documentation, architecture diagrams, and step-by-step setup instructions.

[Explore Workflows](#-categories) · [Quick Start](#-quick-start) · [Contributing](CONTRIBUTING.md)

</div>

---

## 📊 Repository Statistics

| Metric | Count |
|--------|-------|
| Total Workflows | **50** |
| Production Ready | **44** |
| In Development | **5** |
| Categories | **10** |
| Unique APIs Integrated | **62** |
| Technologies Used | **66** |

---

## 📁 Categories

| Category | Workflows | Description |
|----------|-----------|-------------|
| [AI-Agents](./AI-Agents) | 10 | Intelligent agents for task automation, email management, and data analysis |
| [Lead-Generation](./Lead-Generation) | 7 | Automated lead sourcing, scraping, and outreach campaigns |
| [Marketing](./Marketing) | 4 | Content creation, social media publishing, and channel management |
| [CRM](./CRM) | 3 | Customer relationship management and email campaign tools |
| [Productivity](./Productivity) | 4 | Document generation, task management, and content production |
| [Voice-AI](./Voice-AI) | 3 | Voice-based scheduling and calendar management agents |
| [RAG](./RAG) | 4 | Retrieval-augmented generation systems and document Q&A |
| [MCP](./MCP) | 2 | Model Context Protocol integrations for multi-tool AI agents |
| [Utilities](./Utilities) | 9 | Monitoring, logging, surveys, and operational support tools |
| [Integrations](./Integrations) | 4 | Platform detection, web scraping, and cross-service connectors |

---

## ⭐ Featured Workflows


### [Lead Generation Research Pipeline](./Lead-Generation/Lead-Gen-Research-Pipeline)
A comprehensive three-part lead generation system that combines conversational AI intake, automated web scraping, and deep prospect research into a unified pipeline. Users interact with a Telegram-bas...

### [Social Media Publishing Factory](./Marketing/Social-Media-Publishing-Factory)
A fully automated AI-powered content factory that generates platform-specific social media posts for Twitter, Instagram, Facebook, LinkedIn, Threads, and YouTube Shorts. The system uses a Router Agent...

### [Retell Voice Scheduling Agent](./Voice-AI/Retell-Voice-Agent)
A voice-powered appointment scheduling system split into two specialized workflows — availability checking and appointment booking — using Retell's conversational voice AI. The separation ensures user...

### [Customer Support Assistant](./RAG/Customer-Support-Assistant)
A website-aware customer support system that scrapes and indexes entire websites using Crawlbase, stores the content in a Pinecone vector database, and enables users to query the website's information...

### [IT Operations SlackBot](./Utilities/IT-Ops-SlackBot)
A comprehensive IT operations assistant integrated into Slack that combines AI-powered responses with Confluence knowledge base retrieval. The bot handles webhook verification, filters bot messages to...


---

## 🗂️ Folder Structure

```
n8n-ai-automation-collection/
├── README.md
├── LICENSE
├── CONTRIBUTING.md
├── CODE_OF_CONDUCT.md
├── SECURITY.md
├── CHANGELOG.md
├── .gitignore
├── .github/
│   ├── ISSUE_TEMPLATE.md
│   └── PULL_REQUEST_TEMPLATE.md
│
├── AI-Agents/
│   ├── Client-Consultation-CoPilot/
│   ├── Client-Onboarding-Agent/
│   ├── Dynamic-AI-Model-Router/
│   ├── Gmail-Labeling-Agent/
│   ├── AI-Assistant-Google-Tasks/
│   ├── Airtable-Data-Analyst/
│   ├── Expense-Tracker-Agent/
│   ├── Gmail-AI-Auto-Responder/
│   ├── Flowise-Website-Chatbot/
│   └── MongoDB-RAG-Chatbot/
│
├── Lead-Generation/
│   ├── Lead-Gen-Research-Pipeline/
│   ├── LinkedIn-Job-Candidate-Scraper/
│   ├── LinkedIn-Aimfox-Campaign/
│   ├── Google-Maps-Lead-Generator/
│   ├── Google-Maps-Email-Scraper/
│   ├── Social-Media-Link-Finder/
│   └── Cold-Email-Automation/
│
├── Marketing/
│   ├── LinkedIn-Content-Creator/
│   ├── YouTube-Content-Repurposer/
│   ├── YouTube-Channel-Automator/
│   └── Social-Media-Publishing-Factory/
│
├── CRM/
│   ├── Instantly-Custom-Variables/
│   ├── Instantly-Campaign-Leads/
│   └── Personalized-Outreach-Emails/
│
├── Productivity/
│   ├── Invoice-Generator/
│   ├── Proposal-Generator/
│   ├── Jira-Task-Reminders/
│   └── AI-Content-Generator-From-Forms/
│
├── Voice-AI/
│   ├── Retell-Voice-Agent/
│   ├── ElevenLabs-Voice-Agent/
│   └── Elevenlabs-MCP-Calendar/
│
├── RAG/
│   ├── Supabase-File-Chat/
│   ├── WhatsApp-Telegram-Chatbot/
│   ├── Customer-Support-Assistant/
│   └── MongoDB-PDF-RAG-Pipeline/
│
├── MCP/
│   ├── MCP-Telegram-Research/
│   └── MCP-Email-Scraper/
│
├── Utilities/
│   ├── Slack-Summarize-Bot/
│   ├── News-Agent/
│   ├── IT-Ops-SlackBot/
│   ├── Instagram-Reel-Transcriber/
│   ├── Error-Logger/
│   ├── Landing-Page-Analyzer/
│   ├── Product-Satisfaction-Survey/
│   ├── File-Change-Monitor/
│   └── Exponential-Backoff-Handler/
│
├── Integrations/
│   ├── Job-Scraper-MongoDB/
│   ├── AI-Web-Scraper/
│   ├── SSL-Certificate-Monitor/
│   └── Kajabi-Platform-Detector/
│
```

---

## 🛠️ Technologies Used

![Aimfox](https://img.shields.io/badge/Aimfox-3B82F6?style=flat-square&logoColor=white) ![Airtable](https://img.shields.io/badge/Airtable-18BFFF?style=flat-square&logoColor=white) ![Apify](https://img.shields.io/badge/Apify-00C7B7?style=flat-square&logoColor=white) ![Apollo](https://img.shields.io/badge/Apollo-6366F1?style=flat-square&logoColor=white) ![Calendly](https://img.shields.io/badge/Calendly-006BFF?style=flat-square&logoColor=white) ![Confluence](https://img.shields.io/badge/Confluence-0052CC?style=flat-square&logoColor=white) ![Crawlbase](https://img.shields.io/badge/Crawlbase-2563EB?style=flat-square&logoColor=white) ![DeepSeek](https://img.shields.io/badge/DeepSeek-4F46E5?style=flat-square&logoColor=white) ![Discord](https://img.shields.io/badge/Discord-5865F2?style=flat-square&logoColor=white) ![ElevenLabs](https://img.shields.io/badge/ElevenLabs-000000?style=flat-square&logoColor=white) ![Facebook Graph API](https://img.shields.io/badge/Facebook%20Graph%20API-1877F2?style=flat-square&logoColor=white) ![Firecrawl](https://img.shields.io/badge/Firecrawl-FF6B35?style=flat-square&logoColor=white) ![Flowise](https://img.shields.io/badge/Flowise-6366F1?style=flat-square&logoColor=white) ![GPT-4o](https://img.shields.io/badge/GPT--4o-412991?style=flat-square&logoColor=white) ![Gmail](https://img.shields.io/badge/Gmail-EA4335?style=flat-square&logoColor=white) ![GoHighLevel](https://img.shields.io/badge/GoHighLevel-0EA5E9?style=flat-square&logoColor=white) ![Google Calendar](https://img.shields.io/badge/Google%20Calendar-4285F4?style=flat-square&logoColor=white) ![Google Docs](https://img.shields.io/badge/Google%20Docs-4285F4?style=flat-square&logoColor=white) ![Google Drive](https://img.shields.io/badge/Google%20Drive-4285F4?style=flat-square&logoColor=white) ![Google Gemini](https://img.shields.io/badge/Google%20Gemini-8E75B2?style=flat-square&logoColor=white) ![Google Maps](https://img.shields.io/badge/Google%20Maps-4285F4?style=flat-square&logoColor=white) ![Google Sheets](https://img.shields.io/badge/Google%20Sheets-34A853?style=flat-square&logoColor=white) ![Google Slides](https://img.shields.io/badge/Google%20Slides-FBBC04?style=flat-square&logoColor=white) ![Google Tasks](https://img.shields.io/badge/Google%20Tasks-4285F4?style=flat-square&logoColor=white) ![Groq](https://img.shields.io/badge/Groq-F55036?style=flat-square&logoColor=white) ![Hugging Face](https://img.shields.io/badge/Hugging%20Face-FFD21E?style=flat-square&logoColor=white) ![Instantly](https://img.shields.io/badge/Instantly-3B82F6?style=flat-square&logoColor=white) ![Jira](https://img.shields.io/badge/Jira-0052CC?style=flat-square&logoColor=white) ![LinkedIn API](https://img.shields.io/badge/LinkedIn%20API-0A66C2?style=flat-square&logoColor=white) ![LlamaIndex](https://img.shields.io/badge/LlamaIndex-7C3AED?style=flat-square&logoColor=white) ![MCP (Model Context Protocol)](https://img.shields.io/badge/MCP%20(Model%20Context%20Protocol)-7C3AED?style=flat-square&logoColor=white) ![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logoColor=white) ![MongoDB Atlas](https://img.shields.io/badge/MongoDB%20Atlas-47A248?style=flat-square&logoColor=white) ![Notion](https://img.shields.io/badge/Notion-000000?style=flat-square&logoColor=white) ![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=flat-square&logoColor=white) ![OpenAI Embeddings](https://img.shields.io/badge/OpenAI%20Embeddings-412991?style=flat-square&logoColor=white) ![OpenAI GPT-4o-Mini](https://img.shields.io/badge/OpenAI%20GPT--4o--Mini-412991?style=flat-square&logoColor=white) ![OpenAI Whisper](https://img.shields.io/badge/OpenAI%20Whisper-412991?style=flat-square&logoColor=white) ![OpenRouter](https://img.shields.io/badge/OpenRouter-6366F1?style=flat-square&logoColor=white) ![Paperform](https://img.shields.io/badge/Paperform-6366F1?style=flat-square&logoColor=white) ![Perplexity AI](https://img.shields.io/badge/Perplexity%20AI-1E40AF?style=flat-square&logoColor=white) ![Pinecone](https://img.shields.io/badge/Pinecone-000000?style=flat-square&logoColor=white) ![Pollinations](https://img.shields.io/badge/Pollinations-10B981?style=flat-square&logoColor=white) ![RSS Feeds](https://img.shields.io/badge/RSS%20Feeds-FFA500?style=flat-square&logoColor=white) ![RapidAPI](https://img.shields.io/badge/RapidAPI-0055DA?style=flat-square&logoColor=white) ![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logoColor=white) ![Relevance AI](https://img.shields.io/badge/Relevance%20AI-7C3AED?style=flat-square&logoColor=white) ![Retell AI](https://img.shields.io/badge/Retell%20AI-7C3AED?style=flat-square&logoColor=white) ![SIGNL4](https://img.shields.io/badge/SIGNL4-0066CC?style=flat-square&logoColor=white) ![SMTP](https://img.shields.io/badge/SMTP-888888?style=flat-square&logoColor=white) ![ScraperAPI](https://img.shields.io/badge/ScraperAPI-6366F1?style=flat-square&logoColor=white) ![Search1](https://img.shields.io/badge/Search1-555555?style=flat-square&logoColor=white) ![SerpAPI](https://img.shields.io/badge/SerpAPI-3ECF8E?style=flat-square&logoColor=white) ![Slack](https://img.shields.io/badge/Slack-4A154B?style=flat-square&logoColor=white) ![SmartLead](https://img.shields.io/badge/SmartLead-10B981?style=flat-square&logoColor=white) ![Stripe](https://img.shields.io/badge/Stripe-635BFF?style=flat-square&logoColor=white) ![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=flat-square&logoColor=white) ![Tavily](https://img.shields.io/badge/Tavily-6366F1?style=flat-square&logoColor=white) ![Telegram](https://img.shields.io/badge/Telegram-26A5E4?style=flat-square&logoColor=white) ![Twitter API](https://img.shields.io/badge/Twitter%20API-1DA1F2?style=flat-square&logoColor=white) ![WhatsApp Business API](https://img.shields.io/badge/WhatsApp%20Business%20API-25D366?style=flat-square&logoColor=white) ![YouTube API](https://img.shields.io/badge/YouTube%20API-FF0000?style=flat-square&logoColor=white) ![Zoom](https://img.shields.io/badge/Zoom-2D8CFF?style=flat-square&logoColor=white) ![imgbb](https://img.shields.io/badge/imgbb-00B5AD?style=flat-square&logoColor=white) ![n8n](https://img.shields.io/badge/n8n-FF6D5A?style=flat-square&logoColor=white) ![uProc](https://img.shields.io/badge/uProc-0EA5E9?style=flat-square&logoColor=white) 

---

## 🤖 AI Models Used

| Model | Provider | Use Cases |
|-------|----------|-----------|
| GPT-4o | OpenAI | Complex reasoning, content generation, analysis |
| GPT-4o-Mini | OpenAI | Classification, extraction, lightweight tasks |
| Whisper | OpenAI | Audio transcription and speech-to-text |
| DeepSeek | DeepSeek | Cost-effective agent reasoning |
| Groq (LLaMA) | Groq | Fast inference for RAG systems |
| Google Gemini | Google | Embedding generation |

---

## 🔌 APIs Integrated

This collection integrates with **62+ APIs** across categories:

| API | API | API |
|-----|-----|-----|
| Aimfox API | Airtable / Notion API | Airtable API |
| Apify API | Apollo API | Calendly API |
| Confluence API | Crawlbase API | DeepSeek API |
| Discord API | ElevenLabs Conversational API | Facebook Graph API |
| Firecrawl API | Flowise API | Gmail API |
| GoHighLevel API | Google Calendar API | Google Docs API |
| Google Drive API | Google Gemini API | Google Sheets API |
| Google Slides API | Google Tasks API | Groq API |
| Hugging Face MCP | Instantly API | Jira API |
| LinkedIn API | LlamaIndex API | MCP Protocol |
| MongoDB API | MongoDB Atlas API | OpenAI API |
| OpenAI Embeddings API | OpenAI GPT-4o API | OpenAI Whisper API |
| OpenRouter API | Paperform API | Perplexity AI API |
| Pinecone API | Pollinations API | RSS Feeds |
| Redis | Relevance AI API | Retell Voice API |
| SIGNL4 API | SMTP | ScraperAPI |
| Search1 MCP | SerpAPI | Slack API |
| SmartLead API | Stripe API | Supabase API |
| Tavily API | Tavily MCP | Telegram Bot API |
| Twitter API | WhatsApp Business API | YouTube Data API |
| imgbb API | uProc API | |


---

## 🚀 Quick Start

### Prerequisites

- [n8n](https://n8n.io/) instance (self-hosted or cloud)
- API keys for the services used by your chosen workflows
- Node.js 18+ (for self-hosted n8n)

### Import a Workflow

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/n8n-ai-automation-collection.git
   ```

2. **Navigate to the workflow folder**
   ```bash
   cd n8n-ai-automation-collection/AI-Agents/Gmail-Labeling-Agent
   ```

3. **Import into n8n**
   - Open your n8n instance
   - Go to **Workflows** → **Import from File**
   - Select the `workflow.json` file
   - Configure the required credentials
   - Activate the workflow

### Import via n8n CLI

```bash
n8n import:workflow --input=workflow.json
```

---

## 🔐 Environment Variables & Credentials

Each workflow documents its specific credential requirements. Below is the master list:

| Credential | Notes |
|------------|-------|
| `Aimfox API Key` | Required by select workflows |
| `Airtable / Notion API Key` | Required by select workflows |
| `Airtable API Key` | Required by select workflows |
| `Apify API Token` | Required by select workflows |
| `Calendly API Key` | Required by select workflows |
| `Confluence API Token` | Required by select workflows |
| `Crawlbase API Key` | Required by select workflows |
| `DeepSeek API Key` | Required by select workflows |
| `Discord Bot Token` | Required by select workflows |
| `ElevenLabs API Key` | Required by select workflows |
| `Facebook Page Access Token (optional)` | Required by select workflows |
| `Firecrawl API Key` | Required by select workflows |
| `Flowise API Endpoint URL` | Required by select workflows |
| `Flowise API Key (if enabled)` | Required by select workflows |
| `Gmail OAuth2` | Required by select workflows |
| `GoHighLevel API Key` | Required by select workflows |
| `GoHighLevel API Key (optional)` | Required by select workflows |
| `Google Calendar OAuth2` | Required by select workflows |
| `Google Drive OAuth2` | Required by select workflows |
| `Google Gemini API Key` | Required by select workflows |
| `Google OAuth2` | Required by select workflows |
| `Google Sheets OAuth2` | Required by select workflows |
| `Groq API Key` | Required by select workflows |
| `Instantly API Key` | Required by select workflows |
| `Jira API Token` | Required by select workflows |
| `LinkedIn OAuth2 (optional)` | Required by select workflows |
| `LlamaIndex API Key` | Required by select workflows |
| `MCP server configurations` | Required by select workflows |
| `MongoDB Atlas Connection String` | Required by select workflows |
| `MongoDB Connection String` | Required by select workflows |
| `OpenAI API Key` | Required by select workflows |
| `OpenRouter API Key` | Required by select workflows |
| `Pinecone API Key` | Required by select workflows |
| `Redis connection credentials` | Required by select workflows |
| `Relevance AI API Key` | Required by select workflows |
| `Retell API Key` | Required by select workflows |
| `SIGNL4 API Key` | Required by select workflows |
| `SMTP credentials for each sending account (up to 10)` | Required by select workflows |
| `ScraperAPI Key` | Required by select workflows |
| `SerpAPI Key` | Required by select workflows |
| `Slack Bot Token` | Required by select workflows |
| `Slack OAuth2` | Required by select workflows |
| `Slack OAuth2 (Bot Token)` | Required by select workflows |
| `SmartLead API Key` | Required by select workflows |
| `Stripe API Key` | Required by select workflows |
| `Supabase URL and API Key` | Required by select workflows |
| `Tavily API Key` | Required by select workflows |
| `Tavily MCP configuration` | Required by select workflows |
| `Telegram Bot Token` | Required by select workflows |
| `Twitter API Keys (optional)` | Required by select workflows |
| `WhatsApp Business API credentials` | Required by select workflows |
| `YouTube API Key / OAuth2` | Required by select workflows |
| `imgbb API Key` | Required by select workflows |
| `uProc API Key` | Required by select workflows |

> **Note:** Never commit API keys to version control. Use n8n's built-in credential management or environment variables.

---

## 📸 Screenshots

Each workflow folder may contain an `assets/` directory with workflow screenshots and architecture diagrams. Refer to individual workflow READMEs for visual references.

---

## 🤝 Contributing

Contributions are welcome! Please read our [Contributing Guidelines](CONTRIBUTING.md) and [Code of Conduct](CODE_OF_CONDUCT.md) before submitting.

---

## 📄 License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.

---

## 📬 Contact

- **GitHub Issues:** [Open an Issue](../../issues)
- **Discussions:** [Join the Discussion](../../discussions)

---

<div align="center">

**Built with ❤️ using [n8n](https://n8n.io/)**

</div>
