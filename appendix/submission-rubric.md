# Submission Rubric

How coursework is scored. Total: **100 points**. Submissions below 60 are returned for revision.

Reviewers apply this rubric in the order listed. Deductions are subtractive.

---

## 1. Setup and repository hygiene — 10 points

| Item                                                           | Points |
| -------------------------------------------------------------- | ------ |
| Repo is public or shared with reviewer                         | 2      |
| Clean, descriptive commit messages (Conventional Commits)      | 3      |
| `.gitignore` covers OS, editor, env, node_modules, dist        | 2      |
| No secrets committed (`.env`, service account JSON)            | 3      |

**Instant zero:** a real Firebase service account JSON in the git history.

---

## 2. Design fidelity and layout — 15 points

| Item                                                           | Points |
| -------------------------------------------------------------- | ------ |
| `design/tokens.md` exists and is populated                     | 3      |
| Login and Dashboard match Figma within 10% (spacing, typography) | 6    |
| Responsive: usable at 360px, 768px, 1024px, 1440px             | 4      |
| No horizontal scroll at mobile widths (unless intentional, like the categories table) | 2 |

---

## 3. Semantic HTML and accessibility — 20 points

| Item                                                           | Points |
| -------------------------------------------------------------- | ------ |
| Every page has exactly one `<h1>` and a logical heading order  | 3      |
| Landmarks: `<header>`, `<main>`, `<nav>`, `<footer>` correctly used | 3 |
| All form inputs have associated `<label>`s                     | 3      |
| Errors wired via `aria-describedby`; `aria-invalid` toggles    | 2      |
| Skip link; keyboard can reach and operate every feature        | 3      |
| Modal: focus trap, ESC closes, focus returns to trigger        | 3      |
| Lighthouse Accessibility ≥ 95 on both pages                    | 3      |

---

## 4. Tailwind usage — 10 points

| Item                                                           | Points |
| -------------------------------------------------------------- | ------ |
| Design tokens configured in Tailwind (`theme.extend` or `@theme`) | 3   |
| No hand-written hex colors or px values outside the config     | 3      |
| Reused patterns extracted via `@apply` components (in CLI path) or consistent class strings | 2 |
| `focus-visible:` used for keyboard focus rings, not `focus:`   | 2      |

---

## 5. JavaScript architecture — 15 points

| Item                                                           | Points |
| -------------------------------------------------------------- | ------ |
| ES modules; each file has one responsibility                   | 3      |
| `store.js` / `auth.js` wrap Firebase; UI files never import Firebase directly | 4 |
| Event delegation used for list interactions (no per-row listeners) | 2  |
| One `render()` per view; DOM is not treated as state            | 3      |
| `try/catch` around every async call that can fail; errors shown to user | 3 |

---

## 6. CRUD correctness — 15 points

**Products:**

| Item                                                           | Points |
| -------------------------------------------------------------- | ------ |
| Create: form validates, writes to Firestore, appears in list   | 2      |
| Read: list displays all products, search filters live          | 2      |
| Update: edit modal pre-fills, saves in place                   | 1      |
| Delete: confirms, removes                                      | 1      |

**Categories:**

| Item                                                           | Points |
| -------------------------------------------------------------- | ------ |
| Create with slug auto-fill, uniqueness check                   | 2      |
| Read with product count per category                           | 1      |
| Update: name change reflected in Products view immediately     | 2      |
| Delete: blocks if products use it; succeeds otherwise          | 2      |

**Behavior:**

| Item                                                           | Points |
| -------------------------------------------------------------- | ------ |
| Forms do not lose data on failed submit                        | 1      |
| Toasts for success and failure                                 | 1      |

---

## 7. Firebase integration — 10 points

| Item                                                           | Points |
| -------------------------------------------------------------- | ------ |
| Email/Password auth enabled and working                        | 2      |
| Firestore reads/writes functional from the deployed site       | 3      |
| `firestore.rules` denies anonymous access and is deployed      | 3      |
| Admin user exists and is the only sign-in path                 | 2      |

---

## 8. Deployment and performance — 5 points

| Item                                                           | Points |
| -------------------------------------------------------------- | ------ |
| Live URL works and serves HTTPS                                | 2      |
| Tailwind CLI build in production (no CDN script)               | 2      |
| Lighthouse Performance ≥ 85 on the deployed URL                | 1      |

---

## Fixed deductions (stack on top)

| Violation                                                      | Deduction |
| -------------------------------------------------------------- | --------- |
| `.env` with real credentials committed                         | −20       |
| Firestore rules allow `read, write: true`                      | −20       |
| Any React / Vue / Next.js framework used in violation of stack | −100      |
| Copy-pasted solution with no modifications from the brief      | −100      |
| `innerHTML` with unsanitized user input                        | −10       |
| Login page submits via GET (data in URL)                       | −10       |
| No responsive behavior below 640px                             | −10       |
| No commit messages beyond "update"                             | −10       |

---

## Bonus (up to +10 over cap)

| Item                                                           | Bonus |
| -------------------------------------------------------------- | ----- |
| Real-time updates via `onSnapshot` across tabs                 | +3    |
| Custom accessible modal with proper focus trap (not `confirm`) | +3    |
| GitHub Actions workflow auto-deploys on merge to main          | +3    |
| Undo bar after delete, with 10s restore window                 | +2    |

Bonus points cannot push the final score above 110.

---

## How reviewers run your submission

1. Open the GitHub link; read `README.md`.
2. Clone; run `npm install && npm run dev:css`; open with Live Server.
3. If local setup fails, review stops until you fix it (−5 per round trip).
4. Open the deployed URL incognito.
5. Attempt to access `dashboard.html` without logging in (must redirect).
6. Sign in, run through every CRUD flow with good and bad input.
7. Open DevTools Network tab, try to read Firestore as an unauthenticated user (must fail).
8. Run Lighthouse on both pages. Capture the scores.
9. Read commit history for discipline and message quality.
10. Score against this rubric.

Submissions that pass ≥ 80 are showcased to future cohorts (with your consent).
