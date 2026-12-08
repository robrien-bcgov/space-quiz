# Space Exploration Quiz

A single-page, ten-question space exploration quiz with progress tracking, live scoring, animated answer feedback, light and dark themes, and a mission-results screen.

## Live website

Visit the quiz at:

**https://robrien-bcgov.github.io/space-quiz/**

## Run locally

Open `index.html` directly in a browser. No server or dependencies are required.

## Deployment

The repository has no build dependencies. The GitHub Actions workflow in
`.github/workflows/deploy-pages.yml` copies `index.html` into a deployment
artifact and publishes it to GitHub Pages whenever a change reaches `main`, or
when the workflow is started manually.

For repository owners, GitHub Pages must use **GitHub Actions** as the source
under **Settings > Pages > Build and deployment**. The workflow's
`pages: write` and `id-token: write` permissions must also be allowed under
**Settings > Actions > General > Workflow permissions**.

The quiz saves the best score in browser-local storage for the current browser profile. Clearing browser data or unavailable storage can remove or prevent the saved score.
