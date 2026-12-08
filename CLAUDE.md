# Rose Arya – Landing Page (auto-deploy rules)

This repo is Rose Arya's mobile landing page. It is a plain static site (no build step).
GitHub `main` is connected to the Vercel project `rose-arya-skills`, so **every push to `main` goes live automatically in about 1–2 minutes** at https://rose-arya-skills.vercel.app.

## How to make a change
1. Edit `index.html` (all text, sections and the form live here). Photos go in `images/`, videos in `videos/`.
2. Commit with a short message, e.g. `Update hero headline`.
3. Push to `main`. Vercel deploys it automatically; nothing else is needed.
4. Check the live link after ~2 minutes.

## Content rules (must always follow)
- Name: always **Rose Arya**, "Digital Skills Mentor". Never say "housewife" or Delhi. Never mention Learnify or any company/platform name or logo.
- Facts: 2 years of experience, 500+ people taught, 4 skills.
- Only 4 skills: Meta Ads, Video Editing, Web Development, AI & Automation.
- All page text in professional **English**. Talk about learning skills; no earning/income promises, no fake timers or slot counters.
- WhatsApp number: 919289106845 (in the `<script>` at the bottom, `NUM`).
- Keep it mobile-first (max-width 480px layout).
- Offer / main CTA: free 1:1 guidance call, sent to WhatsApp.
- Section order: Hero (offer + 3 ticks) → About (short, big photo with animated 500+ / 2 Yrs / 4 badges) → 4 Skills, 1 Clear Path (numbered 01–04 logo cards + How it works) → Feedback (auto-scrolling video cards) → Form → FAQ.
- Style: navy #0A1A3A + gold #F2B33D + purple. About bg #C4A6FF, Skills bg #D8C4FF, form section #7457D1 with a light purple (#F1EAFF) form card. Plus Jakarta Sans font.
- Form has exactly 4 fields: name, WhatsApp number, occupation, skill.
- Feedback names (in order): Nitin, Sumit, Suraj, Khushi, Ashutosh, Palak, Ishant.

## Files
- `index.html` – the page
- `images/` – rose.jpg and video posters poster1–7.jpg
- `videos/` – feedback videos review1–7.mp4
- `assets/` – files of the previous version (not used by the current page)
- `vercel.json` – Vercel settings (static, clean URLs, auto-deploy on `main`)
