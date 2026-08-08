# Milo Money — website

Marketing, support, how-to and privacy pages for the Milo Money iOS app,
served by GitHub Pages from the `main` branch.

**Live:** https://cloudmustafa.github.io/milomoney/

| Page | Purpose |
|---|---|
| `index.html` | Marketing landing page |
| `how-to.html` | Guide to setting up and using the app |
| `support.html` | FAQ and support contact — use as the App Store **Support URL** |
| `privacy.html` | Privacy policy — use as the App Store **Privacy Policy URL** |

Plain static HTML and one stylesheet. No build step and no dependencies:
edit, commit, push, and the change is live in a minute or two.

`assets/style.css` takes its palette straight from the app's `Palette` enum so the
site and the product look like the same thing. Both light and dark are designed.

`.nojekyll` stops GitHub running the files through Jekyll, which is unnecessary here.

Contact: amustafa2020@gmail.com
