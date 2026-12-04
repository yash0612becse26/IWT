# IWT Practicals – Introduction to Web Technologies

A collection of 24 lab practicals for the **Introduction to Web Technologies (IWT)** course, covering HTML5, CSS3, Bootstrap 5, web accessibility, performance optimisation, and deployment with Git and GitHub Pages.

**Author:** Yash Sharma
**Program:** B.E. (CSE), Chitkara University

---

## Table of Contents

- [Practicals at a Glance](#practicals-at-a-glance)
- [Repository Structure](#repository-structure)
- [How to Run](#how-to-run)
- [Deploying to GitHub Pages](#deploying-to-github-pages)
- [Technologies Used](#technologies-used)
- [Notes](#notes)

---

## Practicals at a Glance

### Part 1: HTML Fundamentals

| # | File | Topic |
|---|------|-------|
| 01 | `practical1.html`, `practical1.css` | Client–Server architecture diagram (HTTP request/response flow) using HTML and external CSS |
| 02 | `practical2.html` | Personal profile page |
| 03 | `practical3.html` | Department page using semantic tags: `header`, `nav`, `main`, `section`, `article`, `aside`, `footer` |
| 04 | `practical4.html` | Course information page with nested lists, ordered lists, and a timetable using `rowspan` / `colspan`, `thead`, `tbody`, `tfoot` |
| 05 | `practical5.html` | Event page with multimedia: `figure`, `figcaption`, `audio`, `video` |

### Part 2: Forms, Validation and Accessibility

| # | File | Topic |
|---|------|-------|
| 06 | `practical6.html` | Student registration form (text, email, password, radio, checkbox, select, textarea, submit/reset buttons) |
| 07 | `practical7.html` | Form validation with HTML5 attributes (`required`, `pattern`, `min`/`max`, `minlength`) and `:valid` / `:invalid` styling |
| 08 | `practical8.html` | SEO-friendly course landing page (semantic structure, meta tags, alt text) |
| 09 | `practical9.html` | Student portal with sticky navbar, CSS Grid course cards, and a feedback form |
| 10 | `practical10.html` | Accessible student portal: skip link, ARIA labels, `fieldset` / `legend`, visible focus styles, `autocomplete` |

### Part 3: CSS3

| # | File | Topic |
|---|------|-------|
| 11 | `practical11.html`, `practical11.css` | Types of CSS (inline, internal, external), units (`px`, `em`, `rem`, `vw`, `%`), colour formats, typography |
| 12 | `practical12.html` | CSS selectors (element, class, ID, attribute, descendant, child, sibling, grouping) and specificity |
| 13 | `practical13.html` | Box model: `content-box` vs `border-box` using product cards |
| 14 | `practical14.html` | Campus cafe menu built with Flexbox and a media query |
| 15 | `practical15.html` | News portal with CSS Grid, CSS variables, and responsive breakpoints (3 → 2 → 1 columns) |
| 16 | `practical16.html` | Pseudo-classes (`:hover`, `:focus`, `:nth-child`, …) and pseudo-elements (`::before`, `::after`, `::first-letter`, tooltips) |
| 17 | `practical17.html` | CSS transforms, transitions, and `@keyframes` animations (hover cards, pulse, spinner) |

### Part 4: Bootstrap 5

| # | File | Topic |
|---|------|-------|
| 18 | `practical18.html` | Bootstrap grid system, utility classes, and flex utilities |
| 19 | `practical19.html` | Student portal with Bootstrap navbar, cards, and forms |

### Part 5: Debugging, Optimisation and Deployment

| # | File(s) | Topic |
|---|---------|-------|
| 20 | `practical20.html` | Debugging a broken page: 10 errors fixed, each annotated with a `FIX n` comment |
| 21 | `practical21.html` | Image and page optimisation: responsive `<picture>`, WebP, lazy loading, preload, `fetchpriority`, explicit `width` / `height` |
| 22 | `practical22/` | Static website deployment on GitHub Pages, including `git_commands.sh` with the Git Bash steps |
| 23 | `practical23/` | College website maintenance: notice banner and "last updated" footer |
| 24 | `practical24.html` | **Mini project:** *CodeCraft*, a responsive coding-club website built with Bootstrap 5 (navbar, hero, cards, gallery, join form) |

---

## Repository Structure

```
IWT_Practicals/
├── practical1.html
├── practical1.css
├── practical2.html
├── practical3.html
├── practical4.html
├── practical5.html
├── practical6.html
├── practical7.html
├── practical8.html
├── practical9.html
├── practical10.html
├── practical11.html
├── practical11.css
├── practical12.html
├── practical13.html
├── practical14.html
├── practical15.html
├── practical16.html
├── practical17.html
├── practical18.html
├── practical19.html
├── practical20.html
├── practical21.html
├── practical22/
│   ├── index.html
│   ├── style.css
│   └── git_commands.sh
├── practical23/
│   └── index.html
├── practical24.html
└── README.md
```

---

## How to Run

No build tools or installation are needed.

1. Clone the repository:
   ```bash
   git clone https://github.com/<your-username>/IWT_Practicals.git
   cd IWT_Practicals
   ```
2. Open any practical in a browser by double-clicking the `.html` file, or serve the folder locally:
   ```bash
   python -m http.server 8000
   ```
   Then visit `http://localhost:8000/practical1.html`.

> **Note:** Practicals 18, 19 and 24 load Bootstrap 5.3.3 from a CDN, so an internet connection is required to see them styled correctly.

---

## Deploying to GitHub Pages

Practical 22 documents the full workflow (see `practical22/git_commands.sh`):

```bash
git init
git add .
git commit -m "Initial commit: college website"
git branch -M main
git remote add origin https://github.com/<your-username>/<repo-name>.git
git push -u origin main
```

Then on GitHub: **Repository → Settings → Pages → Source: Deploy from a branch → Branch: `main` / `(root)` → Save**.
The site goes live after 1–2 minutes at `https://<your-username>.github.io/<repo-name>/`.

---

## Technologies Used

- HTML5 (semantic elements, forms, multimedia)
- CSS3 (Flexbox, Grid, variables, media queries, transitions, animations)
- Bootstrap 5.3.3
- Git and GitHub Pages

---

## Notes

- Several pages reference images and media in an `img/` folder (for example `img/campus.jpg`, `img/event1.jpg`, `img/promo.mp4`). Add your own `img/` folder with these files to see the pages exactly as designed. Without it, the layout still works but images will appear broken.
- `practical23/index.html` links to `style.css`, which is not included in that folder. Add one (or copy `practical22/style.css`) to style the page.

---

## License

This repository is for academic and learning purposes.
