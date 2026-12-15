# TBP — Trading Brothers Partners: website

Live on GitHub Pages: https://tbp-tradeteam.github.io/ (repo TBP-TradeTeam/Tbp-TradeTeam.github.io, branch `main`, root).

## What's here
- `index.html` — the full team site: home, how we work, rules, team (with WhatsApp and Discord join buttons), learn, risk calculator and FAQ. Instagram and TikTok links sit at the bottom of every screen. Its "Join" button opens a sheet with the WhatsApp group, Discord, Instagram and TikTok.
- `learn/posts.json` + `learn/media/` — the Learn section: only educational reels and carousels already posted on Instagram (cover, video or slides, caption). To add a post, add its media to `learn/media/` and one entry to `posts.json` (same fields as the others), and set `updated` to the newest date. `posts.json` also holds `quiz` (story quiz questions, image `learn/media/q-<code>.jpg`) and `glossary` (flip cards). Visitors' "seen" marks stay in their own browser. Each post has a link: `/#learn-<id>`.
- `join/index.html` — the opening-day join page, at https://tbp-tradeteam.github.io/join/ , with WhatsApp and Discord buttons.
- `og.png` — the share picture for the main site (logo + نتناقش · نتعلم · نتداول).
- `og-image.png` — the share picture for the join page (الأبواب مفتوحة).
- `favicon.svg`, `favicon-32.png`, `apple-touch-icon.png` — site icons.
- `.nojekyll` — tells GitHub Pages to serve the files as they are.

Both pages are bilingual: Arabic by default, with an English toggle. No build step; edit a file and push, and Pages redeploys in about a minute.

## Changing the invite links
- Team section and Join sheet in `index.html`: search for `chat.whatsapp.com` and `discord.gg`.
- Join page: the constants `WHATSAPP_URL` and `DISCORD_URL` near the bottom of `join/index.html`. A button hides itself if its link is empty.
- Main site: the two links inside `<div class="links">` in `index.html` (search for `chat.whatsapp.com` and `discord.gg`).

Discord invites expire after 7 days unless the invite is set to "Never expire".

## Brand
- Colours: ink #0B0F14, graphite #1B232D, green #27D07F, paper #EEF2F0.
- Fonts: Tenor Sans + IBM Plex Sans Arabic (+ IBM Plex Mono for numbers on the main site), from Google Fonts.
- Instagram and TikTok: @tbp.tradeteam
- Keep the risk line: TBP is an educational discussion team, gives no signals and manages no one's money.

## بالعربي (مختصر)
- الموقع الكامل على الرابط الرئيسي، وصفحة الانضمام على /join.
- لتغيير روابط الانضمام: `join/index.html` (WHATSAPP_URL و DISCORD_URL) و `index.html` (قسم الروابط).
- أي تعديل ترفعه على فرع main يتحدث الموقع خلال دقيقة تقريباً.
