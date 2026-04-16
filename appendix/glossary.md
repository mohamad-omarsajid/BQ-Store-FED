# Glossary

One-line definitions for terms used across the booklet. If a word appears in a module and you are unsure, check here first.

---

**A11y** — Accessibility. "A" + 11 letters + "y."

**ARIA** — Accessible Rich Internet Applications. A set of HTML attributes (`aria-*`, `role`) that improve how assistive tech understands the page.

**Auto layout** (Figma) — A layout mode in Figma that behaves like Flexbox. Exposed in the right panel when you select a frame with auto layout turned on.

**Breakpoint** — A viewport width at which layout changes. Tailwind defaults: 640, 768, 1024, 1280, 1536.

**Cache** — A stored copy of data that can be read quickly instead of refetching from the source. In BQ Store, we cache Firestore reads in `localStorage`.

**CDN** — Content Delivery Network. A set of servers that deliver files from locations close to the user. Tailwind CDN is fast but ships a runtime; use the CLI build for production.

**Composite index** — A Firestore index for queries that filter on one field and sort on another. Must be created ahead of time; Firestore errors with a creation link.

**CRUD** — Create, Read, Update, Delete. The four operations of any resource.

**CSS variables / CSS custom properties** — Variables declared with `--name: value`, used as `var(--name)`. Tailwind v4 uses them as its internal theme store.

**Delegation** (event) — Listening on a parent element for events bubbling up from children. One listener instead of N.

**Design token** — A named design value (color, space, radius, font size) shared between design and code.

**DOM** — Document Object Model. The tree structure the browser builds from your HTML, and the API you use to manipulate it.

**Emmet** — HTML/CSS abbreviation engine built into VS Code. Press Tab to expand.

**ES Module** — JavaScript's native module system. Opt in with `<script type="module">` and `import`/`export`.

**Event bus** — A small publish/subscribe helper for cross-module communication. We implement one using `CustomEvent` on `window`.

**Figma** — Collaborative design tool. Used in BQ Store for screen design and design-token extraction.

**Firebase** — Google's backend-as-a-service. We use Auth and Firestore.

**Firestore** — Firebase's NoSQL document database. Organized into collections of documents.

**Flexbox** — One-dimensional CSS layout system. Use for rows or columns.

**Focus trap** — A pattern that keeps keyboard focus inside an element (like a modal) until it is closed. Essential for accessible dialogs.

**Grid** (CSS) — Two-dimensional CSS layout system. Use when both rows and columns matter.

**Hash routing** — Client-side navigation via `location.hash` changes. No server config needed.

**Heading level** — The numeric level of a heading element (`<h1>`–`<h6>`). Levels should nest without skipping.

**HTML5** — The current standard for HTML. Includes semantic elements like `<header>`, `<main>`, `<article>`.

**HTTPS** — HTTP over TLS. Mandatory for Firebase Auth and Service Workers; Firebase Hosting provides it automatically.

**Inline error** — Validation error displayed next to the field that caused it, not in a banner.

**Landmark** — A top-level semantic region (`<header>`, `<main>`, `<nav>`, `<aside>`, `<footer>`). Screen readers let users jump between them.

**Lighthouse** — Chrome's built-in audit tool. Scores Performance, Accessibility, Best Practices, SEO.

**Live region** — An ARIA region (`aria-live="polite"` or `"assertive"`) whose content, when changed, is announced by screen readers.

**localStorage** — Browser API for storing strings up to ~5MB. Synchronous, persistent, per-origin.

**Mobile-first** — Writing CSS for small screens first, then enlarging with breakpoints. Opposite of "desktop down."

**Module (JS)** — A file with its own scope that exports bindings to be imported by other files.

**Novalidate** — The attribute on a `<form>` that disables the browser's native error balloons so you can render custom messages.

**onSnapshot** — A Firestore method that subscribes to changes in a query and invokes a callback whenever the result set changes.

**Optimistic update** — UI change applied before the backend confirms. Reverted on failure.

**Paisa** — The 1/100 subunit of the Indian Rupee. BQ Store stores prices in paisa to avoid floating-point bugs. Same idea as cents for USD.

**Palette** — Command bar, usually Cmd/Ctrl+K. Also the design's color set.

**Placeholder** — The faint text inside an empty input (`placeholder="..."`). Disappears on type. Not a label.

**Portal** — A DOM node outside the main content where overlays render. BQ Store has `#modal-root` for this.

**`prefers-color-scheme`** — A media query that reflects the user's OS light/dark preference.

**Promise** — A JavaScript object representing an eventual result of an async operation. Consumed via `.then` or `await`.

**Props** / **Attributes** — Values passed into an element. HTML attributes in our case; React uses the word "props."

**Render function** — A function that reads state and produces DOM. Runs on every state change.

**Responsive** — Adapts to any viewport size without horizontal scroll and without unreadable text.

**Role** (ARIA) — A value passed to `role="..."` that tells assistive tech what an element is. Prefer native elements that supply the role automatically.

**Route** — A URL path (or hash) that maps to a view in your app.

**SDK** — Software Development Kit. Firebase's SDK is the set of JavaScript modules you import.

**Semantic HTML** — HTML that uses elements for their meaning, not appearance.

**Service account** — A non-human Firebase identity used by CI/CD to deploy without a user's password.

**Slug** — URL-safe version of a name. "Men's Watches" → `mens-watches`.

**Snapshot** (Firestore) — A point-in-time view of the result of a query. Comes from `getDocs` (one-shot) or `onSnapshot` (live).

**Source of truth** — The single authoritative store for a piece of data. In BQ Store, the `allProducts` array is the source of truth; the DOM is a rendering.

**Stale-while-revalidate** — Strategy where the app shows cached data immediately and re-fetches in the background.

**Tailwind** — Utility-first CSS framework. Apply styles via class names like `px-4 py-2 rounded-md`.

**Token** (design) — See **Design token**.

**Token** (auth) — A string that proves a user is signed in. Firebase manages these for you.

**UI (factory) function** — A function that returns a DOM node. Our alternative to React components.

**UTF-8** — Text encoding. Required for modern HTML; set via `<meta charset="utf-8">`.

**View** — A full-page chunk of UI. In BQ Store, Products and Categories are views switched via the sidebar.

**visually-hidden** — A utility class that hides content from sighted users but keeps it in the accessibility tree.

**XSS** — Cross-site scripting. An attack where hostile input becomes executable markup. Mitigated by never using `innerHTML` with untrusted data.
