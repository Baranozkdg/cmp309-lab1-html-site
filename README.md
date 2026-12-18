# Lab 1 — Biruni Campus Robotics Society (HTML-only website)

**Student:** Baran Ozakdag (230408039@st.biruni.edu.tr)

## Theme

The website presents a fictional student organization called **Biruni Campus Robotics Society**.
It has four pages: a home page with the club introduction and two project highlights, an about
page explaining the club's purpose, a projects page with the yearly schedule, and a contact page
with a membership form. The site uses only HTML5: there is no CSS and no JavaScript.

## File organization

```
lab1/
├── index.html              Home page: header, nav list, two articles with images, footer
├── about.html              About page: section, figure/figcaption, aside, details, blockquote, mark, time
├── services.html           Projects page: table with thead, tbody, tfoot (5 columns, 6 rows)
├── contact.html            Contact page: form, fieldset, legend, inputs, textarea, select, submit button
├── assets/
│   ├── line-follower.svg   Image for the home page article
│   ├── open-lab.svg        Image for the home page article
│   └── team-photo.svg      Image for the about page figure
└── README.md
```

All links are relative paths between the four HTML files. The same `<nav>` menu appears on every
page so the visitor can move between pages from anywhere.

## What each page contains

- **index.html:** `<header>`, navigation menu using a `<ul>`, `<main>`, two `<article>` elements
  (each with a heading, paragraph and `<img>`), and a `<footer>` with my name and copyright.
- **about.html:** A `<section>` describing the club's purpose, a `<figure>` with an image and
  `<figcaption>`, and additional semantic elements: `<aside>`, `<details>`, `<summary>`,
  `<time>`, `<mark>`, `<blockquote>` and a second `<nav>`.
- **services.html:** A `<table>` with a `<caption>`, five columns, six body rows, a `<thead>`,
  `<tbody>` and `<tfoot>`. Row headings use `<th scope="row">`.
- **contact.html:** A form with `<form>`, `<fieldset>`, `<legend>`, label/input pairs for text,
  email and date, a `<select>` with four options, a `<textarea>` and a submit button.

## Challenges

1. **Writing structure without CSS.** Because no styling was allowed, I had to rely on semantic
   tags and on the document outline (headings, sections, articles) to make the pages readable.
2. **Planning the table.** I drew the table on paper first so that every row had the same five
   columns and the footer spanned all columns with `colspan="5"`.
3. **Form accessibility.** I connected every `<label>` to its input with `for` and `id`, used
   `required` and sensible `maxlength` values, and chose appropriate input types such as `email`
   and `date`.
4. **Local images.** I created simple SVG illustrations in the `assets` folder so the pages work
   offline without depending on external image hosts.
