# My Dashboard — Home · G.GreenHair · Financials

A mobile-first, installable web app with a forest-green, cream and soft-sage palette.

## Included
- Home, business and overview task lists with due dates, completion, editing and deletion
- Editable notes for home life, G.GreenHair, personal finances and business finances
- Separate monthly personal and business income/expense totals and budget targets
- Bills with due dates, frequency, paid/unpaid status and editing
- Debt balances, APR and monthly payment tracking
- Astrology and spirituality page with your Leo Sun, Pisces Moon and Libra Rising, an eight-phase moon reflection guide, and intention/journaling fields
- Local persistence using browser localStorage
- Progressive Web App manifest, offline cache and app icons

## Host it free with GitHub Pages
1. Download and unzip `greenhouse_dashboard.zip`.
2. Create or sign in to a GitHub account at https://github.com.
3. Create a new repository. For a private personal dashboard, choose **Private** if your GitHub plan supports Pages for private repositories; otherwise remember the hosted site URL is public and do not enter sensitive details.
4. Upload all files from this folder (`index.html`, `manifest.webmanifest`, `sw.js`, `icon-192.png`, `icon-512.png`) to the repository root.
5. In the repository, open **Settings → Pages**. Under build/deployment, choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
6. Wait for GitHub Pages to show the published URL. Open that URL in **Safari on your iPhone**.
7. Tap Safari's **Share** button → **Add to Home Screen**. If offered, enable **Open as Web App**, then tap **Add**.
8. Launch it from the new Home Screen icon.

## Important data & privacy notes
- Entries are saved in the browser on the device, for the specific site address. They do not automatically sync between devices or browsers.
- Clearing Safari website data, changing the site's domain, or removing site data can erase saved entries. Use the app's Export backup feature regularly.
- This is not connected to your bank, booking system or calendar. Financial figures are entered manually and are for organization, not tax or financial advice.
- Treat the hosted URL as private only if the hosting setup truly restricts access. Do not put account numbers, passwords, or other highly sensitive data into the dashboard.

## Local preview
You can open `index.html` in a desktop browser to preview core functionality. PWA installation and offline service-worker caching require serving it over HTTPS or localhost. For the full installable experience, host the files on HTTPS.
