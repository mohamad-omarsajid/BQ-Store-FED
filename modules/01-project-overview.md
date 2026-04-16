# Module 01 — Project Overview

**Estimated time:** 45–60 minutes, mostly reading and sketching.
**Goal:** understand what BQ Store is, what it is not, how its pieces fit together, and what the data looks like — before you write a single element of real UI.

Skipping this module is the single most common reason students end the course with a broken app. Architecture done on paper costs nothing. Architecture done in code costs hours.

---

## Prerequisites

- Module 00 complete. You can open VS Code and push to GitHub.
- You know what HTML elements, CSS, and JavaScript are in general terms.

---

## Concepts to understand before starting

### A. Frontend-only applications

BQ Store has **no backend server**. There is no Node.js, Python, or PHP process that you control. The browser talks directly to Firebase over HTTPS.

This works because Firebase **is** the backend: authentication, database, and optional file storage are all services you consume over the network. Security is enforced by Firebase rules on the server side, not by your JavaScript.

### B. Two pages, one app

The app is two HTML files:

- `index.html` — the public login page.
- `dashboard.html` — the protected admin workspace.

Inside `dashboard.html`, you will **not** navigate to different pages for Products and Categories. Instead you will switch views with JavaScript. This is called a **client-side view switch**: the URL can change via `location.hash`, but the page never fully reloads.

Why not more HTML files? Because every additional HTML file duplicates the shell (sidebar, topbar, header scripts), and the point of a dashboard is a single persistent frame around swappable views. Two files keeps the code small; view switching keeps the UX fast.

### C. CRUD

Every feature in this app is some combination of:

- **C**reate — user submits a form, a new record appears.
- **R**ead — app fetches records and renders them as a list or card grid.
- **U**pdate — user edits an existing record and saves.
- **D**elete — user removes a record and the UI updates immediately.

Learn CRUD once, and every admin app you ever build is a variation of it. This course focuses on two CRUD resources: **Products** and **Categories**.

### D. Data model

BQ Store stores two collections in Firestore:

```text
Firestore (logical view)
├── categories/
│   └── {categoryId}
│       ├── name: string
│       ├── slug: string
│       └── createdAt: timestamp
└── products/
    └── {productId}
        ├── name: string
        ├── description: string
        ├── price: number           // in smallest currency unit (paisa/cents)
        ├── imageUrl: string
        ├── categoryId: string      // reference to categories/{id}
        ├── stock: number
        └── createdAt: timestamp
```

Key decisions, with reasoning:

- **Products reference Categories by ID, not by name.** Renaming a category would otherwise orphan products. The product stores `categoryId`; the UI joins them at render time.
- **Price is an integer in the smallest unit.** Storing `2499` (paisa) instead of `24.99` (rupees) avoids floating-point rounding bugs. Format with a utility at display time.
- **No nested subcollections.** We keep `products` and `categories` flat because our reads are simple: "list all products", "list all categories". Subcollections would make later queries harder without any current benefit.

Full reference: [`appendix/firebase-data-model.md`](../appendix/firebase-data-model.md).

### E. Folder layout

This is the target folder structure. Do not create every file now — create them as each module demands.

```text
bq-store/
├── index.html                  # Login
├── dashboard.html              # Admin shell (sidebar + topbar + view slot)
├── 404.html                    # Fallback for unknown routes
├── src/
│   ├── css/
│   │   └── tailwind.css        # Only if Tailwind CLI path; otherwise omit
│   ├── js/
│   │   ├── main.js             # Login page entry
│   │   ├── dashboard.js        # Dashboard entry (routes + init)
│   │   ├── auth.js             # Firebase Auth wrapper
│   │   ├── firestore.js        # Firestore wrapper (getAll, create, update, delete)
│   │   ├── products.js         # Products view: renderList, openForm, handleSubmit
│   │   ├── categories.js       # Categories view: same shape as products.js
│   │   ├── ui.js               # DOM helpers: $, $$, el, toast
│   │   └── config.js           # Reads Firebase config, initializes SDK
│   └── assets/
│       ├── icons/              # SVGs (optimized)
│       └── images/             # Placeholder product imagery
├── design/
│   └── figma-export/           # Screenshots / exports from Figma
├── firestore.rules             # Security rules
├── .env.example                # Placeholder config
├── .gitignore
├── README.md
└── LICENSE
```

Why so many JS files? Because a single `main.js` becomes unreadable past 300 lines. Each file has **one responsibility**:

- `auth.js` knows about Firebase Auth and nothing else.
- `firestore.js` is the only file that calls `getDocs`, `setDoc`, etc. If you change database providers later, you change one file.
- `products.js` and `categories.js` are **view controllers** — they render the DOM and wire up events.
- `ui.js` is shared helpers. Nothing app-specific lives here.

Following this boundary is not optional. It is tested in the rubric.

### F. What "React component thinking" translates to in plain JS

The existing React project in this repository uses components like `<ProductCard>`, `<CartDrawer>`, `<SectionHeader>`. You will not use React. Instead, translate each component idea into:

- A **template string** or a small **factory function** that returns an HTMLElement.
- A **render function** for each list (e.g., `renderProductList(products)` clears and repopulates a `<ul>` or `<div>` container).
- **Event delegation** on the list container instead of per-item listeners.

This mapping — "component → factory + render + delegated events" — is used in every module from 10 onward.

---

## Implementation steps

You are not writing application code in this module. You are producing a one-page architecture plan. Do this in your project's `README.md`. Replace the placeholder readme from Module 00.

Your `README.md` must include, in order:

1. **Project summary** (3–4 sentences). What BQ Store is, what stack it uses, what it does and does not do.
2. **Pages and views.** Bulleted list of the two HTML files and the views within the dashboard.
3. **Data model.** Reproduce the Firestore outline above or draw it in an ASCII tree.
4. **Folder layout.** Reproduce the tree above.
5. **Local run instructions.** `git clone`, then `Open with Live Server`, then `cp .env.example .env` and fill in values.
6. **"Design inspiration" section** (one paragraph). Reference the Figma file once you have it (Module 03). For now, write "TBD after Module 03."

### Why write the README now

Because explaining the system in English forces you to confront the parts you do not understand. Any sentence you cannot finish is a gap in your mental model. Fix the gap now, not when you are debugging at 2 AM.

---

## Expected output

- Your `README.md` is populated with all six sections above.
- You can explain, without looking, why products store `categoryId` instead of a category name.
- You can explain why there are two HTML files and not four.

---

## Common mistakes

- **Creating all files listed in the folder layout immediately.** Don't. Each module creates the files it needs. Premature empty files make navigation harder.
- **Adding features not in the scope.** No cart, no checkout, no payments, no order history, no customer accounts, no theme switcher (unless you finish everything else first and genuinely want to). Extra scope now means nothing finished later.
- **Choosing to use subcollections "because it seems cleaner".** Subcollections are a power tool. In a two-collection app they add cost for no benefit.

---

## Challenge

1. Write a single paragraph (5 sentences max) explaining what happens, step by step, when a user adds a new product. Start with "The user clicks 'Add Product' and ..." and end with "the new row appears in the list."
2. In that paragraph, identify the three points at which something could go wrong (network failure, validation failure, permission denied) and describe what the UI should show for each.
3. Add your paragraph to the bottom of `README.md` under a new heading: "## Happy path and failure paths." Commit it with message `docs: add architecture overview`.

You will reuse this paragraph in Module 10 when you wire up the real form.
