Welcome to the NEURAL-AURORA wiki!

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Neural Aurora — Wiki</title>
<link href="https://fonts.googleapis.com/css2?family=DM+Serif+Display:ital@0;1&family=DM+Mono:wght@400;500&family=Sora:wght@300;400;500;600&display=swap" rel="stylesheet">
<style>
  :root {
    --bg: #0a0a0f;
    --surface: #111118;
    --surface2: #18181f;
    --border: rgba(255,255,255,0.07);
    --border2: rgba(255,255,255,0.12);
    --text: #e8e8f0;
    --muted: #7a7a94;
    --faint: #3a3a52;
    --purple: #9d8fff;
    --purple-dim: #6c5fd4;
    --teal: #4ecdc4;
    --coral: #ff7c5c;
    --gold: #f4c430;
    --accent: #c8b5ff;
  }

  *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

  html { scroll-behavior: smooth; }

  body {
    background: var(--bg);
    color: var(--text);
    font-family: 'Sora', sans-serif;
    font-size: 15px;
    line-height: 1.75;
    min-height: 100vh;
  }

  /* Layout */
  .layout {
    display: grid;
    grid-template-columns: 240px 1fr;
    min-height: 100vh;
  }

  /* Sidebar */
  .sidebar {
    background: var(--surface);
    border-right: 1px solid var(--border);
    padding: 2rem 0;
    position: sticky;
    top: 0;
    height: 100vh;
    overflow-y: auto;
  }

  .sidebar-brand {
    padding: 0 1.5rem 1.5rem;
    border-bottom: 1px solid var(--border);
    margin-bottom: 1.5rem;
  }

  .brand-tag {
    font-family: 'DM Mono', monospace;
    font-size: 9px;
    letter-spacing: 0.2em;
    color: var(--purple);
    text-transform: uppercase;
    margin-bottom: 4px;
  }

  .brand-name {
    font-family: 'DM Serif Display', serif;
    font-size: 20px;
    color: var(--text);
    letter-spacing: 0.01em;
  }

  .brand-name span { color: var(--purple); }

  .sidebar-version {
    display: inline-block;
    margin-top: 6px;
    font-family: 'DM Mono', monospace;
    font-size: 10px;
    color: var(--muted);
    background: var(--surface2);
    border: 1px solid var(--border);
    border-radius: 4px;
    padding: 2px 8px;
  }

  .nav-section {
    padding: 0 1rem;
    margin-bottom: 1.5rem;
  }

  .nav-section-label {
    font-size: 9px;
    font-family: 'DM Mono', monospace;
    letter-spacing: 0.18em;
    text-transform: uppercase;
    color: var(--faint);
    padding: 0 0.5rem;
    margin-bottom: 0.5rem;
  }

  .nav-link {
    display: flex;
    align-items: center;
    gap: 8px;
    padding: 7px 10px;
    border-radius: 8px;
    color: var(--muted);
    text-decoration: none;
    font-size: 13px;
    font-weight: 400;
    transition: all 0.15s;
    cursor: pointer;
  }

  .nav-link:hover { background: var(--surface2); color: var(--text); }
  .nav-link.active { background: rgba(157,143,255,0.1); color: var(--accent); }

  .nav-dot {
    width: 4px; height: 4px; border-radius: 50%;
    background: var(--faint); flex-shrink: 0;
    transition: background 0.15s;
  }

  .nav-link.active .nav-dot,
  .nav-link:hover .nav-dot { background: var(--purple); }

  /* Main content */
  .main {
    padding: 0;
    overflow-x: hidden;
  }

  /* Hero */
  .hero {
    padding: 5rem 4rem 4rem;
    border-bottom: 1px solid var(--border);
    position: relative;
    overflow: hidden;
  }

  .hero::before {
    content: '';
    position: absolute;
    top: -60px; left: -60px;
    width: 400px; height: 400px;
    border-radius: 50%;
    background: radial-gradient(circle, rgba(157,143,255,0.08) 0%, transparent 70%);
    pointer-events: none;
  }

  .hero::after {
    content: '';
    position: absolute;
    bottom: -80px; right: -40px;
    width: 300px; height: 300px;
    border-radius: 50%;
    background: radial-gradient(circle, rgba(78,205,196,0.06) 0%, transparent 70%);
    pointer-events: none;
  }

  .hero-eyebrow {
    font-family: 'DM Mono', monospace;
    font-size: 11px;
    letter-spacing: 0.2em;
    color: var(--purple);
    text-transform: uppercase;
    margin-bottom: 1rem;
  }

  .hero-title {
    font-family: 'DM Serif Display', serif;
    font-size: clamp(2.5rem, 5vw, 3.8rem);
    line-height: 1.1;
    color: var(--text);
    margin-bottom: 1.25rem;
  }

  .hero-title em {
    font-style: italic;
    color: var(--purple);
  }

  .hero-desc {
    font-size: 16px;
    color: var(--muted);
    max-width: 560px;
    line-height: 1.8;
    margin-bottom: 2rem;
  }

  .hero-meta {
    display: flex;
    gap: 1rem;
    flex-wrap: wrap;
  }

  .meta-chip {
    display: flex;
    align-items: center;
    gap: 6px;
    background: var(--surface2);
    border: 1px solid var(--border);
    border-radius: 20px;
    padding: 5px 14px;
    font-size: 12px;
    color: var(--muted);
  }

  .meta-chip .dot { width: 6px; height: 6px; border-radius: 50%; }

  /* Content area */
  .content {
    padding: 3.5rem 4rem;
    max-width: 860px;
  }

  /* Sections */
  .wiki-section {
    margin-bottom: 4rem;
    padding-bottom: 4rem;
    border-bottom: 1px solid var(--border);
  }

  .wiki-section:last-child {
    border-bottom: none;
  }

  .section-id {
    font-family: 'DM Mono', monospace;
    font-size: 10px;
    letter-spacing: 0.18em;
    color: var(--purple-dim);
    text-transform: uppercase;
    margin-bottom: 0.6rem;
  }

  .section-title {
    font-family: 'DM Serif Display', serif;
    font-size: 2rem;
    color: var(--text);
    margin-bottom: 1.25rem;
    line-height: 1.2;
  }

  .section-lead {
    font-size: 15px;
    color: var(--muted);
    line-height: 1.8;
    margin-bottom: 2rem;
    max-width: 640px;
  }

  p { color: var(--muted); line-height: 1.8; margin-bottom: 1rem; }
  p strong { color: var(--text); font-weight: 500; }

  h3 {
    font-family: 'Sora', sans-serif;
    font-size: 14px;
    font-weight: 600;
    color: var(--text);
    margin: 2rem 0 0.75rem;
    letter-spacing: 0.01em;
  }

  /* Feature grid */
  .feat-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
    gap: 12px;
    margin: 1.5rem 0;
  }

  .feat-card {
    background: var(--surface);
    border: 1px solid var(--border);
    border-radius: 12px;
    padding: 1.25rem;
    transition: border-color 0.2s;
  }

  .feat-card:hover { border-color: var(--border2); }

  .feat-icon {
    width: 32px; height: 32px; border-radius: 8px;
    display: flex; align-items: center; justify-content: center;
    font-size: 15px; margin-bottom: 0.75rem;
  }

  .feat-name {
    font-size: 13px; font-weight: 500; color: var(--text);
    margin-bottom: 4px;
  }

  .feat-desc {
    font-size: 12px; color: var(--muted); line-height: 1.6;
  }

  /* Stack table */
  .stack-table {
    width: 100%; border-collapse: collapse; margin: 1.5rem 0;
    font-size: 13px;
  }

  .stack-table th {
    text-align: left;
    font-family: 'DM Mono', monospace;
    font-size: 10px;
    letter-spacing: 0.12em;
    text-transform: uppercase;
    color: var(--faint);
    padding: 0 1rem 0.75rem;
    border-bottom: 1px solid var(--border);
  }

  .stack-table th:first-child { padding-left: 0; }

  .stack-table td {
    padding: 0.75rem 1rem;
    border-bottom: 1px solid var(--border);
    color: var(--muted);
    vertical-align: top;
  }

  .stack-table td:first-child { padding-left: 0; color: var(--text); font-weight: 500; }
  .stack-table tr:last-child td { border-bottom: none; }

  .tag {
    display: inline-block;
    font-family: 'DM Mono', monospace;
    font-size: 10px;
    padding: 2px 8px;
    border-radius: 4px;
    background: rgba(157,143,255,0.1);
    color: var(--accent);
    border: 1px solid rgba(157,143,255,0.2);
    margin-right: 4px;
  }

  /* Code block */
  .code-block {
    background: var(--surface);
    border: 1px solid var(--border);
    border-radius: 10px;
    overflow: hidden;
    margin: 1.5rem 0;
  }

  .code-header {
    display: flex; align-items: center; justify-content: space-between;
    padding: 0.75rem 1rem;
    border-bottom: 1px solid var(--border);
  }

  .code-filename {
    font-family: 'DM Mono', monospace;
    font-size: 11px; color: var(--muted);
  }

  .code-dots { display: flex; gap: 5px; }
  .code-dots span {
    width: 10px; height: 10px; border-radius: 50%;
  }

  pre {
    font-family: 'DM Mono', monospace;
    font-size: 12px;
    color: #b8b8d0;
    padding: 1.25rem;
    overflow-x: auto;
    line-height: 1.7;
  }

  .kw { color: var(--purple); }
  .str { color: var(--teal); }
  .cm { color: var(--faint); }
  .fn { color: var(--gold); }
  .num { color: var(--coral); }

  /* Callout */
  .callout {
    background: rgba(157,143,255,0.06);
    border: 1px solid rgba(157,143,255,0.15);
    border-radius: 10px;
    padding: 1rem 1.25rem;
    margin: 1.5rem 0;
    font-size: 13px;
    color: var(--muted);
    line-height: 1.65;
  }

  .callout strong { color: var(--accent); font-weight: 500; }

  .callout-teal {
    background: rgba(78,205,196,0.05);
    border-color: rgba(78,205,196,0.15);
  }
  .callout-teal strong { color: var(--teal); }

  /* Timeline */
  .timeline { margin: 1.5rem 0; }
  .tl-item {
    display: grid;
    grid-template-columns: 80px 1fr;
    gap: 0 1.5rem;
    margin-bottom: 1.5rem;
    align-items: start;
  }

  .tl-phase {
    font-family: 'DM Mono', monospace;
    font-size: 10px;
    color: var(--purple);
    padding-top: 3px;
    text-align: right;
    white-space: nowrap;
  }

  .tl-content {
    border-left: 1px solid var(--border2);
    padding-left: 1.25rem;
    padding-bottom: 1rem;
    position: relative;
  }

  .tl-content::before {
    content: '';
    position: absolute;
    left: -4px; top: 6px;
    width: 7px; height: 7px;
    border-radius: 50%;
    background: var(--purple-dim);
    border: 1px solid var(--bg);
  }

  .tl-name { font-size: 13px; font-weight: 500; color: var(--text); margin-bottom: 3px; }
  .tl-desc { font-size: 12px; color: var(--muted); line-height: 1.6; }

  /* Pills row */
  .pills { display: flex; flex-wrap: wrap; gap: 8px; margin: 1rem 0; }
  .pill {
    display: inline-block;
    padding: 4px 12px;
    border-radius: 20px;
    font-size: 12px;
    border: 1px solid var(--border2);
    color: var(--muted);
  }

  /* Links */
  .wiki-link {
    display: inline-flex; align-items: center; gap: 6px;
    color: var(--accent);
    text-decoration: none;
    font-size: 13px;
    border-bottom: 1px solid rgba(200,181,255,0.3);
    transition: border-color 0.15s;
  }
  .wiki-link:hover { border-color: var(--accent); }

  /* Responsive */
  @media (max-width: 768px) {
    .layout { grid-template-columns: 1fr; }
    .sidebar { display: none; }
    .hero { padding: 3rem 1.5rem 2.5rem; }
    .content { padding: 2rem 1.5rem; }
  }
</style>
</head>
<body>

<div class="layout">

  <!-- Sidebar -->
  <aside class="sidebar">
    <div class="sidebar-brand">
      <div class="brand-tag">Open Source</div>
      <div class="brand-name">Neural <span>Aurora</span></div>
      <span class="sidebar-version">wiki v1.0</span>
    </div>

    <nav>
      <div class="nav-section">
        <div class="nav-section-label">Introduction</div>
        <a class="nav-link active" href="#overview"><span class="nav-dot"></span>Overview</a>
        <a class="nav-link" href="#why"><span class="nav-dot"></span>Why it exists</a>
        <a class="nav-link" href="#features"><span class="nav-dot"></span>Key features</a>
      </div>

      <div class="nav-section">
        <div class="nav-section-label">Technical</div>
        <a class="nav-link" href="#stack"><span class="nav-dot"></span>Tech stack</a>
        <a class="nav-link" href="#architecture"><span class="nav-dot"></span>Architecture</a>
        <a class="nav-link" href="#quickstart"><span class="nav-dot"></span>Quick start</a>
      </div>

      <div class="nav-section">
        <div class="nav-section-label">Project</div>
        <a class="nav-link" href="#roadmap"><span class="nav-dot"></span>Roadmap</a>
        <a class="nav-link" href="#contribute"><span class="nav-dot"></span>Contributing</a>
        <a class="nav-link" href="#author"><span class="nav-dot"></span>Author</a>
      </div>
    </nav>
  </aside>

  <!-- Main -->
  <main class="main">

    <!-- Hero -->
    <div class="hero">
      <div class="hero-eyebrow">Project Wiki · Open Source</div>
      <h1 class="hero-title">Neural <em>Aurora</em></h1>
      <p class="hero-desc">A full-stack, open-source portfolio platform built for developers, students, freelancers, and professionals who want more than a static page.</p>
      <div class="hero-meta">
        <div class="meta-chip"><div class="dot" style="background:#9d8fff"></div>Open Source</div>
        <div class="meta-chip"><div class="dot" style="background:#4ecdc4"></div>Full Stack</div>
        <div class="meta-chip"><div class="dot" style="background:#f4c430"></div>Vercel Deployed</div>
        <div class="meta-chip"><div class="dot" style="background:#ff7c5c"></div>MIT License</div>
      </div>
    </div>

    <div class="content">

      <!-- Overview -->
      <section class="wiki-section" id="overview">
        <div class="section-id">§ 01 · overview</div>
        <h2 class="section-title">What is Neural Aurora?</h2>
        <p class="section-lead">Neural Aurora is a reusable, scalable portfolio ecosystem — not just another template. It is a living platform built for the next generation of developers.</p>

        <p>Unlike traditional portfolio websites that are hardcoded, single-use, and rebuilt from scratch each time, Neural Aurora is engineered as a <strong>platform</strong> — dynamic, modular, and open to anyone who wants to own their digital identity without reinventing the wheel.</p>

        <p>The project was created by <strong>Amit Kumar (Techhackontime999)</strong> as a response to a simple but frustrating reality: every developer spends hours building and rebuilding the same portfolio infrastructure. Neural Aurora solves this once, and opens the solution to the community.</p>

        <div class="callout">
          <strong>Core philosophy</strong> — Neural Aurora is not a product you use. It is infrastructure you own. Fork it, customize it, deploy it, and make it yours.
        </div>

        <p>The live deployment can be explored at <a class="wiki-link" href="https://neural-aurora.vercel.app" target="_blank">neural-aurora.vercel.app ↗</a> and the full source is available on <a class="wiki-link" href="https://github.com/Techhackontime999/NEURAL-AURORA" target="_blank">GitHub ↗</a>.</p>
      </section>

      <!-- Why -->
      <section class="wiki-section" id="why">
        <div class="section-id">§ 02 · motivation</div>
        <h2 class="section-title">Why it exists</h2>
        <p class="section-lead">The project was born from a question: why does every developer rebuild the same portfolio system from scratch?</p>

        <p>The developer community has an invisible tax — the <strong>portfolio rebuild cycle</strong>. You start a new role, a freelance project, or a personal rebrand. You need a portfolio. So you pick a template, fight with a CSS framework, hardcode your projects, deploy it, and move on. Then six months later, you do it all again.</p>

        <p>Neural Aurora breaks this cycle. It is designed to be <strong>set up once and grown continuously</strong> — a digital identity infrastructure that evolves with you rather than being replaced by you.</p>

        <h3>Who is it for?</h3>
        <div class="pills">
          <span class="pill">Computer science students</span>
          <span class="pill">Full-stack developers</span>
          <span class="pill">Freelancers</span>
          <span class="pill">UI/UX designers</span>
          <span class="pill">Open-source contributors</span>
          <span class="pill">Career switchers</span>
          <span class="pill">Professionals building a brand</span>
        </div>

        <div class="callout callout-teal">
          <strong>The guiding vision</strong> — Accessible personal branding infrastructure for the next generation of developers. Not premium. Not paywalled. Open to all.
        </div>
      </section>

      <!-- Features -->
      <section class="wiki-section" id="features">
        <div class="section-id">§ 03 · features</div>
        <h2 class="section-title">Key features</h2>
        <p class="section-lead">Neural Aurora ships with a set of carefully designed capabilities out of the box.</p>

        <div class="feat-grid">
          <div class="feat-card">
            <div class="feat-icon" style="background:rgba(157,143,255,0.12)">◈</div>
            <div class="feat-name">Modern UI/UX architecture</div>
            <div class="feat-desc">Neural-inspired visual design with intentional, memorable aesthetics — not a generic template.</div>
          </div>
          <div class="feat-card">
            <div class="feat-icon" style="background:rgba(78,205,196,0.12)">⟳</div>
            <div class="feat-name">Dynamic portfolio management</div>
            <div class="feat-desc">Content is not hardcoded. Update your projects, skills, and profile without touching the codebase.</div>
          </div>
          <div class="feat-card">
            <div class="feat-icon" style="background:rgba(244,196,48,0.12)">⬡</div>
            <div class="feat-name">Reusable component system</div>
            <div class="feat-desc">Every UI element is a modular, composable component — swap, extend, or remove without breaking anything.</div>
          </div>
          <div class="feat-card">
            <div class="feat-icon" style="background:rgba(255,124,92,0.12)">◎</div>
            <div class="feat-name">Responsive & interactive</div>
            <div class="feat-desc">Works beautifully on every screen size. Interactions and animations feel intentional, not decorative.</div>
          </div>
          <div class="feat-card">
            <div class="feat-icon" style="background:rgba(157,143,255,0.12)">⚡</div>
            <div class="feat-name">Performance optimized</div>
            <div class="feat-desc">Built with speed in mind. Fast load, clean rendering — because a slow portfolio is a bad first impression.</div>
          </div>
          <div class="feat-card">
            <div class="feat-icon" style="background:rgba(78,205,196,0.12)">⊛</div>
            <div class="feat-name">Full-stack open source</div>
            <div class="feat-desc">Every line of code is public. Fork, customize, deploy — and contribute back if you want.</div>
          </div>
        </div>
      </section>

      <!-- Stack -->
      <section class="wiki-section" id="stack">
        <div class="section-id">§ 04 · technical</div>
        <h2 class="section-title">Tech stack</h2>
        <p class="section-lead">Neural Aurora is built with modern, production-grade technologies chosen for developer experience and performance.</p>

        <table class="stack-table">
          <thead>
            <tr>
              <th>Layer</th>
              <th>Technology</th>
              <th>Purpose</th>
            </tr>
          </thead>
          <tbody>
            <tr>
              <td>Frontend</td>
              <td><span class="tag">React</span> / <span class="tag">Next.js</span></td>
              <td>Component-driven UI with server-side rendering and routing</td>
            </tr>
            <tr>
              <td>Styling</td>
              <td><span class="tag">CSS Modules</span> / <span class="tag">Tailwind</span></td>
              <td>Scoped, maintainable styles with utility-first flexibility</td>
            </tr>
            <tr>
              <td>Backend</td>
              <td><span class="tag">Node.js</span> / <span class="tag">API Routes</span></td>
              <td>Full-stack logic, data handling, and server-side operations</td>
            </tr>
            <tr>
              <td>Deployment</td>
              <td><span class="tag">Vercel</span></td>
              <td>Zero-config CI/CD with edge network delivery</td>
            </tr>
            <tr>
              <td>Version Control</td>
              <td><span class="tag">Git</span> / <span class="tag">GitHub</span></td>
              <td>Open-source collaboration, issues, and pull requests</td>
            </tr>
          </tbody>
        </table>
      </section>

      <!-- Architecture -->
      <section class="wiki-section" id="architecture">
        <div class="section-id">§ 05 · architecture</div>
        <h2 class="section-title">Architecture overview</h2>
        <p class="section-lead">Neural Aurora follows a clean separation of concerns across presentation, logic, and data layers.</p>

        <p>The project is structured around <strong>reusable, self-contained components</strong>. Each section of the portfolio — hero, projects, skills, contact — lives in its own module, styled independently, and wired to a central data layer. This means you can extend, remove, or replace any section without cascade-breaking the rest of the platform.</p>

        <h3>Folder structure (simplified)</h3>
        <div class="code-block">
          <div class="code-header">
            <span class="code-filename">NEURAL-AURORA/</span>
            <div class="code-dots">
              <span style="background:#ff5f57"></span>
              <span style="background:#febc2e"></span>
              <span style="background:#28c840"></span>
            </div>
          </div>
          <pre><span class="cm">├── components/</span>       <span class="cm"># Reusable UI components</span>
<span class="cm">│   ├── Hero/</span>
<span class="cm">│   ├── Projects/</span>
<span class="cm">│   ├── Skills/</span>
<span class="cm">│   └── Contact/</span>
<span class="cm">├── pages/</span>            <span class="cm"># Next.js page routes</span>
<span class="cm">│   ├── index.js</span>
<span class="cm">│   └── api/</span>         <span class="cm"># Backend API routes</span>
<span class="cm">├── data/</span>             <span class="cm"># Portfolio content & config</span>
<span class="cm">├── styles/</span>           <span class="cm"># Global & module CSS</span>
<span class="cm">├── public/</span>           <span class="cm"># Static assets</span>
<span class="cm">└── package.json</span></pre>
        </div>

        <p>Content lives in the <strong>data</strong> layer — separated from presentation — so customizing the portfolio is as simple as editing a config file rather than hunting through component code.</p>
      </section>

      <!-- Quick Start -->
      <section class="wiki-section" id="quickstart">
        <div class="section-id">§ 06 · getting started</div>
        <h2 class="section-title">Quick start</h2>
        <p class="section-lead">Clone, install, and run Neural Aurora locally in under 5 minutes.</p>

        <h3>1. Clone the repository</h3>
        <div class="code-block">
          <div class="code-header">
            <span class="code-filename">terminal</span>
            <div class="code-dots">
              <span style="background:#ff5f57"></span>
              <span style="background:#febc2e"></span>
              <span style="background:#28c840"></span>
            </div>
          </div>
          <pre><span class="kw">git</span> clone https://github.com/Techhackontime999/NEURAL-AURORA.git
<span class="kw">cd</span> NEURAL-AURORA</pre>
        </div>

        <h3>2. Install dependencies</h3>
        <div class="code-block">
          <div class="code-header">
            <span class="code-filename">terminal</span>
            <div class="code-dots">
              <span style="background:#ff5f57"></span>
              <span style="background:#febc2e"></span>
              <span style="background:#28c840"></span>
            </div>
          </div>
          <pre><span class="kw">npm</span> install</pre>
        </div>

        <h3>3. Run locally</h3>
        <div class="code-block">
          <div class="code-header">
            <span class="code-filename">terminal</span>
            <div class="code-dots">
              <span style="background:#ff5f57"></span>
              <span style="background:#febc2e"></span>
              <span style="background:#28c840"></span>
            </div>
          </div>
          <pre><span class="kw">npm</span> run dev
<span class="cm"># App running at http://localhost:3000</span></pre>
        </div>

        <h3>4. Customize your content</h3>
        <p>Open the <code style="font-family:'DM Mono',monospace;font-size:12px;color:var(--accent);background:rgba(157,143,255,0.1);padding:2px 6px;border-radius:4px">data/</code> folder and update the config files with your own name, projects, skills, and links. No deep code knowledge required.</p>

        <div class="callout callout-teal">
          <strong>Deploy to Vercel</strong> — Push to your GitHub fork and import the repo into Vercel. It deploys automatically on every push, zero configuration needed.
        </div>
      </section>

      <!-- Roadmap -->
      <section class="wiki-section" id="roadmap">
        <div class="section-id">§ 07 · roadmap</div>
        <h2 class="section-title">Roadmap</h2>
        <p class="section-lead">Neural Aurora is actively evolving. Here's what's planned across upcoming phases.</p>

        <div class="timeline">
          <div class="tl-item">
            <div class="tl-phase">Now</div>
            <div class="tl-content">
              <div class="tl-name">v1 — Foundation</div>
              <div class="tl-desc">Live platform, responsive UI, open-source repository, Vercel deployment, reusable components, dynamic content layer.</div>
            </div>
          </div>
          <div class="tl-item">
            <div class="tl-phase">Near</div>
            <div class="tl-content">
              <div class="tl-name">v2 — CMS Integration</div>
              <div class="tl-desc">Headless CMS support (Sanity / Contentful) so non-developers can update portfolio content through a visual dashboard.</div>
            </div>
          </div>
          <div class="tl-item">
            <div class="tl-phase">Planned</div>
            <div class="tl-content">
              <div class="tl-name">v3 — Theme Engine</div>
              <div class="tl-desc">Switchable themes and color palettes. Community-contributed theme marketplace. One-click visual customization.</div>
            </div>
          </div>
          <div class="tl-item">
            <div class="tl-phase">Future</div>
            <div class="tl-content">
              <div class="tl-name">v4 — Analytics & Insights</div>
              <div class="tl-desc">Built-in visitor analytics, project view tracking, and engagement insights — all privacy-friendly and self-hosted.</div>
            </div>
          </div>
          <div class="tl-item">
            <div class="tl-phase">Vision</div>
            <div class="tl-content">
              <div class="tl-name">v5 — Community Ecosystem</div>
              <div class="tl-desc">Plugin system, community component library, and a showcase gallery of Neural Aurora deployments from the developer community.</div>
            </div>
          </div>
        </div>
      </section>

      <!-- Contribute -->
      <section class="wiki-section" id="contribute">
        <div class="section-id">§ 08 · contributing</div>
        <h2 class="section-title">Contributing</h2>
        <p class="section-lead">Neural Aurora is open source and community-first. Every contribution — big or small — matters.</p>

        <p>Whether you're fixing a typo, improving a component, adding a feature, or sharing ideas — you're welcome here. The project follows a simple contribution model:</p>

        <h3>How to contribute</h3>
        <p><strong>1. Fork the repository</strong> on GitHub and create a feature branch from <code style="font-family:'DM Mono',monospace;font-size:12px;color:var(--accent);background:rgba(157,143,255,0.1);padding:2px 6px;border-radius:4px">main</code>.</p>
        <p><strong>2. Make your changes</strong> — keep commits focused and descriptive.</p>
        <p><strong>3. Open a pull request</strong> — describe what you changed and why. Screenshots help a lot for UI changes.</p>
        <p><strong>4. Engage in review</strong> — feedback is part of the process, not a blocker.</p>

        <div class="callout">
          <strong>Not a coder?</strong> You can still contribute by starring the repo, sharing the project, reporting bugs as GitHub issues, or giving feedback on features you'd like to see.
        </div>

        <p>All contributors will be recognized in the project. Open source is built by communities, not individuals.</p>
      </section>

      <!-- Author -->
      <section class="wiki-section" id="author">
        <div class="section-id">§ 09 · author</div>
        <h2 class="section-title">Author</h2>

        <div style="display:flex;align-items:center;gap:1.25rem;margin:1.5rem 0;padding:1.25rem;background:var(--surface);border:1px solid var(--border);border-radius:12px">
          <div style="width:52px;height:52px;border-radius:50%;background:linear-gradient(135deg,#9d8fff,#4ecdc4);display:flex;align-items:center;justify-content:center;font-family:'DM Serif Display',serif;font-size:20px;color:#fff;flex-shrink:0">A</div>
          <div>
            <div style="font-size:15px;font-weight:500;color:var(--text)">Amit Kumar</div>
            <div style="font-size:12px;color:var(--muted);margin-top:2px">Full-Stack Developer · UI/UX Architect · Open-Source Builder</div>
            <div style="font-family:'DM Mono',monospace;font-size:11px;color:var(--purple);margin-top:4px">@Techhackontime999</div>
          </div>
        </div>

        <p>Amit is a full-stack developer and UI/UX architect passionate about building accessible, scalable, and beautiful web systems. Neural Aurora reflects his belief that every developer deserves great tooling — regardless of their background or resources.</p>

        <p>His interests span <strong>full-stack development</strong>, <strong>UI/UX engineering</strong>, <strong>open-source collaboration</strong>, and <strong>scalable web architecture</strong>. Neural Aurora is one expression of all four.</p>

        <div style="display:flex;gap:10px;margin-top:1.5rem;flex-wrap:wrap">
          <a class="wiki-link" href="https://neural-aurora.vercel.app" target="_blank">Live site ↗</a>
          <a class="wiki-link" href="https://github.com/Techhackontime999/NEURAL-AURORA" target="_blank">GitHub repository ↗</a>
        </div>
      </section>

    </div>
  </main>

</div>

<script>
  const links = document.querySelectorAll('.nav-link');
  const sections = document.querySelectorAll('.wiki-section');

  const observer = new IntersectionObserver((entries) => {
    entries.forEach(entry => {
      if (entry.isIntersecting) {
        links.forEach(l => l.classList.remove('active'));
        const id = entry.target.id;
        const active = document.querySelector(`.nav-link[href="#${id}"]`);
        if (active) active.classList.add('active');
      }
    });
  }, { threshold: 0.3 });

  sections.forEach(s => observer.observe(s));

  links.forEach(link => {
    link.addEventListener('click', e => {
      e.preventDefault();
      const target = document.querySelector(link.getAttribute('href'));
      if (target) target.scrollIntoView({ behavior: 'smooth' });
    });
  });
</script>

</body>
</html>