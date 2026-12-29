# Personal About Page — Kaushal Some

A modern, responsive, developer-themed personal portfolio and About page built as a single self-contained HTML file using **HTML5**, **Tailwind CSS**, and **Vanilla JavaScript**.

The page uses a warm **creamy light mode**, an **obsidian-espresso dark mode** toggle, and an **orange/amber** accent theme. Each section is styled around a different programming language, data format, or terminal workflow.

**Live Demo:** https://kaushalsome7.github.io/Personal-About-Page/

## Features

- **CLI Hero:** Terminal-style introduction with a live typing animation, a `Run about.py` button, and a link to the Projects Portfolio.
- **Centered Navbar:** Six navigation links for the page sections, including a direct link to the Projects Portfolio.
- **About section (`about.py`):** An object-oriented `Scholar` class and profile snapshot, with an interactive console output.
- **Academic journey (`AcademicJourney.java`):** Education history:
  - **Master of Computer Applications (MCA)** — Siliguri Institute of Technology *(2026–2028, Pursuing)*
  - **Bachelor of Computer Applications (BCA)** — Siliguri Institute of Technology *(2023–2026, Graduated)*
- **OS & Networking (`os_lab.c`):** Research profile and an interactive CPU Scheduling Visualizer for FCFS, SJF, and Round Robin (`q = 2`).
- **Skills (`stack.html`):** Toggleable Rendered / Code view of core skills and technologies.
- **Contact (`connect.sh`):** Terminal-style contact card with one-click copy buttons for GitHub and LinkedIn.

## Accessibility & Responsiveness

- Mobile-first layout for phones, tablets, and desktops.
- Horizontally scrollable code blocks and touch-friendly controls.
- Keyboard Skip to content link and visible keyboard focus outlines.
- `aria-expanded` state management for the mobile navigation menu.
- Respects `prefers-reduced-motion` for background animations and scroll reveals.
- Automatically updates the copyright year.

## Technologies Used

- **Frontend:** HTML5, Tailwind CSS, Vanilla JavaScript
- **Programming languages represented:** C / C++, Python, Java, PHP
- **Framework:** Laravel
- **Databases:** SQL, MySQL, NoSQL
- **Core CS topics:** Operating Systems, Computer Networking, Data Structures & Algorithms (DSA)

## Getting Started

### Run Locally

No build step or package installation is required.

1. Clone the repository:

   ```bash
   git clone https://github.com/kaushalsome7/Personal-About-Page.git
   cd Personal-About-Page
   ```

2. Open `index.html` in any modern web browser.

## Repository Structure

```text
Personal-About-Page/
├── index.html   # Self-contained About page (HTML, Tailwind CDN, and inline JavaScript)
└── README.md    # Project documentation
```

## Deployment

The project is hosted on **GitHub Pages**. Visit the [live demo](https://kaushalsome7.github.io/Personal-About-Page/) to view it.

To deploy your own copy, push the project to a GitHub repository and enable **Settings → Pages**, selecting **Deploy from a branch**, the `main` branch, and the `/ (root)` folder.

## Related Project

**Projects Portfolio:** https://kaushalsome7.github.io/Projects-Portfolio/
