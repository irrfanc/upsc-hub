# UPSC Command Hub — PWA

All-in-one UPSC preparation tracker combining:
- 📋 **Prelims Tracker** — static topic coverage with spaced repetition & flashcards
- 📚 **Mains Command** — session logger, pomodoro timer, resources & essay bank
- ✍️ **Writing Practice** — GS paper answer tracker with revision flashcards

**Live app:** https://irrfanc.github.io/upsc-hub/

---

## Deploy to GitHub Pages (one-time setup)

1. Create a new repo on GitHub named **`upsc-hub`**
2. Push all files in this folder to the `main` branch:
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin https://github.com/irrfanc/upsc-hub.git
   git push -u origin main
   ```
3. Go to your repo → **Settings → Pages**
4. Under **Source**, select **GitHub Actions**
5. The workflow will run automatically and your app will be live at:
   **https://irrfanc.github.io/upsc-hub/**

## Install as PWA

Once the site is live, open it in Chrome/Edge/Safari and:
- **Android/Chrome:** tap the "Add to Home Screen" banner or menu option
- **iOS/Safari:** tap Share → "Add to Home Screen"
- **Desktop Chrome/Edge:** click the install icon in the address bar

All your data is stored in the browser's localStorage — it persists across sessions on the same device.
