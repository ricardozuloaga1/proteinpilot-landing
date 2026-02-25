# AGENTS.md

## Cursor Cloud specific instructions

This is a **static HTML landing page** (single `index.html`) with no package manager, no build system, no test framework, and no linting tools. All dependencies (Tailwind CSS, EmailJS, Google Fonts) are loaded via CDN.

### Running the dev server

Serve the site with any static file server from the repo root:

```
python3 -m http.server 8080
```

The page is then available at `http://localhost:8080/`.

### Key notes

- There is no `package.json`, no `node_modules`, no lockfile, and no build step.
- All JavaScript is inline in `index.html`.
- Forms (beta signup + contact) use EmailJS via CDN with hardcoded API keys; they will attempt to send real emails when submitted.
- Most image assets are in `assets/` and are committed to the repo. The page renders correctly when served locally.
- There are no automated tests, no linter configuration, and no CI pipeline.
