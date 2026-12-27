# CaspianOS Website

A responsive, dark-themed static website for the CaspianOS project.

## Project structure

```text
CaspianOS-Website/
├── index.html
├── styles.css
├── script.js
├── README.md
└── assets/
    └── favicon.svg
```

## Run locally

No build tools or package installation are required.

1. Download or clone this repository.
2. Open `index.html` in a browser.

For a local development server, run:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

## Deploy with GitHub Pages

1. Create a GitHub repository named `CaspianOS-Website`.
2. Upload the contents of this folder to the repository root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select the `main` branch and `/ (root)`, then save.

The site uses plain HTML, CSS, and JavaScript. No build step is needed.

## Before publishing

- Confirm the project description and component status.
- Add real CaspianOS screenshots to `assets/` when available.
- Add release/download links only when public builds are available.
- Add the project's actual license and contribution links when confirmed.
