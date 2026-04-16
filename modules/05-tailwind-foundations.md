# Module 05 — Tailwind Foundations

**Estimated time:** 3–4 hours.
**Goal:** you can set up Tailwind CSS for BQ Store, wire your design tokens into the config, and style any element using utilities without hand-writing custom CSS for 90%+ of cases.

---

## Prerequisites

- Module 03 (tokens) and 04 (semantic HTML) complete.
- `design/tokens.md` is populated from the Figma file.
- `index.html` and `dashboard.html` exist with semantic structure.

---

## Concepts to understand before starting

### A. Utility-first CSS

Instead of writing `.login-button { padding: 12px 20px; background: #111; }` in a separate CSS file, you apply utilities directly in the HTML: `<button class="px-5 py-3 bg-black">`.

Why this is not "inline styles with extra steps":

- Utilities are **constrained** — `py-3` is `12px` because your config says so. You cannot accidentally write `padding-top: 13px`.
- Utilities are **composable** — `hover:bg-gray-800 focus-visible:ring-2 ring-black/20 transition` stacks behaviors that would each need a CSS rule otherwise.
- Utilities are **searchable** — `grep "py-3"` finds every 12px vertical padding in the project. Try that with ad-hoc CSS.

The downside: long class strings. We mitigate this with component extraction (Module 10) and `@apply` sparingly (below).

### B. The two ways to use Tailwind

**Path 1 — CDN (easy, fine for learning):**

```html
<script src="https://cdn.tailwindcss.com"></script>
```

Drop this in your `<head>`. Tailwind runs in the browser, reads your HTML, and generates the CSS. No build step. The browser pays a tax on every page load.

Use this until Module 12.

**Path 2 — CLI build (production):**

```bash
npm install -D tailwindcss
npx tailwindcss init
```

Creates `tailwind.config.js`. You run:

```bash
npx tailwindcss -i src/css/input.css -o dist/tailwind.css --watch
```

The output is a static CSS file that contains only the utilities you actually used. Ship this.

Use this in Module 16 when you deploy.

This module covers both paths. Use CDN for now; switch to CLI in the final module.

### C. Responsive prefixes

Tailwind is **mobile-first**. A utility with no prefix applies to every screen size. A prefix narrows it to that size and up.

| Prefix | Min width | Typical device              |
| ------ | --------- | --------------------------- |
| (none) | 0px       | Phone, default              |
| `sm:`  | 640px     | Large phone, small tablet   |
| `md:`  | 768px     | Tablet portrait             |
| `lg:`  | 1024px    | Tablet landscape, small laptop |
| `xl:`  | 1280px    | Desktop                     |
| `2xl:` | 1536px    | Large desktop               |

Read `flex-col md:flex-row` as: stack vertically by default, switch to a row at 768px and above.

### D. State variants

You attach variants before a utility to control when it applies:

- `hover:bg-gray-800`
- `focus-visible:ring-2` (the new, correct version — do **not** use plain `focus:ring` for keyboard focus styling)
- `disabled:opacity-50`
- `aria-expanded:rotate-180` (available in Tailwind 3.2+; we use this for the user menu chevron)

Use `focus-visible:` instead of `focus:` so the ring appears only for keyboard users, not for mouse clicks.

### E. Dark mode (optional in this course)

We default to a light-only UI. If you implement dark mode, set `darkMode: 'class'` in the config and toggle a `dark` class on `<html>`. The existing React project in this repo uses dark mode — you can skip it for BQ Store unless you finish early.

---

## Implementation steps

### 1. Add Tailwind via CDN

In both `index.html` and `dashboard.html`, add inside `<head>`:

```html
<script src="https://cdn.tailwindcss.com"></script>

<script>
  // Tailwind config — must come AFTER the CDN script.
  tailwind.config = {
    theme: {
      extend: {
        colors: {
          surface: '#FAFAFA',
          'surface-raised': '#FFFFFF',
          'text-primary': '#111827',
          'text-muted': '#6B7280',
          border: '#E5E7EB',
          primary: { DEFAULT: '#111111', hover: '#000000' },
          danger: { DEFAULT: '#DC2626', soft: '#FEE2E2' },
          success: { DEFAULT: '#16A34A', soft: '#DCFCE7' }
        },
        fontFamily: {
          sans: ['Inter', 'system-ui', '-apple-system', 'sans-serif']
        },
        fontSize: {
          display: ['2.5rem', { lineHeight: '3rem', letterSpacing: '-0.02em', fontWeight: 600 }],
          h1: ['1.75rem', { lineHeight: '2.25rem', fontWeight: 600 }],
          h2: ['1.25rem', { lineHeight: '1.75rem', fontWeight: 600 }]
        },
        borderRadius: {
          sm: '6px',
          md: '10px',
          lg: '16px'
        },
        boxShadow: {
          card: '0 1px 2px rgba(0,0,0,0.04), 0 4px 12px rgba(0,0,0,0.04)'
        }
      }
    }
  }
</script>
```

Values must match your `design/tokens.md`. If they do not, one of the two is wrong — fix the source, not the copy.

Why this matters: every utility you type now inherits these values. `bg-primary` → `#111111`. `text-h1` → 28/36 weight 600. You never hardcode a hex in your HTML.

### 2. Style the login page

Replace your plain `<body>` content from Module 04 with the Tailwind-styled version. The goal: match your Figma login screen within 95% before hand-adjusting.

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
        <p class="text-xs font-medium uppercase tracking-widest text-text-muted mb-4">
          Admin Console
        </p>
        <h1 id="brand-title" class="text-display mb-4">
          Manage your<br />store with ease.
        </h1>
        <p class="text-sm text-text-muted max-w-[32ch]">
          Products and categories. One console. No noise.
        </p>
      </div>

      <p class="text-xs text-text-muted/60">
        &copy; 2025 BQ Store
      </p>
    </section>

    <section class="flex items-center justify-center p-6"
             aria-labelledby="login-title">
      <div class="w-full max-w-sm">
        <h2 id="login-title" class="text-h1 mb-1">Sign in</h2>
        <p class="text-sm text-text-muted mb-8">
          Enter your credentials to access the admin panel.
        </p>

        <form id="login-form" class="space-y-4" novalidate>
          <fieldset class="space-y-4">
            <legend class="visually-hidden">Credentials</legend>

            <div>
              <label for="email"
                     class="block text-xs font-medium uppercase tracking-wide text-text-muted mb-1.5">
                Email
              </label>
              <input
                id="email" name="email" type="email" required
                autocomplete="email"
                aria-describedby="email-error"
                class="w-full rounded-sm border border-border bg-white px-3.5 py-3 text-sm
                       focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-primary/20
                       focus-visible:border-primary/40 transition"
                placeholder="admin@bqstore.com"
              />
              <p id="email-error" class="mt-1.5 text-xs text-danger" hidden></p>
            </div>

            <div>
              <label for="password"
                     class="block text-xs font-medium uppercase tracking-wide text-text-muted mb-1.5">
                Password
              </label>
              <input
                id="password" name="password" type="password" required minlength="6"
                autocomplete="current-password"
                aria-describedby="password-error"
                class="w-full rounded-sm border border-border bg-white px-3.5 py-3 text-sm
                       focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-primary/20
                       focus-visible:border-primary/40 transition"
                placeholder="••••••••"
              />
              <p id="password-error" class="mt-1.5 text-xs text-danger" hidden></p>
            </div>
          </fieldset>

          <button
            type="submit"
            class="w-full rounded-md bg-primary px-5 py-3 text-sm font-medium text-white
                   hover:bg-primary-hover
                   focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-primary/30
                   disabled:opacity-60 disabled:cursor-not-allowed transition">
            Sign in
          </button>

          <p id="form-status"
             class="text-xs text-text-muted text-center min-h-[1rem]"
             role="status" aria-live="polite"></p>
        </form>
      </div>
    </section>
  </main>
</body>
```

Read each class and ask yourself: **why this and not something else?** If you cannot answer, re-read the token that defined it.

Examples of the reasoning you should be able to reproduce:

- `min-h-screen grid lg:grid-cols-[420px_1fr]` — full viewport height, two columns on desktop (fixed 420px brand, flexible form), single column below.
- `rounded-sm` on inputs — tokens say inputs are 6px. Buttons are `rounded-md` (10px). Different on purpose.
- `text-xs font-medium uppercase tracking-wide` on labels — small caps label style matches the Figma.
- `focus-visible:ring-2 ring-primary/20` — visible only for keyboard users, at 20% opacity so it does not overwhelm.

### 3. Extract a button component with `@apply` (only if using CLI path)

In Module 16 you will move from CDN to CLI. At that point, extract repeated patterns into component classes. Example `src/css/input.css`:

```css
@tailwind base;
@tailwind components;
@tailwind utilities;

@layer components {
  .btn {
    @apply inline-flex items-center justify-center gap-2 rounded-md px-5 py-3 text-sm font-medium transition focus-visible:outline-none focus-visible:ring-2;
  }
  .btn-primary {
    @apply btn bg-primary text-white hover:bg-primary-hover ring-primary/30;
  }
  .btn-secondary {
    @apply btn bg-white border border-border hover:bg-surface text-text-primary ring-primary/20;
  }
  .btn-danger {
    @apply btn text-danger hover:bg-danger-soft ring-danger/30;
  }
  .input {
    @apply w-full rounded-sm border border-border bg-white px-3.5 py-3 text-sm focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-primary/20 focus-visible:border-primary/40 transition;
  }
}
```

**Rule:** `@apply` only for patterns used **three or more times**. If a style is used twice, keep it inline. Premature extraction is a bigger sin than duplication.

### 4. Verify responsive behavior

With DevTools open, toggle device toolbar. Check at widths **360px, 640px, 768px, 1024px, 1440px**. The login should:

- At 360–1023px: single column, brand panel hidden (`hidden lg:flex`), form centered.
- At 1024px+: brand panel visible on the left, form to the right.
- Tap targets on mobile should be at least 44px tall. Your inputs (`py-3` + 14px line height ≈ 44px) pass.

---

## Expected output

- `index.html` looks within 5% of the Figma login design.
- No hardcoded hex values anywhere in your HTML.
- Tab order, focus rings, and screen reader output still work (verify again with the Accessibility panel).
- Lighthouse Accessibility score remains 95+.

---

## Common mistakes

- **Overriding tokens inline.** `style="color: #3b82f6"` in your HTML is a token leak. If Figma says you need a blue, add `brand-blue` to the config and use `text-brand-blue`.
- **Using `focus:` instead of `focus-visible:`.** Plain `focus:` shows a ring when a user *clicks* the button with a mouse, which looks broken. Always `focus-visible:`.
- **Putting all styles on the parent.** A `<div class="flex gap-4 p-6 ...">` wrapping a button that has none of its own utilities means the button breaks when moved. Style each element.
- **Mixing `space-y-*` with `gap-*`.** `space-y-*` adds margins between children. `gap-*` is grid/flex gap. On a flex or grid container, use `gap`. Anywhere else, `space-y`.
- **Forgetting the CDN config limitation.** CDN supports `theme.extend` but not `plugins`. If you need forms, typography, or aspect-ratio plugins, move to CLI.

---

## Challenge

1. Build a reusable **toast** component using only utilities. It should appear bottom-right on desktop, full-width at the top on mobile, and have three variants: neutral, success, danger. Do not style anything with hand-written CSS.
2. Add three toast-trigger buttons to the login page temporarily: "Show neutral", "Show success", "Show danger". Wire them up in Module 06.
3. Prove your design-token discipline: run `grep -R "#" index.html` and post the output in your commit message. There should be zero hex colors in the HTML. If there are, fix and commit again.

Commit: `feat(ui): login page styled with tokenized Tailwind utilities`.
