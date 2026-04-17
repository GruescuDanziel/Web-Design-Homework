# HW1 — Junior Developer Project Showcase

## Chosen Scenario
**Junior Developer Project Showcase** — a personal portfolio site presenting a junior developer's projects, skills, experience, and contact form.

## Pages
| File | Purpose |
|---|---|
| `index.html` | Home page — hero, featured projects, updates feed |
| `about.html` | Content page — profile, skills list, education/experience timeline |
| `data.html` | Data page — full projects table (10 rows) with badges and a stats section |
| `contact.html` | Form page — accessible contact/feedback form |
| `styles.css` | Single external stylesheet used by all pages |

## Implemented Requirements Checklist

- [x] Valid `<!doctype html>`, `lang="en"`, `meta charset`, `meta viewport` on every page
- [x] Linked external CSS on every page (no inline styles on structural elements)
- [x] One `<h1>` per page; logical heading hierarchy (h1 → h2 → h3)
- [x] Semantic landmarks: `<header>`, `<nav>`, `<main id="main-content">`, `<footer>` on every page
- [x] Skip link (`<a href="#main-content" class="skip-link">`) on every page
- [x] Same navigation menu on all pages; active page marked with `aria-current="page"`
- [x] Navigation works both ways (index ↔ all pages)
- [x] Data page: table with `<caption>`, `<thead>/<tbody>/<tfoot>`, `scope="col"` on `<th>`, 10 data rows
- [x] Form page: 9+ controls — text, email, select, radio group (×4), checkbox group (×4), textarea, privacy checkbox, submit button, reset button
- [x] Explicit `<label for="…">` on all form controls; `fieldset`/`legend` for radio and checkbox groups
- [x] `required` + `aria-required="true"` on mandatory fields
- [x] CSS: body text, headings, nav links, table, form controls, spacing, colours, responsive layout
- [x] No tables used for layout
- [x] README with scenario, checklist, and known limitations

## Known Limitations
- The form uses `action="#"` — it does not submit to a real server (static site).
- The avatar on the About page is an emoji placeholder; a real `<img>` with `alt` text would replace it in production.
- No JavaScript used (pure HTML + CSS per assignment constraints).
