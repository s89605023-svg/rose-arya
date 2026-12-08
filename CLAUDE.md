# Rose Arya – Landing Page (auto-deploy rules)

This repo is Rose Arya's mobile landing page. It is a plain static site (no build step).
GitHub `main` is connected to the Vercel project `rose-arya-skills`, so **every push to `main` goes live automatically in about 1–2 minutes** at https://rose-arya-skills.vercel.app.

## How to make a change
1. Edit `index.html` (all text, sections and the form live here). Photos/videos go in `assets/`.
2. Commit with a short message, e.g. `Update hero headline`.
3. Push to `main`. Vercel deploys it automatically; nothing else is needed.
4. Check the live link after ~2 minutes.

## Content rules (must always follow)
- Name: always **Rose Arya**. Never say "housewife". Never mention Learnify or any platform name.
- Facts: 2 years of experience, 500+ people guided.
- Only 4 skills: Meta Ads, Video Editing, Web Development, AI & Automation.
- All page text in professional **English**.
- No earning/income promises, no fake timers, slot counters or fake reviews (Instagram/Meta policy).
- WhatsApp number: 919289106845 (in the `<script>` at the bottom, `NUM`).
- Keep it mobile-first (max-width 480px layout).
- Goal of the page: sell courses (not 1:1 mentorship). Main CTA = "Get course details" on WhatsApp.
- Section order: Hero → About (short) → Courses (4 small cards) → Reviews (auto-scrolling video cards) → CTA form (always last). No FAQ.
- Style: Apple-like — white / #f5f5f7 backgrounds, #1d1d1f text, one blue accent #0071e3, light animations only (no 3D / heavy effects).
- Keep the CTA form short: name, WhatsApp number, course choice, optional "I am a".

## Files
- `index.html` – the page
- `assets/` – rose.jpg, feedback videos e1–e7.mp4 and their posters e1–e7.jpg
- `vercel.json` – Vercel settings (static, clean URLs, auto-deploy on `main`)
