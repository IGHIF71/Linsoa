# Linsoa website

A static, responsive landing page for the Linsoa Truck navigation project, with a dedicated privacy policy page.

## Local preview

Run `python3 -m http.server 8000` from the repository root and visit `http://localhost:8000/` and `http://localhost:8000/privacy/`.

## Deployment

- GitHub Pages: In the repository, open **Settings → Pages**. Select **Deploy from a branch**, `main`, `/ (root)`, and save. When deployed, the website and policy should be at `https://ighif71.github.io/Linsoa/` and `https://ighif71.github.io/Linsoa/privacy/`.
- Netlify: Import this repository as a new project. The included `netlify.toml` publishes the repository root; no build command is required.

## Before app release

The website itself has no analytics scripts, forms, cookies, local storage or location requests. The mobile app policy is explicitly a **draft**, not a statement of verified production practices. Replace the draft with confirmed details before submitting the app for review. Confirm the developer/operator, public privacy email or private request mechanism, actual foreground/background and precise/approximate location handling, whether data is sent to servers/SDKs or retained, third-party providers, account/payment/diagnostics, actual security safeguards, retention/deletion and applicable rights. Ensure Apple App Privacy and Google Play Data safety disclosures match the actual app and policy. If accounts are created, implement and document the relevant account deletion flows. Do not use public GitHub issues to collect personal data.

Reference guidance: [Apple App Privacy](https://developer.apple.com/app-store/app-privacy-details/), [Google Play User Data](https://support.google.com/googleplay/android-developer/answer/10144311), [FTC mobile app guidance](https://www.ftc.gov/business-guidance/resources/marketing-your-mobile-app-get-it-right-start).

The map on the homepage is an original, static conceptual illustration, not a live route, and the feature descriptions are intentionally framed as planned functionality. The logo is a provisional original wordmark and icon.
