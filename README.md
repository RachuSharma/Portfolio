# Portfolio – Rachana Sharma

My personal portfolio website: a responsive site with a dark mode that remembers your choice.

**Live site:** https://rachusharma.github.io/Portfolio/

![Screenshot of the portfolio hero section](assets/images/projects/portfolio.png)

## Tech stack

- HTML, CSS and JavaScript
- Bootstrap 5
- Font Awesome icons
- Hosted on GitHub Pages

## Features

- Responsive layout for mobile, tablet and desktop
- Dark mode by default, with a toggle that is saved in the browser
- Sections for About, Experience, Skills, Projects and Contact
- Project cards with screenshots and tech tags
- Downloadable CV

## Folder structure

```
├── index.html          Page content
├── styles.css          Styles, including dark mode
├── scripts.js          Smooth scrolling and dark mode toggle
└── assets/
    ├── images/         Profile photos
    │   └── projects/   Project screenshots
    └── docs/           CV (PDF)
```

## Run locally

No build step is needed. Start a small local server from the project folder:

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000.
