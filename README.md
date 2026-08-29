# Sai Puneeth Reddy Kakuru — Portfolio

A static, dependency-free portfolio site (plain HTML/CSS/JS — no build step) built from the
resume content only. Nothing on the page is invented: every project, skill, date, and detail
comes directly from the source resume.

## Project structure

```
portfolio/
├── index.html                    # all sections: hero, about, skills, projects, experience,
│                                  #   education, certifications, contact
├── styles.css                    # design system (tokens, layout, responsive rules)
├── script.js                     # mobile nav, scroll reveal, footer year
├── assets/
│   ├── favicon.svg
│   ├── PLACE_RESUME_HERE.txt     # instructions — replace with resume.pdf
│   └── resume.pdf                # ← add this yourself (see below)
├── .gitignore
└── README.md
```

## 1. Add your resume

Drop your resume PDF into `assets/` and name it `resume.pdf`. The "Download resume" button
in the hero section already links to `assets/resume.pdf`, so it will start working as soon as
the file is in place. Then delete `assets/PLACE_RESUME_HERE.txt`.

## 2. Run it locally

No build step, no dependencies. Any static file server works:

```bash
cd portfolio
npx serve .
```

or simply open `index.html` directly in a browser.

## 3. Push to GitHub

```bash
git init
git add .
git commit -m "Initial portfolio"
git branch -M main
git remote add origin YOUR_GITHUB_REPOSITORY_URL
git push -u origin main
```

## 4. Deploy

### Option A — GitHub Pages
1. Push the repo to GitHub (above).
2. In the repo, go to **Settings → Pages**.
3. Under **Build and deployment**, set **Source** to `Deploy from a branch`.
4. Choose branch `main`, folder `/ (root)`, then **Save**.
5. Your site will be live at `https://YOUR_USERNAME.github.io/YOUR_REPO_NAME/` within a
   couple of minutes.

Because this is a plain static site with relative asset paths (`assets/...`, `styles.css`,
`script.js`), it works correctly whether it's served from a root domain or a GitHub Pages
subpath — no path rewriting needed.

### Option B — Vercel
1. Push the repo to GitHub (above).
2. Go to [vercel.com/new](https://vercel.com/new) and import the repository.
3. Framework preset: choose **Other** (it's a static site — no build command needed).
4. Leave the output directory as the repo root and deploy.

## 5. Customize

- **Colors, type, spacing** — all defined as CSS custom properties at the top of `styles.css`
  under `:root`, so the whole palette can be changed from one place.
- **Content** — edit the relevant section directly in `index.html`. Every section is labeled
  with an HTML comment (`<!-- PROJECTS -->`, etc.).
- **Contact info** — the phone number from the source resume was intentionally left off the
  public contact section to avoid exposing it to scrapers; add it back in `#contact` in
  `index.html` if you'd prefer it visible.

## Final verification checklist

- [ ] `assets/resume.pdf` added and the **Download resume** button works
- [ ] All nav links scroll to the correct section, on desktop and mobile
- [ ] Mobile menu opens/closes correctly and closes after a link is tapped
- [ ] GitHub link opens `github.com/Puneeth-23BCE0191`
- [ ] LinkedIn link opens the correct profile
- [ ] Email link opens a compose window with the correct address
- [ ] No horizontal scroll at 390px, 768px, 1024px, and 1440px widths
- [ ] Page title and meta description look correct in a browser tab / link preview
- [ ] Keyboard-only navigation: every link and button is reachable and shows a visible focus
      ring
- [ ] `prefers-reduced-motion` respected (animations disable when the OS setting is on)
- [ ] No console errors in browser dev tools
- [ ] Site loads correctly after deployment (GitHub Pages and/or Vercel URL)
