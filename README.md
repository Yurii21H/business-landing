# 🏢 Nexora — Business Agency Landing Page

A professional, conversion-focused business landing page for a web agency. Built with pure HTML, CSS, and JavaScript — no frameworks, no build tools, instant deployment.

## ✨ Features

- 🎯 Conversion-optimized layout with clear CTAs
- 🌑 Dark theme with accent color system
- 🎞️ Scroll-triggered reveal animations
- 📱 Fully responsive — mobile-first design
- 🧩 Sections: Hero, Services, Process, Testimonials, CTA, Footer
- ⚡ Zero dependencies — loads instantly
- ♿ Semantic HTML for accessibility and SEO

## 🛠️ Tech Stack

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)

- **HTML5** — semantic, accessible markup
- **CSS3** — custom properties, Grid, Flexbox, backdrop-filter
- **Vanilla JS** — Intersection Observer for scroll animations

## 🚀 Getting Started

```bash
git clone https://github.com/yourusername/business-landing.git
open index.html
```

No build step. No npm install. Just open and it works.

## 📁 Project Structure

```
business-landing/
└── index.html    # Complete single-file landing page
```

## 🎨 Customization Guide

| Element | Location in code | What to change |
|---------|-----------------|----------------|
| Brand name | `.logo` class | Replace "nexora" |
| Hero headline | `.hero h1` | Your value proposition |
| Services | `.services-grid` | Your actual services |
| Testimonials | `.testimonials-grid` | Real client reviews |
| CTA email | `href="mailto:..."` | Your email address |
| Accent color | `--accent` CSS variable | Your brand color |

### Change brand color instantly:
```css
:root {
  --accent: #ff5c35;    /* Change this to your brand color */
  --accent2: #ff8c42;   /* Slightly lighter variant */
}
```

## 📄 License

MIT — free to use and modify for client projects.

---

Built with ❤️ by **Yurii Hohol** · Belgium 🇧🇪
