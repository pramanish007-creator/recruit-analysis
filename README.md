# RecruitAI — Intelligent Resume Screener 🤖

> **AI-powered resume screening tool built with n8n + Groq.**  
> Upload a Job Description and Resume → get an AI score, skill breakdown, recommended action, and auto-drafted email instantly.

[![Live Demo](https://img.shields.io/badge/Live%20Demo-recruit--analysis.vercel.app-6c63ff?style=for-the-badge&logo=vercel)](https://recruit-analysis.vercel.app)
[![License: MIT](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)

---

## ✨ Features

| Feature | Status |
|---|---|
| JD + Resume input (paste or PDF upload) | ✅ Done |
| Real AI scoring (0–100) via Llama 3.3 70B | ✅ Done |
| Interview / Review / Reject recommendation | ✅ Done |
| Skill breakdown (Technical, Experience, Culture) | ✅ Done |
| Keyword coverage — matched and missing skills | ✅ Done |
| Auto-drafted candidate response email | ✅ Done |
| n8n agentic backend workflow | ✅ Done |
| Fallback demo mode (if backend unavailable) | ✅ Done |

---

## 🚀 Getting Started

### Run locally

```bash
git clone https://github.com/pramanish007-creator/recruit-analysis.git
cd recruit-analysis
```

Open `index.html` in your browser. No build step needed.

### Deploy to Vercel

Connect your GitHub repo at [vercel.com/new](https://vercel.com/new).

---

## 🏗️ Architecture

```
Browser (Frontend)
  └── POST → n8n Webhook (Production URL)
                │
                └── HTTP Request Node → Groq API → Llama 3.3 70B
                        │
                        └── Code Node (parse + email draft)
                                │
                                └── Respond to Webhook → Browser
```

### n8n Workflow — 4 Nodes

| Node | Type | Purpose |
|---|---|---|
| Webhook | Trigger | Receives JD + Resume from frontend |
| HTTP Request | Action | Calls Groq API with structured prompt |
| Code (JavaScript) | Transform | Parses AI response, generates email draft |
| Respond to Webhook | Output | Returns JSON to frontend |

---

## 📁 Project Structure

```
recruit-analysis/
├── index.html       ← Full frontend app
├── README.md
└── LICENSE
```

---

## 🧠 Tech Stack

| Layer | Tech |
|---|---|
| Frontend | Vanilla HTML, CSS, JavaScript |
| Backend Agent | n8n Cloud Workflow |
| AI Model | Llama 3.3 70B via Groq API |
| PDF Parsing | PDF.js (Mozilla) |
| Deployment | Vercel |

---

## 📄 License

MIT © 2025

---

## 📬 Contact

Built by **Pramanish** · [GitHub](https://github.com/pramanish007-creator)
