# DojoDesk GitHub Pages Demo

This repository can publish the standalone DojoDesk app to GitHub Pages.

## Publish

1. Create a GitHub repository and add `index.html`, this `README.md`, and `.github/workflows/pages.yml` at the repository root.
2. Push the files to the `main` branch.
3. In the repository, open **Settings → Pages** and set the build source to **GitHub Actions**.
4. Open the **Actions** tab and wait for **Deploy DojoDesk to GitHub Pages** to complete. GitHub will show the website URL in the workflow run and in **Settings → Pages**.

The workflow publishes only `index.html`; it does not upload browser data or other files.

## Data and privacy

This is a static demo. Student records are kept in the browser's local storage, not in GitHub. The hosted site starts with its default data and does not sync data between devices or users. Anyone who can access the Pages URL can load the app, but each browser has separate local data.

Do not add real student data, phone numbers, credentials, or API keys to this repository. WhatsApp reminders open a prefilled message for manual review and sending; they are not sent automatically.
