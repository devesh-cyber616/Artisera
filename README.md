# ARTISERA

**Create. Understand. Improve. Sell.**

An AI-powered business advisory platform that helps rural entrepreneurs assess local market opportunities, generate business feasibility reports, and calculate loan eligibility, financial requirements, and repayment plans through government funding schemes.

## Hackathon Project Details

- **Team Name:** Tech Titans

- **Event:** College Hackathon 2026

- **Problem Focus:** AI-Driven Hyper-Local Business Advisory and Financial Structuring Assistant for Rural Micro-Entrepreneurs

- **Target Users:** Traditional rural weavers, tribal metalworkers, terracotta potters, stone and wood carvers, and micro-scale handicraft entrepreneurs.

## Quick Links

- **Live Backend API:** https://artisera-backend.vercel.app/api

- **Android APK / Release:** [https://github.com/devesh-cyber616/Artisera/releases/download/v1.0.0/Artisera-v1.0.0.apk](https://github.com/jeevanadhithya/Artisera/releases/download/v1.0.0/Artisera-v1.0.0-SIH2026.apk)

## Problem Statement

Over 7 million traditional artisans in India face key barriers when trying to enter digital markets:

1. **Digital & Language Divide:** Existing e-commerce portals require English forms and complex navigation.

2. **Cataloging Overhead:** Creating product listings demands copywriting, SEO tags, dimensions, and HSN codes.

3. **Poor Product Photography:** Home workshops lack studio lighting, causing cluttered photos to be rejected online.

4. **Pricing Uncertainty:** Without market benchmarks, artisans underprice their labor and lose margins to middlemen.

5. **Limited Market Access:** Sales remain tied to seasonal physical fairs instead of year-round B2B and online demand.

## Our Solution

Artisera replaces complex listing forms with a **smartphone photo + regional voice note**, turning raw crafts into market-ready listings through a 5-step AI workflow:

```
1. Capture & Enhance ──▶ 2. Speak in Native Language ──▶ 3. Multimodal Catalog ──▶ 4. Fair Pricing & Score ──▶ 5. Market Linkage & Export

```

### Core Workflow

1. **Capture & Studio Enhancement:** Artisans snap a photo; **BiRefNet-HR** removes background clutter and composites the product onto a clean canvas (with a **Sharp** serverless fallback). Non-generative processing preserves authentic craft textures.

2. **Multilingual Voice Input:** Artisans describe their craft naturally in their regional language using **Sarvam AI** speech-to-text across **7 Indic languages** (Hindi, Bengali, Telugu, Tamil, Marathi, Kannada, and English). Built-in TTS playback assists low-literacy users.

3. **Multimodal Catalog Synthesis:** **Qwen3-VL** combines the enhanced image and voice transcript to generate structured bilingual listings (English + Hindi), SEO keywords, HSN codes, and a Cultural Heritage Story.

4. **Fair Living Wage & Product Score:**
   - **Cost Floor Formula:** `Materials + (Labor Hours × Hourly Wage) + Packaging` (with living wage baseline `≥ ₹120–₹140/hr` and GI-tag premium).

   - **Product Score (0–100):** 5 equal dimensions (20 pts each) — Image Quality, Catalog Completeness, Discoverability, Pricing Fairness, and Market Fit.

5. **Direct Market Linkage & Export:**
   - **5-Factor B2B Matchmaking:** Category (40%), Capacity (20%), Price (20%), Proximity (10%), Lead Time (10%).

   - **Multi-Marketplace Export:** One-tap export packages for **Amazon Karigar** (`.xlsx`/`.csv`), **GeM** (`.pdf`/`.xlsx`/`.json`), **ONDC** (Beckn JSON), and **Flipkart Samarth** (`.csv`).

## Key Features

- **AI Image Studio:** High-resolution background removal (`BiRefNet-HR`), lighting correction, and clean canvas compositing.

- **Voice-First Cataloging:** Regional speech-to-text and audio playback via Sarvam AI across 7 Indic languages.

- **Multimodal Product Intelligence:** Auto-generated titles, descriptions, SEO tags, heritage stories, and HSN codes.

- **Dynamic & Fair Living Wage Pricing:** Prevents distress selling with a deterministic cost floor and market benchmark comparison.

- **Explainable Product Score:** 0–100 readiness score with actionable tips to improve listing visibility.

- **Artisan Copilot (RAG):** Multilingual assistant answering queries about government schemes (e.g., PM Vishwakarma, MUDRA).

- **B2B Lead Matching & Export:** Connects artisans with bulk buyers and exports compliant catalogs for major marketplaces.

## Technology Stack

| Layer                    | Technologies                                                    |
| ------------------------ | --------------------------------------------------------------- |
| **Mobile App**           | Flutter (3.13+), Dart, Provider, Material Design 3              |
| **Backend API**          | Node.js (20+), Express.js, TypeScript, Vercel Serverless        |
| **Database & Storage**   | Supabase (PostgreSQL 15 with Row Level Security, Auth, Storage) |
| **Computer Vision**      | BiRefNet-HR (PyTorch, FastAPI), Node.js Sharp fallback          |
| **Speech & Translation** | Sarvam AI (7 Indic languages STT / Translation / TTS)           |
| **Multimodal LLM & RAG** | Qwen3-VL, PostgreSQL Vector Embeddings                          |
| **Export Compilers**     | ExcelJS, PDFKit                                                 |

## Repository Structure

```
Artisera/
├── Mobile_App/          # Flutter cross-platform mobile application
├── Backend/             # Node.js / Express / TypeScript API gateway
│   ├── api/             # Serverless entrypoint (Vercel)
│   ├── src/             # Routes, services, AI pipelines, middleware
│   ├── migrations/      # SQL & TypeScript database migrations
│   ├── python_worker/   # Lightweight rembg worker
│   └── ML/              # Pricing scrapers and embedding pipeline
├── AI_Models/           # FastAPI BiRefNet-HR image enhancement service
├── docs/                # Architecture, API, database, and setup docs
└── .env.example         # Environment variable template

```

## Getting Started (Local Setup)

### Prerequisites

- Node.js v20+

- Flutter SDK v3.13+

- Python v3.10 or v3.11

### 1. Clone & Configure Environment

```
git clone https://github.com/your-username/Artisera.git
cd Artisera
cp .env.example Backend/.env

```

Update `Backend/.env` with your **Supabase**, **AI model**, and **Speech service** credentials.

### 2. Run the Backend API

```
cd Backend
npm install
npm run dev

```

The API server starts at `http://localhost:8000` (health check: `GET /api/health`).

### 3. Run the AI Image Service (Optional, GPU Recommended)

```
cd AI_Models
python -m venv venv
# Windows: .\venv\Scripts\activate
source venv/bin/activate
pip install -r requirements.txt
python app.py

```

_Note: If the Python service is not running, the backend automatically uses the built-in Node.js **Sharp** fallback._

### 4. Run the Flutter Mobile App

```
cd Mobile_App
flutter pub get
flutter run

```

## Environment Variables

See `.env.example` for the full list. Key variables include:

| Variable                    | Description                           |
| --------------------------- | ------------------------------------- |
| `PORT`                      | Backend server port (default: `8000`) |
| `SUPABASE_URL`              | Supabase project URL                  |
| `SUPABASE_ANON_KEY`         | Supabase public anonymous key         |
| `SUPABASE_SERVICE_ROLE_KEY` | Supabase admin key (server only)      |
| `DATABASE_URL`              | PostgreSQL connection string          |
| `AI_MODEL_ENDPOINT`         | Qwen3-VL / LLM service URL            |
| `SPEECH_AI_URL`             | Sarvam AI speech service URL          |
| `IMAGE_AI_URL`              | BiRefNet-HR FastAPI service URL       |

## Security & Responsible AI

- **Authentication & RBAC:** JWT Bearer verification via Supabase Auth with role guards (`artisan`, `buyer`, `admin`).

- **Row Level Security (RLS):** Enforced in PostgreSQL to isolate artisan inventory and private cost data.

- **Non-Generative Image Guardrails:** Enhances lighting and backgrounds without altering authentic craft textures.

- **Human-in-the-Loop:** Artisans review and approve all AI-generated listings and pricing before publishing.

## Roadmap

- **Implemented:** Flutter app workflow, 7 Indic language support, AI studio enhancement (with Sharp fallback), voice-to-catalog synthesis, Living Wage pricing engine, 0–100 Product Score, B2B matchmaking, RAG Scheme Copilot, multi-marketplace exporters.

- **In Progress:** Direct ONDC Seller Network API submission, automated test suites, neural video reel rendering.

- **Planned:** On-device quantized SLM for offline cataloging, direct GeM SSO integration.
