# Git Commands Reference Guide

A modern, searchable reference website for Git commands, built as a simple static project.

This guide is designed to be practical and beginner-friendly, with command descriptions, examples, risk labels, copy buttons, and category-based organization.

## Features

- Search commands by keyword, description, example, risk, or category
- Quick filters for `Beginner`, `Intermediate`, `Advanced`, `Safe`, `Caution`, and `Destructive`
- Light and dark theme toggle
- Collapsible sections with category navigation
- Copy-to-clipboard buttons for commands
- Responsive layout for desktop and mobile
- Print-friendly styles
- Works fully offline

## Screenshots

Screenshot placeholders:

- `docs/screenshots/home-light.png`
- `docs/screenshots/home-dark.png`
- `docs/screenshots/filters-search.png`

## Tech Stack

- HTML5
- CSS3
- Vanilla JavaScript

No frameworks, no build tools, and no external dependencies.

## How To Run Locally

1. Clone or download this repository.
2. Open the project folder.
3. Double-click `index.html` or open it in your browser.

That is all. There is no install step and no build step.

## How To Use The Guide

1. Browse categories from the table of contents in the sidebar.
2. Use the search bar to find commands quickly.
3. Apply quick filters to narrow results by difficulty and risk.
4. Copy command snippets with the `Copy` button.
5. Use collapse controls if you want a cleaner view while scanning sections.

## Keyboard Shortcuts

- `/` focuses the search input
- `Esc` clears search when search is focused

## Project Structure

```text
.
|-- index.html       # Main page markup + guide data + app logic
|-- styles.css       # Visual design, responsive rules, print styles
|-- robots.txt       # Search crawler allow rules
|-- sitemap.xml      # Sitemap for search engines
|-- .github/workflows/deploy-pages.yml  # GitHub Pages deployment workflow
|-- README.md        # Project overview and usage documentation
|-- CONTRIBUTING.md  # Contribution guide
`-- LICENSE          # MIT license
```

## Deploy Online with GitHub Pages

Expected public URL:

`https://yousif-ahmed-aldhafari.github.io/Git-Commands-Website/`

Enable deployment:

1. Go to your repository **Settings**.
2. Open **Pages**.
3. Under **Build and deployment**, choose **GitHub Actions**.
4. Push to `main`.
5. Wait for the `Deploy to GitHub Pages` workflow to finish.

SEO and discoverability files/config added:

- `robots.txt`
- `sitemap.xml`
- SEO meta tags in `index.html`
- Open Graph and Twitter/X sharing tags in `index.html`
- JSON-LD structured data in `index.html`

Search engine indexing note:

- After publishing, the site may take some time to appear in Google/Bing and other search results.

Asset TODO notes:

- Favicon files are not included yet; add favicon assets and update the TODO block in `index.html`.
- A social preview image (`social-preview.png`) is not included yet; add it to improve share cards.

## Contributing

Contributions are welcome. Please read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a pull request.

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE).

## Offline-First Note

This website is intentionally built as a simple offline HTML/CSS/JavaScript project with no build step and no external dependencies.
