# Portfolio - Shreya Srivastava

Static single-page portfolio (HTML + CSS, no build step).

## Run locally
Open `index.html` in a browser.

## Push to GitHub
1. On github.com click New repository, name it `portfolio`, keep it Public, do not add a README.
2. In this folder run:
   git init
   git add .
   git commit -m "Initial portfolio"
   git branch -M main
   git remote add origin https://github.com/shreyasrivastava11/portfolio.git
   git push -u origin main

## Deploy on Vercel (free)
1. Go to vercel.com, then Add New, then Project, and import the `portfolio` repo.
2. Framework Preset: Other. Leave build settings empty. Click Deploy.
3. Every `git push` updates the site automatically.

## Deploy on GitHub Pages (alternative)
Repo Settings, Pages, Source: Deploy from a branch, Branch: main, folder: / (root).

## Edit content
All text is inside `index.html`. Replace `Shreya_Srivastava_Resume.pdf` whenever your resume changes.
Do not add client code or screenshots from your employer.

## Add screenshots and demo (makes the biggest difference)
- Save screenshots as `assets/prepsphere.png` and `assets/lingua.png`. They appear automatically; until then they stay hidden.
- Open `index.html` and edit the `CONFIG` line near the bottom: add your demo video link (YouTube unlisted or Loom) and a demo login for PrepSphere.
- Use a separate demo account with a throwaway password. Never put your real password on a public site.
