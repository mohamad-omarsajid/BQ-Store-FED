# Module 17 — Deploying to Vercel via GitHub

**Estimated time:** 60–90 minutes.
**Goal:** your BQ Store repository is connected to Vercel, every push to `main` auto-deploys to a public HTTPS URL, and every pull request gets its own preview URL — all on Vercel's free Hobby plan, with no credit card.

This is an **alternative** to Module 16's Firebase Hosting path. Both deploy the same static site; Firestore and Firebase Auth continue to run on Google's side regardless of which host serves the HTML. Pick one and ship. You can keep both running side-by-side while you compare.

---

## Prerequisites

- Modules 12 (Firebase) and 16 (Tailwind CLI build, production polish) complete.
- The app works end-to-end on your machine and your code is pushed to GitHub on `main`.
- A GitHub account (from Module 00). No credit card needed.

---

## Concepts to understand before starting

### A. Why Vercel for a static site

- **Git-native.** One click connects a GitHub repo; every push redeploys.
- **Preview deployments.** Every pull request gets its own unique URL — reviewers see the exact change before merging.
- **Free HTTPS.** `.vercel.app` subdomains have TLS by default.
- **Global edge CDN.** Static assets are served from the location closest to the user.
- **No build server to babysit.** Vercel runs your `build` script in a sandbox and publishes the output.

### B. What stays on Firebase

Vercel hosts your **HTML, CSS, JS, images**. It does **not** replace:

- **Firebase Authentication** — still runs on Google's Identity Platform.
- **Cloud Firestore** — still the database.
- **Firestore security rules** — still enforced server-side by Firebase.

So the deployment picture is:

```text
                ┌───────────────────┐
  browser ─────►│ bq-store.vercel.app│  (HTML/CSS/JS)
                └─────────┬─────────┘
                          │ calls
                          ▼
                ┌───────────────────┐
                │  Firebase (Google) │  (Auth + Firestore)
                └───────────────────┘
```

### C. Free-tier limits you should know

The Vercel **Hobby** plan is free and sufficient for BQ Store. Relevant numbers (as of the time of writing — always verify on the Vercel pricing page):

| Limit                        | Hobby value        |
| ---------------------------- | ------------------ |
| Projects                     | Unlimited          |
| Deployments per day          | 100                |
| Bandwidth / month            | 100 GB             |
| Build minutes / month        | 6,000              |
| Custom domains per project   | Unlimited          |
| Team members                 | 1 (personal only)  |
| Serverless function invocations | Not used by BQ Store |

BQ Store ships as pure static assets, so build minutes and serverless invocations do not apply. You will not come close to 100 GB of bandwidth on a coursework project.

The Hobby plan is **strictly non-commercial**. That is fine: this course explicitly states BQ Store is not a commercial deployment.

### D. Firebase pricing stays free

Your backend continues on the **Firebase Spark (free) plan** you created in Module 00. Relevant daily free quotas:

| Firebase Spark limit        | Value                         |
| --------------------------- | ----------------------------- |
| Firestore reads             | 50,000 / day                  |
| Firestore writes            | 20,000 / day                  |
| Firestore deletes           | 20,000 / day                  |
| Firestore stored data       | 1 GB                          |
| Authentication              | Unlimited users (email/password) |
| Firebase Hosting bandwidth  | 10 GB / month (irrelevant if you use Vercel) |

You do not need to upgrade. If you see "Upgrade to Blaze" prompts in the Firebase console, dismiss them — Blaze is pay-as-you-go with free quotas preserved, but Spark is enough for this course.

### E. Environment variables in a client-only app

BQ Store has no server. The Firebase config is consumed by the browser, so it cannot be "kept secret" the way server-side API keys can. There are two acceptable patterns:

1. **Hardcoded in `src/js/config.js`** (simplest, what Module 12 did). The Firebase config is public by design; Firestore rules are your security boundary.
2. **Injected at build time via Vercel environment variables** (slightly cleaner for open-source repos). Values are written into `config.js` by a pre-build step.

For BQ Store we use **pattern 1**. If your repo is private, that is all you need. If your repo is public and you want an extra layer of "don't commit this to the history," use pattern 2 (covered in the challenge at the bottom).

---

## Implementation steps

### 1. Verify your repo builds locally

Before any deploy, make sure `npm install && npm run build:css` works in a fresh clone. A Vercel build runs in a fresh container with no state from your machine.

```bash
cd /tmp
git clone git@github.com:YOUR-USERNAME/bq-store.git bq-store-check
cd bq-store-check
npm install
npm run build:css
ls dist/tailwind.css   # should exist and be non-empty
```

If that fails, fix it locally first. Vercel will fail the same way.

### 2. Create a Vercel account

Go to <https://vercel.com/signup>. Choose **Continue with GitHub**. This also grants Vercel permission to read repository metadata.

You never need to enter a credit card for the Hobby plan. If you see a form asking for one, you are looking at the Pro plan. Click "Hobby" or "Personal" instead.

### 3. Import your repository

1. On the Vercel dashboard, click **Add New → Project**.
2. Under **Import Git Repository**, pick your `bq-store` repo.
3. If your repo does not appear, click **Adjust GitHub App Permissions** and grant access to that repo.

You land on a **Configure Project** screen. Before you click Deploy, configure the fields below.

### 4. Configure build settings

| Field                   | Value                  |
| ----------------------- | ---------------------- |
| Framework Preset        | **Other**              |
| Root Directory          | `./` (default)         |
| Build Command           | `npm run build:css`    |
| Output Directory        | `.`                    |
| Install Command         | `npm install`          |
| Node.js Version         | `20.x` (default)       |

Why each choice:

- **Framework Preset "Other":** we are not using Next.js, React, or any framework Vercel auto-detects. "Other" tells Vercel to treat the project as a plain static site.
- **Output Directory `.`:** BQ Store's HTML files live at the repo root (`index.html`, `dashboard.html`). Vercel's CDN serves from whatever directory you point at.
- **Build Command `npm run build:css`:** produces `dist/tailwind.css`, which your HTML already links.

### 5. Add a `vercel.json` for cache headers and ignored paths

Create `vercel.json` at the repo root:

```json
{
  "cleanUrls": true,
  "trailingSlash": false,
  "headers": [
    {
      "source": "/dist/(.*)",
      "headers": [{ "key": "Cache-Control", "value": "public, max-age=31536000, immutable" }]
    },
    {
      "source": "/src/assets/(.*)",
      "headers": [{ "key": "Cache-Control", "value": "public, max-age=31536000, immutable" }]
    },
    {
      "source": "/(.*).html",
      "headers": [{ "key": "Cache-Control", "value": "no-cache" }]
    }
  ]
}
```

Read each rule:

- **`cleanUrls: true`** — requests for `/dashboard` serve `dashboard.html` without the extension in the URL. `/index` still resolves to `/`.
- **Long cache on `dist/` and assets** — hashed or stable files can safely cache for a year.
- **No cache on HTML** — so a fresh deploy is visible immediately instead of waiting for a CDN expiry.

Note: `cleanUrls` rewrites the URL the user sees but not the file served. Update internal links in the app accordingly:

- In `main.js`, the post-login redirect `window.location.href = '/dashboard.html'` still works (Vercel handles either spelling), but prefer `/dashboard` once `cleanUrls` is on.
- In `dashboard.js`, the logout redirect to `/index.html` can become `/` (the root).

### 6. Ignore files that should not ship

Create `.vercelignore` at the repo root:

```gitignore
# Course booklet and docs, not part of the app
bq-store-booklet/
design/
scripts/
tests/
**/*.md

# Source CSS — only the built file matters
src/css/input.css

# Env and build tooling artifacts
.env
.env.local
.firebase/
firebase-debug.log
firebase.json
firestore.rules
```

`firebase.json` and `firestore.rules` stay in the repo (you deploy them with the Firebase CLI), but they do not need to be part of the hosted site.

### 7. (Optional) Add environment variables

If you want to keep Firebase config values out of your commits, set them as Vercel env vars. On the **Configure Project** page (or later under **Project Settings → Environment Variables**):

| Name                              | Value                    | Environments                     |
| --------------------------------- | ------------------------ | -------------------------------- |
| `VITE_FIREBASE_API_KEY`           | your api key             | Production, Preview, Development |
| `VITE_FIREBASE_AUTH_DOMAIN`       | your auth domain         | Production, Preview, Development |
| `VITE_FIREBASE_PROJECT_ID`        | your project id          | Production, Preview, Development |
| `VITE_FIREBASE_STORAGE_BUCKET`    | your storage bucket      | Production, Preview, Development |
| `VITE_FIREBASE_MESSAGING_SENDER_ID` | sender id              | Production, Preview, Development |
| `VITE_FIREBASE_APP_ID`            | app id                   | Production, Preview, Development |

With a vanilla-JS project there is no bundler to substitute these at runtime. You have two paths:

1. **Leave them hardcoded in `config.js` and skip this section.** Recommended for BQ Store.
2. **Run a pre-build step that writes `config.js` from the env vars.** Covered in the challenge.

### 8. Click Deploy

Hit **Deploy**. Watch the build log:

```
Running "npm install" ...
Running "npm run build:css" ...
Deploying outputs to edge network...
Success! Deployed to https://bq-store-abc123.vercel.app
```

The first deploy takes ~60 seconds. Subsequent deploys are faster because dependencies and build caches are reused.

### 9. Authorize the production domain in Firebase Auth

Firebase Auth rejects sign-in attempts from domains it does not recognize. After the first deploy:

1. Firebase Console → **Authentication → Settings → Authorized domains**.
2. Click **Add domain**. Add exactly your Vercel production domain, for example `bq-store-abc123.vercel.app`. No protocol, no path.
3. Save.

Optional: also add `*.vercel.app` is **not** allowed — Firebase requires exact hostnames. If you later add a custom domain, add that too.

Without this step, you will sign in locally but get `auth/unauthorized-domain` from the deployed site.

### 10. Push and confirm auto-deploy

From now on, every push to `main` auto-deploys to the production URL. Every push to any other branch (and every PR) creates a **preview deployment** with a unique URL like `bq-store-git-feat-new-filter-you.vercel.app`.

Test the loop:

```bash
git checkout -b chore/vercel-verify
# Make a tiny change — e.g., update README with the live URL
git commit -am "docs: add deploy url"
git push -u origin chore/vercel-verify
```

Open the PR on GitHub. Within a minute, a Vercel bot comments with the preview URL. Click it. Sign in (preview domains share the production Firebase project, so add the preview hostname to Authorized domains too, or use `vercel.app` subdomain patterns defined below).

> Firebase Auth requires **exact** hostname matches. If previews are important to you, accept that sign-in will fail on most preview URLs unless you manually authorize each one. For BQ Store coursework this is acceptable — use the main production URL as your demo; use previews for visual review only.

### 11. (Optional) Add a custom domain

Free domain, free TLS:

1. In Vercel → **Project → Settings → Domains**, add your domain.
2. Point your DNS at Vercel's records (ADD an `A` record to Vercel's anycast IP, or use a CNAME).
3. Vercel provisions a Let's Encrypt certificate automatically.
4. Add the custom hostname to Firebase Authorized domains.

If you do not own a domain, skip this. `bq-store-<hash>.vercel.app` is a perfectly good production URL for a student project.

---

## Expected output

- Pushing to `main` redeploys the production URL within ~60 seconds.
- Opening a PR creates a preview URL that matches the branch.
- The production URL serves the app over HTTPS; login and CRUD flows work end-to-end.
- Lighthouse run against the deployed URL scores ≥ 95 Accessibility and ≥ 90 Performance.
- No secrets are leaked beyond the Firebase config (which is public by design).

---

## Vercel vs Firebase Hosting — pick one

Run this comparison once, pick, and move on. Both are free for BQ Store.

| Criterion                       | Vercel (Hobby)                    | Firebase Hosting (Spark)        |
| ------------------------------- | --------------------------------- | ------------------------------- |
| Setup friction                  | Click GitHub → Import             | `firebase init && firebase deploy` |
| Preview deploys per PR          | Yes, automatic                    | Manual channels with the CLI    |
| Bandwidth / month               | 100 GB                            | 10 GB                           |
| Same vendor as Auth + Firestore | No                                | Yes                             |
| Custom domain with HTTPS        | Yes, free                         | Yes, free                       |
| Commercial use                  | Hobby is non-commercial           | Spark allows small commercial   |
| Deploy command                  | `git push`                        | `firebase deploy`               |

For the submission, either is fine. If you already did Module 16's Firebase Hosting, you can ship that. If you prefer the `git push → URL` loop, switch to this module.

---

## Common mistakes

- **Forgetting to run `build:css` locally before committing.** Vercel will run it for you, but you should verify it works in a fresh clone first — otherwise the first deploy is a debugging session.
- **Setting the output directory to `dist/`.** Wrong. `dist/` only contains the built CSS. The HTML files you want to serve live at the repo root.
- **Committing `dist/tailwind.css` to Git.** Do not. It is a build output. `.gitignore` keeps it out; Vercel builds it on each deploy.
- **Not adding the production hostname to Firebase Authorized domains.** Login will fail silently with `auth/unauthorized-domain` in the console.
- **Using `cleanUrls: true` but leaving `.html` in internal links.** Either turn `cleanUrls` off or update the links. Inconsistency creates cache-busting redirect loops.
- **Assuming a private repo means secrets are safe on the client.** They are not. Firestore rules are the only security boundary. Re-read Module 12 if this point is not obvious.
- **Running `firebase deploy` after switching to Vercel.** This overwrites the Firebase Hosting project with whatever is in your Vercel build directory. Do not mix deploy targets mid-coursework.

---

## Challenge

1. **Two-target deploy.** Configure your repo so `git push` deploys the static site to Vercel **and** deploys `firestore.rules` to Firebase via a GitHub Action. Rules should only deploy when `firestore.rules` changes, not on every push. Document the workflow file in `.github/workflows/firebase-rules.yml` and commit a service account key as a repo secret (**not** in the repo).
2. **Injected config.** Write a pre-build script (`scripts/inject-config.mjs`) that reads `process.env.VITE_FIREBASE_*` variables and writes `src/js/config.js` at build time. Add it to `package.json` as `"prebuild:css": "node scripts/inject-config.mjs"`. Verify a fresh clone with no `config.js` can still deploy successfully. Add `src/js/config.js` to `.gitignore` after this.
3. **Free-tier dashboard.** Create a single-page internal status view (not linked from the main app) that displays: current Vercel bandwidth usage (fetched from the Vercel API with a personal token stored as an env var), Firestore document counts per collection, and the deploy git SHA written by Vercel's `VERCEL_GIT_COMMIT_SHA` env variable into a JSON file at build time. Keep every data source free-tier.

Commit: `feat(deploy): vercel hosting via github, preview URLs, prod auth domain`.

---

## You now have two paths to ship.

Do the full course, ship with Module 16 (Firebase Hosting) or Module 17 (Vercel), and your submission is complete. Do not try to submit both.
