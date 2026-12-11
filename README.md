# Checker's

Checker's is a static HTML app deployed with GitHub Pages.

## Automatic publishing

The `.github/workflows/static.yml` workflow deploys the repository root to GitHub Pages whenever code is pushed to `main`. No Vercel setup is required.

## Firebase Realtime Database rules

The rules are in `database.rules.json`, with the Firebase CLI mapping in `firebase.json` and `.firebaserc`. GitHub Pages serves the app files but does not apply database rules.

To apply the rules through Firebase Console:

1. Open the `project-checkers` project.
2. Go to **Realtime Database → Rules**.
3. Replace the rules with the contents of `database.rules.json`.
4. Select **Publish**.

The rules deny access by default and require an authenticated Firebase user for app data. Review them in Firebase Console before publishing.

## Checker AI

The public static build does not contain the shared AI credential. Checker AI explains that it is unavailable until a secure server endpoint is configured. A static HTML file cannot protect a shared API key.

## Firebase client config

The Firebase web app configuration in `index.html` identifies the Firebase project. Protect data with Realtime Database rules and appropriate Firebase Authentication settings.
