# RiskPilot — Trading Calculator PWA

## Included
- Mobile-first black + gold design
- Lot size calculator for XAUUSD, Forex and US30
- Risk/reward calculator
- Installable PWA with offline cache
- No accounts, analytics, external libraries or backend

## Important pip-value note
Lot size = Risk USD / (Stop-loss pips or points × pip/point value in USD for 1.00 lot).
The instrument presets are illustrative only. Broker contract specifications differ. Verify pip/point value in your trading platform before using a calculated size. Spread, commission, slippage and gaps are not included.

## Free hosting with GitHub Pages
1. Sign in at https://github.com/ and create a **new public repository**, e.g. `riskpilot-calculator`.
2. Extract this ZIP on your phone/computer.
3. Open the repository and choose **Add file → Upload files**. Upload the CONTENTS of this folder (index.html, manifest.webmanifest, sw.js, icons folder, .nojekyll) to the repository root. Do not upload only the ZIP.
4. Commit the files to the `main` branch.
5. Open repository **Settings → Pages**.
6. Under **Build and deployment**, choose **Deploy from a branch**.
7. Select branch **main**, folder **/(root)**, then **Save**.
8. Wait for the deployment to finish. In Settings → Pages, open **Visit site**. GitHub says publishing can take up to 10 minutes.
9. On Android, open the published HTTPS site in Chrome → tap ⋮ → **Install app** or **Add to Home screen** → Install.

## Privacy
GitHub Pages sites are publicly accessible. This app contains no personal account data and calculates locally in the browser. Do not add API keys, passwords or private trading account details to the repository.

## Updating
Upload changed files to the same repository and commit. Refresh the site; if an old cached version remains, close/reopen the app or clear the site's stored data.
