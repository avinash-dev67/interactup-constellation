# InteractUp — Constellation

An exploratory, constellation-inspired reimagining of the InteractUp website for the InteractUp Nexus National Hackathon.

**Core idea:** “Don't scroll. Explore.”

Visitors explore five interactive worlds—Origin, Events, Community, Opportunities, and Join—through an animated starfield. The content changes according to the selected audience: Student, College, or Brand.

## Live demo

https://interactups-avinash67.netlify.app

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
git init
git add .
git commit -m "Initial commit: InteractUp Constellation"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/interactup-constellation.git
git push -u origin main
```

Then visit `http://localhost:8000`.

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

## License

This project is provided under the MIT License. See [`LICENSE`](LICENSE).
