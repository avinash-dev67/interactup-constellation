# InteractUp — Constellation

An exploratory, constellation-inspired reimagining of the InteractUp website for the InteractUp Nexus National Hackathon.

**Core idea:** “Don't scroll. Explore.”

Visitors explore five interactive worlds—Origin, Events, Community, Opportunities, and Join—through an animated starfield. The content changes according to the selected audience: Student, College, or Brand.

## Live demo

Add your deployed website URL here after publishing.

## Features

- Animated Canvas 2D starfield with cursor-responsive constellation connections.
- Five orbiting interactive worlds.
- Audience-specific content for Students, Colleges, and Brands.
- Warp transition into each world and a focused information panel.
- Keyboard support: native buttons, visible focus treatment, and Escape to return to the sky.
- Responsive layout for smaller screens.
- Respects the user's `prefers-reduced-motion` setting.
- No external JavaScript libraries, frameworks, images, or font files are required.

## Built with

| Area | Technology |
|---|---|
| Structure | HTML5 |
| Styling | CSS3 |
| Interaction | Vanilla JavaScript (ES2020) |
| Animated graphics | HTML Canvas 2D API |
| Accessibility | ARIA labels, keyboard interaction, reduced-motion support |

## Run locally

This is a static website. No build step or package installation is required.

1. Download or clone this repository.
2. Open `index.html` in a modern browser.

For a local development server, run either command from the repository root:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Deploy with GitHub Pages

1. Push the repository to GitHub.
2. Open **Settings → Pages** in the repository.
3. Under **Build and deployment**, select **Deploy from a branch**.
4. Select the `main` branch and `/ (root)` folder, then save.
5. Wait for GitHub Pages to publish the site. Copy the published URL into the **Live demo** section above.

## Project structure

```text
interactup/
├── index.html
├── README.md
├── LICENSE
├── CONTRIBUTING.md
├── .gitignore
└── docs/
    ├── TOOLS_AND_AI_DISCLOSURE.md
    ├── WALKTHROUGH_VIDEO_SCRIPT.md
    └── SUBMISSION_CHECKLIST.md
```

## Customisation

The main website is intentionally self-contained in `index.html`.

- Update the `WORLDS` array to edit the five worlds and their Student/College/Brand copy.
- Update the colour values in the CSS `:root` variables to change the visual theme.
- Update the call-to-action URL in the `render()` function if the official destination changes.

## AI-use disclosure

The supplied disclosure document identifies Claude (Anthropic) as having been used for concept brainstorming and the first draft of the website code and submission documents. Complete the human-contribution column with an accurate account of the work you personally reviewed, changed, and tested before submitting.

See [`docs/TOOLS_AND_AI_DISCLOSURE.md`](docs/TOOLS_AND_AI_DISCLOSURE.md).

## Hackathon submission documents

- [Tools & AI Disclosure](docs/TOOLS_AND_AI_DISCLOSURE.md)
- [Walkthrough Video Script](docs/WALKTHROUGH_VIDEO_SCRIPT.md)
- [Submission Checklist](docs/SUBMISSION_CHECKLIST.md)

## Important before submission

- Replace `<TEAM NAME>` and `<NAMES>` in the AI disclosure.
- Fill in the development environment, hosting, and browser-testing details in that document.
- Accurately describe your own review, edits, and testing; do not claim work you did not perform.
- Add the live deployed URL to this README.
- Test the site on a phone and desktop, and complete the remaining hackathon checklist.

## License

This project is provided under the MIT License. See [`LICENSE`](LICENSE).
