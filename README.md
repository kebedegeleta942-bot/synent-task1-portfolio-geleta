# Geleta Kebede — Personal Portfolio Website

**Synent Technologies Web Development & Designing Internship — Task 1**

A clean, responsive, single-page personal portfolio website built strictly with **HTML5** and **CSS3** — with zero JavaScript frameworks, CSS libraries, or backend dependencies.

---

## Project Overview

This portfolio presents my profile as a fourth-year Computer Science and Engineering student at Adama Science and Technology University (ASTU), Ethiopia (expected graduation July 2028), highlighting my software engineering focus, technical stack, real project work, and direct contact channels.

### Mandatory Sections Implemented
1. **Header (Name & Title)** — Sticky three-zone navigation bar with a native zero-JS mobile menu (`<details>` / `<summary>`), hero introduction with name, professional headline, primary/secondary calls to action, and academic summary strip.
2. **About Me** — Authentic background narrative paired with an academic profile ledger (`<dl>`).
3. **Skills** — Categorized into Frontend, Backend, Database, and Development Tools without invented proficiency percentages.
4. **Featured Projects** — Showcase of five real projects (*Oromia LearnSphere*, *Adama City Digital Platform (ASEMS)*, *Ethio ServiceHub*, *RouteIQ*, and *EthioInnovate*) using only verified descriptions, roles, technologies, and URLs.
5. **Contact** — Direct, clickable Email (`mailto:`), LinkedIn, and GitHub links inside a semantic `<address>` ledger.
6. **Footer** — Minimal footer with copyright and quick anchor navigation.

---

## File Structure

```text
portfolio/
├── index.html          # Semantic HTML5 document
├── css/
│   └── style.css       # Modular CSS3 design system, layout, and media queries
├── assets/
│   ├── images/         # Editorial hero and project visuals (16:9 & 4:3)
│   └── icons/          # Reusable SVG affordance icons
└── README.md           # Documentation, QA checklist, and deployment guide
```

---

## Key Engineering & CSS Decisions

- **Pure HTML5 & CSS3**: No React, Tailwind, Bootstrap, or JavaScript required at runtime. Open `index.html` directly in any browser.
- **Zero-JS Accessible Mobile Navigation**: Uses semantic HTML5 `<details>` and `<summary>` below `768px` instead of the hidden-checkbox hack, providing built-in keyboard toggling (`Enter` / `Space`) and native disclosure semantics.
- **CSS Custom Properties (`:root`)**: Centralizes colors, fluid typography (`clamp()`), 8px spacing scale, border radii, container widths, and motion curves in one maintainable location.
- **WCAG AA Contrast**: Deep navy/charcoal palette (`#0B1120` canvas, `#111827` surface) paired with `#F1F5F9` primary text, `#CBD5E1` body copy, `#94A3B8` metadata, and `#60A5FA` / `#2563EB` steel-blue accents.
- **Zero-Pill Metadata**: Technologies and roles are displayed as quiet unboxed text with middot separators (`·`) rather than cluttered pill boxes.
- **Responsive Layout**: Mobile-first styles using CSS Grid and Flexbox stepping up cleanly at `480px`, `768px`, and `1024px`.
- **1 Lead + 2×2 Project Grid**: Highlights *Oromia LearnSphere* as a full-width horizontal featured card on desktop so all five projects form perfectly balanced rows.
- **Accessibility & Motion**: Includes a skip-to-content link, single `<h1>`, landmark regions, visible `:focus-visible` outlines, descriptive `alt` text, screen-reader notices on external links, `loading="lazy"` on below-the-fold images, resilient CSS image fallbacks, and `@media (prefers-reduced-motion: reduce)` support.
- **Print Stylesheet**: Clean light-ground print rules for exporting the portfolio directly from the browser.

---

## Running Locally (No Build Tools Required)

### Option 1 — Open Directly
Double-click `index.html` or open it in any modern browser (Chrome, Edge, Firefox, Safari).

### Option 2 — Local Static Server (Optional)
Using Python 3:
```bash
python3 -m http.server 8000
```
Then visit `http://localhost:8000`.

Or using VS Code:
Install the **Live Server** extension, right-click `index.html`, and choose **Open with Live Server**.

---

## Quality Assurance & Testing Checklist

- [ ] **Mandatory sections present**: Header/Name & Title, About Me, Skills, Projects, Contact, Footer.
- [ ] **Navigation**: Desktop links (`About`, `Skills`, `Projects`, `Contact`) smooth-scroll and never hide headings beneath the sticky header (`scroll-margin-top`).
- [ ] **Mobile menu**: Below `768px`, the `<details>` menu opens and closes cleanly with mouse, touch, and keyboard (`Enter`/`Space`).
- [ ] **Keyboard accessibility**: Pressing `Tab` reveals the skip link first, followed by clear `:focus-visible` rings across every link and button.
- [ ] **External links**:
  - Oromia LearnSphere Frontend (`https://oromia-learnsphere.pages.dev`)
  - Oromia LearnSphere Backend (`https://oromia-learnsphere-api.onrender.com`)
  - Ethio ServiceHub GitHub (`https://github.com/kebedegeleta942-bot/ethio-service-hub`)
  - RouteIQ GitHub (`https://github.com/kebedegeleta942-bot/RouteIQ`)
  - EthioInnovate GitHub (`https://github.com/kebedegeleta942-bot/EthioInnovate`)
  - Email (`mailto:kebedegeleta942@gmail.com`)
  - LinkedIn (`https://www.linkedin.com/in/geleta-kebede-65b005352`)
  - GitHub profile (`https://github.com/kebedegeleta942-bot`)
- [ ] **Responsiveness**: Zero horizontal scrolling at `320px`, `375px`, `480px`, `768px`, `1024px`, `1280px`, and `1440px`.
- [ ] **Images**: All 6 images render with balanced aspect ratios (`4:3` hero, `16:9` projects) and descriptive `alt` text.
- [ ] **Reduced motion**: Smooth scrolling and hover transforms disable cleanly when `prefers-reduced-motion: reduce` is active.
- [ ] **HTML & CSS validation**: Pass the code through the [W3C Markup Validator](https://validator.w3.org/) and [W3C CSS Validator](https://jigsaw.w3.org/css-validator/).

---

## Publishing to GitHub & GitHub Pages

For submitting your standalone HTML5 & CSS3 task repository, copy only the standalone portfolio files (`index.html`, `css/`, `assets/`, `README.md`) into a dedicated folder, then run:

```bash
git init
git add index.html css assets README.md
git commit -m "Build personal portfolio website (Synent Task 1)"
git branch -M main
git remote add origin https://github.com/kebedegeleta942-bot/<your-repo-name>.git
git push -u origin main
```

To enable free hosting with **GitHub Pages**:
1. Open your repository on GitHub and click **Settings → Pages**.
2. Under **Build and deployment**, select **Deploy from a branch**.
3. Choose branch `main` and folder `/ (root)`, then click **Save**.
4. Your live site will be available at `https://kebedegeleta942-bot.github.io/<your-repo-name>/`.
