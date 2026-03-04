# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Static website for **Shreyati Creations**, a handcrafted jewelry & accessories brand. Single-file architecture (`index.html`) with all HTML, CSS, and JS inline — no build tools, no package manager, no framework dependencies.

## Development

Open `index.html` directly in a browser. No build step, no dev server needed.

## Architecture

**Single file: `index.html`** containing three embedded sections in order:
1. `<style>` — All CSS with design tokens via CSS custom properties on `:root`
2. `<body>` — Semantic HTML sections connected by anchor links
3. `<script>` — Vanilla JS (nav scroll, hamburger menu, scroll reveal, form handler)

**Page sections (in DOM order):** Nav → Hero → Products (6-card grid) → About → Values → Contact (info + form) → Footer

## Design System

- **Colors:** `--bg: #FAF6F1` (cream), `--text: #2C1810` (brown), `--accent: #B8860B` (gold), `--bg-card: #F0E6D6` (parchment)
- **Fonts:** "Cormorant Garamond" (serif headings) + "Jost" (sans body) via Google Fonts
- **Responsive breakpoints:** 1200px → 900px → 700px (hamburger triggers) → 600px (single-column products)

## Key Patterns

- All colors use CSS custom properties — change in `:root` to retheme
- Scroll animations use `.reveal` class + IntersectionObserver (one-shot, unobserved after visible)
- Product cards use inline SVG icons as placeholders (no external images)
- Nav transitions to frosted glass (`backdrop-filter: blur`) on scroll past 24px
- Contact form is front-end only — `handleSubmit()` shows confirmation, no backend
- Mobile menu: hamburger toggles `.open` class, locks body scroll
