# Module 07 — Layout and Responsive Design

**Estimated time:** 3 hours.
**Goal:** you can build any layout in BQ Store with Flexbox and CSS Grid, mobile-first, using Tailwind utilities — no media queries by hand, no floats, no absolute-positioned hacks.

---

## Prerequisites

- Modules 04, 05, 06 complete.
- Your login page is styled and works. The dashboard shell exists.

---

## Concepts to understand before starting

### A. Flex vs. Grid — when to use which

| Use **Flexbox** when...                         | Use **Grid** when...                              |
| ----------------------------------------------- | ------------------------------------------------- |
| You have one row or one column of items         | You have a 2D layout (rows **and** columns matter)|
| You want items to wrap naturally                | You want exact column widths                      |
| You want equal-height siblings                  | You want overlapping items (grid areas)           |
| Navbar, button group, card footer               | Dashboard shell, product grid, form grid          |

For BQ Store:

- **Dashboard shell** → Grid (sidebar + topbar + main).
- **Product list** → Grid.
- **Card internals** (image top, text below) → Flex column.
- **Topbar** (logo left, user menu right) → Flex row.

### B. Mobile first

Write the mobile layout first with no prefix, then override it at larger breakpoints. This is the opposite of "build desktop, then cram it into mobile," which always fails.

```html
<div class="flex flex-col gap-4 md:grid md:grid-cols-3 md:gap-6">
  <!-- stacks on mobile, 3-column grid on tablet+ -->
</div>
```

Read left-to-right: "phone first, then tablet up."

### C. The dashboard shell grid

The existing React app (see [`src/admin/AdminLayout.jsx`](../../src/admin/AdminLayout.jsx) for reference — but you are *not* copying it) uses a sidebar + topbar shell. Translate this into a single Grid:

```text
┌──────────────┬─────────────────────────────┐
│              │ topbar                      │
│  sidebar     ├─────────────────────────────┤
│              │                             │
│              │ main                        │
│              │                             │
└──────────────┴─────────────────────────────┘
```

- On mobile, the sidebar collapses into a slide-out drawer.
- On desktop, the sidebar is always visible at ~240px wide.

### D. Container width

For every dashboard content area, constrain max width so lines do not become unreadable on a 27" monitor:

```html
<main class="mx-auto max-w-7xl px-4 md:px-6 py-8">...</main>
```

`max-w-7xl` is ~1280px. For dense data (tables), bump to `max-w-[1600px]`. Never full-width content on a wide monitor.

---

## Implementation steps

### 1. Replace the dashboard shell with a proper grid

Update `dashboard.html`'s body:

```html
<body class="bg-surface text-text-primary font-sans antialiased">
  <a class="skip-link" href="#main">Skip to main content</a>

  <div class="min-h-screen grid grid-rows-[auto_1fr] lg:grid-cols-[240px_1fr] lg:grid-rows-[auto_1fr]">

    <!-- Topbar spans the full width on desktop -->
    <header class="lg:col-span-2 border-b border-border bg-white">
      <div class="h-14 px-4 md:px-6 flex items-center justify-between">
        <div class="flex items-center gap-3">
          <button type="button" id="sidebar-toggle" class="lg:hidden p-2 -ml-2"
                  aria-controls="sidebar" aria-expanded="false" aria-label="Open menu">
            <!-- hamburger svg -->
          </button>
          <div class="flex items-center gap-2">
            <img src="/src/assets/icons/logo.svg" alt="" class="size-6" />
            <span class="font-semibold">BQ Store</span>
          </div>
        </div>
        <nav aria-label="User menu">
          <button type="button" id="user-menu-btn"
                  class="flex items-center gap-2 px-2 py-1.5 rounded-md hover:bg-surface"
                  aria-haspopup="menu" aria-expanded="false">
            <span id="user-email" class="text-sm text-text-muted">admin@bqstore.com</span>
            <svg class="size-3" aria-hidden="true"><!-- chevron --></svg>
          </button>
        </nav>
      </div>
    </header>

    <!-- Sidebar: static on desktop, drawer on mobile -->
    <aside id="sidebar"
           class="hidden lg:block border-r border-border bg-white p-4"
           aria-label="Primary">
      <nav>
        <ul class="space-y-1">
          <li>
            <a href="#/products" data-view="products"
               class="nav-link flex items-center gap-3 px-3 py-2 rounded-md text-sm text-text-muted hover:bg-surface [&.is-active]:bg-surface [&.is-active]:text-text-primary">
              <svg aria-hidden="true" class="size-4"><!-- icon --></svg>
              Products
            </a>
          </li>
          <li>
            <a href="#/categories" data-view="categories"
               class="nav-link flex items-center gap-3 px-3 py-2 rounded-md text-sm text-text-muted hover:bg-surface [&.is-active]:bg-surface [&.is-active]:text-text-primary">
              <svg aria-hidden="true" class="size-4"><!-- icon --></svg>
              Categories
            </a>
          </li>
        </ul>
      </nav>

      <button type="button" id="logout-btn"
              class="mt-8 w-full text-left px-3 py-2 text-sm text-danger hover:bg-danger-soft rounded-md">
        Sign out
      </button>
    </aside>

    <!-- Main content -->
    <main id="main" tabindex="-1" class="min-w-0">
      <div class="mx-auto max-w-7xl px-4 md:px-6 py-6 md:py-8">
        <!-- views go here (from Module 04) -->
      </div>
    </main>
  </div>
</body>
```

Key details:

- `grid grid-rows-[auto_1fr]` on mobile: topbar row fills its content, main fills the rest.
- `lg:grid-cols-[240px_1fr] lg:grid-rows-[auto_1fr]`: at desktop, sidebar becomes a 240px column, topbar spans both via `lg:col-span-2`.
- `min-w-0` on `<main>` is a Grid gotcha: without it, long content (like a table) blows out the column. Add it.
- `[&.is-active]:bg-surface` — Tailwind's arbitrary variant syntax. When the link has the class `is-active`, apply these styles. This replaces needing a custom CSS rule.

### 2. Sidebar drawer on mobile

Add JS in `dashboard.js` (append to the existing code):

```js
import { $, on } from './ui.js'
// ...existing imports

const sidebar = $('#sidebar')
const toggle = $('#sidebar-toggle')

function setSidebar(open) {
  sidebar.classList.toggle('hidden', !open)
  toggle.setAttribute('aria-expanded', open ? 'true' : 'false')
  if (open) sidebar.querySelector('a')?.focus()
}

on(toggle, 'click', () => setSidebar(sidebar.classList.contains('hidden')))

// Close when a nav link is clicked (mobile only)
for (const link of $$('.nav-link')) {
  on(link, 'click', () => {
    if (window.matchMedia('(max-width: 1023px)').matches) setSidebar(false)
  })
}

// Close on ESC
on(document, 'keydown', (e) => {
  if (e.key === 'Escape' && !sidebar.classList.contains('hidden')) setSidebar(false)
})
```

Why this matters:

- Mobile users need the menu hidden by default. A 240px sidebar on a 360px screen is unusable.
- ESC closes — keyboard users expect this.
- Focus moves to the first nav item when opened.

### 3. Product grid layout

Inside the `#view-products` section, add:

```html
<header class="view-header flex flex-wrap items-center justify-between gap-4 mb-6">
  <div>
    <h1 id="products-title" class="text-h1">Products</h1>
    <p class="text-sm text-text-muted">Manage your catalog.</p>
  </div>
  <div class="flex items-center gap-3">
    <label class="visually-hidden" for="products-search">Search products</label>
    <input id="products-search" type="search" placeholder="Search..." class="input w-56" />
    <button id="add-product-btn" class="btn-primary">Add product</button>
  </div>
</header>

<div id="products-list"
     role="list"
     class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4 gap-4">
  <!-- cards injected by products.js -->
</div>
```

- 1 column on mobile, 2 on sm, 3 on lg, 4 on xl. This is the canonical responsive product grid.
- `role="list"` — the Grid container has no intrinsic list semantics; this restores them.

### 4. Category table layout

Categories work better as a table than a grid. Table markup is semantic and screen-reader friendly — use it.

```html
<header class="view-header flex items-center justify-between gap-4 mb-6">
  <div>
    <h1 id="categories-title" class="text-h1">Categories</h1>
    <p class="text-sm text-text-muted">Organize your products.</p>
  </div>
  <button id="add-category-btn" class="btn-primary">Add category</button>
</header>

<div class="overflow-x-auto rounded-md border border-border bg-white">
  <table id="categories-table" class="min-w-full text-sm">
    <thead class="text-left text-text-muted border-b border-border">
      <tr>
        <th class="px-4 py-3 font-medium">Name</th>
        <th class="px-4 py-3 font-medium">Slug</th>
        <th class="px-4 py-3 font-medium">Products</th>
        <th class="px-4 py-3 font-medium w-24">Actions</th>
      </tr>
    </thead>
    <tbody id="categories-list"></tbody>
  </table>
</div>
```

Note `overflow-x-auto` on the wrapper — on narrow screens, the table scrolls horizontally instead of clipping. This is better than cramming table cells into a stacked layout.

### 5. Breakpoint testing discipline

For every layout change, verify at all five widths: 360, 640, 768, 1024, 1440. Write down what should change at each. Example for the product grid:

| Width  | Columns |
| ------ | ------- |
| 360px  | 1       |
| 640px  | 2       |
| 1024px | 3       |
| 1280px | 4       |

If a reviewer opens your page at 414px (iPhone Pro width) and content overflows, you lose points. Test early.

---

## Expected output

- Dashboard shell has a visible sidebar on ≥1024px and a drawer toggle on smaller widths.
- The Products view renders a responsive grid placeholder (empty until Module 10).
- The Categories view renders a table with the headers above (empty rows).
- At 360px wide, the topbar, sidebar toggle, and main content are all usable.
- No horizontal scroll on any breakpoint unless intended (the categories table, for example, is allowed).

---

## Common mistakes

- **Using `flex` where you need `grid`.** A product card grid with `flex flex-wrap gap-4` kind-of works but produces uneven last-row widths. Use `grid grid-cols-*`.
- **Forgetting `min-w-0`** on grid children. Long content will blow out the column silently.
- **Fixed pixel heights**. `h-[720px]` on the sidebar breaks on short screens. Use `min-h-screen` on the shell and let children flex.
- **Hiding on mobile with `display: none` (class `hidden`) without a toggle.** The sidebar is `hidden lg:block` *plus* a JS-controlled `.hidden` toggle on mobile. Be consistent.
- **Trusting `sm:`, `md:` from memory.** Tailwind's defaults: `sm=640`, `md=768`, `lg=1024`. If you need a different breakpoint (e.g., 900px for a chart), extend the config — do not approximate.

---

## Challenge

1. On mobile (<1024px), when the sidebar drawer is open, clicking outside it should close it. Add a semi-transparent backdrop and wire up the click-outside behavior. The backdrop must be keyboard-dismissible (ESC) and must trap focus inside the drawer until closed.
2. Document the exact Tailwind breakpoints you used in a new section of `design/tokens.md`: "Breakpoints." List which views change at which width.
3. Add one CSS-only improvement: when the screen is `sm` but in landscape (uncommon but real), reduce the topbar height. Hint: `sm:max-[480px]:h-10` — understand what it does before you write it.

Commit: `feat(layout): dashboard shell grid + responsive product/category layouts`.
