# BQ Store — Frontend Learning Booklet

A structured, dependency-ordered course that teaches students to build a real ecommerce admin system from scratch using **HTML, Tailwind CSS, vanilla JavaScript, Figma, GitHub, and Firebase**.

This booklet is not a tutorial you copy from. It is a curriculum. Every module has prerequisites, concepts you must understand before writing code, implementation steps with reasoning, common mistakes, and a challenge that forces you to think.

---

## What you will build

**BQ Store** is a two-page ecommerce admin system:

1. **Admin Login Page** — one screen, email + password, Firebase Authentication.
2. **Admin Dashboard** — a protected workspace with two CRUD modules:
   - **Products CRUD** — create, read, update, delete products.
   - **Categories CRUD** — create, read, update, delete categories that products belong to.

There is **no customer-facing storefront, no cart, no checkout, no payment system, and no backend server**. Firebase is used strictly as the database (Firestore) and the authentication provider (Firebase Auth), accessed directly from the browser with sensible Firestore rules.

This is deliberately small. The goal is that you learn the entire pipeline — design, markup, styling, logic, data, deployment — without any part of it being a black box.

---

## Who this is for

- Students with **basic HTML knowledge only**.
- No prior Tailwind, JavaScript framework, or backend experience is assumed.
- You must be willing to type, break, and fix things. Copy-pasting will not pass the challenges.

---

## Stack

| Layer              | Tool                                               |
| ------------------ | -------------------------------------------------- |
| Design             | Figma                                              |
| Markup             | Semantic HTML5                                     |
| Styling            | Tailwind CSS (CDN or CLI build)                    |
| Behavior           | Vanilla JavaScript (ES modules, no framework)      |
| Auth               | Firebase Authentication (Email/Password)           |
| Database           | Cloud Firestore                                    |
| Image hosting      | Firebase Storage (optional) or external image URLs |
| Hosting            | Firebase Hosting or GitHub Pages                   |
| Version control    | Git + GitHub                                       |
| Editor             | VS Code (with Live Server + Tailwind IntelliSense) |

---

## How to use this booklet

1. Read modules **in order**. Each one builds on the previous.
2. Every module states its **prerequisites** at the top. If any are missing, go back.
3. Every module ends with an **Expected Output** and a **Challenge**. Do both before moving on.
4. Commit to GitHub after each module. See [`modules/02-github-workflow.md`](modules/02-github-workflow.md).
5. When something breaks, first check [`appendix/common-errors.md`](appendix/common-errors.md) before asking anyone.

---

## Module map

Start here → [`SYLLABUS.md`](SYLLABUS.md).

```text
modules/
├── 00-environment-setup.md         Install VS Code, Node-free workflow, Live Server, Git, Firebase account
├── 01-project-overview.md          Architecture, folder layout, data model overview
├── 02-github-workflow.md           Repo setup, commits, branches, how to submit
├── 03-figma-design-handoff.md      Read a Figma file like an engineer
├── 04-semantic-html-foundations.md Elements, document outline, accessibility roles
├── 05-tailwind-foundations.md      Utility-first, setup, responsive, design tokens
├── 06-javascript-fundamentals.md   DOM, events, modules, async, fetch
├── 07-layout-and-responsive.md     Flexbox + Grid, mobile-first, container patterns
├── 08-login-page.md                Build the login screen with real validation
├── 09-dashboard-shell.md           Sidebar, topbar, content slot, view switching
├── 10-product-crud.md              Products UI + logic (in memory first)
├── 11-category-crud.md             Categories UI + logic, linking to products
├── 12-firebase-integration.md      Firestore + Auth wired into the dashboard
├── 13-form-validation.md           HTML5 + JS validation, UX of error states
├── 14-dom-state-updates.md         Rendering patterns without a framework
├── 15-local-persistence.md         When and why to cache in localStorage
├── 16-final-polish-and-deploy.md   Accessibility audit, performance, deploy to Firebase Hosting
└── 17-deploy-to-vercel.md          Alternative deploy path: GitHub → Vercel, free tier
```

Modules 16 and 17 are two deploy paths for the same app. Pick one for your submission.

Appendices live in [`appendix/`](appendix/).

---

## Grading / self-assessment

See [`appendix/submission-rubric.md`](appendix/submission-rubric.md) for how each module is graded, and [`CONTRIBUTING.md`](CONTRIBUTING.md) for how to submit.

---

## License

Course material released under the MIT License for educational use. The BQ Store project name is for coursework; students should not deploy it commercially under that name.
