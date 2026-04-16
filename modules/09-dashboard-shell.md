# Module 09 — Dashboard Shell

**Estimated time:** 3 hours.
**Goal:** the dashboard page has a working topbar, sidebar, view router, user menu, and logout flow. All views still render empty placeholders — Modules 10 and 11 fill them in.

---

## Prerequisites

- Module 07 (layout) complete. Shell markup exists.
- Module 08 (login) complete. You can land on `dashboard.html` after a successful mock login.

---

## Concepts to understand before starting

### A. The "app shell" pattern

An app shell is the static UI around swappable views. For BQ Store, the shell is topbar + sidebar + main content slot. Views (Products, Categories) are rendered into the slot.

Why this pattern:

- Fast perceived performance. The shell never reloads.
- A single place to own global state (current user, current view, toasts).
- The shell's accessibility can be audited once and trusted.

### B. Client-side routing without a router library

We will not install a router. We will use `location.hash` and one function. Hash routes are `#/products`, `#/categories`. Changes to `location.hash` fire a `hashchange` event, which we listen to and respond to by showing the matching view.

Why hash routes instead of real paths:

- They work without any server configuration. `dashboard.html#/products` is a single file to serve.
- They do not conflict with deploy paths.
- Back/forward buttons work naturally.

### C. Auth gate

When the dashboard loads, check whether a user is logged in. If not, redirect to `index.html`. In Module 12 this check becomes a Firebase Auth call. For now, use `localStorage` as a mock.

### D. View lifecycle

Each view has a **mount** phase (create/attach DOM, wire events) and an optional **unmount** phase (clean up listeners). In this course, views are always mounted once and toggled with `hidden` — no true unmount — which is simpler and fine for two views. If you add more views, revisit.

---

## Implementation steps

### 1. Auth gate in `dashboard.js`

Replace or extend your dashboard entry file:

```js
// src/js/dashboard.js
import { $, $$, on, showToast } from './ui.js'

// --- Mock auth guard (replaced in Module 12) ---
const mockUser = JSON.parse(localStorage.getItem('bq-mock-user') || 'null')
if (!mockUser) {
  window.location.replace('/index.html')
}

// Populate user email in topbar
$('#user-email').textContent = mockUser?.email ?? ''

// --- Logout ---
on($('#logout-btn'), 'click', () => {
  localStorage.removeItem('bq-mock-user')
  showToast({ type: 'neutral', message: 'Signed out.' })
  setTimeout(() => window.location.replace('/index.html'), 400)
})

// --- User menu (dropdown) ---
const userMenuBtn = $('#user-menu-btn')
let userMenu = null

on(userMenuBtn, 'click', () => {
  const open = userMenuBtn.getAttribute('aria-expanded') === 'true'
  if (open) closeUserMenu()
  else openUserMenu()
})

function openUserMenu() {
  userMenuBtn.setAttribute('aria-expanded', 'true')
  userMenu = document.createElement('div')
  userMenu.setAttribute('role', 'menu')
  userMenu.className = 'absolute right-4 top-12 w-56 bg-white border border-border rounded-md shadow-card py-1 z-40'
  userMenu.innerHTML = `
    <button role="menuitem" class="w-full text-left px-3 py-2 text-sm hover:bg-surface" data-action="signout">
      Sign out
    </button>
  `
  document.body.append(userMenu)

  on(userMenu, 'click', (e) => {
    const btn = e.target.closest('[data-action="signout"]')
    if (btn) $('#logout-btn').click()
  })

  on(document, 'click', closeOnOutsideClick)
  on(document, 'keydown', closeOnEscape)
}

function closeUserMenu() {
  userMenuBtn.setAttribute('aria-expanded', 'false')
  userMenu?.remove()
  userMenu = null
  document.removeEventListener('click', closeOnOutsideClick)
  document.removeEventListener('keydown', closeOnEscape)
}

function closeOnOutsideClick(e) {
  if (!userMenu?.contains(e.target) && !userMenuBtn.contains(e.target)) closeUserMenu()
}

function closeOnEscape(e) {
  if (e.key === 'Escape') { closeUserMenu(); userMenuBtn.focus() }
}
```

Update your `main.js` mock login success path to store the user:

```js
// In main.js, inside the successful login branch
localStorage.setItem('bq-mock-user', JSON.stringify({ email }))
```

### 2. View router

Add to `dashboard.js`:

```js
// --- View router ---
const views = {
  products: $('#view-products'),
  categories: $('#view-categories')
}
const links = $$('.nav-link')

async function showView(name) {
  if (!views[name]) name = 'products'

  for (const key of Object.keys(views)) {
    views[key].hidden = key !== name
  }
  for (const link of links) {
    link.classList.toggle('is-active', link.dataset.view === name)
    link.setAttribute('aria-current', link.dataset.view === name ? 'page' : 'false')
  }

  // Update document title and heading focus
  document.title = `BQ Store — ${name[0].toUpperCase()}${name.slice(1)}`
  $('#main').focus()

  // Lazy-load the view controller the first time it's shown
  if (name === 'products' && !views.products.dataset.mounted) {
    const mod = await import('./products.js')
    mod.mountProducts()
    views.products.dataset.mounted = '1'
  }
  if (name === 'categories' && !views.categories.dataset.mounted) {
    const mod = await import('./categories.js')
    mod.mountCategories()
    views.categories.dataset.mounted = '1'
  }
}

function routeFromHash() {
  const name = (location.hash.replace('#/', '') || 'products').split('/')[0]
  showView(name)
}

for (const link of links) {
  on(link, 'click', (e) => {
    e.preventDefault()
    history.pushState(null, '', `#/${link.dataset.view}`)
    routeFromHash()
  })
}

on(window, 'hashchange', routeFromHash)
routeFromHash()
```

Read each block:

- `showView(name)` — single source of truth. Every view change goes through it.
- `aria-current="page"` — canonical ARIA for "this nav item matches the current page".
- **Lazy imports**: the first time you open a view, its module is dynamically imported. This is `import('./products.js')` — a real feature, not a placeholder. The module loads when needed, not on page load. Free performance.
- `history.pushState` → `routeFromHash` — we push state, then re-read the hash, so the logic has one entry point.

### 3. Placeholder view modules

Create `src/js/products.js`:

```js
// src/js/products.js
import { $ } from './ui.js'

export function mountProducts() {
  const list = $('#products-list')
  list.innerHTML = ''
  const empty = document.createElement('p')
  empty.className = 'text-sm text-text-muted col-span-full py-12 text-center'
  empty.textContent = 'No products yet. Click "Add product" to create one.'
  list.append(empty)
}
```

Create `src/js/categories.js`:

```js
// src/js/categories.js
import { $ } from './ui.js'

export function mountCategories() {
  const tbody = $('#categories-list')
  tbody.innerHTML = ''
  const row = document.createElement('tr')
  row.innerHTML = `<td colspan="4" class="px-4 py-8 text-center text-sm text-text-muted">No categories yet. Click "Add category" to create one.</td>`
  tbody.append(row)
}
```

### 4. Topbar search stub (optional but recommended)

Wire the search input on the products view to filter cards. For now, no products exist, so it is a no-op. The event wiring matters because it demonstrates `input` debouncing.

```js
// Inside products.js, after mountProducts()
import { $, on } from './ui.js'

let searchTimer
on($('#products-search'), 'input', (e) => {
  clearTimeout(searchTimer)
  searchTimer = setTimeout(() => {
    console.log('search:', e.target.value) // real implementation in Module 10
  }, 200)
})
```

### 5. Focus management when switching views

The `$('#main').focus()` call inside `showView` is already doing the right thing: it moves focus to the main region so screen reader users hear the new heading. Because `<main>` has `tabindex="-1"` (from Module 04), this is allowed.

Verify: open the Accessibility panel, switch views via keyboard, confirm the focus outline lands on `<main>` and the announcement reads the new `<h1>`.

---

## Expected output

- Navigating to `dashboard.html` without a mock user redirects to `/index.html`.
- After a mock login, the dashboard loads with the Products view active by default.
- Clicking "Categories" in the sidebar swaps the view, updates the URL hash, updates the document title, and announces the new heading.
- The user menu opens, closes on ESC, closes on outside click, and the signout button works.
- Opening `dashboard.html#/categories` directly loads into the Categories view.
- No JavaScript errors in the console.

---

## Common mistakes

- **Hard-coding the default view.** If a user opens `dashboard.html#/categories`, you must honor the hash. Always derive the initial view from `location.hash`.
- **Attaching menu listeners without cleanup.** If you reopen the menu, you will have two `click` listeners on `document`. Always remove them on close.
- **Redirecting on a race.** If `dashboard.html` loads faster than the Firebase auth state (in Module 12), a naive check redirects the user to login before auth resolves. Handle a `loading` state: show a neutral screen until auth resolves.
- **Focus traps leaking.** When the sidebar drawer is open on mobile, focus must be trapped inside. When it closes, focus returns to the toggle. Test with Tab and Shift+Tab.

---

## Challenge

1. Add a lightweight "command palette" triggered by `Cmd/Ctrl + K`. It should open a centered input that filters the two view names. Enter navigates to the first match. ESC closes. This is a UX pattern you will see in real admin tools (Linear, Vercel) — build a tiny version.
2. Persist the last-visited view in `localStorage`, so if a user refreshes while on Categories, they stay on Categories. Make sure this does not conflict with a deep link (hash wins over localStorage).
3. Add an offline indicator in the topbar: a red dot when `navigator.onLine === false`. Wire the `online`/`offline` events. Use `aria-live` so the change is announced.

Commit: `feat(dashboard): auth gate, router, user menu, view lazy loading`.
