# Module 08 — Login Page

**Estimated time:** 3–4 hours.
**Goal:** a complete, polished admin login screen that validates input, disables the button during submission, shows clear error states, locks out after repeated failures, and is fully keyboard-accessible. Firebase Auth comes in Module 12 — for now, the login function is a stub.

---

## Prerequisites

- Modules 04–07 complete.
- `ui.js` exposes `$`, `showToast`, and friends.
- You can read Figma tokens and translate them to Tailwind.

---

## Concepts to understand before starting

### A. Form UX principles that are not negotiable

1. **Labels above inputs.** Never placeholder-only. Placeholders disappear on type and are invisible to assistive tech.
2. **One primary action.** "Sign in" button is prominent. No secondary "Reset" or "Forgot" buttons competing for visual weight.
3. **Specific errors.** "Email is required" is useful. "Invalid input" is not.
4. **Inline errors, not alerts.** Errors appear next to the field they describe.
5. **Disable the submit button while in flight.** A user double-clicking the button should not submit twice.
6. **Show loading state.** "Signing in..." or a spinner. A static button during a 2-second network round trip looks broken.
7. **Keep email on failure, clear password.** If the password was wrong, keep the email so the user does not retype it. The browser may do this for you with `autocomplete`; verify.

### B. Lockout policy

After **5 consecutive failed attempts**, lock the form for **30 seconds**. Show a countdown in the status area. This is the same policy as the existing React app at [`src/admin/useAdminAuth.js:37`](../../src/admin/useAdminAuth.js#L37) — not because you are copying it, but because it's a sensible default.

Why in the client: this is UX, not security. Real rate limiting must happen on Firebase's side (and it does — Firebase Auth enforces its own limits). The client lockout protects against accidental lockouts and makes the failure mode visible.

### C. Accessibility constraints

- `aria-live="polite"` region for status messages.
- `aria-describedby` linking each input to its error element.
- Error messages announced when they appear (happens automatically when the live region's text changes).
- Focus stays on the failed field (do not move focus on error).

---

## Implementation steps

### 1. Finalize the HTML

You already have a working structure from Modules 04–06. Verify it matches the following and update if needed. Pay attention to every attribute.

```html
<body class="bg-surface font-sans text-text-primary antialiased">
  <main class="min-h-screen grid lg:grid-cols-[420px_1fr]">

    <section class="hidden lg:flex flex-col justify-between p-10 bg-white border-r border-border"
             aria-labelledby="brand-title">
      <div class="flex items-center gap-3">
        <div class="size-8 rounded-md bg-black/5 grid place-items-center">
          <img src="/src/assets/icons/logo.svg" alt="" class="size-4" />
        </div>
        <span class="text-sm font-semibold tracking-wide">BQ Store</span>
      </div>
      <div>
        <p class="text-xs font-medium uppercase tracking-widest text-text-muted mb-4">Admin Console</p>
        <h1 id="brand-title" class="text-display mb-4">Manage your<br/>store with ease.</h1>
        <p class="text-sm text-text-muted max-w-[32ch]">Products and categories. One console. No noise.</p>
      </div>
      <p class="text-xs text-text-muted/60">&copy; 2025 BQ Store</p>
    </section>

    <section class="flex items-center justify-center p-6" aria-labelledby="login-title">
      <div class="w-full max-w-sm">
        <h2 id="login-title" class="text-h1 mb-1">Sign in</h2>
        <p class="text-sm text-text-muted mb-8">Enter your credentials to access the admin panel.</p>

        <div id="login-alert" role="alert" hidden
             class="mb-4 rounded-md bg-danger-soft text-danger px-3 py-2 text-sm"></div>

        <form id="login-form" class="space-y-4" novalidate>
          <fieldset class="space-y-4 disabled:opacity-60">
            <legend class="visually-hidden">Credentials</legend>

            <div>
              <label for="email" class="block text-xs font-medium uppercase tracking-wide text-text-muted mb-1.5">Email</label>
              <input id="email" name="email" type="email" required autocomplete="email"
                     aria-describedby="email-error"
                     class="input"
                     placeholder="admin@bqstore.com" />
              <p id="email-error" class="mt-1.5 text-xs text-danger" hidden></p>
            </div>

            <div>
              <label for="password" class="block text-xs font-medium uppercase tracking-wide text-text-muted mb-1.5">Password</label>
              <div class="relative">
                <input id="password" name="password" type="password" required minlength="6"
                       autocomplete="current-password"
                       aria-describedby="password-error"
                       class="input pr-12"
                       placeholder="••••••••" />
                <button type="button" id="toggle-password"
                        class="absolute inset-y-0 right-2 px-2 text-text-muted hover:text-text-primary"
                        aria-label="Show password" aria-pressed="false">
                  <svg aria-hidden="true" class="size-4"><!-- eye icon --></svg>
                </button>
              </div>
              <p id="password-error" class="mt-1.5 text-xs text-danger" hidden></p>
            </div>
          </fieldset>

          <button type="submit" id="submit-btn" class="btn-primary w-full">
            <span id="submit-label">Sign in</span>
          </button>

          <p id="form-status" class="text-xs text-text-muted text-center min-h-[1rem]"
             role="status" aria-live="polite"></p>
        </form>
      </div>
    </section>
  </main>

  <div id="toast-region" class="fixed bottom-4 right-4 space-y-2 w-[calc(100%-2rem)] max-w-sm pointer-events-none z-50"
       role="status" aria-live="polite"></div>

  <script type="module" src="/src/js/main.js"></script>
</body>
```

New things compared to Module 05:

- A show/hide password toggle with `aria-pressed` for its state.
- A `<fieldset disabled>` pattern — setting `fieldset.disabled = true` disables every input inside it in one line.
- A global `#login-alert` region for server-side errors ("Invalid credentials", "Too many attempts"). This is separate from per-field errors.

### 2. The validation layer

Replace `main.js`'s body with this expanded version. Read every line.

```js
// src/js/main.js
import { $, on, showToast } from './ui.js'

const form = $('#login-form')
const fieldset = form.querySelector('fieldset')
const emailEl = $('#email')
const passwordEl = $('#password')
const emailError = $('#email-error')
const passwordError = $('#password-error')
const alertBox = $('#login-alert')
const submitBtn = $('#submit-btn')
const submitLabel = $('#submit-label')
const status = $('#form-status')
const togglePw = $('#toggle-password')

let failedAttempts = 0
let lockedUntil = 0
let countdownTimer = null

// --- Validation ---
const validators = {
  email: (v) => {
    if (!v.trim()) return 'Email is required.'
    if (!/^\S+@\S+\.\S+$/.test(v.trim())) return 'Enter a valid email.'
    return null
  },
  password: (v) => {
    if (!v) return 'Password is required.'
    if (v.length < 6) return 'Password must be at least 6 characters.'
    return null
  }
}

function setFieldError(errorEl, message) {
  if (message) {
    errorEl.textContent = message
    errorEl.hidden = false
    errorEl.parentElement.querySelector('input')?.setAttribute('aria-invalid', 'true')
  } else {
    errorEl.textContent = ''
    errorEl.hidden = true
    errorEl.parentElement.querySelector('input')?.removeAttribute('aria-invalid')
  }
}

function validateAll() {
  const emailMsg = validators.email(emailEl.value)
  const passwordMsg = validators.password(passwordEl.value)
  setFieldError(emailError, emailMsg)
  setFieldError(passwordError, passwordMsg)
  return !emailMsg && !passwordMsg
}

// Clear field error on input (after the first failed submit)
on(emailEl, 'input', () => { if (!emailError.hidden) setFieldError(emailError, validators.email(emailEl.value)) })
on(passwordEl, 'input', () => { if (!passwordError.hidden) setFieldError(passwordError, validators.password(passwordEl.value)) })

// --- Password visibility toggle ---
on(togglePw, 'click', () => {
  const isHidden = passwordEl.type === 'password'
  passwordEl.type = isHidden ? 'text' : 'password'
  togglePw.setAttribute('aria-pressed', String(isHidden))
  togglePw.setAttribute('aria-label', isHidden ? 'Hide password' : 'Show password')
})

// --- Lockout handling ---
function startCountdown() {
  clearInterval(countdownTimer)
  countdownTimer = setInterval(() => {
    const remaining = Math.max(0, Math.ceil((lockedUntil - Date.now()) / 1000))
    if (remaining === 0) {
      clearInterval(countdownTimer)
      fieldset.disabled = false
      submitBtn.disabled = false
      alertBox.hidden = true
      status.textContent = ''
    } else {
      status.textContent = `Locked. Try again in ${remaining}s.`
    }
  }, 500)
}

function enforceLockout() {
  if (Date.now() < lockedUntil) {
    fieldset.disabled = true
    submitBtn.disabled = true
    startCountdown()
    return true
  }
  return false
}

// --- Submit ---
on(form, 'submit', async (event) => {
  event.preventDefault()
  alertBox.hidden = true

  if (enforceLockout()) return
  if (!validateAll()) {
    // Focus the first invalid field
    const firstInvalid = form.querySelector('[aria-invalid="true"]')
    firstInvalid?.focus()
    return
  }

  const email = emailEl.value.trim()
  const password = passwordEl.value

  setLoading(true)
  try {
    await mockLogin(email, password)
    failedAttempts = 0
    showToast({ type: 'success', message: 'Welcome back.' })
    window.location.href = '/dashboard.html'
  } catch (err) {
    failedAttempts += 1
    passwordEl.value = ''                         // Always clear password on failure
    alertBox.textContent = err.message
    alertBox.hidden = false
    passwordEl.focus()

    if (failedAttempts >= 5) {
      lockedUntil = Date.now() + 30_000
      enforceLockout()
    }
  } finally {
    setLoading(false)
  }
})

function setLoading(isLoading) {
  submitBtn.disabled = isLoading
  submitLabel.textContent = isLoading ? 'Signing in…' : 'Sign in'
}

// --- Mock auth until Module 12 ---
function mockLogin(email, password) {
  return new Promise((resolve, reject) => {
    setTimeout(() => {
      if (email === 'admin@bqstore.com' && password === 'admin123') resolve()
      else reject(new Error('Invalid email or password.'))
    }, 600)
  })
}
```

Read carefully. The logic is:

1. **Block submits while locked.**
2. **Validate before hitting the network.** Fast feedback.
3. **Focus the first invalid field**, so a screen reader user hears the error.
4. **Clear the password on any failure.** Keep email for retries.
5. **Count failures. Lock after 5. Countdown publicly visible via `aria-live`.**
6. **Always reset the loading state in `finally`.** Without `finally`, a rejected promise leaves the button stuck.

### 3. Test matrix

Exercise each of these by hand. Do not skip. Each one is a real user flow.

| Scenario | Expected |
| -------- | -------- |
| Submit empty form | Both fields show errors. Focus lands on email. |
| Enter invalid email, valid password | Email error. Password error cleared. |
| Enter valid creds (admin@bqstore.com / admin123) | Loading state → toast → navigation. |
| Enter valid email, wrong password | Alert at top. Password field cleared and focused. |
| Fail 5 times | Form disables. Countdown ticks. Toast does not re-appear on each failure. |
| Tab through the form | Label, field, error (if visible), next field, show/hide, submit. |
| Submit with Enter on a focused input | Same as click. Button does not submit twice if Enter is held. |
| Narrow browser to 360px | Brand panel hidden. Form centered. Inputs full-width. |

---

## Expected output

- Login page passes every row in the test matrix.
- Submitting a bad password five times locks the form for 30 seconds with a visible countdown.
- Tab order is exactly as described.
- Lighthouse Accessibility score ≥ 95 on the login page.

---

## Common mistakes

- **Moving focus on error.** Do not `.focus()` on a successful submit or while the user is typing. Focus only on the first invalid field after a failed submit.
- **Showing all errors before the user touches anything.** Validate on submit, not on page load. Re-validate on input only for fields that already errored.
- **Clearing email on failure.** Do not. The user's email is probably right; only the password is wrong.
- **Hiding the lockout countdown.** If you lock the form silently, users assume the app is broken.
- **Using `required` without `novalidate`.** Without `novalidate`, the browser's own error balloon will appear first and your custom error will never show.

---

## Challenge

1. Add a "Caps Lock is on" hint that appears next to the password label while the user is typing with Caps Lock on. Use the `getModifierState` method on a KeyboardEvent.
2. Make the login page remember the last-used email in `localStorage` (not the password). On next visit, pre-fill the email. Respect an "autocomplete off" mode: add a checkbox "Don't remember me" that opts out.
3. Write a short note in `design/notes.md` explaining why the password is **not** remembered, even though browsers can do this for you via `autocomplete="current-password"`. Hint: admin context, shared machine, threat model.

Commit: `feat(login): validation, lockout, password toggle, a11y polish`.
