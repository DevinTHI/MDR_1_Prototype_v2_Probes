# Hosting Guide · Cycle 1 Probe Grid

The prototype is a fully static site — just HTML files plus manifest JSONs. No build step, no server code. Any static host works. All external dependencies (Google Fonts, xlsx library) load from CDNs.

**What must be uploaded together (same folder, names unchanged):**
- `index.html` — the 5×5 grid hub
- 25 probe pages: `Cycle1B_01_*` (Estimate-Reveal), `Cycle1B_02_*` (Direct Manipulation), `Cycle1B_03_*` (Conversational), `Cycle1B_04_*` (Narrative Progression), `Cycle1B_05_*` (Ambient)
- `manifest_*.json` (28) — enable "Add to Home Screen" on phones

---

## Option 1 — Netlify Drop (fastest, no account needed to try)

1. Go to https://app.netlify.com/drop
2. Drag the whole "MDR 1 Probe Refinements" folder onto the page
3. Done — you get a URL like `https://random-name.netlify.app`
4. Sign up (free) to keep the site permanently and rename the URL:
   Site settings → Change site name → e.g. `mdr-cycle1-probes.netlify.app`

To update later: drag the folder onto the same site's "Deploys" tab.

## Option 2 — GitHub Pages (best for a thesis: versioned, stable URL)

1. Create a repository on https://github.com (e.g. `mdr-cycle1-probes`, public)
2. Upload all the files: repo page → "uploading an existing file" → drag everything in → Commit
3. Repo → Settings → Pages → Source: "Deploy from a branch" → Branch: `main`, folder `/ (root)` → Save
4. After ~1 minute your site is live at:
   `https://<your-username>.github.io/mdr-cycle1-probes/`

To update: upload changed files again (or use git).

## Option 3 — Vercel

1. https://vercel.com → sign up free → "Add New… → Project"
2. Either import the GitHub repo from Option 2, or use the CLI:
   ```
   npm i -g vercel
   cd "MDR 1 Probe Refinements"
   vercel --prod
   ```
3. URL: `https://<project>.vercel.app`

---

## Testing on devices (important for the probes)

Each probe targets a device — open the URL directly on that device:

| Column | Device | Tip |
|--------|--------|-----|
| 01 Estimate-Reveal | Phone portrait | Open in Safari/Chrome on phone |
| 02 Direct Manipulation | Tablet | Landscape recommended |
| 03 Conversational | Phone | Use "Add to Home Screen" for full-screen chat |
| 04 Narrative Progression | Large display | Press F11 for full-screen |
| 05 Ambient | Projection | Full-screen, hide cursor |

**Add to Home Screen** (uses the manifest files): open the probe on the phone → Share → "Add to Home Screen" (iOS) or ⋮ → "Add to Home screen" (Android). It then launches without browser chrome, like an app.

**QR codes for participants:** generate one per probe URL at https://www.qrcode-monkey.com — handy for workshop sessions.

## Quick local preview (no hosting)

```
cd "MDR 1 Probe Refinements"
python3 -m http.server 8000
```
Open http://localhost:8000 — and from a phone on the same Wi-Fi, http://<your-mac-ip>:8000.
(Don't open index.html via double-click/file:// — manifests and some features won't load.)

---

**Recommendation:** GitHub Pages for the canonical thesis link (stable, citable), Netlify Drop when you want to test a quick iteration with participants.
