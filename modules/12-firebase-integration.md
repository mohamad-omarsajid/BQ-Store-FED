# Module 12 — Firebase Integration

**Estimated time:** 4–6 hours.
**Goal:** replace the in-memory store with real Firebase Auth and Firestore without touching any UI code. Login authenticates a real user. Products and Categories read from and write to Firestore. Security rules block anonymous access.

---

## Prerequisites

- Modules 06, 10, 11 complete.
- Your `store.js` owns all data access. Your UI never imports Firebase directly.
- Firebase project created in Module 00, with Email/Password auth enabled and Firestore created.

---

## Concepts to understand before starting

### A. Why this works

Every UI file in Modules 10 and 11 calls `Products.list()`, `Products.create()`, etc. None of them know whether the data is local or in the cloud. That is the point: we **swap the implementation** of `store.js` (and add a new `auth.js`), and the UI works unchanged.

This is not a coincidence. It is the reason you kept the store layer separate in the first place.

### B. Firebase config in the browser

Firebase's web SDK ships config values as public JavaScript. Anyone viewing your page can read them. **This is safe** because Firebase identifies the project, not the user. Security is enforced by:

1. **Firebase Auth** — only signed-in users get a token.
2. **Firestore rules** — server-side rules decide what the holder of that token can read or write.

So leaking the config object does not compromise your data. Leaking a user's password does.

### C. ESM imports from Firebase

Firebase v9+ is modular. You import only what you need:

```js
import { initializeApp } from 'https://www.gstatic.com/firebasejs/10.12.0/firebase-app.js'
import { getAuth, signInWithEmailAndPassword, onAuthStateChanged, signOut }
  from 'https://www.gstatic.com/firebasejs/10.12.0/firebase-auth.js'
import { getFirestore, collection, doc, getDoc, getDocs, setDoc, addDoc, deleteDoc, serverTimestamp, query, orderBy }
  from 'https://www.gstatic.com/firebasejs/10.12.0/firebase-firestore.js'
```

Import URLs target a pinned version (`10.12.0`) so your code does not break when Firebase ships a new one. Do not use `latest` in URLs.

### D. Async state on page load

`onAuthStateChanged` fires once after Firebase determines the user's auth state. Until it fires, you don't know if the user is logged in or not. Do not redirect to login immediately — show a loading state, then decide.

### E. Firestore data model (restated)

```text
/categories/{categoryId} = { name, slug, createdAt }
/products/{productId}    = { name, description, price, stock, imageUrl, categoryId, createdAt }
```

Collections are plural. Document IDs are auto-generated via `addDoc()` unless you need a deterministic ID.

---

## Implementation steps

### 1. Create Firebase config module

Create `src/js/config.js`:

```js
// src/js/config.js
import { initializeApp } from 'https://www.gstatic.com/firebasejs/10.12.0/firebase-app.js'
import { getAuth } from 'https://www.gstatic.com/firebasejs/10.12.0/firebase-auth.js'
import { getFirestore } from 'https://www.gstatic.com/firebasejs/10.12.0/firebase-firestore.js'

// These values come from Firebase Console → Project settings → General → Your apps.
// They are public; security is enforced by Firestore rules, not secrecy.
const firebaseConfig = {
  apiKey: 'PASTE-YOUR-API-KEY-HERE',
  authDomain: 'your-project.firebaseapp.com',
  projectId: 'your-project',
  storageBucket: 'your-project.appspot.com',
  messagingSenderId: '1234567890',
  appId: '1:1234567890:web:abc123'
}

const app = initializeApp(firebaseConfig)
export const auth = getAuth(app)
export const db = getFirestore(app)
```

**Security reminder:** do not commit real keys if your repo will be public **and** you did not deploy Firestore rules. Deploy rules first, then it is safe.

### 2. Replace `auth.js`

Create `src/js/auth.js`:

```js
// src/js/auth.js
import { auth } from './config.js'
import { signInWithEmailAndPassword, onAuthStateChanged, signOut }
  from 'https://www.gstatic.com/firebasejs/10.12.0/firebase-auth.js'

export async function login(email, password) {
  try {
    const credential = await signInWithEmailAndPassword(auth, email, password)
    return { user: credential.user }
  } catch (error) {
    throw mapAuthError(error)
  }
}

export async function logout() {
  await signOut(auth)
}

export function onAuthChanged(callback) {
  return onAuthStateChanged(auth, callback)
}

function mapAuthError(error) {
  const map = {
    'auth/invalid-credential': 'Invalid email or password.',
    'auth/user-disabled': 'This account has been disabled.',
    'auth/too-many-requests': 'Too many attempts. Try again later.',
    'auth/network-request-failed': 'Network error. Check your connection.'
  }
  const msg = map[error.code] ?? 'Sign-in failed. Try again.'
  const e = new Error(msg)
  e.code = error.code
  return e
}
```

### 3. Wire login page to real auth

Edit `src/js/main.js`. Replace the `mockLogin` import and usage:

```js
import { login } from './auth.js'
// ...remove mockLogin...

// Inside the submit handler, replace:
//   await mockLogin(email, password)
// with:
//   await login(email, password)
```

Remove the `localStorage.setItem('bq-mock-user', ...)` line — we now rely on Firebase's own session.

### 4. Replace `store.js` with Firestore

Create a new `src/js/store.js` (delete the old in-memory version):

```js
// src/js/store.js
import { db } from './config.js'
import {
  collection, doc, getDoc, getDocs, addDoc, setDoc, updateDoc, deleteDoc, query, orderBy, serverTimestamp
} from 'https://www.gstatic.com/firebasejs/10.12.0/firebase-firestore.js'

const productsCol = collection(db, 'products')
const categoriesCol = collection(db, 'categories')

export const Products = {
  list: async () => {
    const snap = await getDocs(query(productsCol, orderBy('createdAt', 'desc')))
    return snap.docs.map(d => ({ id: d.id, ...d.data() }))
  },
  create: async (input) => {
    const ref = await addDoc(productsCol, { ...input, createdAt: serverTimestamp() })
    return { id: ref.id, ...input }
  },
  update: async (id, patch) => {
    await updateDoc(doc(db, 'products', id), patch)
    const snap = await getDoc(doc(db, 'products', id))
    return { id, ...snap.data() }
  },
  remove: async (id) => {
    await deleteDoc(doc(db, 'products', id))
  }
}

export const Categories = {
  list: async () => {
    const snap = await getDocs(query(categoriesCol, orderBy('createdAt', 'desc')))
    return snap.docs.map(d => ({ id: d.id, ...d.data() }))
  },
  create: async (input) => {
    const ref = await addDoc(categoriesCol, { ...input, createdAt: serverTimestamp() })
    return { id: ref.id, ...input }
  },
  update: async (id, patch) => {
    await updateDoc(doc(db, 'categories', id), patch)
    const snap = await getDoc(doc(db, 'categories', id))
    return { id, ...snap.data() }
  },
  remove: async (id) => {
    // Referential integrity check
    const products = await Products.list()
    const usedBy = products.filter(p => p.categoryId === id)
    if (usedBy.length) {
      const e = new Error(`Cannot delete: ${usedBy.length} product(s) use this category.`)
      e.code = 'category-in-use'
      throw e
    }
    await deleteDoc(doc(db, 'categories', id))
  }
}
```

**Important:** the function names and signatures are identical to the in-memory version. Your UI code does not change. If you find yourself editing `products.js`, stop — you are leaking Firebase concepts into the UI.

### 5. Replace the auth gate in dashboard.js

Replace the `localStorage` mock gate with Firebase:

```js
// src/js/dashboard.js (top)
import { onAuthChanged, logout } from './auth.js'
import { $, $$, on, showToast } from './ui.js'

// Show a neutral loading state while Firebase determines auth.
const shell = document.body
shell.classList.add('auth-loading')

const unsubscribe = onAuthChanged((user) => {
  if (!user) {
    window.location.replace('/index.html')
    return
  }
  $('#user-email').textContent = user.email
  shell.classList.remove('auth-loading')
  initAfterAuth()
})

function initAfterAuth() {
  // existing view router setup from Module 09 moves into this function
}

// Logout button
on($('#logout-btn'), 'click', async () => {
  await logout()
  showToast({ type: 'neutral', message: 'Signed out.' })
  // onAuthChanged will redirect.
})
```

Add a matching style rule:

```css
/* In your Tailwind CSS file or via @layer utilities */
.auth-loading .app-shell { opacity: 0.4; pointer-events: none; }
```

Remove the seed block from Module 10 — data now lives in Firestore, seeded via the Firebase console or via a one-off admin script.

### 6. Deploy Firestore security rules

Create `firestore.rules` at the project root:

```js
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {

    // Authenticated users can read/write categories and products.
    // This is sufficient for BQ Store because there is only an admin user.
    match /categories/{id} {
      allow read, write: if request.auth != null;
    }
    match /products/{id} {
      allow read, write: if request.auth != null;
    }

    // Default deny everything else
    match /{document=**} {
      allow read, write: if false;
    }
  }
}
```

Why this shape:

- No anonymous access. If the user is not signed in, every read and write is rejected.
- No role checks. BQ Store has exactly one admin user — the one you create in the Firebase console. If you extended this to multi-user, you would check `request.auth.token.admin == true` (a custom claim) or look up `/users/{uid}` for a role.
- The default deny at the bottom protects collections you may accidentally add later.

Deploy the rules via the Firebase console:

1. Firebase Console → Firestore Database → **Rules** tab.
2. Paste the contents of `firestore.rules`.
3. Click **Publish**.

(Module 16 covers deploying rules from the command line via the Firebase CLI.)

### 7. Create the admin user

In Firebase Console → **Authentication → Users → Add user**. Email and password of your choice. This is the only account that can sign in — the client does not expose a sign-up form.

### 8. Test end-to-end

- Sign out of your account (open Firebase Auth tab in the console and clear any existing session, or just open an incognito window).
- Open `index.html` via Live Server.
- Sign in with the user you created.
- You should land on the dashboard. Products list should be empty initially.
- Create a category. Create a product in that category.
- Refresh the page. Sign in again. Data is still there.
- Open the Firebase Console → Firestore. You should see your documents.

---

## Expected output

- Login uses Firebase Auth. Wrong credentials show the mapped error.
- Logging in lands on the dashboard. Refreshing while signed in keeps you on the dashboard.
- Products and Categories CRUD round-trips through Firestore. Data persists across refreshes.
- Opening the dashboard while signed out redirects to `/index.html`.
- Firebase Console shows `products` and `categories` collections with your documents.
- Running the login page from an incognito window without credentials cannot read Firestore (verify with DevTools: network calls fail with 403).

---

## Common mistakes

- **Copy-pasting the config but keeping the placeholder strings.** You will see a cryptic error like `Invalid API key`. Double-check every value.
- **Forgetting to enable Email/Password in the Auth console.** Login will fail with `auth/operation-not-allowed`.
- **Publishing rules that allow anyone to read.** The default Firebase template "allow read, write: if true" is live for **30 days** when you create the DB. Replace it before storing anything sensitive.
- **Putting Firebase calls directly in UI code.** Resist this. Route everything through `store.js` and `auth.js` so a future change stays local.
- **Assuming `orderBy` without a matching index.** Our queries use single fields (`createdAt`) and do not need a composite index. If you later add `where('categoryId', '==', x).orderBy('createdAt')`, Firestore will throw an error with a direct link to create the missing index. Follow the link.

---

## Challenge

1. Add `onSnapshot` to Products so the grid updates in real time when another browser tab writes. Hint: `onSnapshot(query(productsCol, orderBy('createdAt', 'desc')), (snap) => {...})`. Remove the one-shot `list()` from mount.
2. Write a minimal Node script (you can use a tiny `package.json` for this one task) that seeds 10 sample products using the Firebase Admin SDK. Do not include it in the build. Store it in `scripts/seed.js` and document how to run it in `README.md`.
3. Extend the Firestore rules: allow *reads* to anonymous users (in case you later add a public storefront), but keep *writes* admin-only. Verify: from an incognito window without login, `Products.list()` should work; `Products.create()` should fail.

Commit: `feat(firebase): replace mock store with Firestore, enforce auth in rules`.
