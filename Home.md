<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Neural Aurora — Official Wiki</h1>
<blockquote>
<p><em>"A living neural network suspended in an aurora field. Your work isn't displayed — it's fired across synaptic pathways."</em></p>
</blockquote>
<p><strong>Version:</strong> v2.0.0 — Neural Reverie Release<br>
<strong>Live Site →</strong> https://neural-aurora.vercel.app<br>
<strong>Repository →</strong> https://github.com/Techhackontime999/NEURAL-AURORA<br>
<strong>Author →</strong> Amit Kumar (<a href="https://github.com/Techhackontime999">@Techhackontime999</a>)</p>
<hr>
<h2>Table of Contents</h2>
<ul>
<li><a href="https://claude.ai/chat/dff89282-8da2-4471-b3b1-9a709675e64d#what-is-neural-aurora">What is Neural Aurora?</a></li>
<li><a href="https://claude.ai/chat/dff89282-8da2-4471-b3b1-9a709675e64d#whats-new-in-v200">What's New in v2.0.0</a></li>
<li><a href="https://claude.ai/chat/dff89282-8da2-4471-b3b1-9a709675e64d#core-features">Core Features</a></li>
<li><a href="https://claude.ai/chat/dff89282-8da2-4471-b3b1-9a709675e64d#tech-stack">Tech Stack</a></li>
<li><a href="https://claude.ai/chat/dff89282-8da2-4471-b3b1-9a709675e64d#project-structure">Project Structure</a></li>
<li><a href="https://claude.ai/chat/dff89282-8da2-4471-b3b1-9a709675e64d#quick-start">Quick Start</a></li>
<li><a href="https://claude.ai/chat/dff89282-8da2-4471-b3b1-9a709675e64d#supabase-setup">Supabase Setup</a></li>
<li><a href="https://claude.ai/chat/dff89282-8da2-4471-b3b1-9a709675e64d#environment-variables">Environment Variables</a></li>
<li><a href="https://claude.ai/chat/dff89282-8da2-4471-b3b1-9a709675e64d#admin-dashboard">Admin Dashboard</a></li>
<li><a href="https://claude.ai/chat/dff89282-8da2-4471-b3b1-9a709675e64d#dev-ads-gateway">Dev Ads Gateway</a></li>
<li><a href="https://claude.ai/chat/dff89282-8da2-4471-b3b1-9a709675e64d#reviews-system">Reviews System</a></li>
<li><a href="https://claude.ai/chat/dff89282-8da2-4471-b3b1-9a709675e64d#auto-traverse">Auto Traverse</a></li>
<li><a href="https://claude.ai/chat/dff89282-8da2-4471-b3b1-9a709675e64d#ai-powered-gateway">AI-Powered Gateway</a></li>
<li><a href="https://claude.ai/chat/dff89282-8da2-4471-b3b1-9a709675e64d#configuration">Configuration</a></li>
<li><a href="https://claude.ai/chat/dff89282-8da2-4471-b3b1-9a709675e64d#deployment">Deployment</a></li>
<li><a href="https://claude.ai/chat/dff89282-8da2-4471-b3b1-9a709675e64d#performance-notes">Performance Notes</a></li>
<li><a href="https://claude.ai/chat/dff89282-8da2-4471-b3b1-9a709675e64d#changelog">Changelog</a></li>
<li><a href="https://claude.ai/chat/dff89282-8da2-4471-b3b1-9a709675e64d#contributing">Contributing</a></li>
<li><a href="https://claude.ai/chat/dff89282-8da2-4471-b3b1-9a709675e64d#license">License</a></li>
</ul>
<hr>
<h2>What is Neural Aurora?</h2>
<p><strong>Neural Aurora</strong> is a full-stack, open-source portfolio platform built with React 18, Three.js, Framer Motion 11, Tailwind CSS 3, Vite 6, and Supabase.</p>
<p>It is not a static portfolio template. It is a <strong>living platform</strong> — every project glows, pulses, and connects in real time across a 3D neural aurora background. Visitors are challenged at the gateway, content is managed dynamically through a full admin dashboard, and the entire system is open-source for anyone to fork, customize, and own.</p>
<p>Neural Aurora is built for developers, students, freelancers, and professionals who believe their digital identity should be as engineered as the work it represents.</p>
<hr>
<h2>What's New in v2.0.0</h2>

Feature | Description
-- | --
Watch Dev Ads | Alternative gateway — visitors watch Google AdSense or YouTube ads to unlock the portfolio. Includes ad queue system, animated transitions, and view tracking.
Auto Traverse | One-click full-site demo tour. A glowing cyan cursor autonomously navigates all pages with spring-based smooth scrolling.
Live Visitor Count | Real-time visitor counter synced to Supabase, glowing in the footer with animated number transitions.
Taste-Skill Aesthetics | Liquid Glass design language — cubic-bezier(0.16, 1, 0.3, 1) easing, perpetual micro-interactions, cyan/purple/gold accent palette.
SEO & Discoverability | Google Search Console verified, sitemap.xml, robots.txt, OG/Twitter cards, canonical URLs, Vercel deployment.
Admin Ads Panel | Full CRUD for Dev Ads at /admin/ads — manage Google AdSense + YouTube ads with configurable aspect ratios and duration.
Admin User Roles | User management at /admin/users — promote/demote between admin and user roles.
Enhanced Supabase Migrations | New migrations for dev_ads, visitor_stats, contact RLS fixes — managed via supabase db push.
Vercel Deployment | Migrated from Netlify to Vercel with auto CI/CD on every push to main.


<hr>
<h2>Changelog</h2>
<h3>v2.0.0 — Neural Reverie Release</h3>
<p><strong>Added</strong></p>
<ul>
<li>Dev Ads gateway — Google AdSense + YouTube (landscape/Short) with ad queue, timers, and view counting</li>
<li>Auto Traverse — full-site autonomous tour with spring cursor</li>
<li>Live Visitor Count — real-time Supabase-backed visitor counter in the footer</li>
<li>Taste-Skill design language — Liquid Glass aesthetics with custom easing</li>
<li>SEO metadata — Google Search Console verification, sitemap.xml, robots.txt, OG/Twitter cards</li>
<li>Admin Ads CRUD panel at <code>/admin/ads</code> — ad type, format, aspect ratio, duration management</li>
<li>Admin User Roles panel at <code>/admin/users</code> — role promotion/demotion</li>
<li>Vercel deployment configuration with SPA rewrites</li>
<li>Supabase migrations: <code>dev_ads</code>, <code>visitor_stats</code>, contact RLS fixes</li>
<li><code>_redirects</code> file for Netlify SPA fallback</li>
</ul>
<p><strong>Changed</strong></p>
<ul>
<li>Migrated hosting from Netlify to Vercel with auto CI/CD</li>
<li>Updated all OG/Twitter URLs to Vercel domain</li>
<li>Enhanced admin overview with Test Data Generator</li>
<li>Improved theme toggle with curtain animation</li>
</ul>
<hr>
<h3>v1.0.0 — Initial Release</h3>
<p>First public release. Included the AI-powered gateway, 3D aurora background, Spline hero, full portfolio with Supabase CRUD admin, authentication, reviews system, dark/light theme, and glassmorphism design.</p>
<hr>
<h2>Contributing</h2>
<p>Neural Aurora is open source and community-first.</p>
<p><strong>How to contribute:</strong></p>
<pre><code class="language-bash"># 1. Fork the repository on GitHub
# 2. Create a feature branch
git checkout -b feature/your-feature-name

# 3. Make your changes and commit
git commit -m "feat: describe your change"

# 4. Push and open a pull request
git push origin feature/your-feature-name
</code></pre>
<p>Include screenshots for UI changes. Describe what you changed and why in the PR description.</p>
<p><strong>Non-code contributions are equally welcome:</strong></p>
<ul>
<li>⭐ Star the repository</li>
<li>🐛 <a href="https://github.com/Techhackontime999/NEURAL-AURORA/issues">Report bugs</a></li>
<li>💡 <a href="https://github.com/Techhackontime999/NEURAL-AURORA/issues">Request features</a></li>
<li>📣 Share the project with other developers</li>
<li>📝 Improve this wiki or the README</li>
</ul>
<hr>
<h2>License</h2>
<p>Released under the <strong>MIT License</strong> — free to use, fork, modify, and distribute.<br>
See the <a href="https://github.com/Techhackontime999/NEURAL-AURORA/blob/main/LICENSE"><code>LICENSE</code></a> file for full terms.</p>
<hr>
&lt;div align="center"&gt;
<p><strong>Neural Aurora</strong> — Built with passion. Open to all.</p>
<p><a href="https://neural-aurora.vercel.app/">Live Site</a> · <a href="https://github.com/Techhackontime999/NEURAL-AURORA">Repository</a> · <a href="https://github.com/Techhackontime999/NEURAL-AURORA/issues">Report a Bug</a> · <a href="https://github.com/Techhackontime999/NEURAL-AURORA/issues">Request a Feature</a></p>
<p><em>Made by Amit Kumar (Techhackontime999)</em></p>
&lt;/div&gt;</body></html><!--EndFragment-->
</body>
</html># Neural Aurora — Official Wiki

> *"A living neural network suspended in an aurora field. Your work isn't displayed — it's fired across synaptic pathways."*

**Version:** v2.0.0 — Neural Reverie Release  
**Live Site →** https://neural-aurora.vercel.app  
**Repository →** https://github.com/Techhackontime999/NEURAL-AURORA  
**Author →** Amit Kumar ([[@Techhackontime999](https://github.com/Techhackontime999)](https://github.com/Techhackontime999))

---

## Table of Contents

- [[What is Neural Aurora?](https://claude.ai/chat/dff89282-8da2-4471-b3b1-9a709675e64d#what-is-neural-aurora)](#what-is-neural-aurora)
- [[What's New in v2.0.0](https://claude.ai/chat/dff89282-8da2-4471-b3b1-9a709675e64d#whats-new-in-v200)](#whats-new-in-v200)
- [[Core Features](https://claude.ai/chat/dff89282-8da2-4471-b3b1-9a709675e64d#core-features)](#core-features)
- [[Tech Stack](https://claude.ai/chat/dff89282-8da2-4471-b3b1-9a709675e64d#tech-stack)](#tech-stack)
- [[Project Structure](https://claude.ai/chat/dff89282-8da2-4471-b3b1-9a709675e64d#project-structure)](#project-structure)
- [[Quick Start](https://claude.ai/chat/dff89282-8da2-4471-b3b1-9a709675e64d#quick-start)](#quick-start)
- [[Supabase Setup](https://claude.ai/chat/dff89282-8da2-4471-b3b1-9a709675e64d#supabase-setup)](#supabase-setup)
- [[Environment Variables](https://claude.ai/chat/dff89282-8da2-4471-b3b1-9a709675e64d#environment-variables)](#environment-variables)
- [[Admin Dashboard](https://claude.ai/chat/dff89282-8da2-4471-b3b1-9a709675e64d#admin-dashboard)](#admin-dashboard)
- [[Dev Ads Gateway](https://claude.ai/chat/dff89282-8da2-4471-b3b1-9a709675e64d#dev-ads-gateway)](#dev-ads-gateway)
- [[Reviews System](https://claude.ai/chat/dff89282-8da2-4471-b3b1-9a709675e64d#reviews-system)](#reviews-system)
- [[Auto Traverse](https://claude.ai/chat/dff89282-8da2-4471-b3b1-9a709675e64d#auto-traverse)](#auto-traverse)
- [[AI-Powered Gateway](https://claude.ai/chat/dff89282-8da2-4471-b3b1-9a709675e64d#ai-powered-gateway)](#ai-powered-gateway)
- [[Configuration](https://claude.ai/chat/dff89282-8da2-4471-b3b1-9a709675e64d#configuration)](#configuration)
- [[Deployment](https://claude.ai/chat/dff89282-8da2-4471-b3b1-9a709675e64d#deployment)](#deployment)
- [[Performance Notes](https://claude.ai/chat/dff89282-8da2-4471-b3b1-9a709675e64d#performance-notes)](#performance-notes)
- [[Changelog](https://claude.ai/chat/dff89282-8da2-4471-b3b1-9a709675e64d#changelog)](#changelog)
- [[Contributing](https://claude.ai/chat/dff89282-8da2-4471-b3b1-9a709675e64d#contributing)](#contributing)
- [[License](https://claude.ai/chat/dff89282-8da2-4471-b3b1-9a709675e64d#license)](#license)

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

```
NEURAL-AURORA/
├── public/                        # Static assets (images, resume PDF)
├── scripts/
│   ├── migrate.cjs                # Supabase schema migration runner
│   ├── seed.cjs                   # Initial portfolio data seeder
│   ├── complete-migration.sql     # Schema additions
│   ├── fix-contact-rls.sql        # Contact message RLS fix
│   └── fix-contact-rls-v2.sql    # Contact message RLS v2 fix
├── src/
│   ├── components/
│   │   ├── admin/                 # Admin dashboard CRUD pages
│   │   │   ├── AdminDashboard.jsx
│   │   │   ├── AdminLayout.jsx
│   │   │   ├── AdminPersonalInfo.jsx
│   │   │   ├── AdminSkills.jsx
│   │   │   ├── AdminProjects.jsx
│   │   │   ├── AdminEducation.jsx
│   │   │   ├── AdminExperience.jsx
│   │   │   ├── AdminBlog.jsx
│   │   │   ├── AdminCaseStudies.jsx
│   │   │   ├── AdminSocialLinks.jsx
│   │   │   ├── AdminReviews.jsx
│   │   │   ├── AdminContactMessages.jsx
│   │   │   ├── AdminAds.jsx       # Dev Ads CRUD
│   │   │   ├── AdminUsers.jsx
│   │   │   ├── AdminOverview.jsx
│   │   │   ├── Login.jsx
│   │   │   ├── ForgotPassword.jsx
│   │   │   ├── RichTextEditor.jsx
│   │   │   └── ProtectedRoute.jsx
│   │   ├── ui/                    # Reusable UI primitives
│   │   │   ├── auto-traverse-effect.jsx  # Auto Traverse cursor & navigation
│   │   │   └── AdVideoPlayer.jsx         # Ad player (AdSense + YouTube)
│   │   ├── ReviewForm.jsx         # Public review submission form
│   │   ├── ReviewsList.jsx        # Public approved reviews display
│   │   ├── StartingLoader.jsx     # AI gateway (voice, puzzle, ad verification)
│   │   └── ...                    # Portfolio section components
│   ├── context/
│   │   ├── AuthContext.jsx        # Supabase Auth provider + role management
│   │   └── AutoTraverseContext.jsx# Auto Traverse toggle state
│   ├── lib/
│   │   ├── supabase.js            # Supabase client + all CRUD functions
│   │   ├── usePortfolioData.js    # Dynamic data hooks with static fallback
│   │   ├── gemini.js              # Gemini API client
│   │   └── utils.js               # Utility helpers
│   ├── App.jsx                    # Router + AuthProvider + AutoTraverseProvider
│   ├── main.jsx                   # App entry point
│   └── index.css                  # Tailwind + custom CSS
├── supabase/
│   ├── config.toml
│   └── migrations/
│       ├── 20260522150218_create_dev_ads.sql
│       ├── 20260522152424_add_ad_type_to_dev_ads.sql
│       └── 20260522153455_add_aspect_ratio_to_dev_ads.sql
├── .env                           # API keys (gitignored)
├── .env.example                   # Environment variable template
├── supabase-schema.sql            # Full database schema with RLS policies
├── index.html
├── package.json
├── tailwind.config.js
├── vite.config.js
├── postcss.config.js
└── README.md
```

---

## Quick Start

### Prerequisites
- Node.js 18+
- npm or yarn
- A Supabase account (free tier works)

### Run Locally

```bash
# Clone the repository
git clone https://github.com/Techhackontime999/NEURAL-AURORA.git
cd NEURAL-AURORA

# Install dependencies
npm install

# Start the dev server
npm run dev
```

Open [http://localhost:5173/](http://localhost:5173) in your browser.

### Build for Production

```bash
npm run build
npm run preview
```

---

## Supabase Setup

Neural Aurora uses Supabase for dynamic data, authentication, and file storage. The app works without Supabase — it falls back to static data automatically — but full functionality requires a connected project.

### Step 1 — Create a Supabase project

Go to [[supabase.com](https://supabase.com/)](https://supabase.com) and create a new project. Free tier is sufficient.

### Step 2 — Run the database schema

**Option A — Supabase CLI (recommended):**

```bash
supabase login
supabase link --project-ref your-project-ref
supabase db push
```

Migrations are stored in `supabase/migrations/` and applied in order.

**Option B — Manual SQL:**

Open the Supabase SQL Editor and paste the contents of `supabase-schema.sql`.

### Step 3 — Seed initial data (optional)

```bash
node scripts/seed.cjs
```

Test data can also be generated from the Admin Dashboard → Overview page. Supports projects, skills, blog posts, reviews, education, experience, and case studies. Test projects receive unique placeholder images automatically via `picsum.photos`.

### Step 4 — Configure environment variables

Copy `.env.example` to `.env` and fill in your credentials:

```env
VITE_SUPABASE_URL=https://your-project.supabase.co
VITE_SUPABASE_ANON_KEY=your_supabase_anon_key
VITE_GEMINI_API_KEY=your_gemini_api_key
```

### Step 5 — Create your admin account

1. Start the dev server and go to `/login`
2. Click the **Register** tab
3. Create an account — the **first registered user is automatically assigned the `admin` role**
4. Sign in and visit `/admin` to manage your portfolio
5. Forgot your password? Use `/forgot-password` to reset it

> **Important:** Subsequent registrations after the first admin are blocked from admin routes by default.

---

## Environment Variables

| Variable | Required | Description |
|---|---|---|
| `VITE_SUPABASE_URL` | Yes | Your Supabase project URL |
| `VITE_SUPABASE_ANON_KEY` | Yes | Your Supabase anon/public key |
| `VITE_GEMINI_API_KEY` | No | Gemini API key for dynamic puzzle generation |

> **Never commit your `.env` file.** Use `.env.example` as a safe template to share with collaborators.

---

## Admin Dashboard

Access the admin panel at `/admin` after signing in with your admin account.

| Route | Description |
|---|---|
| `/admin` | Overview — item counts + Test Data Generator |
| `/admin/personal-info` | Edit name, title, bio, avatar, resume link |
| `/admin/skills` | Add/edit/delete skills with category and level |
| `/admin/projects` | Manage projects with technologies, links, and images |
| `/admin/education` | Manage education history |
| `/admin/experience` | Manage work experience entries |
| `/admin/blog` | Create and edit blog posts |
| `/admin/case-studies` | Manage case studies |
| `/admin/social-links` | Manage social media links |
| `/admin/reviews` | Approve or reject public reviews |
| `/admin/messages` | View and manage visitor contact submissions |
| `/admin/ads` | Manage Dev Ads (AdSense + YouTube, configurable format and duration) |
| `/admin/users` | Manage user roles (promote/demote admin) |

---

## Dev Ads Gateway

Dev Ads provide an alternative gateway verification method — visitors watch ads to unlock the portfolio, generating ad revenue in the process.

### Ad Types

| Type | Source | Format | Description |
|---|---|---|---|
| **Google AdSense** | Auto-served by Google | Responsive auto-display | Generates revenue while unlocking the portfolio |
| **YouTube Video** | Custom URL | Landscape (16:9, 4:3, 21:9, 1:1, 3:2, 16:10) | Specific YouTube video with configurable aspect ratio |
| **YouTube Short** | Custom URL | Vertical 9:16 | Phone-style Shorts player with animated side progress bar |

### How the Ad Queue Works

1. Active ads are loaded from Supabase and played sequentially
2. Each ad runs for its configured `duration_seconds`
3. Animated slide transitions between ads with an "Ad X / Y" counter
4. View count is incremented after each ad completes
5. After all ads finish, the visitor gains full access to the portfolio

### Managing Ads

Admins manage ads at `/admin/ads`:
- Add, edit, or delete ad entries
- Choose ad type: Google AdSense or YouTube
- For YouTube: select format (Landscape or Short) and aspect ratio
- Toggle active/inactive status, set duration, and track cumulative view counts

> **Note:** Google AdSense script is loaded **only** when the ad-watching phase is entered — never on the initial page load.

---

## Reviews System

- Visitors submit a review (name, email, star rating, message) at the bottom of the homepage
- Reviews are stored in Supabase and require admin approval before public display
- Admins approve or reject reviews in the `/admin/reviews` panel
- Approved reviews appear in the "What People Say" section on the homepage

---

## Auto Traverse

Auto Traverse is a one-click full-site demo tour mode.

- A glowing cyan cursor autonomously navigates through all pages: `/` → `/services` → `/more` → `/blog`
- Uses spring-based smooth scrolling to follow the reading position on each page
- Configurable dwell time per page
- Zero re-renders during 60fps animation — built with `useMotionValue` and `useSpring` from Framer Motion
- Toggled via `AutoTraverseContext` — accessible from anywhere in the app

This feature is designed to let visitors or recruiters watch a hands-free walkthrough of the entire portfolio without any interaction.

---

## AI-Powered Gateway

The gateway is the first thing visitors see. It blocks access to the portfolio until a challenge is passed.

### Challenge Types

**Voice Verification**
- Uses the Web SpeechRecognition API
- Visitor must say "Amit" clearly into their microphone
- Includes a visual voice waveform and feedback

**Logic Puzzle**
- Puzzles are generated dynamically by the Google Gemini API (`gemini-2.0-flash`) with `temperature: 1.0` and random topic rotation for diverse, non-repeating questions
- If no Gemini API key is configured, the app falls back to a built-in pool of 12 static questions

**Watch Dev Ads**
- Alternative to the challenge — visitors watch the configured ad queue instead
- See [[Dev Ads Gateway](https://claude.ai/chat/dff89282-8da2-4471-b3b1-9a709675e64d#dev-ads-gateway)](#dev-ads-gateway) for full details

### Gateway Sequence

```
Terminal boot animation
        ↓
Choose verification method
   ↙          ↘
Voice/Puzzle    Watch Ads
        ↓
Access-granted celebration
        ↓
Portfolio unlocked (Spline hero instantly revealed)
```

The Spline 3D hero scene is preloaded during the gateway phase so it appears instantly on access with no loading delay.

---

## Configuration

### Customizing Portfolio Content (Static Fallback)

If Supabase is not configured, edit `src/data/portfolio.js` directly.

**Adding a project:**

```js
{
  id: "my-project",
  title: "My Project",
  description: "What it does.",
  technologies: ["React", "Three.js"],
  image: "/images/project-image.png",
  github: "https://github.com/...",
  link: "https://..."
}
```

**Adding a skill:**

Add entries to the `skills` array. Skills are grouped by category: `Frontend`, `Backend`, `Languages`, `DevOps`, `Design`.

### Customizing Colors

Edit the CSS custom properties in `src/index.css` (inside `:root` and `.dark` blocks) to adjust the light and dark theme palette. The Tailwind config in `tailwind.config.js` extends the `neural` color family with the same tokens.

### Gemini API Setup

1. Get a free API key at [[aistudio.google.com/apikey](https://aistudio.google.com/apikey)](https://aistudio.google.com/apikey)
2. Add to your `.env` file:
   ```env
   VITE_GEMINI_API_KEY=your_key_here
   ```
3. Restart the dev server

Without a key, the gateway puzzle falls back to 12 built-in static questions automatically.

---

## Deployment

### Option 1 — Vercel (Recommended)

[![Deploy with Vercel](https://[vercel.com](https://vercel.com/)/button)](https://vercel.com/new/clone?repository-url=https%3A%2F%2Fgithub.com%2FTechhackontime999%2FNEURAL-AURORA)

1. Push your fork to GitHub
2. Go to [vercel.com](https://vercel.com) and import your repository
3. Vercel auto-detects Vite — no build config needed
4. Add environment variables in the Vercel dashboard
5. Deploy — live with auto CI/CD on every push to `main`

### Option 2 — Netlify

1. Push to GitHub and import at [[netlify.com](https://netlify.com/)](https://netlify.com)
2. Build command: `npm run build`
3. Publish directory: `dist`
4. Add environment variables
5. The `_redirects` file handles SPA fallback automatically

### Option 3 — [Cloudflare Pages](https://pages.cloudflare.com/)

1. Connect your repo at [Cloudflare Pages](https://pages.cloudflare.com)
2. Build command: `npm run build`
3. Build output directory: `dist`
4. Add environment variables and deploy

---

## Performance Notes

| Area | Optimization |
|---|---|
| **3D Background** | GPU-accelerated Three.js rendering via React Three Fiber |
| **Spline Hero** | Lazy-loaded with React Suspense, preloaded during gateway for instant reveal |
| **Animations** | Framer Motion spring physics for optimal, jank-free frame rate |
| **Auto Traverse** | `useMotionValue` + `useSpring` — zero re-renders at 60fps |
| **AdSense Script** | Loaded only when ad-watching phase is entered, not on page load |
| **CSS** | Tailwind CSS is fully purged in production builds |
| **AI Puzzles** | Gemini calls use `temperature: 1.0` with random topic rotation for diversity |
| **Admin Routes** | Lazy-loadable and fully separate from the public site bundle |

---

## Changelog

### v2.0.0 — Neural Reverie Release

**Added**
- Dev Ads gateway — Google AdSense + YouTube (landscape/Short) with ad queue, timers, and view counting
- Auto Traverse — full-site autonomous tour with spring cursor
- Live Visitor Count — real-time Supabase-backed visitor counter in the footer
- Taste-Skill design language — Liquid Glass aesthetics with custom easing
- SEO metadata — Google Search Console verification, sitemap.xml, robots.txt, OG/Twitter cards
- Admin Ads CRUD panel at `/admin/ads` — ad type, format, aspect ratio, duration management
- Admin User Roles panel at `/admin/users` — role promotion/demotion
- Vercel deployment configuration with SPA rewrites
- Supabase migrations: `dev_ads`, `visitor_stats`, contact RLS fixes
- `_redirects` file for Netlify SPA fallback

**Changed**
- Migrated hosting from Netlify to Vercel with auto CI/CD
- Updated all OG/Twitter URLs to Vercel domain
- Enhanced admin overview with Test Data Generator
- Improved theme toggle with curtain animation

---

### v1.0.0 — Initial Release

First public release. Included the AI-powered gateway, 3D aurora background, Spline hero, full portfolio with Supabase CRUD admin, authentication, reviews system, dark/light theme, and glassmorphism design.

---

## Contributing

Neural Aurora is open source and community-first.

**How to contribute:**

```bash
# 1. Fork the repository on GitHub
# 2. Create a feature branch
git checkout -b feature/your-feature-name

# 3. Make your changes and commit
git commit -m "feat: describe your change"

# 4. Push and open a pull request
git push origin feature/your-feature-name
```

Include screenshots for UI changes. Describe what you changed and why in the PR description.

**Non-code contributions are equally welcome:**
- ⭐ Star the repository
- 🐛 [[Report bugs](https://github.com/Techhackontime999/NEURAL-AURORA/issues)](https://github.com/Techhackontime999/NEURAL-AURORA/issues)
- 💡 [[Request features](https://github.com/Techhackontime999/NEURAL-AURORA/issues)](https://github.com/Techhackontime999/NEURAL-AURORA/issues)
- 📣 Share the project with other developers
- 📝 Improve this wiki or the README

---

## License

Released under the **MIT License** — free to use, fork, modify, and distribute.  
See the [`[LICENSE](https://github.com/Techhackontime999/NEURAL-AURORA/blob/main/LICENSE)`](https://github.com/Techhackontime999/NEURAL-AURORA/blob/main/LICENSE) file for full terms.

---

<div align="center">

**Neural Aurora** — Built with passion. Open to all.

[[Live Site](https://neural-aurora.vercel.app/)](https://neural-aurora.vercel.app) · [[Repository](https://github.com/Techhackontime999/NEURAL-AURORA)](https://github.com/Techhackontime999/NEURAL-AURORA) · [[Report a Bug](https://github.com/Techhackontime999/NEURAL-AURORA/issues)](https://github.com/Techhackontime999/NEURAL-AURORA/issues) · [[Request a Feature](https://github.com/Techhackontime999/NEURAL-AURORA/issues)](https://github.com/Techhackontime999/NEURAL-AURORA/issues)

*Made by Amit Kumar (Techhackontime999)*

</div>