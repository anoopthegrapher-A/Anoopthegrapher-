# Anoopthegrapher — Call Sheet & Gallery Portal

Single-file web portal for studio call sheets, booking calendar clash detection, quotes & invoices, crew payment tracking, delivery tracking, and client photo selection galleries.

## Files to Upload to Your GitHub Repository

Place these files at the **root** of your GitHub repository:

```text
your-repo-name/
├── index.html   (Complete standalone portal website)
└── README.md    (This guide)
```

*(Optional: you can also add an empty file named `.nojekyll` if you ever add folders starting with `_`.)*

## Publish on GitHub Pages (Step by Step)

1. Go to GitHub and create a new **Public** repository (for example, `anoopthegrapher-portal`).
2. Click **Add file → Upload files**, drop **`index.html`** (exact lowercase filename) and **`README.md`** into the root of the repository, and click **Commit changes**.
3. Open **Settings → Pages** in your repository.
4. Under **Build and deployment**:
   - **Source:** `Deploy from a branch`
   - **Branch:** `main`
   - **Folder:** `/ (root)`
5. Click **Save**, wait 1–2 minutes, and refresh **Settings → Pages** to open your live HTTPS URL:
   ```text
   https://<your-username>.github.io/anoopthegrapher-portal/
   ```

## Optional: Cross-Device Google Drive Photo Hosting

GitHub Pages serves static HTML only. Without cloud storage configured, saved shoots, passcodes, and IndexedDB gallery photos stay inside the browser where you created them.

To host compressed gallery photos in Google Drive so they load across client phones:

1. Open **Settings → Google Drive** inside the live portal.
2. Click **Copy Apps Script**.
3. Go to [script.google.com](https://script.google.com/), create a new project, paste the script, and deploy it as a **Web app** (**Execute as:** `Me`, **Who has access:** `Anyone`).
4. Paste the deployed Web App URL back into **Settings → Google Drive** and click **Save Drive Settings**.

*(Note: Because `localStorage` is browser-local, back up your studio data regularly using **Settings → Security → Export JSON**.)*