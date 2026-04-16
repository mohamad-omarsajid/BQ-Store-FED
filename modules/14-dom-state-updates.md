# Module 14 — DOM State Updates

**Estimated time:** 2–3 hours.
**Goal:** your rendering logic is predictable and cheap. One render function per view, re-runs whenever state changes, never leaks stale DOM. By the end of this module you understand exactly why frameworks exist — and why for two views, you do not need one.

---

## Prerequisites

- Modules 10–13 complete. CRUD works. Validation is centralized.

---

## Concepts to understand before starting

### A. The render loop

Every view has the same shape:

```text
state (JS data)  ──►  render(state) ──► DOM
      ▲                                  │
      └────── events update state ◄──────┘
```

This is the same model React uses. You implement it by hand with three rules:

1. **Read** state at the top of `render()`. Never read the DOM to make decisions.
2. **Replace** what is cheap to replace. **Patch** what is expensive.
3. **Re-render** by calling `render()` after any state mutation. Do not update individual DOM nodes outside `render()`.

### B. Replace vs. patch

"Replace" means: clear the container's children, create new ones from state. This is what your CRUD code does today. It is fine for lists of up to hundreds of items.

"Patch" means: look at what exists in the DOM, diff it against state, add/update/remove only what changed. This is what React and Vue do for you. It matters when:

- The list has thousands of items.
- The list has children with focus, scroll position, or input state that would be destroyed on replace.

BQ Store's products and categories are short lists with read-only rows — replace is fine.

### C. The focus problem

Replace kills focus. If a user clicks "Edit" while filtering the product list and the list re-renders for any reason (a category rename event, say), the card they clicked is gone. A modal that was opened from the card might keep working, but tab order is jumbled.

Solutions:

1. **Preserve focus intent** — store the focused element's `data-id` and `data-action` before replace, find the matching node after, refocus.
2. **Don't replace while a modal is open** — modals are outside the list, so this is naturally safe. If the user is interacting with a list row, freeze re-renders during that interaction.

We use (2) because (1) is overkill for our scale.

### D. Derived state

Some UI depends on combinations of state:

- "Are there products that use this category?" is computed from `products` and `categoryId`.
- "How many products match the current search?" is computed from `products` and `query`.

Compute these on demand, in `render()`. Do not store them in a variable and forget to update them.

### E. Event sources

Three event kinds update state:

1. **User input** (click, input, submit) — direct.
2. **Network completion** (Firestore write returned) — `await` finishes, you re-read the list.
3. **Cross-view broadcasts** (category rename) — a `CustomEvent` on `window`.

Each source should lead to exactly one state update and one `render()`.

---

## Implementation steps

### 1. Audit your render functions

Open `products.js` and `categories.js`. For each:

- Confirm `render()` reads `allProducts`/`allCategories`/`query` at the top.
- Confirm `render()` never reads the DOM. (No `listEl.children[0].textContent`.)
- Confirm every state mutation is followed by `render()`.

If you find a pattern like:

```js
const card = listEl.querySelector(`[data-id="${id}"]`)
card.querySelector('h3').textContent = patch.name
```

replace it with:

```js
allProducts = allProducts.map(p => p.id === id ? { ...p, ...patch } : p)
render()
```

The DOM is a derivation of state, not the other way around.

### 2. Add an `onSnapshot` subscription for Products

Replace the one-shot `Products.list()` in `mountProducts()` with a live subscription from Firestore:

```js
// src/js/products.js
import { db } from './config.js'
import {
  collection, query, orderBy, onSnapshot
} from 'https://www.gstatic.com/firebasejs/10.12.0/firebase-firestore.js'

let unsubscribe = null

export function mountProducts() {
  // ...existing listeners...
  allCategories = /* ...load once... */
  if (unsubscribe) unsubscribe()
  const q = query(collection(db, 'products'), orderBy('createdAt', 'desc'))
  unsubscribe = onSnapshot(q, (snap) => {
    allProducts = snap.docs.map(d => ({ id: d.id, ...d.data() }))
    render()
  })
}
```

Now the grid updates in real time when any other client (another tab, a teammate) writes. This is a small code change that yields a big UX win.

### 3. Freeze renders during modal interaction

Add a module-level flag:

```js
let frozen = false

export function freezeRenders() { frozen = true }
export function unfreezeRenders() { frozen = false; render() }

function render() {
  if (frozen) return
  // ...existing render
}
```

Call `freezeRenders()` when a modal opens; `unfreezeRenders()` when it closes. Update `modal.js` to expose hooks:

```js
// modal.js
export function openModal({ title, content, onClose, onOpen }) {
  onOpen?.()
  // ... existing ...
  const close = () => {
    // ... existing ...
    onClose?.()
  }
}
```

And in `products.js`:

```js
modal = openModal({
  title, content: form,
  onOpen: freezeRenders,
  onClose: unfreezeRenders
})
```

### 4. Use an event bus for cross-view updates

You already dispatched `bq:categories-changed`. Formalize it in `ui.js`:

```js
// src/js/ui.js (append)
export const bus = {
  emit(name, detail) { window.dispatchEvent(new CustomEvent(`bq:${name}`, { detail })) },
  on(name, handler) {
    const fn = (e) => handler(e.detail)
    window.addEventListener(`bq:${name}`, fn)
    return () => window.removeEventListener(`bq:${name}`, fn)
  }
}
```

Use:

```js
// categories.js
bus.emit('categories-changed')

// products.js
bus.on('categories-changed', async () => {
  allCategories = await Categories.list()
  render()
})
```

This replaces ad-hoc `window.addEventListener('bq:categories-changed', ...)` calls scattered across files.

### 5. Render an optimistic new item, reconcile on snapshot

When creating a product, the Firestore write returns after a network round-trip. If you only re-render after `snapshot` arrives, the UI feels slow. Add the new item to `allProducts` immediately with a temporary id, then let the snapshot replace it:

```js
// Inside openForm → onSubmit for create:
const tempId = 'temp_' + Date.now()
allProducts = [{ id: tempId, ...data, __optimistic: true }, ...allProducts]
render()

try {
  await Products.create(data)
  // onSnapshot will reconcile; remove the optimistic entry defensively
} catch (err) {
  allProducts = allProducts.filter(p => p.id !== tempId)
  render()
  throw err
}
```

In `card()`, add:

```js
if (p.__optimistic) cardEl.classList.add('opacity-60')
```

so the user sees the pending state.

### 6. Memoize expensive derivations

If `filtered` is computed from `allProducts` and `query`, and `render()` runs on every keystroke, that is fine for our sizes. But if your list is huge, cache it:

```js
let _filteredCache = { query: null, result: [] }
function filteredProducts() {
  if (_filteredCache.query === query) return _filteredCache.result
  const r = query ? allProducts.filter(p => p.name.toLowerCase().includes(query)) : allProducts
  _filteredCache = { query, result: r }
  return r
}
```

Only do this when the profiler says it matters. Premature memoization makes bugs, not performance.

---

## Expected output

- Opening two tabs side by side: adding a product in tab A makes it appear in tab B within seconds.
- Clicking "Add product" shows the new card immediately (optimistic), at 60% opacity, then snaps to full opacity when Firestore confirms.
- Editing a product and hitting Save closes the modal and the card updates in place without a full-list flash.
- Typing into the search box re-renders smoothly. No lag at 100 products.

---

## Common mistakes

- **Holding two sources of truth.** `allProducts` and the DOM both think they are the truth. The DOM is derived. Never treat it as state.
- **Updating DOM from event handlers.** A click handler should update `allProducts` and call `render()`. Nothing else.
- **Forgetting to unsubscribe.** `onSnapshot` returns an unsub function. If the user logs out, call it. Otherwise you leak listeners.
- **Overusing optimistic updates.** Only use them for clearly reversible operations (create, delete). Don't optimistically rename a product when the server might reject the rename.

---

## Challenge

1. Measure your render time. Wrap `render()` with `performance.mark` + `performance.measure` and log to console. Seed the list with 500 products and see how long it takes. If render > 16ms, your UI will feel janky on slow devices.
2. Implement **keyed re-use**: instead of wiping `listEl.innerHTML = ''` on every render, diff by `id` — add new cards, remove missing ones, leave unchanged cards alone. Measure again. You should see 5–10× faster re-renders.
3. Add a small undo bar: when a delete succeeds, show a toast with an "Undo" button that re-creates the deleted item from the snapshot the UI had before delete. 10-second window. Clicking undo calls `Products.create()` with the captured data.

Commit: `feat(render): onSnapshot, freeze-on-modal, optimistic updates`.
