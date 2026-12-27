# homebasemoney.app

The website for [Homebase](https://github.com/c8creative/Homebase), a personal finance app by c8creative. Two plain pages, the home page and `updates/`, with their own pictures and font, and no build step.

- **Publishing:** every push to `main` goes live at https://homebasemoney.app through GitHub Pages (`.github/workflows/pages.yml`).
- **The app lives elsewhere:** https://c8creative.github.io/Homebase/, from the Homebase repo. Never set homebasemoney.app as the custom domain there: it would move the app and break installed copies, saved browser data and Google sign-in.
- **Links open the main app, never Beta, with one exception:** the "Help us test" section (`#beta`) and the announcement bar on both pages that points to it (Josh, 12/27/2026: let others test Reports before it goes to everyone). When Reports is released, take out both, or point them at the main app and add the release to What's new.
- **Rules for words, pictures and motion** are under Website in the app's [`DESIGN.md`](https://github.com/c8creative/Homebase/blob/main/DESIGN.md).
- **What's new (`updates/index.html`):** add an entry at the top with every release, on the day it goes to everyone. Say what people will notice, in plain words. Small fixes join the version they belong to.
- **Preview locally:** `python3 -m http.server 8000`, then open http://localhost:8000.
