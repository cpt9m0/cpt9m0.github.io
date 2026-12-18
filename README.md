# ali-ayati.com

Personal website of Ali Ayati. Plain HTML pages plus one small shared
`style.css`. No JavaScript, no build step, mobile friendly, dark mode
follows the system setting.

Pages: `index.html`, `about.html`, `research.html`,
`publications.html`, `projects.html`, `teaching.html`, `blog.html`
(posts in `blog/`), `news.html`, `cv.html`. Resume PDF is in
`files/resume.pdf`.

Production deploys to GitHub Pages on push to `main`
(`.github/workflows/deploy.yml`). Every pull request gets a Cloudflare
Pages preview that is deleted automatically when the PR closes; see
`docs/preview-deployments.md`.
