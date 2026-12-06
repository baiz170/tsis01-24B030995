# Agent instructions

## Scope

This repository contains a personal portfolio website for TSIS #01. The website is implemented with HTML, CSS, and vanilla JavaScript.

The project should accurately represent the student's education, skills, completed work, and current progress. Do not invent achievements, test results, or completed features.

## Commands

- Start the local server: `python3 -m http.server 8000`
- Open the website: `http://localhost:8000/src/`
- Check whitespace and patch formatting: `git diff --check`
- Check repository status: `git status`
- Review recent commits: `git log --oneline -5`

## Conventions

- Keep the implementation simple and readable.
- Use semantic HTML elements.
- Keep styling in `src/style.css`.
- Keep website interactions in `src/script.js`.
- Preserve the English, Russian, and Kazakh translations.
- Maintain responsive layouts and mobile navigation.
- Do not add external dependencies without a clear need.
- Do not include passwords, access tokens, private addresses, or confidential information.
- Use HTTPS for public website links.

## Acceptance criteria

- The website loads without broken main sections.
- Navigation and language switching work.
- The layout remains usable on mobile screens.
- Project and contact links point to the intended destinations.
- Documentation reflects the actual implementation and testing.
- All changes pass `git diff --check`.
- The public repository contains no secrets or private data.
