# The Missing Field Trip List

A one-hour, beginner Linux lesson hosted by TESSERA. Learners use a simulated Linux terminal in the browser (nothing to install) to find a hidden field trip permission list.

## Put it on GitHub Pages

1. Create a new public repository on GitHub (for example `missing-field-trip-list`).
2. Upload everything in this folder **with the git command line**, not the browser uploader (the browser uploader can drop files that start with a dot):
   ```
   git init
   git add .
   git commit -m "Missing Field Trip List lesson"
   git branch -M main
   git remote add origin https://github.com/YOUR-USERNAME/missing-field-trip-list.git
   git push -u origin main
   ```
3. On GitHub: **Settings > Pages > Source: Deploy from a branch > main / (root) > Save**.
4. After a minute the lesson is live at `https://YOUR-USERNAME.github.io/missing-field-trip-list/`.

## What's inside

| File | What it is |
| --- | --- |
| `index.html` | The whole lesson: terminal, missions, host mode, TESSERA briefing |
| `img/` | TESSERA's avatar and hologram still |
| `audio/` | 68 TESSERA voice clips, named by script ID (for example `m5_brief.mp3`) |

## Test before the session

Open the page, click **Watch TESSERA's briefing**, press **Play**, and make sure you hear her. Then click **Host mode** and try each phase button.

Note: some school web filters block `github.io` addresses. Open the page on the PD network ahead of time. If it's blocked, use the CodeHS version instead.
