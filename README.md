# Phonetics Made Easy — GitHub Pages Audio Hub

This folder contains all **82 General British (GB) audio tracks** (`PME-01-01` – `PME-10-08`) plus responsive web pages (`index.html` and `ch01.html` – `ch10.html`) ready for direct hosting on **GitHub Pages**.

## Folder Structure
- `index.html` — Master Audio Hub landing page
- `ch01.html` … `ch10.html` — Chapter-by-chapter audio players with anchor IDs (`#PME-XX-YY`)
- `audio/ch01/` … `audio/ch10/` — All 82 WAV audio files (`24 kHz mono`)

## Quick Upload to GitHub Pages
1. Create a new public GitHub repository (e.g. `phonetics-made-easy-audio`).
2. Extract this ZIP and upload **everything inside** to the root of the repository (`main` branch).
3. Go to **Settings → Pages → Build and deployment**:
   - **Source:** Deploy from a branch
   - **Branch:** `main` · `/ (root)`
   - Click **Save**.
4. Your live site will appear at:
   `https://<your-username>.github.io/<repo-name>/`
   - Chapter 1: `.../ch01.html`
   - Track anchor example: `.../ch10.html#PME-10-01`

## Academic Note
These recordings are AI-synthesized `en-GB` voice tracks intended for rapid prototyping and classroom listening. Please review subtle acoustic cues (especially sustained isolated fricatives/nasals in Chapter 2 and Praat lab targets) before final publication.
