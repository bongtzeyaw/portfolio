# Portfolio "Under Construction" Page — Design

**Date:** 2026-08-02
**Status:** Approved

## Purpose

A single-page static placeholder for Bong Tze Yaw's portfolio site, hosted on
GitHub Pages, to be replaced by a full portfolio later. It announces the site
is under construction and shows basic identity info and contact links.

## Approach

Hand-written static HTML, zero build tools. One file: `index.html` at the
repository root (GitHub Pages serves it directly from the `main` branch).
CSS is embedded in a `<style>` block. No JavaScript, no external assets,
no dependencies.

## Content

Centered hero/card containing, in order:

1. Name: **Bong Tze Yaw** — with "(you can call me Yaw)"
2. Role: Ruby on Rails backend engineer
3. Fun fact: speaks 5 languages — English, Chinese, Malay, French, Japanese
4. Links:
   - GitHub → https://github.com/bongtzeyaw
   - LinkedIn → https://www.linkedin.com/in/bongtzeyaw/
5. Notice: "🚧 This site is under construction — stay tuned!"

## Styling

- Clean, modern, minimal. System font stack (no webfonts).
- Responsive: renders well on mobile and desktop (single column, centered,
  fluid widths).
- Light/dark mode via `prefers-color-scheme` media query.
- Links open in a new tab with `rel="noopener noreferrer"`.

## Non-goals

- No SEO work beyond a sensible `<title>` and meta description.
- No analytics, no favicon asset (emoji/default is fine), no custom domain
  configuration.
- No CI, tests, or tooling — verification is opening the page in a browser.

## Deployment

User enables GitHub Pages on the repo (serve from `main`, root). No build
step required.
