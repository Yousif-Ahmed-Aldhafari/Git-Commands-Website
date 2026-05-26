# Git Commands Reference Guide

A premium, animated, static website for learning and using Git commands faster.

The site combines a modern landing page experience with a full searchable command reference, while staying lightweight and dependency-free.

## Highlights

- Animated homepage with hero, feature blocks, workflow preview, and FAQ
- Sticky top navigation with mobile menu and active section highlighting
- Searchable command reference with category rendering from built-in guide data
- Quick filters: `Beginner`, `Intermediate`, `Advanced`, `Safe`, `Caution`, `Destructive`
- Risk-aware command cards with copy buttons and feedback states
- Light and dark themes
- Scroll progress indicator, scroll reveal effects, and smooth micro-interactions
- Print-friendly command output
- Works offline with no build step

## Website Sections

- Home
- Features
- How It Works
- Workflow Preview
- Commands
- FAQ
- Footer

## Command Reference Experience

Inside the Commands section, the guide includes:

- Search input with keyboard shortcut support
- Filter chips and clear-filter actions
- Result count and active context summary
- Category table of contents
- Collapsible category sections
- Copy-to-clipboard buttons with accessible announcements
- Empty-state recovery action

## Keyboard Shortcuts

- `/` focuses search
- `Esc` clears search (when search is focused)

## Accessibility and Motion

- Visible focus states for keyboard users
- ARIA labels and live regions for key interactions
- Reduced-motion support via `prefers-reduced-motion`
  - Non-essential animations are disabled or greatly reduced
  - Reveal effects render immediately for motion-sensitive users

## Tech Stack

- HTML5
- CSS3
- Vanilla JavaScript

No frameworks, no npm packages, no external runtime dependencies.

## Run Locally

1. Clone or download this repository.
2. Open the project folder.
3. Open `index.html` in your browser.

No install or build command is required.

## Project Structure

```text
.
|-- index.html                            # Main page + guide data + JavaScript behavior
|-- styles.css                            # Visual system, animations, responsiveness, print styles
|-- robots.txt                            # Search crawler rules
|-- sitemap.xml                           # Sitemap for indexing
|-- .github/workflows/deploy-pages.yml    # GitHub Pages deployment workflow
|-- README.md                             # Project documentation
|-- CONTRIBUTING.md                       # Contribution guide
`-- LICENSE                               # MIT license
```

## Deploy Online with GitHub Pages

Expected public URL:

`https://yousif-ahmed-aldhafari.github.io/Git-Commands-Website/`

Enable deployment:

1. Go to repository **Settings**.
2. Open **Pages**.
3. Under **Build and deployment**, choose **GitHub Actions**.
4. Push to `main`.
5. Wait for the `Deploy to GitHub Pages` workflow to finish.

SEO/discoverability included:

- SEO meta tags in `index.html`
- Open Graph and Twitter/X tags
- JSON-LD structured data
- `robots.txt`
- `sitemap.xml`

Search indexing note:

- After publishing, the site may take time to appear in search results.

Asset TODO notes:

- Add favicon assets and replace the favicon TODO comment in `index.html`.
- Add `social-preview.png` at the repository root for better social card previews.

## Contributing

Contributions are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

Licensed under MIT. See [LICENSE](LICENSE).

## Offline-First Note

This website is intentionally built as a static, offline-friendly project with no build step.