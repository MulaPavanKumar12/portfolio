# Mula Pavan Kumar · Portfolio

Static site, no build step. Files: `index.html`, `photo.jpg`, `vercel.json`.

## Deploy on Vercel
**Drag and drop:** go to vercel.com/new, choose "Deploy" from a folder (or run `npx vercel` inside this folder) and accept the defaults. Framework preset: **Other**. Build command: none. Output directory: `.`

**Via GitHub:** push this folder to a new repo, then import it on vercel.com/new. Every push redeploys.

## Editing content
All text lives in `data.json` in the source folder. Edit it, then run `python3 build.py` and copy `dist/2-console/index.html` here.
To update the photo, replace `photo.jpg`.
