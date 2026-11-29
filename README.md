# Project 1 — The Botanical Edit
### AI-Powered Ingredient Storytelling Campaign

**Live:** https://shaurya3130.github.io/the-botanical-edit/

> Self-initiated concept project inspired by Soulflower. Not an official campaign. Products are fictional.

A weekly Instagram series that explains one natural ingredient at a time (rosemary, aloe vera, lavender, red onion and tea tree) in three slides: **hook → facts → ritual**. Every claim is deliberately conservative: traditional use is labelled as tradition, limited evidence is stated, and no medical or hair-growth promises are made.

![Desktop](screenshots/desktop.jpg)

## Deliverables
| Asset | Size | Files |
|---|---|---|
| 5 ingredient carousels × 3 slides | 1080 × 1350 | `assets/carousels/` |
| 3 promotional posters | 1600 × 2400 | `assets/posters/` |
| 2 Instagram story ads | 1080 × 1920 | `assets/stories/` |
| 1 promotional banner | 1500 × 500 | `assets/banner/` |
| 8 visual studies (macro, product, backgrounds) + AI image prompts | 1200 × 1200 | `assets/ai-visuals/` |
| Website case study (moodboard, palette, type, process, final presentation) | — | `index.html` |

## Files
- `index.html` — the case study website
- `js/art.js` — shared vector engine (botanicals, packaging)
- `js/project.js` — every creative in this project, plus captions and prompts
- `js/site.js`, `css/site.css`, `fonts/` — layout, interactions and self-hosted fonts
- `screenshots/` — desktop and mobile previews

**Repository:** https://github.com/shaurya3130/the-botanical-edit

Part of a three-project concept portfolio for the AI Design & Video Editing Intern application: [The Botanical Edit](https://github.com/shaurya3130/the-botanical-edit) · [From Nature to Beauty](https://github.com/shaurya3130/from-nature-to-beauty) · [The Glow Festival](https://github.com/shaurya3130/the-glow-festival)

## Run locally
```bash
git clone https://github.com/shaurya3130/the-botanical-edit.git
cd the-botanical-edit
python3 -m http.server 8000   # then open http://localhost:8000
```
Re-export the PNGs: `python3 tools/export_assets.py .` (needs `pip install playwright && playwright install chromium`).
