# Piyush Kumar — Portfolio Site

A single-page developer portfolio, styled around a git-log / diff theme (commit-graph timeline, `git diff --stat` impact section) to match a full-stack engineer's actual toolkit. Pure HTML/CSS/JS — no build step, no dependencies to install.

## Files

```
index.html                      → the entire site (self-contained)
assets/Piyush_Kumar_Resume.pdf   → downloadable résumé (linked from the nav & contact section)
```

## Host it on GitHub Pages (free, ~2 minutes)

1. Create a new GitHub repository — for a personal site named `<your-username>.github.io`, or any name if you're fine with a `/repo-name` URL suffix.
2. Upload `index.html` and the `assets/` folder to the repo (drag-and-drop on github.com works, or via git):
   ```bash
   git init
   git add .
   git commit -m "Initial portfolio"
   git branch -M main
   git remote add origin https://github.com/<your-username>/<repo-name>.git
   git push -u origin main
   ```
3. In the repo, go to **Settings → Pages**.
4. Under **Source**, choose the `main` branch and `/ (root)` folder, then **Save**.
5. GitHub will give you a live URL within a minute or two:
   - `https://<your-username>.github.io` (if the repo is named `<your-username>.github.io`)
   - `https://<your-username>.github.io/<repo-name>` (otherwise)

That's it — no server, no framework, no build process required.

## Editing later

Everything — copy, links, colors — lives in the single `index.html` file:
- Colors/fonts are CSS variables at the top of the `<style>` block (`:root`).
- Each section is clearly commented (`<!-- HERO -->`, `<!-- EXPERIENCE -->`, etc.).
- Swap the résumé by replacing `assets/Piyush_Kumar_Resume.pdf` and keeping the same filename, or update the two links that point to it.
