# Pull request preview deployments

Every same-repository pull request gets a Cloudflare Pages preview, and the
preview is deleted automatically when the pull request closes.

## How it works

- `.github/workflows/preview.yml` runs when a pull request is opened, updated,
  or reopened. It builds the Jekyll site the same way production does, removes
  the `CNAME` file from the preview output, adds an `X-Robots-Tag: noindex,
  nofollow` header so previews stay out of search results, and deploys to the
  Cloudflare Pages project `ali-ayati-com-preview` on branch `pr-<number>`.
- The workflow posts one sticky comment on the pull request with the preview
  link and updates that same comment on later pushes.
- Preview URL pattern: `https://pr-<number>.ali-ayati-com-preview.pages.dev`
- `.github/workflows/preview-teardown.yml` runs when a pull request closes. It
  deletes every non-production Cloudflare Pages deployment for branch
  `pr-<number>` and updates the sticky comment to say the preview was torn
  down.
- Production is unchanged. ali-ayati.com still deploys to GitHub Pages from
  `main` through `.github/workflows/deploy.yml`. Cloudflare is only used for
  previews, and no DNS changes are needed.

## One-time setup

1. In Cloudflare, create a Pages project named `ali-ayati-com-preview` using
   Direct Upload, with production branch `main`.
2. In Cloudflare, create an API token with the permission
   Account > Cloudflare Pages > Edit, scoped to your account.
3. In this GitHub repository, add two Actions secrets under
   Settings > Secrets and variables > Actions:
   - `CLOUDFLARE_API_TOKEN`: the token from step 2.
   - `CLOUDFLARE_ACCOUNT_ID`: your Cloudflare account ID.
4. Merge the pull request that adds these workflows. The workflows only apply
   to pull requests after they exist on `main`.

Until the project, token, and secrets exist and the workflows are merged,
nothing deploys. The teardown workflow exits cleanly with a notice when the
secrets are missing.

Pull requests that are already open, such as PR #22, get a preview after setup
by pushing a new commit to the branch or by closing and reopening the pull
request.
