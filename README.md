# Shadman Chhapekar – AI Engineer Portfolio

A responsive, single-file portfolio website showcasing my real-world projects, experience, skills, and contributions as an AI Engineer.

**Live site:** [https://shadmanportfolio.vercel.app/](https://shadmanportfolio.vercel.app/)

## About

I'm Shadman Chhapekar, an AI Engineer based in Navi Mumbai. I build agentic workflows, RAG pipelines, and LLM evaluation systems with Python, LangGraph, and FastAPI, with a focus on measurable, structured, and cost-bounded LLM applications.

## Sections

| Section | What's inside |
| --- | --- |
| **Home** | Introduction, animated document-extraction workflow, tech marquee, and quick links |
| **About** | Background, education, journey, and achievements |
| **Experience** | Timeline across four roles in AI engineering and data analytics |
| **Projects** | Filterable showcase of an automated document extraction/prompt optimization agent and a RAG-based Q&A system |
| **Skills** | Toolkit grouped by GenAI & agents, vector DBs & APIs, Python, ML, data, and tools, plus core focus areas |
| **Contact** | Email, LinkedIn, copy-to-clipboard button, and a mailto message form |

## Features

- **Single self-contained HTML file** — inline CSS and JavaScript, no build tools or dependencies to install
- **Hash-based client-side routing** (`#home`, `#about`, `#experience`, `#projects`, `#skills`, `#contact`) with shareable URLs and per-page document titles
- **Light / dark theme toggle** that respects `prefers-color-scheme`, persists the choice in `localStorage`, and applies before first paint to avoid flashing
- **Responsive design** with a collapsible mobile menu, safe-area insets, and reduced-motion support
- **Interactive touches**: typing headline, animated workflow diagram, count-up stats, scroll-reveal sections, skill bars, scroll-progress bar, filterable project cards with 3D tilt, and a back-to-top button
- **Accessible**: skip-to-content link, semantic landmarks, ARIA labels/states, keyboard-dismissible menu, and visible focus styles
- **SEO / social**: meta description, theme-color, Open Graph tags, and an inline SVG favicon

## Tech Stack

- HTML5, CSS3 (custom properties, `color-mix`, grid/flexbox, animations), and vanilla JavaScript
- Google Fonts: Bricolage Grotesque and JetBrains Mono
- Deployed on Vercel

## Run Locally

No installation or build step is required.

```bash
# Open the HTML file directly in your browser
start "Shadman Chhapekar – Portfolio.html"
```

On macOS/Linux, open `index.html` in a browser or serve the folder with any static server:

```bash
python -m http.server 8000
# then visit http://localhost:8000
```

> Note: the HTML file uses an en dash (`–`) in its filename. If you rename it to `index.html`, Vercel or any static host will serve it at the root automatically.

## Deployment

The site is deployed as a static site on Vercel at [https://shadmanportfolio.vercel.app/](https://shadmanportfolio.vercel.app/). To redeploy, push the HTML file to a connected Git repository or upload the folder to Vercel; no framework preset or build command is needed.

## Contact

- **Email:** [shadmannc0516@gmail.com](mailto:shadmannc0516@gmail.com)
- **LinkedIn:** [linkedin.com/in/shadman-chhapekar-05s16](https://linkedin.com/in/shadman-chhapekar-05s16)
