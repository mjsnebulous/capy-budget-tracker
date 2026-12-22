# Capy — Personal & Family Budget Tracker

A single-file budget tracker inspired by Tarsi, featuring a sleeping capybara mascot, Personal & Family workspaces, recurring credit cards & bills, investments, debts, cashflow forecast, quick notes, and optional Firebase Cloud Sync.

## Publish on GitHub Pages (2 minutes)

1. Create a new **public** repository on GitHub (e.g., `capy-budget`).
2. Click **uploading an existing file** and drag in `index.html`, `manifest.json`, and `README.md`, then click **Commit changes**.
3. Go to **Settings → Pages**.
4. Under **Build and deployment → Source**, select **Deploy from a branch**, pick `main` and `/ (root)`, and click **Save**.
5. Wait ~1 minute—your live URL will appear at:
   `https://<your-username>.github.io/<repo-name>/`

## Enable Live Family Sync (Firebase)

1. Open **Firebase Console → Authentication → Settings → Authorized domains** and add `<your-username>.github.io`.
2. Open your live Capy URL, tap **Share → Config**, paste your `firebaseConfig`, and tap **Save**.
3. Tap **Sign in with Google** to sync the **Family** tab in real time across devices.
