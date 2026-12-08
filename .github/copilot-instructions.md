# Copilot Instructions

## Project shape

- This is a dependency-free, single-page quiz. All application markup, styles, data, and behavior are in `index.html`.
- `README.md` documents the live GitHub Pages URL and local usage.
- GitHub Pages publishes the `main` branch from the repository root.
- There is no package manifest, build system, test runner, linter, or server-side application.

## Commands

- Local preview: open `index.html` directly in a browser. An optional static server can be used for browser testing, but is not required by the project.
- Browser automation: `.vscode/mcp.json` configures the Playwright MCP server through `npx`.
- Full browser smoke test: load the page, complete all 10 questions, and verify the score, feedback, and results screen.
- Single interaction test: reload the page and exercise one known answer, for example first question `Mars` as correct and `Venus` as incorrect.
- Repository status: `git --no-pager status --short --branch`
- Publish: `git add <changed-files> && git commit -m "<type>(scope): description" && git push origin main`

## Architecture

`index.html` has three connected sections:

- CSS defines the mission-control card, progress and answer states, light/dark variables, responsive layout, focus states, and reduced-motion behavior.
- The `questions` array is the source of truth for quiz content and correct answer indexes.
- DOM state for `currentQuestion`, `score`, and `acceptingAnswers` drives rendering, answer locking, progress, feedback, results, and restart behavior.
- A canvas-based `drawStarfield()` function owns the detached background. It resizes with the viewport and is deliberately deterministic through a fixed seed.

Keep the single-file and zero-dependency structure unless the repository is explicitly changed to introduce tooling.

## Conventions

- Preserve `prefers-color-scheme` support by changing theme values through CSS variables rather than duplicating page markup.
- Keep answer options dynamically rendered from the `questions` array; do not add separate answer markup.
- Every answer selection increments `score` only for `index === item.correct`, locks all answer buttons immediately, and advances after the feedback interval.
- Preserve visible and keyboard focus states. Answer and restart controls must remain native buttons and work with Tab and Enter.
- Use the existing `.correct`, `.wrong`, and feedback states for answer outcomes. Keep incorrect selections visually distinct while also marking the correct option.
- Preserve reduced-motion behavior and avoid introducing continuous or distracting animation.
- Keep the starfield responsive and non-interactive (`aria-hidden="true"` and pointer events disabled).
- Update `README.md` if deployment or local-use instructions change.
- Always use the functional style paradigm when writing code. It should be elegant, efficient, and should manage code complexity through functional composition.
