# Module 11 — Category CRUD (with referential integrity)

**Estimated time:** 3–4 hours.
**Goal:** the Categories view supports full CRUD against the same in-memory store, a category cannot be deleted while products depend on it, and the Products view reflects category renames automatically.

---

## Prerequisites

- Module 10 complete. Products CRUD works.
- You understand the `Products`/`Categories` store API in `store.js`.

---

## Concepts to understand before starting

### A. Referential integrity from the UI

Products reference categories by `categoryId`. If a category is deleted, products pointing at it become orphans ("Uncategorized"). You have three possible rules:

1. **Forbid delete while in use** (safest; we use this for BQ Store).
2. **Cascade delete** (delete all products in that category — destructive; requires confirmation).
3. **Set null on delete** (products get `categoryId: null`).

Rule 1 is what the `store.js` Categories.remove already throws for. The UI must show that error clearly and offer the user a way to see which products block the delete.

### B. Why categories go in a table, not cards

Categories are data, not merchandise. A table is:

- More scannable (aligned columns).
- Denser (more rows visible).
- Easier to sort and filter.
- Semantically correct (`<table>` rows have real accessibility semantics).

### C. Slug generation

A slug is the URL-safe version of a name: "Men's Watches" → `mens-watches`. Slugs are used in real ecommerce to build SEO-friendly URLs. In BQ Store we store the slug even though we never route by it — it is practice for real systems and gives you a second field to validate for uniqueness.

Generate the slug automatically from the name, but let the user override it.

### D. Unique constraints in the UI

Firestore does not enforce uniqueness for arbitrary fields; you must check before writing. Check for:

- Duplicate `slug` across categories.
- Duplicate `name` across categories (case-insensitive).

If found, block the submit and show an inline error.

---

## Implementation steps

### 1. Build the category form

Create `src/js/category-form.js`:

```js
// src/js/category-form.js
import { el } from './ui.js'
import { Categories } from './store.js'

export async function categoryForm({ initial = {}, onSubmit }) {
  const form = el('form', { class: 'space-y-4', novalidate: true })
  const existing = await Categories.list()

  const nameInput = el('input', { id: 'c-name', name: 'name', required: true, class: 'input', value: initial.name ?? '' })
  const slugInput = el('input', { id: 'c-slug', name: 'slug', required: true, class: 'input', value: initial.slug ?? '' })

  let slugTouched = !!initial.slug
  nameInput.addEventListener('input', () => {
    if (!slugTouched) slugInput.value = toSlug(nameInput.value)
  })
  slugInput.addEventListener('input', () => { slugTouched = true })

  const field = (label, input, errorId) => el('div', {},
    el('label', { for: input.id, class: 'block text-xs font-medium uppercase tracking-wide text-text-muted mb-1.5' }, label),
    input,
    el('p', { id: errorId, class: 'mt-1.5 text-xs text-danger', hidden: true })
  )

  form.append(
    field('Name', nameInput, 'e-c-name'),
    field('Slug', slugInput, 'e-c-slug'),
    el('div', { class: 'flex justify-end gap-2 pt-2' },
      el('button', { type: 'button', class: 'btn-secondary', dataset: { action: 'cancel' } }, 'Cancel'),
      el('button', { type: 'submit', class: 'btn-primary' }, initial.id ? 'Save changes' : 'Add category')
    )
  )

  form.addEventListener('submit', async (e) => {
    e.preventDefault()
    const fd = new FormData(form)
    const data = {
      name: String(fd.get('name') ?? '').trim(),
      slug: String(fd.get('slug') ?? '').trim()
    }
    const errors = validate(data, existing, initial.id)
    paintErrors(form, errors)
    if (Object.keys(errors).length) return
    await onSubmit(data)
  })

  form.addEventListener('click', (e) => {
    if (e.target.dataset.action === 'cancel') onSubmit(null)
  })

  return form
}

function validate(data, existing, selfId) {
  const errors = {}
  if (!data.name) errors.name = 'Name is required.'
  if (!data.slug) errors.slug = 'Slug is required.'
  else if (!/^[a-z0-9]+(?:-[a-z0-9]+)*$/.test(data.slug)) {
    errors.slug = 'Slug may only contain lowercase letters, numbers, and hyphens.'
  } else if (existing.some(c => c.id !== selfId && c.slug === data.slug)) {
    errors.slug = 'A category with this slug already exists.'
  }
  if (data.name && existing.some(c => c.id !== selfId && c.name.toLowerCase() === data.name.toLowerCase())) {
    errors.name = 'A category with this name already exists.'
  }
  return errors
}

function paintErrors(form, errors) {
  const map = { name: 'e-c-name', slug: 'e-c-slug' }
  for (const [key, id] of Object.entries(map)) {
    const err = form.querySelector('#' + id)
    if (errors[key]) { err.textContent = errors[key]; err.hidden = false }
    else { err.textContent = ''; err.hidden = true }
  }
  const first = Object.keys(errors)[0]
  if (first) form.querySelector(`[name="${first}"]`)?.focus()
}

function toSlug(s) {
  return String(s).toLowerCase().trim().replace(/[^a-z0-9]+/g, '-').replace(/^-+|-+$/g, '')
}
```

Notice the uniqueness check reads from the in-memory store. In Module 12 you will switch `existing = await Categories.list()` to a live Firestore query. The uniqueness logic stays.

### 2. Wire the Categories view

Replace your placeholder `categories.js`:

```js
// src/js/categories.js
import { $, el, on, showToast } from './ui.js'
import { Categories, Products } from './store.js'
import { openModal } from './modal.js'
import { categoryForm } from './category-form.js'

const tbody = () => $('#categories-list')
let allCategories = []
let productsByCat = new Map()
let listenersAttached = false

export async function mountCategories() {
  allCategories = await Categories.list()
  productsByCat = await countProductsPerCategory()

  if (!listenersAttached) {
    on($('#add-category-btn'), 'click', () => openForm())

    on(tbody(), 'click', (e) => {
      const btn = e.target.closest('[data-action]')
      if (!btn) return
      const id = btn.dataset.id
      if (btn.dataset.action === 'edit') openForm(id)
      if (btn.dataset.action === 'delete') confirmDelete(id)
    })

    listenersAttached = true
  }

  render()
}

async function countProductsPerCategory() {
  const products = await Products.list()
  const map = new Map()
  for (const p of products) {
    if (!p.categoryId) continue
    map.set(p.categoryId, (map.get(p.categoryId) ?? 0) + 1)
  }
  return map
}

function render() {
  const target = tbody()
  target.innerHTML = ''
  if (allCategories.length === 0) {
    target.append(el('tr', {},
      el('td', { colspan: 4, class: 'px-4 py-8 text-center text-sm text-text-muted' },
        'No categories yet. Click "Add category" to create one.')))
    return
  }
  for (const c of allCategories) target.append(row(c))
}

function row(c) {
  const count = productsByCat.get(c.id) ?? 0
  return el('tr', { class: 'border-b border-border last:border-0 hover:bg-surface/40' },
    el('td', { class: 'px-4 py-3 font-medium' }, c.name),
    el('td', { class: 'px-4 py-3 text-text-muted' }, c.slug),
    el('td', { class: 'px-4 py-3 text-text-muted' }, String(count)),
    el('td', { class: 'px-4 py-3' },
      el('div', { class: 'flex gap-1' },
        el('button', { type: 'button', class: 'px-2 py-1 text-xs rounded-sm hover:bg-surface', dataset: { action: 'edit', id: c.id } }, 'Edit'),
        el('button', { type: 'button', class: 'px-2 py-1 text-xs text-danger rounded-sm hover:bg-danger-soft', dataset: { action: 'delete', id: c.id } }, 'Delete')
      )
    )
  )
}

async function openForm(id) {
  const existing = id ? allCategories.find(c => c.id === id) : undefined
  let modal
  const form = await categoryForm({
    initial: existing ?? {},
    onSubmit: async (data) => {
      if (data == null) { modal?.close(); return }
      try {
        if (existing) await Categories.update(existing.id, data)
        else await Categories.create(data)
        allCategories = await Categories.list()
        productsByCat = await countProductsPerCategory()
        render()
        notifyProductsViewOfCategoryChange()
        modal?.close()
        showToast({ type: 'success', message: existing ? 'Category updated.' : 'Category added.' })
      } catch (err) {
        showToast({ type: 'danger', message: err.message })
      }
    }
  })
  modal = openModal({ title: existing ? 'Edit category' : 'Add category', content: form })
}

async function confirmDelete(id) {
  const c = allCategories.find(c => c.id === id)
  if (!c) return
  const count = productsByCat.get(id) ?? 0
  if (count > 0) {
    showToast({ type: 'danger', message: `Cannot delete "${c.name}" — ${count} product(s) depend on it.` })
    return
  }
  if (!window.confirm(`Delete "${c.name}"? This cannot be undone.`)) return
  try {
    await Categories.remove(id)
    allCategories = await Categories.list()
    productsByCat = await countProductsPerCategory()
    render()
    showToast({ type: 'success', message: 'Category deleted.' })
  } catch (err) {
    showToast({ type: 'danger', message: err.message })
  }
}

function notifyProductsViewOfCategoryChange() {
  // Simple event bus so Products.js can re-read categories on change
  window.dispatchEvent(new CustomEvent('bq:categories-changed'))
}
```

### 3. Make Products listen for category changes

In `products.js`, add:

```js
import { $, $$, el, on, showToast, formatPrice } from './ui.js'
// ...

export async function mountProducts() {
  // ...existing
  on(window, 'bq:categories-changed', async () => {
    const { Categories } = await import('./store.js')
    allCategories = await Categories.list()
    render()
  })
}
```

Result: rename a category, and every product card showing that category's name updates immediately.

### 4. Defensive rendering

If a product's `categoryId` points at a deleted category (possible if data comes from an external source), the UI must show "Uncategorized" rather than `undefined`. You already handle this in the `card()` factory:

```js
const catName = allCategories.find(c => c.id === p.categoryId)?.name ?? 'Uncategorized'
```

The `??` operator is deliberate. `||` would misinterpret a valid empty string. Always prefer `??` for nullish fallbacks.

---

## Expected output

- Adding a category inserts a new row. Editing updates in place. Deleting removes the row.
- Trying to delete a category that has products attached shows a toast and does not delete.
- Renaming a category immediately updates every product card's displayed category name.
- Duplicate names or slugs are blocked at submit with inline errors.
- Typing a name auto-fills the slug; editing the slug manually stops the auto-fill.

---

## Common mistakes

- **Cascading delete silently.** If you let users delete a category that has products, and you silently orphan the products, the user will be confused when products lose their categories. Block the delete; tell them why.
- **Case-sensitive uniqueness.** "Watches" and "watches" must be treated as duplicates.
- **Forgetting to re-read categories in Products after a rename.** Without the event, the Products view shows stale names until a full reload.
- **Using the slug as the id.** A user can change the slug; the id must be immutable. Keep them separate.

---

## Challenge

1. Add a "Merge into..." option for categories. When you delete a category that has products, instead of blocking, offer a select: "Move N products to another category before deleting." Implement this as a second modal step. Make sure the user can cancel and lose no data.
2. Show each category's created date in a new column. Format as a relative string ("2 days ago"). Write the formatter yourself; do not install a library.
3. Add keyboard navigation: arrow keys move between rows, Enter opens the edit modal, Delete key triggers the delete flow. Do it without breaking mouse interaction.

Commit: `feat(categories): CRUD, uniqueness checks, referential integrity`.
