# Common Errors and How to Fix Them

A running catalog of the mistakes students hit most often. Scan this before asking for help. Most of what trips you up here is not unique.

---

## Setup and tooling

### "command not found: git" (or `code`, or `firebase`)

The executable is not on your `PATH`. Close every terminal, reopen, retry. If still missing, the install did not finish — re-run the installer for Git, or run **Shell Command: Install 'code' command in PATH** from VS Code's command palette for `code`.

### Live Server not reloading

Three causes:

1. The Live Server extension is not installed. Install **Ritwick Dey — Live Server**, not another clone.
2. You opened the file via double-click (`file://`). Right-click the file in VS Code → **Open with Live Server**.
3. Your file is not inside the workspace folder. Live Server only watches the folder VS Code has open.

### `import` statement throws "Unexpected token export"

Your `<script>` tag is missing `type="module"`. Always:

```html
<script type="module" src="/src/js/main.js"></script>
```

### CSS utilities have no effect

If you are on the CDN path, check that the `<script src="https://cdn.tailwindcss.com"></script>` tag is in `<head>` and the `tailwind.config = {...}` block is **after** it.

If you are on the CLI path, check that `dist/tailwind.css` exists and is linked in HTML. Your watcher may have exited silently — restart it.

### "Refused to connect" in the Firebase network tab

You are not signed in and the rules require auth. Sign in first. If you just deployed new rules, wait 30 seconds for them to propagate.

---

## HTML / accessibility

### "Form contains fields that lack a label"

Every input needs a `<label>`. Two valid shapes:

```html
<label for="email">Email</label>
<input id="email" ...>
```

or

```html
<label>Email <input ...></label>
```

A `placeholder` is not a label. Visually hiding the label is fine — use `.visually-hidden`.

### Tab order jumps unexpectedly

You added `tabindex="0"` to a non-interactive element, or `tabindex="1"` to something. Rule: **only use `tabindex="-1"`** (make programmatically focusable) and **`tabindex="0"`** (add to natural tab order). Never `tabindex="1"` or higher.

### "Each child in a list should have a unique key" — wait, that's React

You are not writing React. If you see this, you accidentally imported a React component somewhere. Remove the import.

### Headings skip levels

Lighthouse warns when you go from `<h1>` to `<h3>` with no `<h2>` in between. Rewrite your hierarchy so levels do not skip. For visual sizing, use a Tailwind font-size utility, not the heading level.

---

## JavaScript

### "Cannot read properties of null (reading 'addEventListener')"

`document.querySelector(...)` returned `null` because the element does not exist yet, or the selector is wrong. Check:

1. Is the `<script>` at the bottom of `<body>` or is it a module (both defer execution until parse is done)?
2. Is the selector correct? Copy it from DevTools' **Copy selector** to be sure.
3. Did you misspell an ID?

### "Uncaught (in promise) ..." in the console

Every `await` that can fail needs a `try/catch`. If you see an uncaught promise, find the code that awaits and wrap it.

### Event fires twice on click

You bound the listener twice. Common cause: calling `attachListeners()` inside `render()`. Listeners go on once; render re-runs many times. Use event delegation: one listener on the container, reads `data-action` off the clicked child.

### `this` is undefined inside a function

Arrow functions do not have their own `this`. If you wrote a callback as `function(...)` and used `this` expecting the outer scope, switch to an arrow `(...) => {...}`.

### `setTimeout` fires too many times

You called `setTimeout` inside a loop or an event, without `clearTimeout` on the previous one. Debounce pattern:

```js
let t
input.addEventListener('input', () => {
  clearTimeout(t)
  t = setTimeout(run, 300)
})
```

---

## Tailwind / Styling

### "Class `foo-bar` does not exist"

You wrote a utility with a typo. Tailwind IntelliSense should autocomplete. Restart VS Code if it stopped suggesting.

### Dark mode toggling does nothing

Dark mode in Tailwind v4 is opt-in via `@media (prefers-color-scheme)` or via a `dark:` variant gated on a parent class. For BQ Store we do not ship dark mode — do not add it in the final module.

### Grid columns collapse to one despite `grid-cols-3`

The parent is not the grid. The `grid grid-cols-3` goes on the container; the children should not have their own `grid grid-cols-*`. Also check that children are not `display: block` fighting the grid (Tailwind does not do this by default).

---

## Firebase

### "Missing or insufficient permissions"

The rules block the operation. Causes, in order:

1. You are not signed in. Check `auth.currentUser`.
2. You are signed in but your rules require more (e.g., a custom claim). In BQ Store, plain auth is enough.
3. The rules file you edited is not the one deployed. Open Firebase Console → Firestore → Rules, compare to `firestore.rules`.

### `FirebaseError: Quota exceeded`

Free-tier Firestore gives you 50k reads and 20k writes per day. If you hit it, your app is looping. Look for an `onSnapshot` that triggers a write that triggers the snapshot again.

### "Firebase: No Firebase App has been created"

You called `getFirestore()` before `initializeApp()`. Make sure `config.js` is imported before any file that reads `db`.

### `orderBy` requires an index

Your query combines `where` + `orderBy` on different fields. Firestore tells you a link to create the composite index. Click it, create it, wait a minute. Do not invent indexes manually.

### Deployed site shows "Missing or insufficient permissions" but local works

The deployed site loaded rules from the last deploy. Run `firebase deploy --only firestore:rules`.

---

## Git / GitHub

### "src refspec main does not match any"

You are on `master`, not `main`. Run `git branch -M main`, then `git push -u origin main`.

### "failed to push some refs"

The remote has commits you do not have locally. Run `git pull --rebase` then push again.

### `.env` committed by accident

1. Rotate the Firebase API key in the console immediately. (Even though the key itself is not a secret, rotate it to force re-deploy and to set a habit.)
2. `git rm --cached .env && git commit -m "chore: remove .env from tracking"`.
3. If the repo was public, consider purging the history with `git filter-repo`. Ask an instructor first.

### Merge conflict in `package-lock.json`

Delete the file, regenerate with `npm install`, commit. Do not try to merge it by hand.

---

## Submission

### "I can't deploy, my terminal says 'Firebase is not initialized'"

Run `firebase init` once per project. If the project is already initialized but the CLI is not logged in, `firebase login` again.

### Lighthouse Accessibility score is 60

You are shipping CDN Tailwind + debug console logs + missing labels. Walk through the audit panel. Fix each finding; each one is 5–10 points.

### "My submission URL is broken"

Browsers will show a cached version after deploy. Open incognito. If the page still 404s, your `firebase.json` hosting `public` field is wrong — it should be `.` for BQ Store.
