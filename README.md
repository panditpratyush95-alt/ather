# ATHER GitHub Actions publishing

## Files
- `index.html` — ATHER directory with add/edit/delete and footer Discover link.
- `apps.json` — current seven application entries.
- `.github/workflows/publish-apps.yml` — validates and commits published JSON.

## Setup
1. Copy all three items into the root of `panditpratyush95-alt/ather`.
2. Commit and push them to the `main` branch.
3. In GitHub, open Settings → Actions → General and ensure workflow permissions allow the workflow to write repository contents. The workflow declares `contents: write`.
4. Create a fine-grained personal access token limited to this repository, with **Actions: Read and write** permission. Use it only when publishing from ATHER. The token is not stored by the page.
5. Open the GitHub Pages site, select **Discover** in the footer, make changes, and choose **Publish to GitHub**.
6. GitHub Actions will run `Publish ATHER applications` and commit the updated `apps.json`. Pages may take a short time to redeploy.

## Security notes
- Do not use a classic broad-scope token. Use a fine-grained token limited to this repository.
- Do not paste the token on a shared/public computer.
- The browser sends the token directly to `api.github.com` to dispatch the workflow; it is not persisted by this page.
- The local Discover control is only a UI toggle, not an authentication boundary. Publishing authorization is enforced by GitHub's token permissions.
