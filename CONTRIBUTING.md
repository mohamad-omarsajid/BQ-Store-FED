# Submission Guide

This document describes how students submit BQ Store coursework. The rules exist because a messy submission costs your reviewer time, and time costs points.

---

## Repository layout expected at submission

Your final repository must look like this:

```text
bq-store/
├── index.html                  # Login page
├── dashboard.html              # Admin dashboard
├── 404.html                    # Optional but recommended
├── src/
│   ├── css/
│   │   └── tailwind.css        # If using Tailwind CLI build
│   ├── js/
│   │   ├── main.js             # Entry point for login
│   │   ├── dashboard.js        # Entry point for dashboard
│   │   ├── auth.js             # Firebase Auth wrapper
│   │   ├── firestore.js        # Firestore read/write wrapper
│   │   ├── products.js         # Product CRUD logic
│   │   ├── categories.js       # Category CRUD logic
│   │   ├── ui.js               # Shared DOM helpers
│   │   └── config.js           # Firebase config import
│   └── assets/
│       ├── icons/              # SVGs used in UI
│       └── images/             # Placeholder product images
├── design/
│   └── figma-export/           # PNG exports or a link in README
├── .gitignore
├── .env.example                # NEVER commit .env itself
├── firestore.rules             # Firestore security rules
├── README.md                   # Project readme (not this one)
└── LICENSE
```

No other layout will be graded. If you want to deviate, document the deviation in your `README.md` and justify it.

---

## Commit rules

- **Commit after every module.** At minimum one commit per module; more is fine.
- **Write real messages.** `fix stuff` is worth zero points. `feat(login): add lockout after 5 failed attempts` is worth the points.
- Follow the [Conventional Commits](https://www.conventionalcommits.org/) prefix list: `feat:`, `fix:`, `refactor:`, `docs:`, `style:`, `chore:`, `test:`.
- Do not commit `node_modules/`, `.env`, build artifacts, or your Firebase private keys. If you do, you lose points even if everything else is perfect.

---

## Branch rules

- `main` is always in a working state. Do not push broken code to `main`.
- Work on feature branches: `feat/login-ui`, `feat/product-crud`, `fix/category-modal-focus`.
- Open a Pull Request from the feature branch into `main`. Merge only after self-review.

---

## What to submit

1. A link to your GitHub repository (public or shared with the reviewer).
2. A link to your deployed site (Firebase Hosting or GitHub Pages).
3. A link to your Figma file (view access for the reviewer).
4. Your `README.md` must contain all three above plus:
   - A screenshot of each of the two pages.
   - A short "What I would do next" section — what you would improve with more time.

---

## What gets you deducted

| Issue                                                | Points lost |
| ---------------------------------------------------- | ----------- |
| `.env` with real keys committed                      | −20         |
| No commit messages beyond "update"                   | −10         |
| Non-semantic HTML (`<div>` soup)                     | −10         |
| No responsive behavior below 640px                   | −10         |
| Form without client-side validation                  | −8          |
| CRUD that silently fails (no feedback to user)       | −8          |
| Hardcoded Firebase secrets in client without rules   | −15         |
| Copied solution with no modifications from the brief | −100        |

See the full rubric: [`appendix/submission-rubric.md`](appendix/submission-rubric.md).

---

## What will not be graded

- Pixel-perfect matching of a reference design. Reviewers check structure, hierarchy, and usability. A cleaner UI that deviates from the brief is acceptable if it is justified.
- Stack preferences outside the prescribed stack. Do not submit a React, Vue, or Next.js version. This course grades the stack specified in the [README](README.md).
