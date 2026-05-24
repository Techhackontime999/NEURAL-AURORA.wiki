<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Neural Aurora — Official Wiki</h1>
<blockquote>
<p>A full-stack, open-source portfolio platform built for developers, students, freelancers, and professionals who want more than a static page.</p>
</blockquote>
<p><strong>Live Site →</strong> https://neural-aurora.vercel.app<br>
<strong>Repository →</strong> https://github.com/Techhackontime999/NEURAL-AURORA</p>
<hr>
<h2>Table of Contents</h2>
<ul>
<li><a href="https://claude.ai/chat/dff89282-8da2-4471-b3b1-9a709675e64d#overview">Overview</a></li>
<li><a href="https://claude.ai/chat/dff89282-8da2-4471-b3b1-9a709675e64d#why-it-exists">Why It Exists</a></li>
<li><a href="https://claude.ai/chat/dff89282-8da2-4471-b3b1-9a709675e64d#key-features">Key Features</a></li>
<li><a href="https://claude.ai/chat/dff89282-8da2-4471-b3b1-9a709675e64d#tech-stack">Tech Stack</a></li>
<li><a href="https://claude.ai/chat/dff89282-8da2-4471-b3b1-9a709675e64d#architecture">Architecture</a></li>
<li><a href="https://claude.ai/chat/dff89282-8da2-4471-b3b1-9a709675e64d#quick-start">Quick Start</a></li>
<li><a href="https://claude.ai/chat/dff89282-8da2-4471-b3b1-9a709675e64d#roadmap">Roadmap</a></li>
<li><a href="https://claude.ai/chat/dff89282-8da2-4471-b3b1-9a709675e64d#contributing">Contributing</a></li>
<li><a href="https://claude.ai/chat/dff89282-8da2-4471-b3b1-9a709675e64d#author">Author</a></li>
<li><a href="https://claude.ai/chat/dff89282-8da2-4471-b3b1-9a709675e64d#license">License</a></li>
</ul>
<hr>
<h2>Overview</h2>
<p><strong>Neural Aurora</strong> is a reusable, scalable portfolio ecosystem — not just another template. It is a living platform engineered for the next generation of developers.</p>
<p>Unlike traditional portfolio websites that are hardcoded, single-use, and rebuilt from scratch each time, Neural Aurora is designed as a <strong>platform</strong> — dynamic, modular, and open to anyone who wants to own their digital identity without reinventing the wheel.</p>
<p>The project was created by <strong>Amit Kumar (Techhackontime999)</strong> as a response to a simple but frustrating reality: every developer spends hours building and rebuilding the same portfolio infrastructure. Neural Aurora solves this once — and opens the solution to the entire community.</p>
<blockquote>
<p><strong>Core philosophy</strong> — Neural Aurora is not a product you use. It is infrastructure you own. Fork it, customize it, deploy it, and make it yours.</p>
</blockquote>
<hr>
<h2>Why It Exists</h2>
<p>The developer community carries an invisible tax — the <strong>portfolio rebuild cycle</strong>.</p>
<p>You start a new role, a freelance project, or a personal rebrand. You need a portfolio. So you pick a template, fight with a CSS framework, hardcode your projects, deploy it, and move on. Then six months later, you do it all again.</p>
<p>Neural Aurora breaks this cycle. It is designed to be <strong>set up once and grown continuously</strong> — a digital identity infrastructure that evolves with you rather than being replaced by you.</p>
<h3>Who Is It For?</h3>

Audience | Use Case
-- | --
CS Students | Build a portfolio before their first job, grow it through college
Full-Stack Developers | Showcase projects with a system that reflects their engineering standards
Freelancers | Maintain a professional presence that's easy to update between clients
UI/UX Designers | Display work in a visually rich, interactive environment
Career Switchers | Launch a compelling digital identity fast, without starting from zero
Open Source Contributors | Fork, improve, and give back to the community


<hr>
<h2>Architecture</h2>
<p>Neural Aurora follows a clean separation of concerns across presentation, logic, and data layers.</p>
<p>The project is structured around <strong>reusable, self-contained components</strong>. Each section of the portfolio — hero, projects, skills, contact — lives in its own module, styled independently, and wired to a central data layer. This means you can extend, remove, or replace any section without cascade-breaking the rest of the platform.</p>
<h3>Folder Structure</h3>
<pre><code>NEURAL-AURORA/
├── components/          # Reusable UI components
│   ├── Hero/
│   ├── Projects/
│   ├── Skills/
│   └── Contact/
├── pages/               # Next.js page routes
│   ├── index.js
│   └── api/             # Backend API routes
├── data/                # Portfolio content &amp; config
├── styles/              # Global &amp; module CSS
├── public/              # Static assets &amp; images
└── package.json
</code></pre>
<h3>Data Flow</h3>
<pre><code>data/ (your content)
   ↓
pages/ (Next.js routes)
   ↓
components/ (UI modules)
   ↓
Vercel (deployed globally)
</code></pre>
<p>Content lives in the <code>data/</code> layer — separated from presentation — so customizing the portfolio means editing a config file, not hunting through component code.</p>
<hr>
<h2>Quick Start</h2>
<p>Clone, install, and run Neural Aurora locally in under 5 minutes.</p>
<h3>1. Fork &amp; Clone</h3>
<pre><code class="language-bash">git clone https://github.com/Techhackontime999/NEURAL-AURORA.git
cd NEURAL-AURORA
</code></pre>
<h3>2. Install Dependencies</h3>
<pre><code class="language-bash">npm install
</code></pre>
<h3>3. Run Locally</h3>
<pre><code class="language-bash">npm run dev
# App running at http://localhost:3000
</code></pre>
<h3>4. Customize Your Content</h3>
<p>Open the <code>data/</code> folder and update the config files with your own:</p>
<ul>
<li>Name and bio</li>
<li>Projects and descriptions</li>
<li>Skills and technologies</li>
<li>Social links and contact info</li>
</ul>
<p>No deep code knowledge required.</p>
<h3>5. Deploy to Vercel</h3>
<pre><code class="language-bash"># Push to your GitHub fork, then:
# 1. Go to vercel.com
# 2. Import your forked repository
# 3. Click Deploy — done.
</code></pre>
<p>Vercel auto-deploys on every push to <code>main</code>. Zero configuration needed.</p>
<blockquote>
<p><strong>Tip:</strong> You can also click the button below to deploy instantly.</p>
<p><a href="https://vercel.com/new/clone?repository-url=https://github.com/Techhackontime999/NEURAL-AURORA"><img src="https://vercel.com/button" alt="Deploy with Vercel"></a></p>
</blockquote>
<hr>
<h2>Roadmap</h2>
<p>Neural Aurora is actively evolving across planned phases.</p>
<h3>✅ v1 — Foundation <em>(live now)</em></h3>
<ul>
<li>Live platform with neural-inspired UI</li>
<li>Fully responsive across all devices</li>
<li>Open-source repository on GitHub</li>
<li>Vercel deployment with CI/CD</li>
<li>Reusable component architecture</li>
<li>Dynamic content data layer</li>
</ul>
<h3>🔄 v2 — CMS Integration <em>(near)</em></h3>
<ul>
<li>Headless CMS support (Sanity / Contentful)</li>
<li>Visual dashboard for content updates</li>
<li>No-code portfolio management for non-developers</li>
</ul>
<h3>📋 v3 — Theme Engine <em>(planned)</em></h3>
<ul>
<li>Switchable themes and color palettes</li>
<li>Community-contributed theme system</li>
<li>One-click visual customization panel</li>
</ul>
<h3>📊 v4 — Analytics &amp; Insights <em>(future)</em></h3>
<ul>
<li>Built-in visitor analytics</li>
<li>Project view tracking</li>
<li>Engagement insights — privacy-friendly and self-hosted</li>
</ul>
<h3>🌐 v5 — Community Ecosystem <em>(vision)</em></h3>
<ul>
<li>Plugin and extension system</li>
<li>Community component library</li>
<li>Showcase gallery of Neural Aurora deployments worldwide</li>
</ul>
<hr>
<h2>Contributing</h2>
<p>Neural Aurora is open source and community-first. Every contribution — big or small — matters.</p>
<p>Whether you're fixing a typo, improving a component, adding a feature, or sharing ideas — you are welcome here.</p>
<h3>How to Contribute</h3>
<p><strong>1. Fork the repository</strong></p>
<pre><code class="language-bash">git fork https://github.com/Techhackontime999/NEURAL-AURORA
</code></pre>
<p><strong>2. Create a feature branch</strong></p>
<pre><code class="language-bash">git checkout -b feature/your-feature-name
</code></pre>
<p><strong>3. Make your changes</strong><br>
Keep commits focused and descriptive.</p>
<p><strong>4. Push and open a pull request</strong></p>
<pre><code class="language-bash">git push origin feature/your-feature-name
</code></pre>
<p>Describe what you changed and why. Screenshots help a lot for UI changes.</p>
<p><strong>5. Engage in review</strong><br>
Feedback is part of the process, not a blocker.</p>
<h3>Ways to Contribute Without Code</h3>
<ul>
<li>⭐ Star the repository</li>
<li>🐛 Report bugs via GitHub Issues</li>
<li>💡 Suggest features in Discussions</li>
<li>📣 Share the project with other developers</li>
<li>📝 Improve this wiki or the README</li>
</ul>
<blockquote>
<p>All contributors will be recognized in the project. Open source is built by communities, not individuals.</p>
</blockquote>
<hr>
<h2>Author</h2>
<p><strong>Amit Kumar</strong><br>
Full-Stack Developer · UI/UX Architect · Open-Source Builder<br>
GitHub: <a href="https://github.com/Techhackontime999">@Techhackontime999</a></p>
<p>Amit is a full-stack developer and UI/UX architect passionate about building accessible, scalable, and beautiful web systems. Neural Aurora reflects his belief that every developer deserves great tooling — regardless of their background or resources.</p>
<p>His work spans full-stack development, UI/UX engineering, open-source collaboration, and scalable web architecture. Neural Aurora is one expression of all four.</p>
<hr>
<h2>License</h2>
<p>Neural Aurora is released under the <strong>MIT License</strong> — free to use, fork, modify, and distribute. See the <a href="https://claude.ai/chat/LICENSE"><code>LICENSE</code></a> file in the repository for full terms.</p>
<hr>
&lt;div align="center"&gt;
<p><strong>Neural Aurora</strong> — Built with passion. Open to all.</p>
<p><a href="https://neural-aurora.vercel.app/">Live Site</a> · <a href="https://github.com/Techhackontime999/NEURAL-AURORA">Repository</a> · <a href="https://github.com/Techhackontime999/NEURAL-AURORA/issues">Report a Bug</a> · <a href="https://github.com/Techhackontime999/NEURAL-AURORA/issues">Request a Feature</a></p>
<p><em>Made by Amit Kumar (Techhackontime999)</em></p>
&lt;/div&gt;</body></html><!--EndFragment-->
</body>
</html># Neural Aurora — Official Wiki

> A full-stack, open-source portfolio platform built for developers, students, freelancers, and professionals who want more than a static page.

**Live Site →** https://neural-aurora.vercel.app  
**Repository →** https://github.com/Techhackontime999/NEURAL-AURORA

---

## Table of Contents

- [[Overview](https://claude.ai/chat/dff89282-8da2-4471-b3b1-9a709675e64d#overview)](#overview)
- [[Why It Exists](https://claude.ai/chat/dff89282-8da2-4471-b3b1-9a709675e64d#why-it-exists)](#why-it-exists)
- [[Key Features](https://claude.ai/chat/dff89282-8da2-4471-b3b1-9a709675e64d#key-features)](#key-features)
- [[Tech Stack](https://claude.ai/chat/dff89282-8da2-4471-b3b1-9a709675e64d#tech-stack)](#tech-stack)
- [[Architecture](https://claude.ai/chat/dff89282-8da2-4471-b3b1-9a709675e64d#architecture)](#architecture)
- [[Quick Start](https://claude.ai/chat/dff89282-8da2-4471-b3b1-9a709675e64d#quick-start)](#quick-start)
- [[Roadmap](https://claude.ai/chat/dff89282-8da2-4471-b3b1-9a709675e64d#roadmap)](#roadmap)
- [[Contributing](https://claude.ai/chat/dff89282-8da2-4471-b3b1-9a709675e64d#contributing)](#contributing)
- [[Author](https://claude.ai/chat/dff89282-8da2-4471-b3b1-9a709675e64d#author)](#author)
- [[License](https://claude.ai/chat/dff89282-8da2-4471-b3b1-9a709675e64d#license)](#license)

---

## Overview

**Neural Aurora** is a reusable, scalable portfolio ecosystem — not just another template. It is a living platform engineered for the next generation of developers.

Unlike traditional portfolio websites that are hardcoded, single-use, and rebuilt from scratch each time, Neural Aurora is designed as a **platform** — dynamic, modular, and open to anyone who wants to own their digital identity without reinventing the wheel.

The project was created by **Amit Kumar (Techhackontime999)** as a response to a simple but frustrating reality: every developer spends hours building and rebuilding the same portfolio infrastructure. Neural Aurora solves this once — and opens the solution to the entire community.

> **Core philosophy** — Neural Aurora is not a product you use. It is infrastructure you own. Fork it, customize it, deploy it, and make it yours.

---

## Why It Exists

The developer community carries an invisible tax — the **portfolio rebuild cycle**.

You start a new role, a freelance project, or a personal rebrand. You need a portfolio. So you pick a template, fight with a CSS framework, hardcode your projects, deploy it, and move on. Then six months later, you do it all again.

Neural Aurora breaks this cycle. It is designed to be **set up once and grown continuously** — a digital identity infrastructure that evolves with you rather than being replaced by you.

### Who Is It For?

| Audience | Use Case |
|---|---|
| CS Students | Build a portfolio before their first job, grow it through college |
| Full-Stack Developers | Showcase projects with a system that reflects their engineering standards |
| Freelancers | Maintain a professional presence that's easy to update between clients |
| UI/UX Designers | Display work in a visually rich, interactive environment |
| Career Switchers | Launch a compelling digital identity fast, without starting from zero |
| Open Source Contributors | Fork, improve, and give back to the community |

---

## Key Features

### 🎨 Modern UI/UX Architecture
Neural-inspired visual design with intentional, memorable aesthetics. Not a generic template — every design decision has a reason.

### ⟳ Dynamic Portfolio Management
Content is not hardcoded. Update your projects, skills, and profile without touching the codebase. Built for real-world use, not just demo purposes.

### ⬡ Reusable Component System
Every UI element is a modular, composable component. Swap, extend, or remove sections without breaking anything else. Built to be extended by the community.

### 📱 Responsive & Interactive Design
Works beautifully on every screen size — mobile, tablet, and desktop. Interactions and animations feel intentional, not decorative.

### ⚡ Performance Optimized
Built with speed at the core. Fast load times and clean rendering — because a slow portfolio is a bad first impression.

### 🌍 Full-Stack Open Source Infrastructure
Every line of code is public. The entire platform — frontend, backend, deployment config — is open for anyone to use, study, and contribute to.

### 🧩 Developer-Centric Experience
Clean codebase, clear folder structure, and a detailed README. Built so another developer can actually read the code and build on it — not just copy-paste it.

---

## Tech Stack

| Layer | Technology | Purpose |
|---|---|---|
| **Frontend** | React / Next.js | Component-driven UI with SSR and routing |
| **Styling** | CSS Modules / Tailwind CSS | Scoped, maintainable styles with utility-first flexibility |
| **Backend** | Node.js / Next.js API Routes | Full-stack logic, data handling, server-side operations |
| **Deployment** | Vercel | Zero-config CI/CD with global edge network delivery |
| **Version Control** | Git / GitHub | Open-source collaboration, issues, and pull requests |

---

## Architecture

Neural Aurora follows a clean separation of concerns across presentation, logic, and data layers.

The project is structured around **reusable, self-contained components**. Each section of the portfolio — hero, projects, skills, contact — lives in its own module, styled independently, and wired to a central data layer. This means you can extend, remove, or replace any section without cascade-breaking the rest of the platform.

### Folder Structure

```
NEURAL-AURORA/
├── components/          # Reusable UI components
│   ├── Hero/
│   ├── Projects/
│   ├── Skills/
│   └── Contact/
├── pages/               # Next.js page routes
│   ├── index.js
│   └── api/             # Backend API routes
├── data/                # Portfolio content & config
├── styles/              # Global & module CSS
├── public/              # Static assets & images
└── package.json
```

### Data Flow

```
data/ (your content)
   ↓
pages/ (Next.js routes)
   ↓
components/ (UI modules)
   ↓
Vercel (deployed globally)
```

Content lives in the `data/` layer — separated from presentation — so customizing the portfolio means editing a config file, not hunting through component code.

---

## Quick Start

Clone, install, and run Neural Aurora locally in under 5 minutes.

### 1. Fork & Clone

```bash
git clone https://github.com/Techhackontime999/NEURAL-AURORA.git
cd NEURAL-AURORA
```

### 2. Install Dependencies

```bash
npm install
```

### 3. Run Locally

```bash
npm run dev
# App running at http://localhost:3000
```

### 4. Customize Your Content

Open the `data/` folder and update the config files with your own:

- Name and bio
- Projects and descriptions
- Skills and technologies
- Social links and contact info

No deep code knowledge required.

### 5. Deploy to Vercel

```bash
# Push to your GitHub fork, then:
# 1. Go to vercel.com
# 2. Import your forked repository
# 3. Click Deploy — done.
```

Vercel auto-deploys on every push to `main`. Zero configuration needed.

> **Tip:** You can also click the button below to deploy instantly.
>
> [![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https://github.com/Techhackontime999/NEURAL-AURORA)

---

## Roadmap

Neural Aurora is actively evolving across planned phases.

### ✅ v1 — Foundation *(live now)*
- Live platform with neural-inspired UI
- Fully responsive across all devices
- Open-source repository on GitHub
- Vercel deployment with CI/CD
- Reusable component architecture
- Dynamic content data layer

### 🔄 v2 — CMS Integration *(near)*
- Headless CMS support (Sanity / Contentful)
- Visual dashboard for content updates
- No-code portfolio management for non-developers

### 📋 v3 — Theme Engine *(planned)*
- Switchable themes and color palettes
- Community-contributed theme system
- One-click visual customization panel

### 📊 v4 — Analytics & Insights *(future)*
- Built-in visitor analytics
- Project view tracking
- Engagement insights — privacy-friendly and self-hosted

### 🌐 v5 — Community Ecosystem *(vision)*
- Plugin and extension system
- Community component library
- Showcase gallery of Neural Aurora deployments worldwide

---

## Contributing

Neural Aurora is open source and community-first. Every contribution — big or small — matters.

Whether you're fixing a typo, improving a component, adding a feature, or sharing ideas — you are welcome here.

### How to Contribute

**1. Fork the repository**
```bash
git fork https://github.com/Techhackontime999/NEURAL-AURORA
```

**2. Create a feature branch**
```bash
git checkout -b feature/your-feature-name
```

**3. Make your changes**  
Keep commits focused and descriptive.

**4. Push and open a pull request**
```bash
git push origin feature/your-feature-name
```
Describe what you changed and why. Screenshots help a lot for UI changes.

**5. Engage in review**  
Feedback is part of the process, not a blocker.

### Ways to Contribute Without Code

- ⭐ Star the repository
- 🐛 Report bugs via GitHub Issues
- 💡 Suggest features in Discussions
- 📣 Share the project with other developers
- 📝 Improve this wiki or the README

> All contributors will be recognized in the project. Open source is built by communities, not individuals.

---

## Author

**Amit Kumar**  
Full-Stack Developer · UI/UX Architect · Open-Source Builder  
GitHub: [[@Techhackontime999](https://github.com/Techhackontime999)](https://github.com/Techhackontime999)

Amit is a full-stack developer and UI/UX architect passionate about building accessible, scalable, and beautiful web systems. Neural Aurora reflects his belief that every developer deserves great tooling — regardless of their background or resources.

His work spans full-stack development, UI/UX engineering, open-source collaboration, and scalable web architecture. Neural Aurora is one expression of all four.

---

## License

Neural Aurora is released under the **MIT License** — free to use, fork, modify, and distribute. See the [`[LICENSE](https://claude.ai/chat/LICENSE)`](./LICENSE) file in the repository for full terms.

---

<div align="center">

**Neural Aurora** — Built with passion. Open to all.

[[Live Site](https://neural-aurora.vercel.app/)](https://neural-aurora.vercel.app) · [[Repository](https://github.com/Techhackontime999/NEURAL-AURORA)](https://github.com/Techhackontime999/NEURAL-AURORA) · [[Report a Bug](https://github.com/Techhackontime999/NEURAL-AURORA/issues)](https://github.com/Techhackontime999/NEURAL-AURORA/issues) · [[Request a Feature](https://github.com/Techhackontime999/NEURAL-AURORA/issues)](https://github.com/Techhackontime999/NEURAL-AURORA/issues)

*Made by Amit Kumar (Techhackontime999)*

</div>