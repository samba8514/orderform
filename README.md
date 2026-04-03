# Order Form — Setup Guide

A mobile-friendly single-page order form that saves submissions to Google Sheets via Google Apps Script, hostable for free on GitHub Pages.

---

## Files

| File | Purpose |
|---|---|
| `index.html` | The complete front-end app |
| `Code.gs` | Google Apps Script backend |
| `README.md` | This file |

---

## Step 1 — Create a Google Sheet

1. Go to [sheets.google.com](https://sheets.google.com) and create a new blank spreadsheet.
2. Rename the first tab to **Orders** (or note whatever name you use — you'll match it in `Code.gs`).
3. Leave the sheet empty; the script will add a header row automatically on the first submission.

---

## Step 2 — Create the Apps Script project

1. In your Google Sheet, click **Extensions → Apps Script**.
2. Delete all default code in the editor.
3. Paste the entire contents of `Code.gs` into the editor.
4. If you named your sheet tab something other than **Orders**, update the `SHEET_NAME` variable at the top of `Code.gs`.
5. Click **Save** (floppy disk icon) and give the project a name (e.g. *Order Form Backend*).

---

## Step 3 — Deploy the Apps Script as a Web App

1. Click **Deploy → New deployment**.
2. Click the gear icon next to *Select type* and choose **Web app**.
3. Fill in the fields:
   - **Description**: `Order Form v1` (any text)
   - **Execute as**: `Me`
   - **Who has access**: `Anyone` *(this is required for the form to post without login)*
4. Click **Deploy**.
5. When prompted, click **Authorize access** and follow the Google sign-in prompts to grant permission.
6. After authorization, Google shows you a **Web app URL** — it looks like:
   ```
   https://script.google.com/macros/s/AKfyc.../exec
   ```
7. Copy this URL.

---

## Step 4 — Paste the URL into index.html

1. Open `index.html` in a text editor.
2. Find this line near the top of the `<script>` block:
   ```js
   const APPS_SCRIPT_URL = "https://script.google.com/macros/s/YOUR_DEPLOYMENT_ID/exec";
   ```
3. Replace `YOUR_DEPLOYMENT_ID` (keeping the surrounding URL) with your actual deployment ID, **or** replace the whole string with the URL you copied.
4. Save the file.

---

## Step 5 — Test locally

Open `index.html` directly in a browser (double-click it or drag it into Chrome/Safari). Fill out the form and submit. Check your Google Sheet — a new row should appear within a few seconds.

> **Tip:** You can also open the Web App URL in a browser tab to confirm it responds with `{"status":"ok","message":"Order form backend is running."}`.

---

## Step 6 — Host on GitHub Pages (free)

1. Create a new **public** repository on [github.com](https://github.com).
2. Push (or upload) `index.html` to the root of the `main` branch.
   ```bash
   git init
   git add index.html
   git commit -m "Initial order form"
   git branch -M main
   git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO.git
   git push -u origin main
   ```
3. In the repository, go to **Settings → Pages**.
4. Under *Source*, select **Deploy from a branch**, choose **main**, folder **/ (root)**, then click **Save**.
5. GitHub will provide a URL like `https://YOUR_USERNAME.github.io/YOUR_REPO/`. The site is live within ~60 seconds.

---

## Updating the Apps Script after changes

If you ever re-deploy Code.gs (e.g. after edits), you **must** create a **new deployment** — editing an existing deployment does not update the live URL. After redeploying, copy the new URL and update `APPS_SCRIPT_URL` in `index.html`, then push the updated file to GitHub.

---

## Customizing products

Edit the `PRODUCTS` object inside `index.html`:

```js
const PRODUCTS = {
  "101": {
    name: "Product A",
    sizes: { Small: 10, Medium: 20, Large: 30 }
  },
  "102": {
    name: "Product B",
    sizes: { Small: 11, Medium: 21, Large: 31 }
  }
  // add more entries here
};
```

No back-end changes are needed — the product data lives entirely in the front end.

---

## Troubleshooting

| Symptom | Fix |
|---|---|
| Submission fails with network error | Make sure **Who has access** is set to `Anyone` in the Apps Script deployment |
| Sheet row not appearing | Check that `SHEET_NAME` in `Code.gs` matches the actual tab name (case-sensitive) |
| CORS error in browser console | Ensure you are using `"Content-Type": "text/plain"` in the fetch call (already set) — this avoids the preflight OPTIONS request |
| Re-deployed but old URL still used | Copy the *new* URL from the latest deployment and update `index.html` |
