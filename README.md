# PulsePost

## Overview

A social media management platform built as a monorepo with a React/Vite frontend and FastAPI backend. PulsePost provides post scheduling, content tools, analytics, and multi-platform publishing to Meta (Facebook/Instagram), X (Twitter), and LinkedIn. Supabase handles the database and Redis powers the job queue.

## Tech Stack

| Technology | Purpose |
|---|---|
| React | Frontend UI framework |
| Vite | Frontend build tool and dev server |
| Tailwind CSS 3 | Utility-first styling |
| FastAPI | Python backend API |
| Supabase | PostgreSQL database and authentication |
| Redis | Background job queue and caching |
| SendGrid | Transactional email delivery |
| Meta Graph API | Facebook and Instagram publishing |
| X API v2 | Twitter/X publishing |
| LinkedIn API | LinkedIn publishing |

## Features

- **Post Scheduling** -- Schedule posts across multiple social platforms with a unified calendar
- **Content Tools** -- Content settings and revision request workflow for teams
- **Analytics Dashboard** -- Track engagement metrics with historical data and dashboard statistics
- **A/B Testing** -- Built-in A/B test tracking for optimizing post performance
- **Multi-Platform Publishing** -- Publish to Meta (Facebook/Instagram), X, and LinkedIn from one interface
- **Customer Management** -- Multi-tenant customer system with per-account settings
- **Audit Logging** -- Comprehensive audit trail for all platform actions
- **Email Notifications** -- Automated transactional emails via SendGrid
- **Secure Configuration** -- Encryption key support for sensitive credential storage

## Getting Started

### Prerequisites

- Node.js 18+
- Python 3.10+
- Supabase project
- Redis instance
- API credentials for target social platforms

### Installation

```bash
git clone https://github.com/kstephens0331/pulsepost.git
cd pulsepost
```

### Frontend Setup

```bash
cd frontend
npm install
npm run dev
```

### Backend Setup

```bash
cd backend
pip install -r requirements.txt
uvicorn main:app --reload --port 8000
```

### Configuration

Copy the example environment file and fill in your credentials:

```bash
cp .env.example .env
```

Required environment variables:

```env
API_URL=http://localhost:8000
FRONTEND_URL=http://localhost:5173
SUPABASE_URL=your_supabase_url
SUPABASE_SERVICE_ROLE=your_service_role_key
SUPABASE_ANON_KEY=your_anon_key
ENCRYPTION_KEY=base64:your_32_byte_base64_key
SENDGRID_API_KEY=your_sendgrid_key
EMAIL_FROM=no-reply@yourdomain.com
META_APP_ID=your_meta_app_id
META_APP_SECRET=your_meta_app_secret
X_CLIENT_ID=your_x_client_id
X_CLIENT_SECRET=your_x_client_secret
LINKEDIN_CLIENT_ID=your_linkedin_client_id
LINKEDIN_CLIENT_SECRET=your_linkedin_client_secret
REDIS_URL=redis://localhost:6379
```

## Project Structure

```
pulsepost/
├── .github/
│   └── workflows/
├── frontend/
│   ├── src/
│   ├── public/
│   ├── package.json
│   └── vite.config.js
├── backend/
│   ├── main.py
│   ├── requirements.txt
│   └── ...
├── .env.example
├── .gitignore
└── README.md
```

## Database Tables

| Table | Purpose |
|---|---|
| `customers` | Multi-tenant customer accounts |
| `ai_settings` | Per-customer content configuration |
| `scheduled_posts` | Queued and published posts |
| `revision_requests` | Content revision workflow |
| `audit_log` | Action audit trail |
| `dashboard_stats` | Aggregated dashboard metrics |
| `engagement_history` | Historical engagement data |
| `ab_test_results` | A/B test performance data |

## License

MIT License

---

**Built by StephensCode LLC**
