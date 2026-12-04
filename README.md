# ATHER — Passkey-only static directory

This edition uses only GitHub Pages and the browser WebAuthn API (Windows Hello or another platform passkey authenticator). It has no Cloudflare, server, database, or third-party authentication service.

## Publish
1. Create a GitHub repository for the directory.
2. Upload `index.html` and `apps.json` to the repository root.
3. Enable GitHub Pages from the `main` branch and `/ (root)`.
4. Open the HTTPS GitHub Pages URL.

## First use
- Select **Set up passkey** and create the passkey using Windows Hello.
- The page stores the credential ID and a registration marker in IndexedDB for this browser profile.
- After setup, the page hides the registration option and offers owner authentication instead.
- Use **Lock** to hide owner controls.

## Add and publish apps
1. Authenticate with the passkey.
2. Add applications with their website URLs.
3. Choose **Export apps.json**.
4. Replace the repository's `apps.json` with the downloaded file and commit/push it. The public directory then loads the shared list.

## Important security and platform limits
This is deliberately a static, passkey-only implementation. WebAuthn credentials are created and asserted by the browser, but without a trusted server there is no server-side signature verification and no authoritative global registration lock. The IndexedDB registration marker is local to one browser profile and can be cleared or bypassed by someone who controls that profile. The local owner UI is therefore a convenience lock, not secure owner-only publishing. Exporting and committing `apps.json` is the publishing step; the page cannot write to GitHub on its own.

A true permanent one-passkey-per-directory rule and secure owner-only publishing cannot be guaranteed by GitHub Pages alone. That requires a trusted verifier and protected write endpoint, which this project intentionally does not include because the requested architecture is passkey + GitHub Pages only.
