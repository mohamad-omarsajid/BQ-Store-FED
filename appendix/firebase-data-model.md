# Firebase Data Model Reference

BQ Store uses two Firestore collections and Firebase Authentication. This document is the canonical reference for every field, every type, and every rule.

---

## Collections

### `categories/{categoryId}`

A single category that groups products.

| Field     | Type        | Required | Notes                                             |
| --------- | ----------- | -------- | ------------------------------------------------- |
| name      | string      | yes      | Human-readable. Uniqueness enforced in the UI.    |
| slug      | string      | yes      | URL-safe. `^[a-z0-9]+(?:-[a-z0-9]+)*$`. Unique.   |
| createdAt | timestamp   | yes      | Set via `serverTimestamp()`. Never client clocks. |

Document IDs are auto-generated via `addDoc()`. Do not store the ID inside the document body.

### `products/{productId}`

A single product in the catalog.

| Field       | Type          | Required | Notes                                                            |
| ----------- | ------------- | -------- | ---------------------------------------------------------------- |
| name        | string        | yes      | Max 100 chars.                                                   |
| description | string        | no       | Max 1000 chars.                                                  |
| price       | number (int)  | yes      | In paisa (1 INR = 100 paisa). Always integer, always ≥ 0.        |
| stock       | number (int)  | yes      | ≥ 0.                                                             |
| imageUrl    | string (URL)  | no       | External URL, `https://…`. Empty string allowed.                 |
| categoryId  | string \| null| no       | ID from `categories/`. `null` means uncategorized.               |
| createdAt   | timestamp     | yes      | `serverTimestamp()`.                                             |

**Why `categoryId` is a reference, not a denormalized copy of the name:** so that renaming a category does not require a batch update of every product.

**Why `price` is an integer in paisa:** floating-point arithmetic produces `0.1 + 0.2 = 0.30000000000000004`. Currency in a decimal float is a bug waiting to happen. Store the smallest unit, format at display time.

---

## Authentication

Only one auth method is enabled: **Email/Password**.

Admin users are created manually in the Firebase Console. There is no public sign-up form in the BQ Store UI.

### User identity

After sign-in, Firebase exposes:

```js
auth.currentUser
// => { uid: '...', email: 'admin@bqstore.com', ... }
```

`uid` is the stable identifier. Do not use `email` to identify a user in rules — emails can change.

---

## Firestore security rules

The full contents of `firestore.rules`:

```js
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {

    match /categories/{id} {
      allow read, write: if request.auth != null;
    }

    match /products/{id} {
      allow read, write: if request.auth != null;
    }

    match /{document=**} {
      allow read, write: if false;
    }
  }
}
```

### Why this is enough for BQ Store

- Only authenticated users can read or write.
- The only authenticated users are the admins you create in the console.
- Everything else is denied by default.

### How to tighten further (out of course scope)

If you later add more roles, prefer **custom claims** over database lookups:

```js
// In a cloud function (not this course):
admin.auth().setCustomUserClaims(uid, { role: 'editor' })

// Then in rules:
match /products/{id} {
  allow read: if request.auth != null;
  allow write: if request.auth.token.role in ['admin', 'editor'];
}
```

Avoid writing rules that read other documents to authorize the current one — those reads count against your quota and slow every request.

---

## Indexes

No composite indexes are needed for BQ Store. The queries used are:

- `collection('products').orderBy('createdAt', 'desc')` — single-field, uses default index.
- `collection('categories').orderBy('createdAt', 'desc')` — same.

If you extend with `where('categoryId', '==', x).orderBy('createdAt')`, Firestore will throw with a direct link to create the matching composite index. Click the link; do not invent indexes manually.

---

## Naming conventions

- **Collections**: plural, lowercase, kebab-case if compound. `products`, `order-items`.
- **Document IDs**: auto-generated unless you need determinism.
- **Fields**: camelCase. `categoryId`, `createdAt`, `imageUrl`.
- **Boolean fields**: prefix with `is`, `has`, or `should`. `isActive`, `hasStock`.
- **Timestamps**: suffix with `At`. `createdAt`, `updatedAt`.

---

## What is NOT in this data model

- No `users/` collection. Auth's own user table is the source of truth.
- No `orders/`, `cart/`, `checkout/`. BQ Store has no storefront.
- No subcollections. Flat is simpler and enough.
- No denormalized joins. Reads are small; we resolve `categoryId → name` on the client.

If you find yourself adding any of the above, you are outside the course scope. Finish the course first.
