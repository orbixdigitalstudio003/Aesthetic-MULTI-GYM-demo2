# Aesthetic Multi Gym website

Single-page static site. No build step: `index.html` + `assets/`.

## Where things live
- **Contact details, hours, hero video**: the `GYM` object at the top of the `<script>` in `index.html`. The WhatsApp links, call buttons, live "Open now" status and the weekly timings chart all read from it.
- **Text content**: plain HTML sections in `index.html` (`#about`, `#training`, `#membership`, `#timings`, `#gallery`, `#visit`).
- **Styling**: the `<style>` block. Colours and fonts are tokens on `:root` (`--gold`, `--ink`, `--f-display`, etc.).
- **Images**: `assets/` as WebP. Keep new photos at about 1360px wide, quality 70-75.

## Rules
- Keep it a single static page that works when opened from disk and on Netlify/Cloudflare Pages.
- Mobile-first: check at 390px wide. No horizontal scroll.
- Membership prices are NOT shown on purpose. Every membership CTA opens WhatsApp with a pre-filled message.
- If a hero video is added, put it in `assets/hero.mp4` (under 4 MB, muted) and set `GYM.heroVideo`.
- Update the JSON-LD block in `<head>` whenever the address, phone or hours change.

## Reusing for another gym
Copy the folder, replace `assets/`, update `GYM`, the JSON-LD, the `<title>`/meta tags, and the text in each section.
