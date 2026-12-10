# Jeba Khatun — Portfolio

A static site: plain HTML, CSS and JavaScript. No build step and no dependencies.

## Run locally
Open `index.html` in a browser, or serve the folder:
```
npx serve .
```

## Put it on GitHub
```
git init
git add .
git commit -m "Portfolio"
git branch -M main
git remote add origin https://github.com/jeba57/<your-repo>.git
git push -u origin main
```

## Deploy on Vercel
1. Go to vercel.com, choose **Add New → Project**, and import the GitHub repository.
2. Framework preset: **Other**. Leave build command and output directory empty.
3. Deploy. Every `git push` redeploys automatically.

## What to edit
| What | Where |
| --- | --- |
| Avatar poses | `assets/avatar/*.webp` (tl, u, tr, l, c, r, bl, br, b1). Missing poses fall back: `d` uses `c`. |
| Project screenshots | `assets/projects/artist.webp`, `cyra.webp` |
| Group photo | `assets/group.webp` (shown in the footer) |
| Resume | `assets/Jeba_Khatun_Resume.pdf` |
| Contact form | `script.js`: set `CF.endpoint` to a form service URL to send without an email app. Left empty, the form opens an email draft. |
| Analytics | Paste a Umami, GoatCounter or Plausible snippet where `index.html` says ANALYTICS. |

## Notes
- The contribution graph refreshes from a public GitHub-activity API when the site loads. If that request fails it shows a saved snapshot.
- Sounds are off when the visitor turns them off with the speaker button. The choice is remembered.
