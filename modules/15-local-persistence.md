# Module 15 — Local Persistence

**Estimated time:** 90 minutes.
**Goal:** the app feels instant on repeat visits by caching Firestore reads in `localStorage`, and remembers the user's UI preferences (last-used view, search text) across sessions. You know when to cache and, more importantly, when not to.

---

## Prerequisites

- Module 12 (Firebase) complete. The app reads and writes Firestore.
- Module 14 (render) complete. The render loop is clean.

---

## Concepts to understand before starting

### A. Three kinds of local state

| Kind            | Example                         | Lifetime           | Storage             |
| --------------- | ------------------------------- | ------------------ | ------------------- |
| Session UI      | Modal open, focused field       | Tab only           | In-memory           |
| User preference | Last-used view, theme           | Across tabs/visits | `localStorage`      |
| Data cache      | Last-known product list         | Across visits      | `localStorage`      |

Do not confuse them. Session UI must never go to `localStorage` — it causes stale state when two tabs are open.

### B. Cache invalidation

"There are only two hard things in computer science: cache invalidation and naming things."

Our rule: the cache is always **stale-while-revalidate**. On mount, you:

1. Read the cache and render immediately.
2. Fire the Firestore fetch.
3. When the fetch returns, overwrite the cache and re-render.

If the network is slow, the user sees the last-known list instantly. If the cache is wrong (rare), the network overwrites it within a second.

### C. What *not* to cache

- Authentication state. Firebase owns this. Do not put the user's UID in `localStorage`.
- Passwords. Ever.
- Private data on shared machines. BQ Store's data is admin-only; on a shared machine, logging out should clear the cache.

### D. `localStorage` API

Synchronous, string-only, ~5MB per origin. Wrap it:

```js
// src/js/storage.js
const prefix = 'bq:'

export function read(key, fallback = null) {
  try {
    const raw = localStorage.getItem(prefix + key)
    return raw == null ? fallback : JSON.parse(raw)
  } catch {
    return fallback
  }
}

export function write(key, value) {
  try {
    localStorage.setItem(prefix + key, JSON.stringify(value))
  } catch {
    // Quota exceeded or private mode. Silently no-op.
  }
}

export function remove(key) {
  localStorage.removeItem(prefix + key)
}

export function clearAll() {
  for (const k of Object.keys(localStorage)) {
    if (k.startsWith(prefix)) localStorage.removeItem(k)
  }
}
```

Wrapping `localStorage` is about error handling and prefixing. Bare `localStorage.setItem` throws in private mode; your wrapper makes that a no-op.

---

## Implementation steps

### 1. Cache the Products and Categories lists

In `products.js`, add:

```js
import { read, write } from './storage.js'

export function mountProducts() {
  // ...existing

  // 1. Hydrate from cache
  const cached = read('products', [])
  if (cached.length) {
    allProducts = cached
    render()
  }

  // 2. Subscribe to live updates (as in Module 14)
  unsubscribe = onSnapshot(query(collection(db, 'products'), orderBy('createdAt', 'desc')), (snap) => {
    allProducts = snap.docs.map(d => ({ id: d.id, ...d.data() }))
    write('products', allProducts)
    render()
  })
}
```

Do the same for categories.

Now: open the app, see products in ~200ms (cache). The live subscription refreshes within a second. On a slow connection, this is the difference between "feels broken" and "feels instant."

### 2. Clear the cache on logout

In `dashboard.js`'s logout handler:

```js
import { clearAll } from './storage.js'

on($('#logout-btn'), 'click', async () => {
  clearAll()
  await logout()
  // onAuthChanged redirects
})
```

This protects against a second admin landing on the same machine and seeing the first admin's data before the live subscription has re-fetched.

### 3. Remember the last-used view

In `dashboard.js`:

```js
import { read, write } from './storage.js'

function routeFromHash() {
  const hashName = location.hash.replace('#/', '').split('/')[0]
  const savedName = read('last-view')
  const name = hashName || savedName || 'products'
  if (!hashName && name !== 'products') history.replaceState(null, '', `#/${name}`)
  showView(name)
  write('last-view', name)
}
```

Hash wins over saved preference — deep links keep working.

### 4. Remember the last search query

In `products.js`:

```js
on(searchEl(), 'input', (e) => {
  query = e.target.value.trim().toLowerCase()
  write('products-search', query)
  render()
})

// On mount:
query = read('products-search', '')
searchEl().value = query
```

If the user was searching "strap" and refreshes, their filter comes back. Small touch, real value.

### 5. Detect offline

Wrap `Products.create`, `update`, `remove` with an offline check:

```js
// src/js/store.js (add near the top)
function assertOnline() {
  if (!navigator.onLine) {
    const e = new Error('You are offline. Changes will not be saved until you reconnect.')
    e.code = 'offline'
    throw e
  }
}
```

Call `assertOnline()` at the start of each write. Catch the error in the UI and show a toast.

A fancier version of this would queue writes and flush on reconnect. Out of scope for BQ Store — show the limitation to the user and let them retry.

### 6. Versioning the cache

If you change the data shape (add a field, rename a field), old cached entries may not match. Include a version key:

```js
// src/js/storage.js
const VERSION = 1

export function read(key, fallback = null) {
  const entry = safeParse(localStorage.getItem(prefix + key))
  if (!entry || entry.v !== VERSION) return fallback
  return entry.d
}

export function write(key, value) {
  try { localStorage.setItem(prefix + key, JSON.stringify({ v: VERSION, d: value })) } catch {}
}
```

When you bump the schema, bump `VERSION`. The old cache silently becomes invalid, no migration headaches.

---

## Expected output

- First load: products appear from Firestore. Cached in localStorage.
- Second load (same session): products appear from cache in <100ms, then refresh from Firestore within 1s.
- Logging out wipes all cached BQ data.
- Opening the dashboard offline shows the last-known list. Attempting to write shows a toast explaining the offline state.
- Refreshing while on Categories keeps you on Categories. Deep links override the saved preference.

---

## Common mistakes

- **Storing auth tokens in localStorage.** Firebase handles token storage. Do not roll your own.
- **Returning cache indefinitely.** Every cache read must be followed by a network read in the background.
- **Writing every keystroke of the search to localStorage at 60fps.** Debounce writes if they are frequent (`setTimeout(..., 300)` around the write).
- **Forgetting private mode.** Safari's private mode throws on `localStorage.setItem`. Your wrapper must swallow the error.
- **Not clearing on logout.** Second admin sees first admin's cache. Privacy leak.

---

## Challenge

1. Add a "sync status" pill in the topbar: green dot + "Synced" when online and subscription is live; amber + "Offline — showing cached data" when offline. Use `online`/`offline` events.
2. Write a small "export data" button in the user menu that dumps all products and categories as JSON to a downloaded file. Useful for manual backups during dev. Do not log it anywhere.
3. Replace `localStorage` with `IndexedDB` for the products cache. This is a stretch — the API is uglier but supports much larger payloads. Wrap it behind the same `read/write/remove/clearAll` signatures so nothing else changes.

Commit: `feat(persist): stale-while-revalidate cache, UI preferences, offline guard`.
