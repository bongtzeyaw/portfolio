# Under-Construction Portfolio Page Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Publish a single static `index.html` placeholder page for Bong Tze Yaw's portfolio, servable as-is by GitHub Pages.

**Architecture:** One hand-written HTML file at the repository root with all CSS embedded in a `<style>` block. No JavaScript, no build step, no external assets.

**Tech Stack:** HTML5 + CSS only.

## Global Constraints

- Exactly one deliverable file: `index.html` at the repo root.
- No JavaScript, no external requests (fonts, images, scripts, stylesheets).
- System font stack only.
- Light/dark theme via `prefers-color-scheme` media query.
- External links use `target="_blank"` with `rel="noopener noreferrer"`.
- Copy (verbatim from spec): name "Bong Tze Yaw" + "(you can call me Yaw)"; role "Ruby on Rails backend engineer"; languages "English, Chinese, Malay, French, Japanese"; notice "🚧 This site is under construction — stay tuned!".
- Links: https://github.com/bongtzeyaw and https://www.linkedin.com/in/bongtzeyaw/
- **No git commits by the agent.** The user performs all git operations themselves.

---

### Task 1: index.html

**Files:**
- Create: `index.html`

**Interfaces:**
- Consumes: nothing (greenfield).
- Produces: the complete site. GitHub Pages (main branch, root) serves it with no further configuration.

- [ ] **Step 1: Write `index.html` at the repo root with exactly this content**

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="description" content="Portfolio of Bong Tze Yaw, Ruby on Rails backend engineer. Site under construction.">
  <title>Bong Tze Yaw — Backend Engineer</title>
  <style>
    :root {
      --bg: #f5f5f4;
      --card-bg: #ffffff;
      --text: #1c1917;
      --muted: #57534e;
      --accent: #b91c1c;
      --border: #e7e5e4;
      --notice-bg: #fef3c7;
      --notice-text: #92400e;
      --shadow: 0 10px 30px rgba(0, 0, 0, 0.08);
    }
    @media (prefers-color-scheme: dark) {
      :root {
        --bg: #171412;
        --card-bg: #211d1a;
        --text: #f5f5f4;
        --muted: #a8a29e;
        --accent: #f87171;
        --border: #35302c;
        --notice-bg: #3a2e14;
        --notice-text: #fcd34d;
        --shadow: 0 10px 30px rgba(0, 0, 0, 0.4);
      }
    }
    * { margin: 0; padding: 0; box-sizing: border-box; }
    body {
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto,
        "Helvetica Neue", Arial, sans-serif;
      background: var(--bg);
      color: var(--text);
      min-height: 100svh;
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 1.5rem;
      line-height: 1.6;
    }
    main {
      background: var(--card-bg);
      border: 1px solid var(--border);
      border-radius: 16px;
      box-shadow: var(--shadow);
      max-width: 34rem;
      width: 100%;
      padding: 2.5rem 2rem;
      text-align: center;
    }
    h1 { font-size: 2rem; letter-spacing: -0.02em; }
    .nickname { color: var(--muted); font-size: 1rem; font-weight: 400; }
    .role {
      margin-top: 0.5rem;
      font-size: 1.125rem;
      color: var(--accent);
      font-weight: 600;
    }
    .fact { margin-top: 1.25rem; color: var(--muted); font-size: 0.95rem; }
    .links {
      margin-top: 1.5rem;
      display: flex;
      gap: 1rem;
      justify-content: center;
      flex-wrap: wrap;
    }
    .links a {
      color: var(--text);
      text-decoration: none;
      font-weight: 600;
      font-size: 0.95rem;
      padding: 0.5rem 1.25rem;
      border: 1px solid var(--border);
      border-radius: 999px;
      transition: border-color 0.2s ease;
    }
    .links a:hover, .links a:focus-visible { border-color: var(--accent); }
    .notice {
      margin-top: 2rem;
      background: var(--notice-bg);
      color: var(--notice-text);
      border-radius: 10px;
      padding: 0.75rem 1rem;
      font-size: 0.95rem;
      font-weight: 500;
    }
  </style>
</head>
<body>
  <main>
    <h1>Bong Tze Yaw <span class="nickname">(you can call me Yaw)</span></h1>
    <p class="role">Ruby on Rails backend engineer</p>
    <p class="fact">Fun fact: I can speak up to 5 languages — English, Chinese, Malay, French and Japanese.</p>
    <div class="links">
      <a href="https://github.com/bongtzeyaw" target="_blank" rel="noopener noreferrer">GitHub</a>
      <a href="https://www.linkedin.com/in/bongtzeyaw/" target="_blank" rel="noopener noreferrer">LinkedIn</a>
    </div>
    <p class="notice">🚧 This site is under construction — stay tuned!</p>
  </main>
</body>
</html>
```

- [ ] **Step 2: Verify the page renders**

Open `index.html` in a browser (or load it headlessly and screenshot). Check:
- Card is centered, all five content items present and readable.
- Both links point to the correct URLs and open in a new tab.
- Page renders sensibly at a narrow (~375px) width.
- Dark mode: colors switch when the OS theme is dark.

Expected: all checks pass with no layout breakage.

- [ ] **Step 3: Hand off to user**

No commit (user handles git). User enables GitHub Pages: repo Settings → Pages → deploy from branch `main`, root directory.
