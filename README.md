# homebasemoney.app

The website for [Homebase](https://github.com/c8creative/Homebase), a personal finance app by c8creative. Two plain pages, the home page and `updates/`, with their own pictures and font, and no build step.

- **Publishing:** every push to `main` goes live at https://homebasemoney.app through GitHub Pages (`.github/workflows/pages.yml`).
- **The app lives elsewhere:** https://c8creative.github.io/Homebase/, from the Homebase repo. Never set homebasemoney.app as the custom domain there: it would move the app and break installed copies, saved browser data and Google sign-in.
- **Links open the main app, never the separate Beta app.** Features that carry a Beta tag in the main app (Investments and Reports since 2.5) carry the same tag here.
- **Themes are not a section** (Josh, 12/28/2026: not a selling point). The theme menu in the header says they come from the app. It also has the animation switch.
- **Every number and picture comes from the app's demo.** If the demo data or the app's look changes, change the figures in the page and retake the pictures in `img/`: dark theme, demo data, demo bar hidden, in all eight themes. `over` is the Overview at 1280 x 800, 1.5x; `p1` to `p4` are Spending, Food, Groceries and Green Grocer at 390 x 800, 2x.
- **Text stays easy to read:** the theme art sits at 11% (`--art-level`), the same on phones and computers, and page backgrounds are darker than the app's.
- **Words:** "Free to start", never "free forever" or "always free". AI is optional and uses the person's own key. Don't name other finance apps. The only address shown is josh@c8creates.com.
- **Motion** stops with the page's own switch and the device's reduced-motion setting, and nothing may stay hidden if it doesn't run.
- **Support** (Josh, 12/30/2026): voluntary, never called a donation, and it unlocks nothing. The same Stripe links are in the app (`SUPPORT` in its `index.html`); change both together. It belongs here and in the app, not on c8creates.com.
- **No analytics, cookies or outside services.** The font is served with the page.
- **Social posts:** each one gets its own picture of what it's about, not the home page's sharing picture (Josh, 12/28/2026).
- **What's new (`updates/index.html`):** add an entry at the top with every release, on the day it goes to everyone. Say what people will notice, in plain words. Small fixes join the version they belong to.
- **Preview locally:** `python3 -m http.server 8000`, then open http://localhost:8000.
