# Cena Physique Protocol — iPhone PWA

## Deploy to Netlify
1. Log in at https://app.netlify.com.
2. Select **Add new site** → **Deploy manually**.
3. Drag the contents of this folder into the deployment area (or upload the supplied ZIP).
4. Open the published HTTPS URL on your iPhone in Safari.
5. Tap **Share** → **Add to Home Screen** → **Add**.

The app opens in its own full-screen standalone window from your Home Screen. After its first successful load, the service worker caches the app shell for offline use. Your in-app tracking data stays on the device via browser storage; do not clear website data if you wish to retain it.

## Updating
Deploy the replacement folder through Netlify. Close the installed app and reopen it after deployment so it can pick up the updated service worker.
