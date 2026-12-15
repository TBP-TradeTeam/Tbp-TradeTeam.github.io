# TBP — Trading Brothers Partners: public join site

This folder is TBP's public join page for the team's opening: `index.html` plus `og-image.png`, the 1200x630 picture that shows when the link is shared (WhatsApp, X, Discord). No build step needed. It opens as-is in any browser. Arabic is the default language, with an English toggle.

## The two invite links
Open `index.html`, find these two lines near the top of the `<script>` at the bottom, and paste the links between the quotes:

```js
const WHATSAPP_URL = "";   // WhatsApp group invite link, e.g. https://chat.whatsapp.com/...
const DISCORD_URL = "";    // Discord server invite link, e.g. https://discord.gg/...
```

Both links are already filled in (Dec 15). To change one, edit its line. A button hides itself if its link is left empty, and the page shows a "Message us on Instagram" button if both are empty.

## Upload to GitHub Pages
1. On GitHub, create a new repository (for example `tbp-site`). Public repos get Pages on the free plan.
2. Upload `index.html` (and this README) to the root of the `main` branch: "Add file" > "Upload files".
3. Settings > Pages > Build and deployment > Source: "Deploy from a branch", Branch: `main`, folder `/ (root)`, Save.
4. After a minute the site is live at `https://<your-username>.github.io/tbp-site/`.
5. Optional: add your own domain under Settings > Pages > Custom domain.

To update later, edit `index.html` in the repo (or upload a new copy); Pages redeploys by itself.

## الرفع على GitHub Pages (مختصر)
1. حط رابط قروب الواتساب ورابط سيرفر الديسكورد في `WHATSAPP_URL` و `DISCORD_URL` داخل `index.html`.
2. سوّ ريبو جديد في GitHub وارفع `index.html` في الجذر.
3. Settings > Pages > اختر الفرع `main` والمجلد `/ (root)` واحفظ.
4. بعد دقيقة يكون الموقع شغال على رابط github.io.

## Brand
- Colours: ink #0B0F14, graphite #1B232D, green #27D07F, paper #EEF2F0.
- Fonts: Tenor Sans (Latin display) + IBM Plex Sans Arabic (body), from Google Fonts.
- Instagram: @tbp.tradeteam
- Keep the risk line in the footer: TBP is an educational discussion team, gives no signals and manages no one's money.
