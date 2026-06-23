# AI Frontier 2026

> 探索 AI 的下一个前沿 · Explore what comes next.

Landing page for the AI Frontier 2026 conference — single-file HTML, zero external dependencies, designed in the Vercel-style minimal dark aesthetic.

## Live

- **Feishu MiaoDa**: https://icnvg58yabm0.aiforce.cloud/app/app_178s67w500h
- **Vercel**: see deployment URL printed after `vercel deploy`

## Stack

- Pure HTML + CSS + vanilla JS
- Geist / Inter font stack + JetBrains Mono
- Single file, no build step, no external assets
- `prefers-reduced-motion` honored throughout

## Modules

1. Hero with live countdown to 2026-10-17 09:00 CST
2. Speakers grid (6 speakers)
3. Schedule timeline (Day 1 / Day 2 tabs)
4. Stats with scroll-triggered count-up animation
5. Registration form with email validation
6. Footer with social links

## Run locally

```bash
python3 -m http.server 8823
# open http://127.0.0.1:8823/index.html
```