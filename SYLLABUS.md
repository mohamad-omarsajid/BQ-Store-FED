# Syllabus — BQ Store Frontend Course

A 16-module progression from empty folder to deployed admin system. Total estimated effort: **40–55 hours** across 4–6 weeks at ~8 hours/week.

Every module states the concepts it introduces, the concepts it assumes you already have, and what you will have built by the end.

---

## Unit A — Foundations (modules 00–03)

Purpose: stop fighting your tools. Get comfortable with the environment, the design file, and the GitHub loop before you write any production code.

| # | Module | Introduces | Ends with |
| - | ------ | ---------- | --------- |
| 00 | [Environment Setup](modules/00-environment-setup.md) | VS Code, Live Server, Git, Firebase console | A working dev machine and a blank repo |
| 01 | [Project Overview](modules/01-project-overview.md) | BQ Store architecture, folder layout, data model | A written one-page architecture plan |
| 02 | [GitHub Workflow](modules/02-github-workflow.md) | Commits, branches, PRs, commit discipline | First commit pushed to GitHub |
| 03 | [Figma Design Handoff](modules/03-figma-design-handoff.md) | Inspecting spacing, type scale, color tokens, components | A written design-token table |

---

## Unit B — Core technologies (modules 04–06)

Purpose: write real HTML, real Tailwind, and real JavaScript. Each skill will be exercised in later modules, so avoid shortcuts now.

| # | Module | Introduces | Ends with |
| - | ------ | ---------- | --------- |
| 04 | [Semantic HTML Foundations](modules/04-semantic-html-foundations.md) | Document outline, landmarks, forms, a11y roles | A static, a11y-valid skeleton of the admin app |
| 05 | [Tailwind Foundations](modules/05-tailwind-foundations.md) | Utility-first, config, responsive prefixes, dark mode | Skeleton styled with design tokens |
| 06 | [JavaScript Fundamentals](modules/06-javascript-fundamentals.md) | Modules, DOM, events, async, fetch, error handling | A testable `utils.js` with unit-style checks |

---

## Unit C — UI build (modules 07–09)

Purpose: translate the design into real screens.

| # | Module | Introduces | Ends with |
| - | ------ | ---------- | --------- |
| 07 | [Layout & Responsive](modules/07-layout-and-responsive.md) | Flexbox, Grid, mobile-first breakpoints | A responsive page shell |
| 08 | [Login Page](modules/08-login-page.md) | Form semantics, validation UX, lockout behavior | Functional login UI, wired to a mock auth fn |
| 09 | [Dashboard Shell](modules/09-dashboard-shell.md) | App shell, sidebar nav, view switching via JS | Shell that loads Products / Categories views |

---

## Unit D — CRUD logic (modules 10–11)

Purpose: build the two features that define the product.

| # | Module | Introduces | Ends with |
| - | ------ | ---------- | --------- |
| 10 | [Product CRUD](modules/10-product-crud.md) | Render lists, modal forms, optimistic updates | Full Product CRUD with in-memory store |
| 11 | [Category CRUD](modules/11-category-crud.md) | Referential integrity in the UI, cascading deletes UX | Category CRUD that products depend on |

---

## Unit E — Data, validation, persistence (modules 12–15)

Purpose: replace the in-memory store with real Firebase and harden the UI.

| # | Module | Introduces | Ends with |
| - | ------ | ---------- | --------- |
| 12 | [Firebase Integration](modules/12-firebase-integration.md) | Firestore SDK, Auth SDK, security rules | CRUD writing to live Firestore |
| 13 | [Form Validation](modules/13-form-validation.md) | HTML5 constraints, JS rules, error messaging | Every form validates client-side |
| 14 | [DOM State Updates](modules/14-dom-state-updates.md) | Single source of truth, re-render patterns | One render function per view, no stale UI |
| 15 | [Local Persistence](modules/15-local-persistence.md) | localStorage cache, offline-friendly UX | App survives a refresh when Firestore is slow |

---

## Unit F — Ship (modules 16–17)

Modules 16 and 17 are **two deploy paths** for the same app. Complete Module 16 for the full polish pass, then pick **either** Firebase Hosting (Module 16's final step) **or** Vercel (Module 17) for your production URL. Do not submit both.

| # | Module | Introduces | Ends with |
| - | ------ | ---------- | --------- |
| 16 | [Final Polish & Deploy (Firebase Hosting)](modules/16-final-polish-and-deploy.md) | A11y audit, Lighthouse, Tailwind CLI build, Firebase Hosting | App polished; optionally deployed on Firebase |
| 17 | [Deploy to Vercel via GitHub](modules/17-deploy-to-vercel.md) | Vercel Hobby (free), preview deployments, build config | Auto-deploy on push; public HTTPS URL |

---

## Learning outcomes

By the end of this booklet you will be able to:

1. Translate a Figma screen into accessible, semantic HTML.
2. Apply Tailwind utilities using a consistent design-token system.
3. Write vanilla JavaScript that manipulates the DOM without a framework.
4. Design a minimal Firestore data model and read/write from the browser.
5. Use Git and GitHub with commit discipline appropriate to a real team.
6. Ship a small web app to a public URL with working auth and a working database.

---

## Appendices

- [Emmet Cheatsheet](appendix/emmet-cheatsheet.md)
- [Common Errors](appendix/common-errors.md)
- [Glossary](appendix/glossary.md)
- [Firebase Data Model Reference](appendix/firebase-data-model.md)
- [Submission Rubric](appendix/submission-rubric.md)
