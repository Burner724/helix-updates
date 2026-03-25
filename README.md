# Helix AI — Update Server

This repository is served via **GitHub Pages** and acts as the update endpoint for the Helix AI Android app.

## Endpoint

```
https://Burner724.github.io/helix-updates/update.json
```

Every phone checks this URL on app launch to detect new versions.

## Structure

```
update.json              ← phones check this on every launch
release-history.json     ← full log of all published versions
releases/
  apk/
    helix-v2.1.0.apk    ← APK files downloaded by phones
    helix-v2.2.0.apk
    ...
```

## Publishing a new release

Use the VS Code task **"🚀 APK: Build + Publish"** in the Helix AI Beta workspace.
The publish wizard handles everything — it writes the files and prints the exact git commands to push.

You never edit this repo manually.
