# Module 04 — Semantic HTML Foundations

**Estimated time:** 2–3 hours.
**Goal:** you can scaffold any BQ Store page using the correct HTML5 elements, with a valid document outline, keyboard-reachable controls, and correct ARIA roles — without using `<div>` as a default.

A page built from nothing but `<div>` and `<span>` technically renders, but it is unreadable to assistive tech, worse for SEO, and harder for you to style consistently. Semantic HTML is free performance, free accessibility, and free clarity.

---

## Prerequisites

- Module 00–03 complete.
- You can write a minimal HTML document with `<!doctype html>`, `<html>`, `<head>`, and `<body>`.

---

## Concepts to understand before starting

### A. What "semantic" actually means

An element is semantic when its tag communicates its role to anyone (or anything) reading the page: browsers, screen readers, search engines, your future self.

- `<nav>` says "this is navigation."
- `<main>` says "this is the primary content."
- `<button>` says "this is a clickable action."
- `<div>` says nothing.

When every element you reach for is chosen for what it means, not for how it looks, the structure of the page becomes self-documenting.

### B. The document outline

Every page has an **outline** derived from its heading levels and landmark elements. A correct outline has:

- Exactly one `<h1>` per page.
- Headings nested in order: `<h1>` → `<h2>` → `<h3>`. Do not skip levels (jumping from `<h1>` to `<h4>` is a bug).
- Landmark elements (`<header>`, `<nav>`, `<main>`, `<aside>`, `<footer>`) to group sections.

A screen reader user navigates by these. If your outline is garbage, the page is unusable for them.

### C. Landmark elements

| Element      | Use                                                         |
| ------------ | ----------------------------------------------------------- |
| `<header>`   | Introductory content at the top of a page or section.       |
| `<nav>`      | A block of navigation links.                                |
| `<main>`     | The primary content. Exactly **one** per page.              |
| `<aside>`    | Tangential content: sidebars, supplementary info.           |
| `<section>`  | Thematic grouping with a heading. Needs a heading to be meaningful. |
| `<article>`  | Self-contained content (a product card, a blog post).       |
| `<footer>`   | Closing content of a page or section.                       |

### D. Interactive elements

- `<button>` for actions that do not navigate (Save, Delete, Open modal).
- `<a href>` for actions that navigate (Go to dashboard, link to another page).
- Never put an `onclick` on a `<div>`. It breaks keyboard users. If you need a click handler, use a real `<button>` and style it.

### E. Forms

- Every `<input>` needs a label. Either wrap the input in `<label>`, or use `<label for="id">` pointing at the input's `id`.
- Related fields live inside `<fieldset>` with a `<legend>`. Use this for the login form (`<fieldset>` wraps the email/password pair with a legend "Credentials").
- Use the right `type`: `type="email"`, `type="password"`, `type="number"`, `type="url"`. The browser gives you validation and a better on-screen keyboard on mobile for free.

### F. ARIA is a patch, not a replacement

Use native HTML first. Only add `role="..."` or `aria-*` when no native element does the job. Wrong: `<div role="button">`. Right: `<button>`. The native button has keyboard handling, focus ring, and correct role already.

---

## Implementation steps

You will write two files: `index.html` (login) and `dashboard.html` (admin shell). In this module you are **not** styling them yet. Plain browser-default styles. Styling happens in Module 05.

### 1. The document head (shared across both files)

Use Emmet: type `!` in a blank file and press Tab. It expands to a boilerplate. Adjust to:

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <meta name="description" content="BQ Store admin — product and category management." />
    <meta name="theme-color" content="#111111" />
    <title>BQ Store — Admin Login</title>
    <link rel="icon" type="image/svg+xml" href="/src/assets/icons/favicon.svg" />
    <!-- Tailwind and JS imports go here in Module 05/06 -->
  </head>
  <body>
    <!-- content -->
  </body>
</html>
```

Why each meta:

- `lang="en"` — tells screen readers which language to pronounce.
- `charset="utf-8"` — required; without it characters like `—` or `₹` can break.
- `viewport` — without this, mobile browsers render desktop-sized and zoom out.
- `description` — used in SEO snippets.
- `theme-color` — colors the mobile browser chrome to match your design.

### 2. Login page structure (`index.html`)

Type the following skeleton. Note the Emmet shortcuts listed.

Emmet: `main>section.shell>div.brand+form.form` expands most of this in two keystrokes.

```html
<body>
  <main id="app" class="login">
    <section class="brand" aria-labelledby="brand-title">
      <h1 id="brand-title">BQ Store</h1>
      <p>Admin console for products and categories.</p>
    </section>

    <section class="form" aria-labelledby="login-title">
      <h2 id="login-title">Sign in</h2>

      <form id="login-form" novalidate>
        <fieldset>
          <legend class="visually-hidden">Credentials</legend>

          <div class="field">
            <label for="email">Email</label>
            <input
              id="email"
              name="email"
              type="email"
              autocomplete="email"
              required
              aria-describedby="email-error"
            />
            <p class="error" id="email-error" hidden></p>
          </div>

          <div class="field">
            <label for="password">Password</label>
            <input
              id="password"
              name="password"
              type="password"
              autocomplete="current-password"
              minlength="6"
              required
              aria-describedby="password-error"
            />
            <p class="error" id="password-error" hidden></p>
          </div>
        </fieldset>

        <button type="submit">Sign in</button>

        <p class="form-status" role="status" aria-live="polite"></p>
      </form>
    </section>
  </main>
</body>
```

Why each decision:

- `<main id="app">` — exactly one `<main>`, so assistive tech can jump straight to the content.
- `aria-labelledby="brand-title"` — names the section for screen readers using an existing visible heading.
- `novalidate` on the form — disables the browser's default error balloon so *you* can show custom messages in Module 13. Validation still runs; only the UI is disabled.
- `type="email"` + `type="password"` — native validation and correct mobile keyboards.
- `autocomplete="email"` and `current-password` — lets password managers fill the form. Without these, admin login is painful.
- `aria-describedby="email-error"` — ties the input to the error message so screen readers announce the error when the field has focus.
- `<p class="error" hidden>` — the element exists in the DOM, just hidden. Your JS will unhide it and set text when validation fails.
- `role="status" aria-live="polite"` on the status paragraph — announces "Signing in..." or "Invalid credentials" without stealing focus.

### 3. Dashboard structure (`dashboard.html`)

```html
<body>
  <a class="skip-link" href="#main">Skip to main content</a>

  <div class="app-shell">
    <header class="topbar" role="banner">
      <div class="brand-mark">
        <img src="/src/assets/icons/logo.svg" alt="" />
        <span>BQ Store</span>
      </div>

      <nav class="topbar-nav" aria-label="User menu">
        <button type="button" id="user-menu-btn" aria-haspopup="menu" aria-expanded="false">
          <span id="user-email">admin@bqstore.com</span>
          <svg aria-hidden="true" width="12" height="12"><!-- chevron --></svg>
        </button>
      </nav>
    </header>

    <aside class="sidebar" aria-label="Primary">
      <nav>
        <ul>
          <li>
            <a href="#/products" class="nav-link is-active" data-view="products">
              <svg aria-hidden="true"><!-- icon --></svg>
              Products
            </a>
          </li>
          <li>
            <a href="#/categories" class="nav-link" data-view="categories">
              <svg aria-hidden="true"><!-- icon --></svg>
              Categories
            </a>
          </li>
        </ul>
      </nav>

      <button type="button" id="logout-btn">Sign out</button>
    </aside>

    <main id="main" tabindex="-1">
      <section id="view-products" class="view" aria-labelledby="products-title" hidden>
        <header class="view-header">
          <h1 id="products-title">Products</h1>
          <button type="button" id="add-product-btn">Add product</button>
        </header>
        <div id="products-list" role="list"></div>
      </section>

      <section id="view-categories" class="view" aria-labelledby="categories-title" hidden>
        <header class="view-header">
          <h1 id="categories-title">Categories</h1>
          <button type="button" id="add-category-btn">Add category</button>
        </header>
        <div id="categories-list" role="list"></div>
      </section>
    </main>
  </div>

  <!-- Modal root; portal target. Modals render here so they escape overflow: hidden parents. -->
  <div id="modal-root"></div>

  <!-- Toast region. role="status" so it announces politely. -->
  <div id="toast-region" class="toasts" role="status" aria-live="polite"></div>
</body>
```

Why each decision:

- **Skip link** — the first focusable element on the page. Press Tab on load and it appears. Keyboard users use it to bypass the sidebar.
- `role="banner"` on the topbar — redundant with `<header>` when at page level, but explicit and safe.
- `aria-haspopup="menu" aria-expanded="false"` on the user menu button — tells assistive tech a menu will open. Your JS toggles `aria-expanded` on click.
- `aria-label="Primary"` on the sidebar's `<aside>` — distinguishes it from the topbar nav.
- `data-view="products"` on each link — your router reads this attribute in Module 09 to decide which view to show.
- `<main id="main" tabindex="-1">` — `tabindex="-1"` allows JavaScript to focus the `<main>` element programmatically when a view changes, so screen reader users hear the new view's heading.
- `hidden` attribute on each view section — hides both visually and from assistive tech. JS toggles this to switch views.
- `#modal-root` — a dedicated portal so modals can render outside of any `overflow: hidden` containers.
- `#toast-region` — a single live region for all toasts. One region with `aria-live` keeps announcements coherent.

### 4. The visually-hidden utility

Add a single CSS rule in `src/css/tailwind.css` (we will expand this file in Module 05):

```css
.visually-hidden {
  position: absolute;
  width: 1px;
  height: 1px;
  margin: -1px;
  padding: 0;
  border: 0;
  clip: rect(0 0 0 0);
  white-space: nowrap;
  overflow: hidden;
}

.skip-link {
  position: absolute;
  top: -40px;
  left: 8px;
  padding: 8px 12px;
  background: #111;
  color: white;
  text-decoration: none;
  border-radius: 6px;
}

.skip-link:focus {
  top: 8px;
}
```

Why: content that must exist for screen readers but should not be visible (like the `<legend>` "Credentials") uses `.visually-hidden`. The skip link stays offscreen until it receives focus.

### 5. Verify accessibility

Open `index.html` in Live Server. Then:

1. Press **Tab** repeatedly. Focus should land on: email → password → Sign in. Each focused element must have a visible focus outline. The browser default outline is acceptable until Module 05.
2. Open DevTools → **Accessibility** panel (Chrome) or **Accessibility Inspector** (Firefox). Inspect the page. The tree should show: `main → section (Brand section) → section (Sign in section) → form → fieldset (Credentials) → email, password, button`.
3. Run the **Lighthouse → Accessibility** audit. You should score 95+ at this stage.

---

## Expected output

- `index.html` renders with the structure above. No Tailwind yet.
- `dashboard.html` renders the shell with both views present but `hidden`.
- Tab order is logical and every control has a visible focus ring.
- Lighthouse Accessibility score is 95+.
- You can explain, without looking, why you used `<main>` instead of `<div id="main">`, and why `type="email"` is preferable to `type="text"` + custom validation.

---

## Common mistakes

- **`<div>` soup.** If you cannot justify a tag, it is probably wrong. Reach for a `<section>`, `<article>`, or heading first.
- **Multiple `<h1>` tags.** One per page. The dashboard `<h1>` changes depending on which view is visible; only one view is visible at a time, so this still holds.
- **`<button>` without `type`.** The default is `type="submit"`. A button inside a form without a type submits the form on click. Always write `type="button"` unless you want submit.
- **Using `onclick` on a link or div.** Real buttons and links do the right thing on Enter and Space automatically. Your ad-hoc handler does not.
- **Skipping the skip link.** It is 8 lines of HTML and saves screen reader users 15 Tab presses on every page load.

---

## Challenge

1. Add a `<footer>` to `dashboard.html` containing the app version (read from a `data-version` attribute on `<html>`) and a link to your GitHub repo.
2. Add a keyboard shortcut hint at the bottom of the login page: "Press Enter to sign in." Wrap the key in a `<kbd>` element. Explain in your commit message why `<kbd>` is correct and `<span>` is not.
3. Use DevTools' Accessibility tree to verify that the `<footer>` is listed as a `contentinfo` landmark. If it is not, you nested it inside another landmark by mistake. Fix it.

Commit as `feat(html): add footer and keyboard hint with kbd`.
