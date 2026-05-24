# Neural Aurora — Official Wiki

> *"A living neural network suspended in an aurora field. Your work isn't displayed — it's fired across synaptic pathways."*

**Version:** v2.0.0 — Neural Reverie Release  
**Live Site →** https://neural-aurora.vercel.app  
**Repository →** https://github.com/Techhackontime999/NEURAL-AURORA  
**Author →** Amit Kumar ([@Techhackontime999](https://github.com/Techhackontime999))

---

## Table of Contents

- [What is Neural Aurora?](#what-is-neural-aurora)
- [What's New in v2.0.0](#whats-new-in-v200)
- [Core Features](#core-features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Quick Start](#quick-start)
- [Supabase Setup](#supabase-setup)
- [Environment Variables](#environment-variables)
- [Admin Dashboard](#admin-dashboard)
- [Dev Ads Gateway](#dev-ads-gateway)
- [Reviews System](#reviews-system)
- [Auto Traverse](#auto-traverse)
- [AI-Powered Gateway](#ai-powered-gateway)
- [Configuration](#configuration)
- [Deployment](#deployment)
- [Performance Notes](#performance-notes)
- [Changelog](#changelog)
- [Contributing](#contributing)
- [License](#license)

---

## What is Neural Aurora?

**Neural Aurora** is a full-stack, open-source portfolio platform built with React 18, Three.js, Framer Motion 11, Tailwind CSS 3, Vite 6, and Supabase.

It is not a static portfolio template. It is a **living platform** — every project glows, pulses, and connects in real time across a 3D neural aurora background. Visitors are challenged at the gateway, content is managed dynamically through a full admin dashboard, and the entire system is open-source for anyone to fork, customize, and own.

Neural Aurora is built for developers, students, freelancers, and professionals who believe their digital identity should be as engineered as the work it represents.

---

## What's New in v2.0.0

| Feature | Description |
|---|---|
| **Watch Dev Ads** | Alternative gateway — visitors watch Google AdSense or YouTube ads to unlock the portfolio. Includes ad queue system, animated transitions, and view tracking. |
| **Auto Traverse** | One-click full-site demo tour. A glowing cyan cursor autonomously navigates all pages with spring-based smooth scrolling. |
| **Live Visitor Count** | Real-time visitor counter synced to Supabase, glowing in the footer with animated number transitions. |
| **Taste-Skill Aesthetics** | Liquid Glass design language — `cubic-bezier(0.16, 1, 0.3, 1)` easing, perpetual micro-interactions, cyan/purple/gold accent palette. |
| **SEO & Discoverability** | Google Search Console verified, sitemap.xml, robots.txt, OG/Twitter cards, canonical URLs, Vercel deployment. |
| **Admin Ads Panel** | Full CRUD for Dev Ads at `/admin/ads` — manage Google AdSense + YouTube ads with configurable aspect ratios and duration. |
| **Admin User Roles** | User management at `/admin/users` — promote/demote between admin and user roles. |
| **Enhanced Supabase Migrations** | New migrations for `dev_ads`, `visitor_stats`, contact RLS fixes — managed via `supabase db push`. |
| **Vercel Deployment** | Migrated from Netlify to Vercel with auto CI/CD on every push to `main`. |

---

## Core Features

### 🔐 AI-Powered Gateway
Visitors must pass a challenge to unlock the portfolio. Includes a terminal boot sequence, Web SpeechRecognition voice verification (say "Amit"), Gemini API-generated logic puzzles, and a celebratory access-granted animation.

### 📺 Watch Dev Ads
Alternative gateway method. Visitors watch Google AdSense or custom YouTube videos (landscape or Shorts format) to unlock the site. Ads are queued sequentially with animated transitions and view counting.

### 🤖 Auto Traverse
One-click full-site demo tour. A visual cyan cursor automatically navigates through all pages (`/` → `/services` → `/more` → `/blog`) with configurable dwell time, spring-based smooth scrolling, and a glowing cursor that follows reading position.

### 🌌 3D Aurora Background
Neural particles, aurora waves, floating nodes with synaptic connections, and a cursor-following synaptic fire particle system — built with React Three Fiber and Drei.

### 🎮 Spline 3D Hero
An embedded interactive Spline 3D scene in the hero section. Preloaded during the gateway phase for an instant reveal on access.

### 📁 Full Portfolio Sections
Hero, About, Skills (animated bars by category), Projects (expandable cards), Resume download, and Contact form.

### 📄 Extended Pages
- `/services` — consulting services and pricing
- `/more` — experience, education, blog, and case studies
- `/blog` — blog listing and individual post pages

### 🗄️ Dynamic Data via Supabase
All portfolio content is loaded from Supabase (PostgreSQL) with automatic fallback to static data when Supabase is not configured.

### 🛠️ Admin Dashboard
Full CRUD admin panel at `/admin` to manage personal info, skills, projects, education, experience, blog posts, case studies, social links, reviews, contact messages, user roles, and dev ads.

### 🔑 Authentication & Authorization
Email/password auth via Supabase Auth. The first user to register receives the `admin` role automatically. Subsequent registrations are blocked from admin routes.

### ⭐ Reviews & Feedback
Public visitors can submit reviews with star ratings. Reviews appear after admin approval in the admin panel.

### 🌓 Dark/Light Theme
Custom curtain-animation theme toggle with full dark and light mode support.

### 🪟 Glassmorphism Design
Glass panels, diffusion shadows, noise overlay, and animated gradients across the entire UI.

### 📱 Fully Responsive
Mobile-first responsive design with hamburger navigation on smaller screens.

---

## Tech Stack

| Category | Technology | Purpose |
|---|---|---|
| **Framework** | React 18 + Vite 6 | Component-driven UI, fast HMR dev server |
| **Backend & Auth** | Supabase (PostgreSQL + Auth + Storage) | Dynamic data, user auth, file storage |
| **AI** | Google Gemini API (`gemini-2.0-flash`) | Dynamic puzzle generation at gateway |
| **Speech** | Web SpeechRecognition API | Voice verification at gateway |
| **Ads** | Google AdSense + YouTube IFrame Player API | Dev Ads gateway system |
| **3D Graphics** | React Three Fiber, Drei, Three.js | Aurora background, neural particles |
| **3D Embed** | Spline (`@splinetool/react-spline`) | Interactive hero 3D scene |
| **Animation** | Framer Motion 11 | Spring physics, micro-interactions, page transitions |
| **Styling** | Tailwind CSS 3, PostCSS, Autoprefixer | Utility-first styling + custom design tokens |
| **Routing** | React Router DOM 7 | Client-side page routing |
| **Icons** | Lucide React | UI icon system |
| **CLI** | Supabase CLI | Database migrations via `supabase db push` |
| **Utilities** | clsx | Conditional class name management |

---

## Project Structure

```bash
NEURAL-AURORA/
├── public/                        # Static assets (images, resume PDF)
├── scripts/
│   ├── migrate.cjs                # Supabase schema migration runner
│   ├── seed.cjs                   # Initial portfolio data seeder
│   ├── complete-migration.sql     # Schema additions
│   ├── fix-contact-rls.sql        # Contact message RLS fix
│   └── fix-contact-rls-v2.sql     # Contact message RLS v2 fix
├── src/
│   ├── components/
│   │   ├── admin/
│   │   ├── ui/
│   │   ├── ReviewForm.jsx
│   │   ├── ReviewsList.jsx
│   │   ├── StartingLoader.jsx
│   │   └── ...
│   ├── context/
│   ├── lib/
│   ├── App.jsx
│   ├── main.jsx
│   └── index.css
├── supabase/
├── .env
├── .env.example
├── supabase-schema.sql
├── package.json
├── vite.config.js
└── README.md
```

---

## Quick Start

### Prerequisites
- Node.js 18+
- npm or yarn
- A Supabase account

### Run Locally

```bash
# Clone repository
git clone https://github.com/Techhackontime999/NEURAL-AURORA.git

# Enter project
cd NEURAL-AURORA

# Install dependencies
npm install

# Start development server
npm run dev
```

Open:

```txt
http://localhost:5173
```

### Production Build

```bash
npm run build
npm run preview
```

---

## Supabase Setup

Neural Aurora uses Supabase for:
- Dynamic portfolio data
- Authentication
- Storage
- Reviews
- Admin management
- Visitor analytics

### Step 1 — Create Project

Go to:

```txt
https://supabase.com
```

Create a new project.

---

### Step 2 — Push Database

```bash
supabase login
supabase link --project-ref your-project-ref
supabase db push
```

---

### Step 3 — Configure Environment Variables

Create `.env`

```env
VITE_SUPABASE_URL=https://your-project.supabase.co
VITE_SUPABASE_ANON_KEY=your_key
VITE_GEMINI_API_KEY=your_gemini_key
```

---

## Environment Variables

| Variable | Description |
|---|---|
| `VITE_SUPABASE_URL` | Supabase project URL |
| `VITE_SUPABASE_ANON_KEY` | Public Supabase key |
| `VITE_GEMINI_API_KEY` | Gemini AI key |

---

## Admin Dashboard

Access:

```txt
/admin
```

### Features
- Manage projects
- Manage skills
- Manage blogs
- Manage reviews
- Manage users
- Manage ads
- Generate test data
- Approve public feedback

---

## Dev Ads Gateway

The Dev Ads system allows visitors to unlock the portfolio by watching:
- Google AdSense ads
- YouTube videos
- YouTube Shorts

### Supported Formats

| Type | Format |
|---|---|
| Landscape Video | 16:9 |
| Square | 1:1 |
| Short/Reel | 9:16 |

### Features
- Sequential ad queue
- Animated transitions
- View counting
- Revenue generation
- Admin control panel

---

## Reviews System

Visitors can:
- Submit reviews
- Give star ratings
- Leave messages

Admins can:
- Approve reviews
- Reject spam
- Moderate public feedback

---

## Auto Traverse

A fully automated portfolio walkthrough mode.

### Includes
- AI-like cursor navigation
- Smooth scrolling
- Page-to-page transitions
- Reading simulation
- Recruiter showcase mode

---

## AI-Powered Gateway

### Verification Methods

#### Voice Recognition
Visitor says:

```txt
Amit
```

Using:
- Web SpeechRecognition API

---

#### Logic Puzzles
Generated dynamically with:
- Gemini AI

Fallback:
- Built-in puzzle pool

---

#### Watch Ads
Visitors can alternatively unlock the portfolio by watching ads.

---

## Configuration

### Customize Portfolio Data

Edit:

```txt
src/data/portfolio.js
```

### Customize Theme

Edit:

```txt
src/index.css
```

### Add Gemini API

```env
VITE_GEMINI_API_KEY=your_key
```

---

## Deployment

### Vercel (Recommended)

```txt
https://vercel.com
```

### Netlify

```txt
https://netlify.com
```

### Cloudflare Pages

```txt
https://pages.cloudflare.com
```

---

## Performance Notes

| Area | Optimization |
|---|---|
| 3D Rendering | GPU Accelerated |
| Animations | Framer Motion Springs |
| CSS | Tailwind Purged |
| Admin | Lazy Loaded |
| AI | Optimized Prompt Generation |

---

## Changelog

## v2.0.0 — Neural Reverie Release

### Added
- Dev Ads gateway
- Auto Traverse
- Live visitor counter
- Liquid Glass UI
- SEO metadata
- Admin ads panel
- User roles
- Supabase migrations

### Changed
- Migrated Netlify → Vercel
- Improved animations
- Better admin tools

---

## v1.0.0 — Initial Release

Initial public release with:
- AI gateway
- 3D aurora background
- Portfolio system
- Authentication
- Reviews
- Glassmorphism UI

---

## Contributing

```bash
# Fork repository
# Create branch
git checkout -b feature/my-feature

# Commit changes
git commit -m "feat: added feature"

# Push branch
git push origin feature/my-feature
```

### Contributions Welcome
- ⭐ Star the repo
- 🐛 Report bugs
- 💡 Suggest features
- 📝 Improve docs

---

## License

Released under the MIT License.

See:

```txt
LICENSE
```

for full details.

---

<div align="center">

## Neural Aurora

Built with passion. Open to all.

[Live Site](https://neural-aurora.vercel.app) •
[Repository](https://github.com/Techhackontime999/NEURAL-AURORA) •
[Issues](https://github.com/Techhackontime999/NEURAL-AURORA/issues)

*Made by Amit Kumar (Techhackontime999)*

</div>