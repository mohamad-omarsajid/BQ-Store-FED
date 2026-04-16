# Module 13 — Form Validation

**Estimated time:** 2–3 hours.
**Goal:** every form in BQ Store uses a shared validation layer, shows consistent error messages, and has excellent UX: inline errors, correct focus management, live re-validation after first submit, and no reliance on the browser's default error balloons.

---

## Prerequisites

- Modules 08, 10, 11 complete.
- You have three forms: login, product, category. They each have ad-hoc validation.

This module consolidates that ad-hoc logic into a single reusable pattern.

---

## Concepts to understand before starting

### A. HTML5 validation vs. JavaScript validation

HTML5 gives you `required`, `minlength`, `maxlength`, `min`, `max`, `pattern`, `type="email"`, `type="url"`, `type="number"`. Use these first. They work without JavaScript, they announce correctly to screen readers, and they cost you nothing.

JavaScript validation supplements HTML5 when:

- You need cross-field rules (password confirmation, date ranges).
- You need custom messages ("Enter a valid email" instead of the browser default).
- You need async validation (uniqueness check against Firestore).

### B. When to validate

| Event           | What to validate                              |
| --------------- | --------------------------------------------- |
| `submit`        | Everything. Block submit if invalid.          |
| `input`         | Re-validate only fields that already errored. |
| `blur`          | Optional: validate the field that just lost focus. |
| `change` (select) | Re-validate immediately.                    |

Do **not** validate on every keypress for pristine fields. You will annoy the user by showing "Email is required" before they have typed anything.

### C. `novalidate` is not optional

Every form in this course has `novalidate`. This disables the browser's default error balloons so your custom messages can appear. HTML5 constraints still fire via `input.validity`, so you can still read them in JS.

### D. ARIA patterns for forms

- `aria-invalid="true"` on the input when it has an error, removed when it does not.
- `aria-describedby="error-id"` points at the error element. Screen readers read the error when the field has focus.
- The error element starts `hidden`; your JS toggles it.

---

## Implementation steps

### 1. Build the validator helper

Create `src/js/validate.js`:

```js
// src/js/validate.js

// A rule is: { name, test, message }
// test(value, allData) -> true (pass) | false (fail)

export const Rules = {
  required: (message = 'Required.') => ({ test: v => v != null && String(v).trim() !== '', message }),
  minLength: (n, message) => ({ test: v => String(v).length >= n, message: message ?? `Must be at least ${n} characters.` }),
  maxLength: (n, message) => ({ test: v => String(v).length <= n, message: message ?? `Must be at most ${n} characters.` }),
  email: (message = 'Enter a valid email.') => ({ test: v => /^\S+@\S+\.\S+$/.test(String(v).trim()), message }),
  url: (message = 'Must be a valid URL.') => ({ test: v => !v || /^https?:\/\/.+/.test(v), message }),
  slug: (message = 'Lowercase letters, numbers, hyphens only.') => ({
    test: v => /^[a-z0-9]+(?:-[a-z0-9]+)*$/.test(String(v)), message
  }),
  min: (n, message) => ({ test: v => Number(v) >= n, message: message ?? `Must be ≥ ${n}.` }),
  max: (n, message) => ({ test: v => Number(v) <= n, message: message ?? `Must be ≤ ${n}.` }),
  integer: (message = 'Must be a whole number.') => ({ test: v => Number.isInteger(Number(v)), message }),
  custom: (fn, message) => ({ test: fn, message })
}

// schema: { fieldName: [Rules.required(), Rules.email()], ... }
export function validate(data, schema, context = {}) {
  const errors = {}
  for (const [field, rules] of Object.entries(schema)) {
    const value = data[field]
    for (const rule of rules) {
      const ok = rule.test(value, data, context)
      if (!ok) { errors[field] = rule.message; break }  // one error per field
    }
  }
  return errors
}
```

This is ~30 lines but it is the entire validation engine for BQ Store.

### 2. Build the form painter

Create `src/js/form-paint.js` — it attaches errors to the DOM:

```js
// src/js/form-paint.js
export function paintErrors(form, errors) {
  for (const input of form.querySelectorAll('[name]')) {
    const name = input.name
    const errorEl = form.querySelector(`[data-error="${name}"]`)
    if (errors[name]) {
      input.setAttribute('aria-invalid', 'true')
      if (errorEl) { errorEl.textContent = errors[name]; errorEl.hidden = false }
    } else {
      input.removeAttribute('aria-invalid')
      if (errorEl) { errorEl.textContent = ''; errorEl.hidden = true }
    }
  }
  const firstInvalid = form.querySelector('[aria-invalid="true"]')
  firstInvalid?.focus()
}

// Wire "revalidate on input after first failed submit"
export function wireRevalidation(form, onValidate) {
  let everSubmitted = false

  form.addEventListener('submit', () => { everSubmitted = true })

  form.addEventListener('input', (e) => {
    if (!everSubmitted) return
    if (!e.target.matches('[name]')) return
    onValidate()
  })
}
```

And note the convention: every error `<p>` carries `data-error="fieldName"` that matches the input's `name`.

### 3. Refactor the login form

Replace the validation block in `main.js`:

```js
// src/js/main.js (top)
import { validate, Rules } from './validate.js'
import { paintErrors, wireRevalidation } from './form-paint.js'

const loginSchema = {
  email: [Rules.required('Email is required.'), Rules.email()],
  password: [Rules.required('Password is required.'), Rules.minLength(6)]
}

function currentValues() {
  return {
    email: emailEl.value.trim(),
    password: passwordEl.value
  }
}

function runValidation() {
  const errors = validate(currentValues(), loginSchema)
  paintErrors(form, errors)
  return Object.keys(errors).length === 0
}

wireRevalidation(form, runValidation)
```

Update the error markup to carry `data-error`:

```html
<p id="email-error" data-error="email" class="mt-1.5 text-xs text-danger" hidden></p>
<p id="password-error" data-error="password" class="mt-1.5 text-xs text-danger" hidden></p>
```

Replace the manual validation call in the submit handler with `runValidation()`. Everything else stays.

### 4. Refactor the product form

Add to `product-form.js`:

```js
import { validate, Rules } from './validate.js'
import { paintErrors } from './form-paint.js'

const productSchema = {
  name: [Rules.required('Name is required.'), Rules.maxLength(100)],
  price: [Rules.required('Price is required.'), Rules.integer(), Rules.min(0, 'Price must be ≥ 0.')],
  stock: [Rules.required('Stock is required.'), Rules.integer(), Rules.min(0)],
  imageUrl: [Rules.url()],
}
```

Replace the inline `validate()` and `paintErrors()` functions with the shared versions. The form's error `<p>` elements already use `id="e-name"` etc.; change them to `data-error="name"` to match.

### 5. Refactor the category form

Same swap as above. Add a **cross-field uniqueness rule** using `Rules.custom`:

```js
const existing = await Categories.list()
const selfId = initial.id
const uniqueName = Rules.custom(
  v => !existing.some(c => c.id !== selfId && c.name.toLowerCase() === String(v ?? '').toLowerCase().trim()),
  'A category with this name already exists.'
)
const uniqueSlug = Rules.custom(
  v => !existing.some(c => c.id !== selfId && c.slug === v),
  'A category with this slug already exists.'
)

const categorySchema = {
  name: [Rules.required('Name is required.'), uniqueName],
  slug: [Rules.required('Slug is required.'), Rules.slug(), uniqueSlug]
}
```

### 6. Inline error display rules

Every form now follows the same UX rules:

- On first submit with errors: paint all errors at once, move focus to the first.
- On subsequent keystrokes in an errored field: silently re-validate; hide the message as soon as the field becomes valid.
- On fields the user has not touched: do not show errors.

If you catch yourself writing "if field === 'email' ..." anywhere, stop — that is what the schema is for.

### 7. Success UX

Submitting a valid form does two things:

1. Immediately disables the submit button (to block double submits).
2. On completion, shows a toast, closes the modal, and re-renders.

If the network call fails (caught `err`), the button re-enables, the form stays open, and a danger toast shows the mapped error from the server. The user's data is not lost.

---

## Expected output

- Every form uses the schema + `validate()` + `paintErrors()` pattern.
- Typing into an errored field clears its error as soon as the value becomes valid.
- Fields the user has never touched do not show errors.
- Password requirements are enforced client-side but not re-announced to the user after login succeeds.
- A user who cannot see the screen can still fill out any form using only a screen reader and keyboard.

---

## Common mistakes

- **Validating on every keypress from the first render.** Pristine fields should not show errors.
- **Stopping at the first error.** Your `paintErrors` should mark every invalid field. Only the **focus** moves to the first.
- **Relying on `.reportValidity()`.** That brings back the browser's error balloon. Do not.
- **Using `pattern="..."` without a message.** The default browser message is vague. Pair every `pattern` with a JS rule + message.
- **Revalidating by re-binding listeners.** Bind once, call `runValidation()` inside.

---

## Challenge

1. Add a password strength meter to the login form — colored bar under the password field that fills as the password gets stronger. Score by: length ≥ 8, mixed case, numbers, symbols. Do not block weak passwords for the admin login — this is an admin tool and you trust the admin — but show the meter.
2. Add async uniqueness validation to the product form: when the user finishes typing a product name, check Firestore for an exact match (case-insensitive) and warn (not block) if one exists. Debounce the check by 400ms.
3. Write a single test-file `tests/validate.html` that runs a table of inputs through `validate()` and logs pass/fail. Prove at least 10 distinct rules.

Commit: `refactor(forms): centralize validation via schema + paintErrors`.
