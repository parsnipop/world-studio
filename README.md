# World Studio

A tiny, fast, offline-capable shortcut dashboard for your creative tools. Dark theme, big touch targets, no account, no database, no paid services.

## What's inside

- `index.html` — the whole app (layout, styles, logic)
- `links.json` — your buttons: section titles, names, and URLs
- `manifest.json` — makes it installable on Android
- `service-worker.js` — makes it work offline after the first load
- `icons/` — home-screen icons

## Publish free on GitHub Pages (beginner steps, all from your phone)

1. Go to https://github.com and sign in (free account is fine).
2. Tap **+** → **New repository**.
3. Name it `world-studio`, keep it **Public**, tap **Create repository**.
4. On the new repo page, tap **uploading an existing file** (or **Add file → Upload files**).
5. Upload everything from this folder: `index.html`, `links.json`, `manifest.json`, `service-worker.js`, `README.md`, and the three PNGs from `icons/`.
   - Important: the icons must end up in a folder called `icons`. If the uploader flattens them, upload the PNGs, then use **Add file → Create new file**, type `icons/placeholder.txt` to create the folder — or easier: when uploading, drag the whole unzipped folder from a computer, which preserves the structure. On mobile, if the icons end up in the root, edit `manifest.json` and `service-worker.js` and remove `icons/` from the paths — everything still works.
6. Tap **Commit changes**.
7. In the repo, go to **Settings → Pages**.
8. Under **Build and deployment → Source**, choose **Deploy from a branch**. Branch: `main`, folder: `/ (root)`. Tap **Save**.
9. Wait 1–2 minutes. Your app will be live at:
   `https://YOUR-USERNAME.github.io/world-studio/`

## Install on your S24 Ultra

1. Open the GitHub Pages URL in **Chrome**.
2. Tap the **⋮** menu (top right).
3. Tap **Add to Home screen** (Chrome may show **Install app** — same thing).
4. Tap **Install** / **Add**.

It now opens full-screen like a native app, and works offline after the first load.

## Editing your links

Two ways:

**On-device (instant):** tap **Edit links** in the app, change the JSON, tap **Save changes**. This is stored on your phone only and survives offline. **Reset to links.json** clears it.

**Permanent (all devices):** edit `links.json` in your GitHub repo (open the file → pencil icon → commit). Format:

```json
{
  "sections": [
    {
      "title": "Create",
      "links": [
        { "name": "ChatGPT", "url": "https://chatgpt.com" }
      ]
    }
  ]
}
```

After changing files in the repo, bump `CACHE_VERSION` in `service-worker.js` (e.g. `world-studio-v2`) so installed phones pick up the update, then reopen the app twice.

## Notes

- All links open in a new tab.
- No tracking, no analytics, no login.
