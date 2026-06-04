# 🏠 AI Real Estate Marketing Kit — Top 1% Agency Edition
### Week 11 — Haus of Intelligence Cohort

An end-to-end n8n automation that converts one property listing intake into a complete go-to-market package in under 60 seconds.

---

## 🎯 What It Does

Takes a single property listing form submission and automatically generates:
- **Portal-ready copy** for 99acres, MagicBricks, Housing.com, Instagram, LinkedIn, WhatsApp
- **3 AI buyer personas** with tailored headlines and messaging per persona
- **Competitive positioning analysis** with objection handlers and confidence score
- **Listing quality score** (1-10) with improvement recommendations
- **AI-generated visuals** for Instagram and LinkedIn (via gpt-image-2)
- **Polished HTML emails** delivered to agent and property owner automatically
- **Google Sheets logging** for every listing

---

## 🏗️ Architecture

### Pipeline A — Marketing Copy
```
Property Form → Config → Parse Details → Score Listing Quality → 
Gemini Generate Kit → Parse Kit → Persona Engine AI → Parse Personas → 
Positioning Engine AI → Parse Positioning → Build HTML Email → 
SafeMode Check → Send to Agent → Build Owner Report → SafeMode Check → Send to Owner
                                    ↕
                            Log to Sheets
```

### Pipeline B — Image Generation
```
Parse Details → Create Image Prompts → Parse Prompts → 
Generate Instagram Visual (gpt-image-2) → Generate LinkedIn Visual (gpt-image-2) → 
Package Images + Captions → SafeMode Check → Send Visuals to Agent
```

---

## ⚙️ Tech Stack

| Component | Technology |
|-----------|-----------|
| Automation | n8n (self-hosted) |
| Marketing Copy | Gemini 2.5 Flash |
| Buyer Personas | GPT-4o-mini |
| Competitive Positioning | GPT-4o-mini |
| Image Generation | gpt-image-2 |
| Data Storage | Google Sheets |
| Email Delivery | Gmail API |

---

## 🚀 Key Features

- **24 nodes** across dual parallel pipelines
- **Enterprise SAFE_MODE** — routes all emails to test address when enabled
- **Listing Quality Scoring** — flags weak listings before AI processing
- **3 Buyer Personas** per listing with channel-specific messaging
- **Competitive Positioning** with objection handlers
- **AI Image Generation** with base64 attachments in email
- **Error resilience** — fallbacks at every AI parsing stage

---

## 💡 Zero-Cost Optimization

Leveraged GPT-4o-mini + Gemini 2.5 Flash to consolidate multi-persona reasoning and quality auditing into single high-density calls, reducing execution cost by ~85% while maintaining top 1% agency output quality.

**Replaces:**
- Property marketing agency (₹15,000–50,000/listing)
- Canva Pro for visuals
- Buffer for social scheduling
- Dedicated copywriter

---

## 🔧 Setup

1. Import `AI_Real_Estate_Marketing_Kit.json` into your n8n instance
2. Configure credentials:
   - **Google Gemini** — Query Auth with your Gemini API key
   - **OpenAI** — OpenAI API key (gpt-4o-mini + gpt-image-2 access required)
   - **Gmail** — OAuth2
   - **Google Sheets** — OAuth2, create sheet named "AI Real Estate Listings"
3. Update the **⚙️ Config** node with your test email
4. Set `safeMode: false` when ready for production

---

## 📊 Google Sheets Setup

Create a spreadsheet named **"AI Real Estate Listings"** with these tabs:
- `Listings` — main data tab
- `Decision_Trace` — audit log
- `Market_Benchmarks` — competitive data

---

## 🎬 Demo

> *"Imagine turning one listing into a 10-portal marketing blitz in 60 seconds. It intakes property data, identifies 3 buyer personas with tailored copy, generates competitive positioning and objection handlers, then creates AI visuals for Instagram and LinkedIn — all safeguarded by enterprise safe-mode."*

---

## 👤 Author

**Ram** — AI Automation Agency founder  
Building done-for-you AI systems for real estate and service businesses  
[GitHub](https://github.com/Ram-cyber-dev)
