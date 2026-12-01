<div align="center">
  <img src="docs/banner.svg" alt="FinValora — intelligent personal finance" width="100%" />
</div>

<div align="center">

# FinValora

**Personal finance, made intelligent — budgets, expenses, receipt OCR, and an AI money assistant in one app.**

[![Next.js](https://img.shields.io/badge/Next.js-16-000000?logo=nextdotjs&logoColor=white)](https://nextjs.org)
[![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)](https://react.dev)
[![MongoDB](https://img.shields.io/badge/MongoDB-8-47A248?logo=mongodb&logoColor=white)](https://www.mongodb.com)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?logo=tailwindcss&logoColor=white)](https://tailwindcss.com)
[![OpenAI](https://img.shields.io/badge/AI-OpenAI_compatible-412991?logo=openai&logoColor=white)](#ai-assistant)
[![Tesseract](https://img.shields.io/badge/OCR-Tesseract.js-5B21B6)](#receipt-ocr)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](#contributing)

[Overview](#overview) · [Features](#features) · [Tech Stack](#tech-stack) · [Architecture](#architecture) · [Getting Started](#getting-started)

</div>

---

## Overview

**FinValora** is a full-stack personal finance platform that turns raw spending data into decisions. Users set a monthly budget, track income and expenses, scan receipts to log spending automatically, and ask an AI assistant questions about their real financial data.

It is built with the **Next.js Pages Router**, **MongoDB**, and an **OpenAI-compatible AI layer** with tool calling. The OCR pipeline supports both receipt images and PDF bills, extracting the amount, merchant, date, and category before the user confirms the entry.

| Area | What's inside |
|---|---|
| 💰 **Budgeting** | Monthly income, spending limit, savings goal, live progress |
| 📊 **Tracking** | Income and expenses, categories, recurring patterns, tags, notes, attachments |
| 📈 **Insights** | Dashboard charts, category breakdowns, monthly summaries, PDF reports |
| 🤖 **Automation** | Receipt OCR scanner and an AI assistant with access to live user data |
| 🔐 **Accounts** | JWT auth, profile settings, 25 currencies, activity log, feedback |
| 🛠️ **Admin** | Admin login, dashboard, user management, activity monitoring |

---

## Features

### 💰 Budgeting
- Monthly budget setup: **income limit**, **spending limit**, and **savings goal**
- Live budget progress — amount spent vs limit, amount saved vs goal
- Budget-scoped transactions so every entry belongs to the right cycle

### 📊 Income & expense tracking
- Full CRUD for transactions with **Income / Expense** types
- Categories with names and colours
- Merchant, tags, notes, and receipt attachments
- Recurring transaction patterns (daily, weekly, monthly, yearly)

### 📈 Insights & reporting
- Dashboard built with **ECharts** — spending trends and category breakdowns
- Server-side aggregation for monthly summaries and category totals
- **PDF report export** using jsPDF + autotable

### 🧾 Receipt OCR
- Upload a **receipt image** (JPG/PNG) or a **PDF bill**
- Images are processed with **Tesseract.js**; text PDFs with **pdf-parse**
- Automatic extraction of amount, merchant, date, and category with a confidence score
- Human review step before saving — OCR never writes an expense silently
- One-click **apply as expense** with the extracted values prefilled

### 🤖 AI assistant
- Chat interface backed by an **OpenAI-compatible API** (works with OpenAI, DeepSeek, and similar providers)
- **Tool calling** over the signed-in user's live data:
  - current budget and progress
  - category list
  - transaction queries by date range and type
  - spending summaries
- Guardrails: bounded tool rounds, message count and content-length limits
- Model, base URL, and API key are fully configurable through environment variables

### 🔐 Accounts & security
- Signup and login with **bcrypt** password hashing (cost 12)
- **JWT** sessions stored in `httpOnly` cookies
- Server-side auth middleware and per-user data scoping on every route
- Passwords excluded from queries by default (`select: false`)
- Dedicated **admin panel** protected by environment-based credentials
- **25 currencies** with a centralised currency module

### 📝 Extras
- Activity log for account events
- In-app feedback collection
- About, Privacy, and Terms pages
- Clean, responsive Tailwind CSS v4 interface

---

## Tech Stack

| Layer | Technology |
|---|---|
| **Framework** | Next.js 16 (Pages Router, API Routes) |
| **UI** | React 19, Tailwind CSS v4, ECharts |
| **Database** | MongoDB with Mongoose 8 |
| **Auth** | JWT (`jsonwebtoken`) + bcryptjs, `httpOnly` cookies |
| **AI** | OpenAI SDK with function/tool calling |
| **OCR** | Tesseract.js (images) + pdf-parse (PDFs) |
| **Documents** | jsPDF + jspdf-autotable |
| **Uploads** | Formidable |
| **Markdown** | Marked (AI message rendering) |

---

## Architecture

```mermaid
flowchart LR
    UI[Next.js Pages Router UI] --> MW[Auth Middleware]
    MW --> API[API Routes]
    API --> DB[(MongoDB)]
    API --> OCR[OCR Pipeline<br/>Tesseract.js / pdf-parse]
    API --> AI[AI Assistant<br/>OpenAI-compatible]
    AI --> TOOLS[Tool calls<br/>budget · categories · transactions]
```

**Request flow**

1. Pages call `/api/*` routes; protected routes validate the JWT through `middleware/auth.js`.
2. Every query is scoped to the authenticated `userId` — one user can never read another user's data.
3. OCR jobs are stored as scan records; the user reviews extracted fields before applying them as a transaction.
4. The AI route runs a bounded tool-calling loop that queries the same user-scoped data layer.

---

## Project Structure

```
finvalora/
├── pages/
│   ├── index.js                 # landing page
│   ├── login/ signup/           # authentication
│   ├── dashboard/               # financial overview
│   ├── income/ expenses/        # transaction management
│   ├── categories/              # category management
│   ├── budget-setup/            # monthly budget wizard
│   ├── reports/                 # charts + PDF export
│   ├── ocr-scanner/             # receipt scanning flow
│   ├── ai-chat/                 # AI assistant
│   ├── activity/ feedback/
│   ├── settings/                # profile, currency, password, budget
│   ├── admin/                   # admin login, dashboard, activity
│   └── api/                     # auth, budget, transactions, categories,
│                                # ocr, ai, activity, admin, feedback
├── components/                  # shared UI, navigation, charts
├── models/                      # User, Budget, Transaction, Category,
│                                # OCRScan, ActivityLog, Feedback
├── lib/
│   ├── mongodb.js  jwt.js  adminAuth.js
│   ├── receiptOcr.js            # OCR extraction pipeline
│   └── ai/tools.js              # AI tool implementations
├── middleware/auth.js           # request authentication
├── utils/                       # currency, formatting, PDF reports
├── constants/currencies.js      # 25 supported currencies
└── public/
```

---

## Getting Started

### Prerequisites
- **Node.js 20+**
- **MongoDB** — local instance or MongoDB Atlas
- An **OpenAI-compatible API key** (optional for the AI assistant)

### 1. Clone and install

```bash
git clone https://github.com/amnamunir795/Fin-Valora.git
cd Fin-Valora
npm install
```

### 2. Configure environment

Create `.env.local` in the project root:

```env
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
JWT_EXPIRES_IN=7d

# AI assistant (OpenAI-compatible)
OPENAI_API_KEY=your_api_key
OPENAI_BASE_URL=https://api.openai.com/v1
OPENAI_MODEL=gpt-4o-mini

# Admin panel
ADMIN_USERNAME=admin
ADMIN_PASSWORD=change_me
```

> `.env.local` is git-ignored. Never commit real credentials.

### 3. Run the app

```bash
npm run dev
```

| URL | Description |
|---|---|
| `http://localhost:3000` | Landing page |
| `http://localhost:3000/signup` | Create an account |
| `http://localhost:3000/dashboard` | Financial dashboard |
| `http://localhost:3000/ocr-scanner` | Receipt scanner |
| `http://localhost:3000/ai-chat` | AI assistant |
| `http://localhost:3000/admin/login` | Admin panel |

> The first OCR run may take a little longer while Tesseract initialises its language data.

---

## Environment Variables

| Variable | Required | Purpose |
|---|---|---|
| `MONGODB_URI` | ✅ | MongoDB connection string |
| `JWT_SECRET` | ✅ | Signs user and admin session tokens |
| `JWT_EXPIRES_IN` | — | Session lifetime (default `7d`) |
| `OPENAI_API_KEY` | — | API key for the AI assistant |
| `OPENAI_BASE_URL` | — | Base URL for an OpenAI-compatible provider (e.g. DeepSeek) |
| `OPENAI_MODEL` | — | Model name used for chat and tool calling |
| `ADMIN_USERNAME` | ✅ | Admin panel username |
| `ADMIN_PASSWORD` | ✅ | Admin panel password |

---

## API Overview

| Group | Endpoints |
|---|---|
| **Auth** | `/api/auth/signup`, `login`, `logout`, `me`, `profile`, `password`, `check-email` |
| **Budget** | `/api/budget/setup`, `/api/budget/current` |
| **Transactions** | `/api/transactions`, `/api/transactions/[id]` |
| **Categories** | `/api/categories`, `/api/categories/[id]` |
| **OCR** | `/api/ocr/upload`, `/api/ocr/scans`, `/api/ocr/scan/[id]`, `/api/ocr/scan/[id]/apply-expense` |
| **AI** | `/api/ai/chat` |
| **Activity & Feedback** | `/api/activity`, `/api/feedback` |
| **Admin** | `/api/admin/login`, `logout`, `users`, `activity` |

All protected routes verify the JWT and scope every query to the authenticated user.

---

## Scripts

| Command | Description |
|---|---|
| `npm run dev` | Start the development server |
| `npm run build` | Create a production build |
| `npm start` | Run the production build |
| `npm run lint` | Run ESLint |

---

## Engineering Highlights

- **User-scoped data access** — every API route filters by the authenticated user ID
- **OCR with a review gate** — extracted values are stored as a scan first, then explicitly applied
- **Bounded AI tool calling** — maximum tool rounds, message count, and content length prevent runaway requests
- **Indexed queries** — compound indexes on user, date, type, and category for fast history and reports
- **Centralised currency module** — 25 currencies handled consistently across UI, storage, and reports
- **Clean schema design** — reusable statics for date ranges, category breakdowns, and monthly summaries

---

## Roadmap

- [ ] Remove development-only debug routes from production builds
- [ ] Add CSV/OFX bank statement import
- [ ] Schedule recurring transactions automatically
- [ ] Introduce automated tests (Vitest + Playwright)
- [ ] Ship a mobile-first PWA experience

---

## Contributing

Contributions and ideas are welcome.

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/your-feature`
3. Commit your changes: `git commit -m "feat: add your feature"`
4. Push and open a Pull Request

Please run `npm run lint` before submitting.

---

## Author

**FinValora** is maintained by [amnamunir795](https://github.com/amnamunir795).

If this project helped or inspired you, consider giving the repository a ⭐.
