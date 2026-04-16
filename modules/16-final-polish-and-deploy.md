# Module 16 — Final Polish and Deploy

**Estimated time:** 4–6 hours.
**Goal:** BQ Store is deployed to a public HTTPS URL, passes an accessibility audit, ships optimized CSS, and has a `README.md` that a stranger could use to set the project up from scratch. This is the submission-ready state.

---

## Prerequisites

- All previous modules complete.
- The app works locally with real Firebase.

---

## Concepts to understand before starting

### A. What "done" means for this course

A reviewer will:

1. Clone your repo.
2. Read your README.
3. Follow your setup instructions.
4. Open your deployed URL.
5. Log in and try to break the two CRUD flows.
6. Run Lighthouse on both pages.
7. Inspect your git history.

Every one of these steps must succeed.

### B. Why move to the Tailwind CLI now

CDN Tailwind downloads 3–4MB of JavaScript on every page load and recomputes CSS at runtime. Fine for development, wasteful for production. The CLI scans your files, generates a CSS file with only the utilities you actually used (usually 10–50KB), and ships that.

### C. Deployment options

| Option            | Good for                     | Notes                                      |
| ----------------- | ---------------------------- | ------------------------------------------ |
| Firebase Hosting  | This project                 | Same vendor as Auth/Firestore. Free tier.  |
| GitHub Pages      | Any static site              | Free. No custom domain needed.             |
| Netlify / Vercel  | Any static site              | Free. Good DX, but overkill here.          |

We use **Firebase Hosting** because it is one CLI away.

### D. Lighthouse audit targets

- Performance: ≥ 90.
- Accessibility: ≥ 95.
- Best Practices: ≥ 95.
- SEO: ≥ 90.

Accessibility is non-negotiable for this course. Miss the mark there and you lose points even if everything else is perfect.

---

## Implementation steps

### 1. Move Tailwind to the CLI

Initialize in your project:

```bash
npm init -y
npm install -D tailwindcss @tailwindcss/cli
```

Create `src/css/input.css`:

```css
@import "tailwindcss";

/* Theme overrides — mirror the CDN config from Module 05. */
@theme {
  --color-surface: #FAFAFA;
  --color-surface-raised: #FFFFFF;
  --color-text-primary: #111827;
  --color-text-muted: #6B7280;
  --color-border: #E5E7EB;
  --color-primary: #111111;
  --color-primary-hover: #000000;
  --color-danger: #DC2626;
  --color-danger-soft: #FEE2E2;
  --color-success: #16A34A;
  --color-success-soft: #DCFCE7;
  --font-sans: "Inter", system-ui, -apple-system, sans-serif;
}

@layer components {
  .btn {
    @apply inline-flex items-center justify-center gap-2 rounded-md px-5 py-3 text-sm font-medium transition focus-visible:outline-none focus-visible:ring-2;
  }
  .btn-primary { @apply btn bg-primary text-white hover:bg-primary-hover ring-primary/30; }
  .btn-secondary { @apply btn bg-white border border-border hover:bg-surface text-text-primary ring-primary/20; }
  .btn-danger { @apply btn text-danger hover:bg-danger-soft ring-danger/30; }
  .input {
    @apply w-full rounded-sm border border-border bg-white px-3.5 py-3 text-sm focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-primary/20 focus-visible:border-primary/40 transition;
  }
  .visually-hidden {
    @apply absolute w-px h-px overflow-hidden whitespace-nowrap;
    clip: rect(0 0 0 0);
  }
  .skip-link { @apply absolute -top-10 left-2 px-3 py-1.5 bg-black text-white rounded-sm; }
  .skip-link:focus { @apply top-2; }
}
```

Add a `build` and `dev` script to `package.json`:

```json
{
  "scripts": {
    "dev:css": "tailwindcss -i src/css/input.css -o dist/tailwind.css --watch",
    "build:css": "tailwindcss -i src/css/input.css -o dist/tailwind.css --minify"
  }
}
```

Replace the CDN `<script src="https://cdn.tailwindcss.com">` in both HTML files with:

```html
<link rel="stylesheet" href="/dist/tailwind.css" />
```

Remove the `<script>tailwind.config = {...}</script>` block — the CLI reads the config from `input.css`.

Add `dist/` to `.gitignore`. Commit the source, not the built file.

Run `npm run build:css` once to generate the file. During development, run `npm run dev:css` in a second terminal.

### 2. Preload fonts

Add to both HTML heads:

```html
<link rel="preconnect" href="https://fonts.googleapis.com" />
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
<link rel="preload" as="style" href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap" />
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet" />
```

`preconnect` warms up the TLS handshake. `preload` fetches the CSS during document parse. Small but measurable Lighthouse win.

### 3. Optimize images

Every image you ship through `src/assets/images` should be:

- **Compressed.** Use <https://squoosh.app> (runs locally, no upload) or `imagemin`. Target <100KB per image.
- **Modern format.** Prefer WebP or AVIF over PNG/JPEG for photos. Keep a PNG fallback if you care about ancient browsers — you do not.
- **Lazy-loaded.** Every `<img>` below the fold has `loading="lazy"`.
- **Explicit dimensions.** Always `width` and `height` attributes on `<img>`, even when CSS handles the actual size. Prevents layout shift.

### 4. Accessibility audit

Open Chrome DevTools → Lighthouse → run on `dashboard.html` with the dashboard logged in (not the blank login redirect). Fix any issues. Common fixes at this stage:

- **Color contrast:** text-muted on white has to be ≥ 4.5:1 for body text. Our `#6B7280` on `#FFFFFF` is 4.84:1 — borderline but passing. If you adjust tokens, re-check.
- **Missing `<label>`s on icons-only buttons:** add `aria-label="Delete product"`.
- **Empty `<th>` in tables:** every header cell must have text or `aria-label`.

Then keyboard-audit by hand:

- Tab through the whole page. Focus order is top-down, left-to-right.
- Focus is always visible on keyboard.
- You can open the user menu, navigate it with arrow keys, and close with ESC.
- You can submit any form and cancel any modal from the keyboard alone.

### 5. Write a shipping-quality README

Your root `README.md` is what a stranger sees first. It must have:

```markdown
# BQ Store

A minimal ecommerce admin system. Two pages: login and a dashboard. Two CRUD resources: products and categories. Built with HTML, Tailwind CSS, vanilla JavaScript, and Firebase.

## Live demo
→ <https://bq-store-<you>.web.app>

## Tech
HTML5, Tailwind CSS v4, vanilla JS (ES modules), Firebase Auth, Cloud Firestore, Firebase Hosting.

## Local setup
1. Clone: `git clone git@github.com:you/bq-store.git`
2. `npm install`
3. Copy `.env.example` to `.env.local` and fill your Firebase config, OR edit `src/js/config.js` directly.
4. Run `npm run dev:css` in one terminal (Tailwind watcher).
5. Open `index.html` with VS Code Live Server.

## Deployment
1. `npm run build:css`
2. `firebase deploy --only hosting,firestore:rules`

## Data model
See [`appendix/firebase-data-model.md`](./appendix/firebase-data-model.md) in the course booklet.

## Design
Figma file: <https://www.figma.com/file/.../bq-store> (view-only).

## What I would do next
- Product image uploads to Firebase Storage (currently external URL only).
- Role-based rules (owner / editor / viewer).
- Offline write queue with sync on reconnect.
```

### 6. Install Firebase CLI and deploy

```bash
npm install -g firebase-tools
firebase login
firebase init
```

In `firebase init`:

- Pick **Hosting** and **Firestore**.
- Use an existing project → select your BQ Store project.
- Public directory: `.` (the project root) — BQ Store does not build into a subdirectory.
- Single-page app: **No**. (We have two distinct pages.)
- Overwrite `index.html`: **No**.
- Firestore rules file: `firestore.rules` (already exists).

Edit `firebase.json` to exclude things that should not ship:

```json
{
  "hosting": {
    "public": ".",
    "ignore": [
      "firebase.json",
      "**/.*",
      "**/node_modules/**",
      "**/src/css/input.css",
      "**/tests/**",
      "**/scripts/**",
      "**/design/**",
      "**/bq-store-booklet/**",
      "**/*.md"
    ],
    "headers": [
      {
        "source": "**/*.@(js|css|svg|png|webp|woff2)",
        "headers": [{ "key": "Cache-Control", "value": "public, max-age=31536000, immutable" }]
      },
      {
        "source": "**/*.html",
        "headers": [{ "key": "Cache-Control", "value": "no-cache" }]
      }
    ]
  },
  "firestore": {
    "rules": "firestore.rules"
  }
}
```

Deploy:

```bash
npm run build:css
firebase deploy
```

You will get a URL like `https://bq-store-<you>.web.app`. Open it. Sign in with the admin user. Run CRUD flows.

### 7. Lighthouse the deployed URL

Running Lighthouse against the deployed site is more honest than against `localhost` — real latency, real caching, real TLS. Aim for the scores listed in "Lighthouse audit targets" above. Fix anything below target.

### 8. Final commit and submit

```bash
git add .
git commit -m "chore: prepare for submission, deploy to firebase hosting"
git push
```

Submit your three links per [`CONTRIBUTING.md`](../CONTRIBUTING.md):

- GitHub repo.
- Deployed URL.
- Figma file (view access).

Add screenshots of both pages to your `README.md` under a "Screenshots" section.

---

## Expected output

- `dist/tailwind.css` is generated and linked from both HTML files.
- Deployed URL loads in <2 seconds on a throttled 3G network.
- Lighthouse scores meet or exceed the targets on both pages.
- A stranger can clone, install, and deploy your repo by reading only the README.
- Git history is clean: one merged feature branch per module, sensible commit messages.

---

## Common mistakes

- **Committing the built CSS.** `dist/` is in `.gitignore`. Rebuild in CI / on deploy.
- **Deploying with CDN Tailwind in production.** You will lose 20+ Lighthouse Performance points and ship megabytes of unused JS.
- **Deploying without Firestore rules.** Someone will find your project, open the network tab, and start writing to your database. Rules must ship with the first deploy.
- **Submitting a README that says "clone and run npm start".** Follow-instruction clarity matters. Every step a reviewer has to guess is a step you lose points on.
- **Deploying a different stack than specified.** Reviewer will fail the submission. Stick to HTML + Tailwind + vanilla JS + Firebase.

---

## Challenge

1. Configure a **GitHub Actions** workflow that runs `npm run build:css` on every push to `main` and deploys to Firebase Hosting using a service account token. Template: `.github/workflows/deploy.yml`. Store the token as a repo secret named `FIREBASE_SERVICE_ACCOUNT`.
2. Add a tiny **status page** inside the dashboard (not deployed publicly): shows Firebase project id, rule version, and deploy timestamp. Use a JSON file written by the GitHub Action at deploy time (`dist/deploy-info.json`).
3. Write a post-mortem in `design/notes.md` titled "What broke and what I fixed." Document at least three non-trivial bugs you hit during the course and the root cause. This is the single most valuable document in the entire submission — reviewers read it.

Commit: `chore: production build, hosting config, deployment workflow`.

---

## You're done.

Submit your three links. Expect to be asked to walk through your code. Be ready to explain, without looking at the code, why `categoryId` is stored on products instead of the category name, why `novalidate` is on every form, and what happens when a user clicks Delete on a category that has products.

If you can answer those three questions from memory, you understand the system. That is the whole point.
