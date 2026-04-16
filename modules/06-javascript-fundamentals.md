# Module 06 — JavaScript Fundamentals

**Estimated time:** 4–6 hours over multiple sessions.
**Goal:** you can write clean, modular vanilla JavaScript for BQ Store: ES modules, DOM queries, events (including delegation), async/await with proper error handling, and small helper utilities that every later module will rely on.

This is where we build the `ui.js` toolkit you will use in every other module. Your later code is only as good as this foundation.

---

## Prerequisites

- Module 04 (HTML) complete. You have `index.html` and `dashboard.html` with real IDs and classes.
- Module 05 (Tailwind) complete. Your UI is styled.

---

## Concepts to understand before starting

### A. ES modules

You will use **ES modules** throughout this course. In an ES module:

- Each file is a module with its own scope. Variables declared at the top level are not global.
- You opt in with `<script type="module" src="...">` in your HTML.
- You `import` and `export` to share code between files.

```html
<!-- dashboard.html -->
<script type="module" src="/src/js/dashboard.js"></script>
```

```js
// src/js/dashboard.js
import { $, on } from './ui.js'
import { initProductsView } from './products.js'

on(document, 'DOMContentLoaded', () => {
  initProductsView()
})
```

Why modules: they replace the `<script>` tag soup of old websites. No more global `window.doThing` collisions. Your modules can be loaded in any order. The browser handles dependencies.

Gotchas:

- Modules are **deferred by default** — they run after HTML parses. You do not need `defer` or `DOMContentLoaded` for simple cases.
- Paths are **relative** — `./products.js`, not `products.js`. The leading `./` matters.
- Modules are loaded over HTTP. You need Live Server. `file://` does not work.

### B. Variable declarations

- `const` — default. Use for everything that is not reassigned.
- `let` — when you need to reassign (`let count = 0; count++`).
- `var` — never. It has function scope and gets hoisted. It causes bugs.

### C. Functions

Two primary forms:

```js
// Named function declaration — hoisted.
function toSlug(str) {
  return str.toLowerCase().trim().replace(/\s+/g, '-')
}

// Arrow function — short syntax, no own `this`. Use for callbacks.
const formatPrice = (paisa) => `Rs. ${(paisa / 100).toFixed(2)}`
```

When in doubt, use a `function` declaration for top-level utilities and arrows for callbacks.

### D. Objects and arrays

```js
const product = {
  id: 'p-123',
  name: 'Leather Strap',
  price: 249900,
  categoryId: 'c-straps'
}

// Destructure to pull fields:
const { name, price } = product

// Spread to copy with modifications:
const updated = { ...product, price: 199900 }

// Arrays:
const list = [product, { ...product, id: 'p-124' }]
const onSale = list.filter((p) => p.price < 200000)
const names = list.map((p) => p.name)
```

`.map`, `.filter`, `.find`, `.reduce`, `.forEach` — learn these by heart. Every CRUD operation uses at least one.

### E. The DOM

The browser exposes HTML as a tree of `Node` objects. You interact with it through:

- `document.getElementById(id)` → fast, returns one element or null.
- `document.querySelector(selector)` → CSS selector, returns first match.
- `document.querySelectorAll(selector)` → returns a `NodeList` (iterable).

Convention in this course:

```js
export const $ = (selector, parent = document) => parent.querySelector(selector)
export const $$ = (selector, parent = document) => parent.querySelectorAll(selector)
```

Short names, two files deep. Do not shadow `$` with jQuery — you are not using jQuery.

### F. Events

```js
button.addEventListener('click', (event) => {
  event.preventDefault()
  console.log('clicked', event.target)
})
```

Every event handler receives an `Event` object with:

- `event.target` — the element the event fired on (could be a child of the one you bound to).
- `event.currentTarget` — the element the listener is attached to.
- `event.preventDefault()` — cancels default browser behavior (e.g., form submit).
- `event.stopPropagation()` — use sparingly; prevents parent listeners from firing.

### G. Event delegation

Instead of attaching a listener to every product card, attach one to the product list container and read `event.target` to figure out which card was clicked.

```js
productsList.addEventListener('click', (event) => {
  const editBtn = event.target.closest('[data-action="edit"]')
  if (!editBtn) return
  const id = editBtn.dataset.id
  openEditModal(id)
})
```

Why delegation:

- One listener instead of N.
- Works for elements added later (new products) without rewiring.
- `data-action` and `data-id` attributes make the intent readable.

### H. Async, await, and promises

Firebase SDK calls return Promises. Handle them with `async/await`:

```js
async function loadProducts() {
  try {
    const products = await fetchProducts()
    renderProductList(products)
  } catch (error) {
    console.error('Failed to load products', error)
    showToast({ type: 'danger', message: 'Could not load products. Try again.' })
  }
}
```

Rules:

- Every `await` should be inside a `try/catch` if the operation can fail (network, permission, validation).
- Never swallow errors silently. Show the user *something* when it fails.
- Do not mix `.then()` chains with `await` in the same function. Pick one style; `await` is cleaner.

### I. Modules you will build

| File             | Exports                                                    |
| ---------------- | ---------------------------------------------------------- |
| `src/js/ui.js`   | `$`, `$$`, `el`, `on`, `showToast`, `formatPrice`, `toSlug`|
| `src/js/auth.js` | `login(email, pw)`, `logout()`, `onAuthChanged(cb)`        |
| `src/js/firestore.js` | `listProducts()`, `saveProduct(p)`, `deleteProduct(id)`, same for categories |
| `src/js/products.js` | `initProductsView()`, owns products DOM                |
| `src/js/categories.js` | `initCategoriesView()`, owns categories DOM          |
| `src/js/dashboard.js` | entry: routes + init                                  |
| `src/js/main.js` | entry for login page                                       |

---

## Implementation steps

### 1. Build `ui.js`

Create `src/js/ui.js`. This is your shared toolkit.

```js
// src/js/ui.js

// --- DOM selection ---
export const $ = (selector, parent = document) => parent.querySelector(selector)
export const $$ = (selector, parent = document) => Array.from(parent.querySelectorAll(selector))

// --- Element factory ---
// Creates an element with attributes and children.
// el('div', { class: 'card' }, 'Hello', el('span', null, 'world'))
export function el(tag, attrs = {}, ...children) {
  const node = document.createElement(tag)
  if (attrs) {
    for (const [key, value] of Object.entries(attrs)) {
      if (key === 'class') node.className = value
      else if (key === 'dataset') Object.assign(node.dataset, value)
      else if (key.startsWith('on') && typeof value === 'function') {
        node.addEventListener(key.slice(2).toLowerCase(), value)
      } else if (value === true) node.setAttribute(key, '')
      else if (value === false || value == null) { /* skip */ }
      else node.setAttribute(key, value)
    }
  }
  for (const child of children.flat()) {
    if (child == null || child === false) continue
    node.append(child instanceof Node ? child : document.createTextNode(String(child)))
  }
  return node
}

// --- Event helper ---
export function on(target, event, handler, options) {
  target.addEventListener(event, handler, options)
  return () => target.removeEventListener(event, handler, options)
}

// --- Toasts ---
const toastRegion = () => $('#toast-region')

export function showToast({ type = 'neutral', message, timeout = 3000 }) {
  const region = toastRegion()
  if (!region) return
  const toast = el('div', {
    class: [
      'rounded-md px-4 py-2 text-sm shadow-card pointer-events-auto',
      type === 'success' && 'bg-success-soft text-success',
      type === 'danger' && 'bg-danger-soft text-danger',
      type === 'neutral' && 'bg-white text-text-primary border border-border'
    ].filter(Boolean).join(' ')
  }, message)

  region.append(toast)
  setTimeout(() => toast.remove(), timeout)
}

// --- Formatters ---
export const formatPrice = (paisa) => `Rs. ${(paisa / 100).toLocaleString('en-IN', {
  minimumFractionDigits: 2, maximumFractionDigits: 2
})}`

export const toSlug = (str) => String(str)
  .toLowerCase()
  .trim()
  .replace(/[^a-z0-9]+/g, '-')
  .replace(/^-+|-+$/g, '')

// --- Safe HTML insertion ---
// The ONLY acceptable way to insert user-provided text into HTML is textContent.
// Do not use innerHTML with user input. Ever. If you need rich content, use el().
export const setText = (node, text) => { node.textContent = text ?? '' }
```

Why each helper:

- `$` and `$$` save you from typing `document.querySelector` 400 times.
- `el()` is a mini template engine. It prevents you from using `innerHTML` with untrusted strings, which is an XSS hole.
- `on()` returns a cleanup function so you can detach listeners when needed.
- `showToast` reuses the toast region you built in Module 04.
- `formatPrice` converts internal paisa to a rendered rupee string, once, in one place.
- `toSlug` converts "Leather Strap" to "leather-strap" for URL-safe identifiers.
- `setText` is your XSS-safe text setter. Use it; avoid `innerHTML`.

### 2. Wire `main.js` to the login page

Create `src/js/main.js`:

```js
import { $, on, showToast } from './ui.js'

const form = $('#login-form')
const emailInput = $('#email')
const passwordInput = $('#password')
const emailError = $('#email-error')
const passwordError = $('#password-error')
const status = $('#form-status')
const submitBtn = form.querySelector('button[type="submit"]')

on(form, 'submit', async (event) => {
  event.preventDefault()

  // Clear previous error state
  hideError(emailError)
  hideError(passwordError)

  const email = emailInput.value.trim()
  const password = passwordInput.value

  let ok = true
  if (!email) { showError(emailError, 'Email is required.'); ok = false }
  else if (!/^\S+@\S+\.\S+$/.test(email)) { showError(emailError, 'Enter a valid email.'); ok = false }

  if (!password) { showError(passwordError, 'Password is required.'); ok = false }
  else if (password.length < 6) { showError(passwordError, 'Password must be at least 6 characters.'); ok = false }

  if (!ok) return

  // Mock login until Module 12 wires real Firebase
  submitBtn.disabled = true
  status.textContent = 'Signing in...'
  try {
    await mockLogin(email, password)
    showToast({ type: 'success', message: 'Welcome back.' })
    window.location.href = '/dashboard.html'
  } catch (err) {
    status.textContent = ''
    showToast({ type: 'danger', message: err.message })
  } finally {
    submitBtn.disabled = false
  }
})

function showError(node, message) {
  node.textContent = message
  node.hidden = false
}
function hideError(node) {
  node.textContent = ''
  node.hidden = true
}

// Placeholder. Replaced in Module 12 with real Firebase Auth.
function mockLogin(email, password) {
  return new Promise((resolve, reject) => {
    setTimeout(() => {
      if (email === 'admin@bqstore.com' && password === 'admin123') resolve()
      else reject(new Error('Invalid email or password.'))
    }, 600)
  })
}
```

Add to the bottom of `index.html`:

```html
<script type="module" src="/src/js/main.js"></script>
```

Reload Live Server. Try wrong credentials — you should see inline errors and a toast. Try `admin@bqstore.com / admin123` — you should navigate to the dashboard.

### 3. Basic dashboard entry

Create `src/js/dashboard.js`. Keep it skeletal; Module 09 expands it.

```js
import { $, $$, on } from './ui.js'

const links = $$('.nav-link')
const views = $$('.view')

function showView(name) {
  for (const v of views) v.hidden = v.id !== `view-${name}`
  for (const l of links) l.classList.toggle('is-active', l.dataset.view === name)
  $('#main').focus()
}

for (const link of links) {
  on(link, 'click', (event) => {
    event.preventDefault()
    const name = link.dataset.view
    history.replaceState(null, '', `#/${name}`)
    showView(name)
  })
}

// Initial view from hash, default to products
const initial = (location.hash.replace('#/', '') || 'products')
showView(initial)
```

Add to the bottom of `dashboard.html`:

```html
<script type="module" src="/src/js/dashboard.js"></script>
```

Reload. Click Products / Categories in the sidebar — the view should switch without a full page reload.

---

## Expected output

- `src/js/ui.js` exports every helper listed.
- Login form shows inline validation errors and navigates to `dashboard.html` on success.
- Dashboard navigation swaps between the Products and Categories views.
- No errors in the browser console.

---

## Common mistakes

- **Using `innerHTML = someString`** with user input. This is XSS. Use `textContent` or the `el()` factory.
- **Forgetting `type="module"`** on the `<script>` tag. Your imports will throw `Unexpected token 'export'`.
- **Relative path mistakes.** `import './ui.js'` means "sibling file". `import '/src/js/ui.js'` means "absolute from site root". Pick one style per file.
- **Binding listeners before the DOM exists.** ES modules are deferred, so the DOM is ready when the module runs — but if you also include the module at the top of `<head>` without `type="module"`, it runs too early. Always place module scripts at the end of `<body>` or use `type="module"`.
- **Swallowing errors.** `try/catch` that only `console.log`s is a broken UX. Show a toast. Log the details for you.

---

## Challenge

1. Extend `ui.js` with a `confirm(message)` function that returns a Promise resolving to `true` or `false`. It should render a custom modal (not the browser's native `window.confirm`) with two buttons. Keep it accessible: focus trap, ESC closes, focus returns to the trigger.
2. Replace the browser's native confirmation in later modules with this helper.
3. Write a tiny self-check file: `tests/check.html` that imports `ui.js` and logs the result of `formatPrice(249900)`, `toSlug('Leather Strap  Pro')`, and a call to `el()` inserted into the DOM. Serve it via Live Server and verify visually.

Commit: `feat(js): ui helpers, login logic, dashboard view router`.
