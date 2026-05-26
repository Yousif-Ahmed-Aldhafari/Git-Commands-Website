# Contributing Guide

Thanks for contributing to the Git Commands Reference Guide.

## Project Overview

This project is a static, offline HTML/CSS/JavaScript website for learning and referencing Git commands.

- No build step
- No package manager setup
- No external dependencies

The goal is to keep the guide practical, clear, and friendly for beginners and advanced users.

## How To Contribute

You can help by:

- Fixing typos or unclear wording
- Improving layout, accessibility, or usability
- Adding new Git commands or categories
- Improving examples and notes
- Reporting bugs and suggesting enhancements

## Local Setup

1. Fork the repository (or create a branch if you already have write access).
2. Clone the repository locally.
3. Open the project folder.
4. Open `index.html` in your browser.

That is it. No install or build commands are needed.

## Suggested Workflow Using Git Branches

1. Sync your local `main` branch.
2. Create a feature branch with a clear name.
3. Make focused changes.
4. Commit with clear messages.
5. Push your branch.
6. Open a pull request.

Example branch names:

- `docs/improve-readme`
- `feat/add-rebase-commands`
- `fix/search-empty-state`

## Coding Style

- Keep the project static and dependency-free.
- Prefer semantic HTML.
- Keep CSS organized and readable.
- Use clear JavaScript names for variables and functions.
- Preserve keyboard support and accessible labels.
- Avoid unrelated refactors in the same pull request.

## Adding Or Editing Git Commands

Git command content is stored in the `guide` array inside `index.html`.

For each command entry, keep these fields complete and clear:

- `command`
- `does`
- `when`
- `example`
- `notes`
- `difficulty`
- `risk`

Use only these difficulty labels:

- `Beginner`
- `Intermediate`
- `Advanced`

Use only these risk labels:

- `Safe`
- `Caution`
- `Destructive`

## Testing Changes Manually

Before opening a pull request, confirm:

1. `index.html` opens and renders correctly.
2. Search works.
3. Quick filters work and combine with search.
4. Copy buttons work.
5. Theme toggle works.
6. Keyboard shortcuts work (`/` focuses search, `Esc` clears search input).
7. Empty-state messaging appears correctly when no results match.
8. Layout works on both desktop and mobile widths.
9. Light and dark themes both remain readable.

## Pull Request Checklist

- [ ] Kept the project static with no new dependencies
- [ ] Tested changes manually in a browser
- [ ] Did not break search, filters, theme toggle, or copy buttons
- [ ] Preserved accessibility basics (labels, focus states, keyboard behavior)
- [ ] Updated documentation if behavior changed
- [ ] Used a clear PR title and commit messages

## Reporting Issues

When filing an issue, include:

- Short summary
- Steps to reproduce
- Expected behavior
- Actual behavior
- Browser and OS details
- Screenshot (if useful)

## Code Of Conduct Note

Please be respectful and constructive in all project discussions and reviews. We want this project to remain welcoming to everyone, especially beginners.