# 🤖 AI Customer Support Email Agent

An AI-powered customer support automation built with **n8n**, **Google Gemini**, **Gmail**, and **Google Sheets** that automatically classifies incoming emails, retrieves relevant FAQ information, generates professional responses, and replies to customers without manual intervention.

The workflow helps businesses reduce response times while maintaining accurate and professional customer communication.

---

## ✨ Features

- 📥 Automatically monitors incoming Gmail messages
- 🧠 AI-powered email classification
- 🏷️ Detects Customer Support emails
- 🚫 Ignores newsletters, spam, and promotional emails
- 📚 Retrieves answers from a Google Sheets FAQ knowledge base
- 💬 Generates professional customer support responses using Google Gemini
- 📧 Automatically sends email replies
- 🤝 Escalates unknown or sensitive issues appropriately
- ⚡ Fully automated workflow built in n8n

---

## 🛠 Tech Stack

- n8n
- Google Gemini
- Gmail API
- Google Sheets API
- AI Agents
- Prompt Engineering
- Workflow Automation

---

## Workflow Architecture

```

Incoming Gmail
│
▼
Gmail Trigger
│
▼
AI Text Classifier
│
├── Customer Support
│ │
│ ▼
│ AI Agent
│ │
│ ▼
│ FAQ Lookup (Google Sheets)
│ │
│ ▼
│ AI Response Generation
│ │
│ ▼
│ Gmail Reply
│
└── Others
│
▼
Ignore Email

```

---

## How It Works

1. Monitors incoming Gmail messages.
2. AI classifies emails into:
   - Customer Support
   - Others
3. Non-support emails are ignored.
4. Customer support emails are sent to the AI agent.
5. The AI searches the FAQ knowledge base stored in Google Sheets.
6. If the answer exists, the AI uses it.
7. If not, the AI generates a professional response using customer support best practices.
8. The reply is automatically sent back to the customer.

---

## AI Capabilities

- Email Classification
- FAQ Retrieval
- Response Generation
- Context-Aware Replies
- Human-like Professional Communication

---

## Example Use Cases

- Product Questions
- Order Issues
- Billing Questions
- Refund Requests
- Login Problems
- Technical Support
- Account Assistance
- General Customer Inquiries

<img width="1366" height="688" alt="s1" src="https://github.com/user-attachments/assets/34f21d39-3133-4a20-b815-23db49917ced" />
<img width="1044" height="560" alt="s2" src="https://github.com/user-attachments/assets/d8a176cf-c947-41fb-abd0-def570574603" />
<img width="1027" height="537" alt="s3" src="https://github.com/user-attachments/assets/ce32f9b4-8b30-4b92-8c23-4b33ec59eb6e" />

---

## Future Improvements

- Multi-language support
- Sentiment analysis
- CRM integration
- Ticket creation (Zendesk/Freshdesk/Jira)
- Human approval mode
- Confidence scoring
- Conversation history
- RAG-based document search
- Slack & Microsoft Teams notifications

---

## Technologies Used

- n8n
- Google Gemini
- Gmail API
- Google Sheets
- AI Agents
- Prompt Engineering
- Workflow Automation

---

## Author

**Muhammad Sarim**

Computer Science Student | AI Automation Developer | Building intelligent AI-powered workflow automation solutions.
