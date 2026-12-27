# Thau·Duc News (thauduc.de)

<p align="left">
  <a href="https://thauduc.de"><img src="https://img.shields.io/badge/Live-thauduc.de-0F766E?style=flat-square" alt="Live Site" /></a>
  <img src="https://img.shields.io/badge/Next.js-App_Router-0F172A?style=flat-square&logo=nextdotjs" alt="Next.js" />
  <img src="https://img.shields.io/badge/TypeScript-5-1D4ED8?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Gemini_AI-Editorial_Pipeline-4F46E5?style=flat-square" alt="Gemini AI" />
  <img src="https://img.shields.io/badge/GitHub_Actions-3x_Daily_Cron-2088FF?style=flat-square&logo=githubactions&logoColor=white" alt="GitHub Actions" />
  <img src="https://img.shields.io/badge/Deploy-Vercel-000000?style=flat-square&logo=vercel" alt="Vercel" />
</p>

**Automated German news and policy intelligence for the Vietnamese community in Germany.**

**Thau·Duc** (`thauduc.de`) is an automated news aggregator and Vietnamese-language editorial platform covering Berlin politics, new German laws, immigration and citizenship, economy, taxes, and daily life topics affecting Vietnamese residents in Germany.

---

## Tổng quan (Tiếng Việt)

**Thau·Duc (`thauduc.de`)** tự động tổng hợp, sàng lọc và biên tập phân tích chuyên sâu các tin tức quan trọng từ nước Đức sang tiếng Việt. Hệ thống chạy hoàn toàn tự động **3 lần mỗi ngày** (06:00, 12:00 và 18:00 giờ Berlin / CET, tương ứng 05:00, 11:00 và 17:00 UTC) thông qua GitHub Actions và triển khai lên Vercel.

## Architecture & Automated Pipeline

```text
RSS / Public German News Sources
        |
        v
  Queue & Deduplication (scripts/cron-ingest.ts)
        |
        v
  Gemini AI Deep Editorial Synthesis (Vietnamese)
        |
        v
  Pexels & Editorial Visual Pairing
        |
        v
  Git-Backed Content Storage (content/articles/)
        |
        v
  Vercel Deployment (https://thauduc.de)
```

## Key Features

- **Scheduled AI Publishing**: GitHub Actions workflow (`.github/workflows/daily-news-ingest.yml`) triggers ingestion 3 times daily (05:00, 11:00, 17:00 UTC) and supports manual `workflow_dispatch` runs.
- **Git-Backed Storage**: Articles, feed queues, and run logs are committed directly under `content/` for simple versioning, zero external database dependency in production, and fast static/edge reads on Vercel.
- **SEO & Structured Data**: Built with dynamic `sitemap.ts`, `robots.ts`, OpenGraph metadata, and `NewsArticle` JSON-LD schema.
- **Protected Admin & API Routes**: `/api/ingest` enforces `CRON_SECRET` and `/quan-tri` enforces `ADMIN_TOKEN` in production to prevent unauthorized calls.
- **Editorial Transparency**: Generated stories cite public sources and pair imagery via Pexels API or editorial visuals.

## Tech Stack

- **Framework**: Next.js (App Router), React, TypeScript
- **Styling**: Tailwind CSS, `Be Vietnam Pro` & `Newsreader` typography
- **AI & Media**: Google Gemini API, Pexels API
- **Automation & Hosting**: GitHub Actions, Vercel

## Local Setup

```bash
git clone https://github.com/XuanChienHoang/thau-duc-news.git
cd thau-duc-news
npm ci
cp .env.example .env.local
# Fill in required environment variables in .env.local
npm run dev
```

### Environment Variables

All secrets are supplied via `.env.local` locally or GitHub Actions / Vercel secrets in production (never commit `.env*` files):

| Variable | Purpose |
| :--- | :--- |
| `DATABASE_URL` | Optional local PGlite (`pglite://./data/pgdata`) or PostgreSQL connection string |
| `GEMINI_API_KEY` | Google Gemini API key for editorial synthesis |
| `GEMINI_MODEL` | Gemini model identifier (e.g., `gemini-3.8-flash`) |
| `PEXELS_API_KEY` | Optional Pexels API key for contextual stock imagery |
| `NEXT_PUBLIC_BRAND_ID` | Brand profile selector (`thau-duc`) |
| `NEXT_PUBLIC_SITE_URL` | Canonical production URL (`https://thauduc.de`) |
| `INGEST_INTERVAL_MINUTES` | Ingestion interval setting |
| `INGEST_MAX_AI` | Max AI-processed articles per run |
| `INGEST_MAX_AUTO` | Max auto-ingested items per run |
| `CRON_SECRET` | Bearer/query secret required for `/api/ingest` in production |
| `ADMIN_TOKEN` | Admin access token required for `/quan-tri` in production |

## Author

Built and maintained by **Dr. Xuan Chien Hoang** (Hamburg, Germany)

- GitHub: [github.com/XuanChienHoang](https://github.com/XuanChienHoang)
- Science Platform: [phyto-codex.org](https://www.phyto-codex.org)
- LinkedIn: [linkedin.com/in/dr-chien-xuan-hoang](https://www.linkedin.com/in/dr-chien-xuan-hoang/)