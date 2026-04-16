# Module 10 — Product CRUD (in-memory)

**Estimated time:** 5–7 hours across two sessions.
**Goal:** the Products view supports full Create, Read, Update, Delete against an **in-memory** store. Firebase replaces the store in Module 12 without changing the UI code.

This is the first module where you build a real feature end-to-end. Take your time. The patterns you set here are reused for Categories in Module 11.

---

## Prerequisites

- Modules 06, 07, 09 complete.
- `ui.js` with `el`, `$`, `showToast`, `formatPrice`, `toSlug`.
- Dashboard shell, view router, and the empty Products view all work.

---

## Concepts to understand before starting

### A. Separating state from DOM

There is exactly **one source of truth** for products: the `products` array held in `products.js`. The DOM is a **rendering** of that array. When you change the array, you re-render.

Never edit the DOM and hope the array will catch up. Edit the array, then call `render()`.

```js
let products = []

function render() {
  // wipe and rebuild
  listEl.innerHTML = ''
  if (products.length === 0) {
    listEl.append(emptyStateNode())
    return
  }
  for (const p of products) listEl.append(productCard(p))
}

function createProduct(input) {
  const product = { id: crypto.randomUUID(), ...input, createdAt: Date.now() }
  products = [product, ...products]
  render()
}
```

This is also how React works under the hood: state changes, UI re-renders. You are writing a miniature React by hand.

### B. Optimistic updates

When a user saves a product, the UI should feel instant. Update the local array first, render, **then** call the backend. If the backend fails, revert the local change and show an error.

In this module there is no backend yet, so every operation is synchronous. But structure your code so Module 12 can drop in network calls without restructuring.

### C. Modal form pattern

Adding or editing a product opens a modal. The modal:

- Traps focus.
- Closes on ESC and backdrop click.
- Returns focus to the triggering button on close.
- Has its own form, validated the same way as the login form.
- Submits without reloading the page.

### D. Rendering a card

A product card is image + name + category + price + actions. You will build a factory function that returns an `<article>` element.

```js
function productCard(p) {
  return el('article', {
    class: 'bg-white rounded-md border border-border overflow-hidden group',
    role: 'listitem',
    dataset: { id: p.id }
  },
    el('div', { class: 'aspect-square bg-surface relative' },
      el('img', {
        src: p.imageUrl || '/src/assets/images/placeholder.svg',
        alt: '', loading: 'lazy',
        class: 'w-full h-full object-cover'
      })
    ),
    el('div', { class: 'p-4 space-y-1' },
      el('h3', { class: 'text-sm font-medium truncate' }, p.name),
      el('p', { class: 'text-xs text-text-muted' }, categoryName(p.categoryId) || 'Uncategorized'),
      el('p', { class: 'text-sm font-semibold' }, formatPrice(p.price))
    ),
    el('div', { class: 'border-t border-border flex divide-x divide-border' },
      el('button', {
        type: 'button',
        class: 'flex-1 py-2 text-xs text-text-muted hover:bg-surface hover:text-text-primary',
        dataset: { action: 'edit', id: p.id }
      }, 'Edit'),
      el('button', {
        type: 'button',
        class: 'flex-1 py-2 text-xs text-danger hover:bg-danger-soft',
        dataset: { action: 'delete', id: p.id }
      }, 'Delete')
    )
  )
}
```

`data-action` and `data-id` drive event delegation.

---

## Implementation steps

### 1. Sketch the data shape

```js
// A product in memory
{
  id: 'p_abcd',            // string, immutable
  name: 'Leather Strap',   // required
  description: '...',      // optional
  price: 249900,           // integer paisa
  imageUrl: '...',         // optional external URL
  categoryId: 'c_123',     // string reference or null
  stock: 12,               // integer ≥ 0
  createdAt: 1720000000000 // ms timestamp
}
```

### 2. Build the store layer

Create `src/js/store.js`. In Module 12 this file is replaced by real Firestore calls; keeping it separate means no UI code changes.

```js
// src/js/store.js — in-memory for Modules 10–11, swapped in Module 12.

const makeId = () => (crypto.randomUUID?.() ?? 'id_' + Math.random().toString(36).slice(2))

let products = []
let categories = []

export const Products = {
  list: async () => [...products],
  create: async (input) => {
    const p = { id: makeId(), createdAt: Date.now(), ...input }
    products = [p, ...products]
    return p
  },
  update: async (id, patch) => {
    products = products.map(p => p.id === id ? { ...p, ...patch } : p)
    return products.find(p => p.id === id)
  },
  remove: async (id) => {
    products = products.filter(p => p.id !== id)
  }
}

export const Categories = {
  list: async () => [...categories],
  create: async (input) => {
    const c = { id: makeId(), createdAt: Date.now(), ...input }
    categories = [c, ...categories]
    return c
  },
  update: async (id, patch) => {
    categories = categories.map(c => c.id === id ? { ...c, ...patch } : c)
    return categories.find(c => c.id === id)
  },
  remove: async (id) => {
    const usedBy = products.filter(p => p.categoryId === id)
    if (usedBy.length > 0) {
      const err = new Error(`Cannot delete: ${usedBy.length} product(s) use this category.`)
      err.code = 'category-in-use'
      throw err
    }
    categories = categories.filter(c => c.id !== id)
  }
}
```

Every function returns a Promise. When we wire Firestore, the signatures do not change.

### 3. Build the modal helper

Create `src/js/modal.js`:

```js
// src/js/modal.js
import { $, on, el } from './ui.js'

let activeModal = null
let previousFocus = null

export function openModal({ title, content, onClose }) {
  closeModal() // only one at a time
  previousFocus = document.activeElement

  const backdrop = el('div', {
    class: 'fixed inset-0 bg-black/40 z-50 grid place-items-center p-4',
    role: 'presentation'
  })
  const dialog = el('div', {
    role: 'dialog', 'aria-modal': true, 'aria-labelledby': 'modal-title',
    class: 'bg-white rounded-md max-w-lg w-full shadow-card max-h-[90vh] overflow-auto'
  })
  const header = el('header', { class: 'flex items-center justify-between px-5 py-4 border-b border-border' },
    el('h2', { id: 'modal-title', class: 'text-base font-semibold' }, title),
    el('button', { type: 'button', 'aria-label': 'Close',
      class: 'size-8 grid place-items-center rounded-md hover:bg-surface' }, '✕')
  )
  const body = el('div', { class: 'p-5' })
  body.append(content)
  dialog.append(header, body)
  backdrop.append(dialog)
  $('#modal-root').append(backdrop)

  // Focus the first focusable inside the dialog
  const focusable = dialog.querySelector('input, textarea, select, button, [tabindex]:not([tabindex="-1"])')
  focusable?.focus()

  // Close handlers
  const close = () => {
    backdrop.remove()
    activeModal = null
    previousFocus?.focus()
    onClose?.()
  }
  header.querySelector('button').addEventListener('click', close)
  backdrop.addEventListener('click', (e) => { if (e.target === backdrop) close() })
  on(document, 'keydown', (e) => { if (e.key === 'Escape') close() }, { once: true })

  // Simple focus trap
  on(dialog, 'keydown', (e) => {
    if (e.key !== 'Tab') return
    const f = Array.from(dialog.querySelectorAll('input, textarea, select, button, [tabindex]:not([tabindex="-1"])'))
      .filter(n => !n.disabled && n.offsetParent !== null)
    if (!f.length) return
    const first = f[0], last = f[f.length - 1]
    if (e.shiftKey && document.activeElement === first) { e.preventDefault(); last.focus() }
    else if (!e.shiftKey && document.activeElement === last) { e.preventDefault(); first.focus() }
  })

  activeModal = { close }
  return { close }
}

export function closeModal() {
  activeModal?.close()
}
```

Read every line. If the focus trap does not work for keyboard users, the whole modal is broken.

### 4. Build the product form

Create `src/js/product-form.js`:

```js
// src/js/product-form.js
import { el, $ } from './ui.js'
import { Categories } from './store.js'

export async function productForm({ initial = {}, onSubmit }) {
  const cats = await Categories.list()
  const form = el('form', { class: 'space-y-4', novalidate: true })

  const field = (labelText, input, errorId) => el('div', {},
    el('label', { for: input.id, class: 'block text-xs font-medium uppercase tracking-wide text-text-muted mb-1.5' }, labelText),
    input,
    el('p', { id: errorId, class: 'mt-1.5 text-xs text-danger', hidden: true })
  )

  const nameInput = el('input', { id: 'f-name', name: 'name', required: true,
    class: 'input', value: initial.name ?? '' })
  const descInput = el('textarea', { id: 'f-desc', name: 'description', rows: 3,
    class: 'input', }, initial.description ?? '')
  const priceInput = el('input', { id: 'f-price', name: 'price', type: 'number', min: '0', step: '1', required: true,
    class: 'input', value: initial.price != null ? String(initial.price) : '' })
  const imageInput = el('input', { id: 'f-image', name: 'imageUrl', type: 'url',
    class: 'input', value: initial.imageUrl ?? '', placeholder: 'https://…' })
  const stockInput = el('input', { id: 'f-stock', name: 'stock', type: 'number', min: '0', step: '1', required: true,
    class: 'input', value: initial.stock != null ? String(initial.stock) : '0' })

  const catSelect = el('select', { id: 'f-cat', name: 'categoryId', class: 'input' },
    el('option', { value: '' }, '— Uncategorized —'),
    ...cats.map(c => el('option', { value: c.id, selected: c.id === initial.categoryId }, c.name))
  )

  form.append(
    field('Name', nameInput, 'e-name'),
    field('Description', descInput, 'e-desc'),
    el('div', { class: 'grid grid-cols-2 gap-4' },
      field('Price (paisa)', priceInput, 'e-price'),
      field('Stock', stockInput, 'e-stock')
    ),
    field('Image URL', imageInput, 'e-image'),
    field('Category', catSelect, 'e-cat'),
    el('div', { class: 'flex justify-end gap-2 pt-2' },
      el('button', { type: 'button', class: 'btn-secondary', dataset: { action: 'cancel' } }, 'Cancel'),
      el('button', { type: 'submit', class: 'btn-primary' }, initial.id ? 'Save changes' : 'Add product')
    )
  )

  form.addEventListener('submit', async (e) => {
    e.preventDefault()
    const fd = new FormData(form)
    const data = {
      name: String(fd.get('name') ?? '').trim(),
      description: String(fd.get('description') ?? '').trim(),
      price: Number(fd.get('price')),
      stock: Number(fd.get('stock')),
      imageUrl: String(fd.get('imageUrl') ?? '').trim(),
      categoryId: String(fd.get('categoryId') ?? '') || null
    }
    const errors = validate(data)
    paintErrors(form, errors)
    if (Object.keys(errors).length) return

    await onSubmit(data)
  })

  form.addEventListener('click', (e) => {
    if (e.target.dataset.action === 'cancel') onSubmit(null)
  })

  return form
}

function validate(data) {
  const errors = {}
  if (!data.name) errors.name = 'Name is required.'
  if (!Number.isInteger(data.price) || data.price < 0) errors.price = 'Price must be a non-negative integer.'
  if (!Number.isInteger(data.stock) || data.stock < 0) errors.stock = 'Stock must be a non-negative integer.'
  if (data.imageUrl && !/^https?:\/\//.test(data.imageUrl)) errors.imageUrl = 'Image URL must start with http(s).'
  return errors
}

function paintErrors(form, errors) {
  const map = { name: 'e-name', price: 'e-price', stock: 'e-stock', imageUrl: 'e-image' }
  for (const [key, id] of Object.entries(map)) {
    const el = form.querySelector('#' + id)
    if (!el) continue
    if (errors[key]) { el.textContent = errors[key]; el.hidden = false }
    else { el.textContent = ''; el.hidden = true }
  }
  const firstErrorKey = Object.keys(errors)[0]
  if (firstErrorKey) form.querySelector(`[name="${firstErrorKey}"]`)?.focus()
}
```

### 5. Wire it all up in `products.js`

Replace your placeholder `products.js` with this:

```js
// src/js/products.js
import { $, $$, el, on, showToast, formatPrice } from './ui.js'
import { Products, Categories } from './store.js'
import { openModal } from './modal.js'
import { productForm } from './product-form.js'

const listEl = () => $('#products-list')
const searchEl = () => $('#products-search')

let allProducts = []
let allCategories = []
let query = ''
let listenersAttached = false

export async function mountProducts() {
  allProducts = await Products.list()
  allCategories = await Categories.list()

  if (!listenersAttached) {
    attachListeners()
    listenersAttached = true
  }
  render()
}

function attachListeners() {
  on($('#add-product-btn'), 'click', () => openForm())

  on(searchEl(), 'input', (e) => {
    query = e.target.value.trim().toLowerCase()
    render()
  })

  // Delegated edit/delete
  on(listEl(), 'click', async (e) => {
    const btn = e.target.closest('[data-action]')
    if (!btn) return
    const id = btn.dataset.id
    if (btn.dataset.action === 'edit') openForm(id)
    if (btn.dataset.action === 'delete') confirmDelete(id)
  })
}

function render() {
  const target = listEl()
  target.innerHTML = ''
  const filtered = query
    ? allProducts.filter(p => p.name.toLowerCase().includes(query))
    : allProducts

  if (filtered.length === 0) {
    target.append(el('p', {
      class: 'col-span-full py-12 text-center text-sm text-text-muted'
    }, query ? `No products match “${query}”.` : 'No products yet. Click "Add product" to create one.'))
    return
  }

  for (const p of filtered) target.append(card(p))
}

function card(p) {
  const catName = allCategories.find(c => c.id === p.categoryId)?.name ?? 'Uncategorized'
  return el('article', {
    class: 'bg-white rounded-md border border-border overflow-hidden',
    role: 'listitem', dataset: { id: p.id }
  },
    el('div', { class: 'aspect-square bg-surface' },
      el('img', {
        src: p.imageUrl || '/src/assets/images/placeholder.svg',
        alt: '', loading: 'lazy', class: 'w-full h-full object-cover'
      })
    ),
    el('div', { class: 'p-4 space-y-1' },
      el('h3', { class: 'text-sm font-medium truncate' }, p.name),
      el('p', { class: 'text-xs text-text-muted' }, catName),
      el('p', { class: 'text-sm font-semibold' }, formatPrice(p.price))
    ),
    el('div', { class: 'border-t border-border flex divide-x divide-border' },
      el('button', { type: 'button', class: 'flex-1 py-2 text-xs text-text-muted hover:bg-surface hover:text-text-primary', dataset: { action: 'edit', id: p.id } }, 'Edit'),
      el('button', { type: 'button', class: 'flex-1 py-2 text-xs text-danger hover:bg-danger-soft', dataset: { action: 'delete', id: p.id } }, 'Delete')
    )
  )
}

async function openForm(id) {
  const existing = id ? allProducts.find(p => p.id === id) : undefined
  let modal
  const form = await productForm({
    initial: existing ?? {},
    onSubmit: async (data) => {
      if (data == null) { modal?.close(); return }
      try {
        if (existing) await Products.update(existing.id, data)
        else await Products.create(data)
        allProducts = await Products.list()
        render()
        modal?.close()
        showToast({ type: 'success', message: existing ? 'Product updated.' : 'Product added.' })
      } catch (err) {
        showToast({ type: 'danger', message: err.message })
      }
    }
  })
  modal = openModal({ title: existing ? 'Edit product' : 'Add product', content: form })
}

async function confirmDelete(id) {
  const p = allProducts.find(p => p.id === id)
  if (!p) return
  if (!window.confirm(`Delete “${p.name}”? This cannot be undone.`)) return
  try {
    await Products.remove(id)
    allProducts = await Products.list()
    render()
    showToast({ type: 'success', message: 'Product deleted.' })
  } catch (err) {
    showToast({ type: 'danger', message: err.message })
  }
}
```

(We use the native `window.confirm` here for brevity. Replace with your custom modal `confirm()` from the Module 06 challenge if you built it.)

### 6. Seed some test data

Add to `dashboard.js` right after the auth check, **only during development**:

```js
// Seed some products + categories on first load
if (!localStorage.getItem('bq-seeded')) {
  const { Products, Categories } = await import('./store.js')
  const cat1 = await Categories.create({ name: 'Watches', slug: 'watches' })
  const cat2 = await Categories.create({ name: 'Straps', slug: 'straps' })
  await Products.create({ name: 'Chronos Elite', price: 249900, stock: 12, categoryId: cat1.id, imageUrl: '' })
  await Products.create({ name: 'Leather Band', price: 59900, stock: 40, categoryId: cat2.id, imageUrl: '' })
  localStorage.setItem('bq-seeded', '1')
}
```

This is temporary. Remove it in Module 12 once Firestore seeds itself from the console.

---

## Expected output

- Clicking "Add product" opens the modal. Submitting a valid form adds a card to the grid and shows a success toast.
- Clicking "Edit" opens the modal pre-filled. Saving updates the existing card (not a duplicate).
- Clicking "Delete" asks for confirmation. Accepting removes the card.
- Typing in the search box filters the grid in real time.
- Invalid form input (e.g., empty name, negative price) shows inline errors and does not submit.
- Modal closes on ESC, backdrop click, and the Cancel button. Focus returns to the triggering button.

---

## Common mistakes

- **Mutating the array with `.push` then forgetting to re-render.** Always `render()` after every state change.
- **Using `innerHTML = ...template...`** with user-provided fields. XSS. Use `el()` or `textContent` only.
- **Rebuilding the event listeners on every render.** Set them once on `mountProducts`, use event delegation on the list container, and do **not** re-attach inside `render()`.
- **Forgetting the `min-w-0` on the grid child.** A long product name with no wrap will blow out the column.
- **Passing the `id` through global state instead of `data-id`.** Reading `btn.dataset.id` is local to the event. Global state for "which product is being edited" leads to stale state bugs.

---

## Challenge

1. Add a sort control to the toolbar: Name (A–Z), Price (low→high), Price (high→low), Stock (low→high). Store the current sort in the URL hash: `#/products?sort=price-asc`. Changing the sort should update the URL and render.
2. Make the image preview in the modal live: typing a URL into the Image URL field should render a thumbnail beside the input. If the URL fails to load, show a fallback and do not submit until the user either fixes it or clears the field.
3. Add a "duplicate" action next to Edit and Delete. Clicking it should open the modal pre-filled with the current product's data and no `id`, so submitting creates a copy. Implementing this should take less than 20 lines — if it takes more, you are duplicating logic instead of reusing `openForm`.

Commit: `feat(products): full CRUD with modal form, search, optimistic updates`.
