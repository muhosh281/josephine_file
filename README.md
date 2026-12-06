# StageFitness — Moi University Student Gym Website

A complete, responsive **4-page gym website** built with semantic **HTML5**, **CSS3 (Flexbox + media queries)**, and vanilla **JavaScript (DOM & events)** for **CSC 114 | Introduction to Web Development** at Moi University Main Campus.

![StageFitness gym hero](images/hero.jpg)

- **Author:** Josephine Wanjiru (`COM/B/10267/26`)
- **Live Demo (GitHub Pages):** https://muhosh281.github.io/josephine_file/

---

## Pages

| Page | File | Highlights |
|---|---|---|
| **Home** | `index.html` | Time-of-day greeting, hero banner, inline-CSS offer banner, tick list, Flexbox class cards, testimonials, opening hours `<aside>` |
| **Classes & Timetable** | `classes.html` | Accessible weekly timetable (`caption`, `scope`, `colspan="5"`, `rowspan="2"`, `tfoot`), description list `<dl>`, ordered `<ol>` & nested `<ul>` lists |
| **Membership** | `membership.html` | Fees table with inline "Best value" highlight, `<details>/<summary>` FAQ, 9-control-type registration form with built-in validation & JS thank-you message |
| **BMI Calculator** | `bmi.html` | Internal CSS `<style>` + internal JS `<script>`: `parseFloat`, `if...else if` WHO categories, colour-coded result & matching table row highlight, inline Clear handler |

## Concepts Demonstrated
- **Semantic HTML5:** `header`, `nav`, `main`, `section`, `article`, `aside`, `figure`/`figcaption`, `blockquote`, `time`, `footer`, `address`.
- **All 3 CSS methods:** External (`css/style.css`), Internal (`<style>` in `bmi.html`), Inline (offer banner & Best value cell) — including cascade/specificity.
- **All 3 JS methods:** External (`js/main.js`), Internal (`<script>` in `bmi.html`), Inline (`onclick` on Back to top & Clear buttons).
- **Responsive design:** Flexbox wrapping layouts, horizontally scrollable tables (`.table-wrap`), and a mobile hamburger menu at `max-width: 700px` with `aria-expanded`.
- **Accessibility & validation:** Matching `<label for>` / `id`, `required`, `pattern="0[17][0-9]{8}"`, `min`/`max`, `aria-current="page"`, `aria-live="polite"`, visible `:focus` outlines.

## Project Structure
```text
├── index.html
├── classes.html
├── membership.html
├── bmi.html
├── answers.txt          # 13 lab review answers
├── css/style.css        # Shared external stylesheet (with STEP banners)
├── js/main.js           # Shared external script (with STEP banners)
├── images/              # 7 optimized Unsplash/Pexels gym photos
└── .github/workflows/   # Deploys the site to GitHub Pages on pushes to main
```

## Run Locally
1. Clone or download this repository.
2. Open the folder in **VS Code** and press `Alt + Z` for Word Wrap.
3. Right-click `index.html` → **Open with Live Server** (or double-click `index.html` in File Explorer). No build step or internet connection is required.

## Deploy on GitHub Pages
1. In repository **Settings → Pages**, select **GitHub Actions** as the source if it is not already selected.
2. Push changes to `main` (or manually run **Deploy static content to Pages** from the **Actions** tab).
3. Check the workflow run in **Actions**. When it succeeds, the site is live at https://muhosh281.github.io/josephine_file/.

---
*StageFitness is a fictional student gym created for the CSC 114 lab. Photos are from Unsplash and Pexels (free to use under their respective licenses).*
