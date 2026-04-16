# Module 03 — Figma Design Handoff

**Estimated time:** 90–120 minutes.
**Goal:** you can open a Figma file, extract exact spacing, typography, color, and component patterns, and translate those decisions into a written token table that you will use in every later module.

A developer who cannot read a Figma file guesses at pixel values and produces muddy UI. A developer who can read one produces UI that looks like the design on the first try.

---

## Prerequisites

- Module 01 complete. You understand what screens the app has.
- A free Figma account at <https://www.figma.com>.

---

## Concepts to understand before starting

### A. What a Figma file gives you

A Figma file is not a picture. It is a hierarchy of objects (frames, groups, components) with measured properties. The **Inspect** panel (right sidebar, with the file opened in view mode) exposes all of it: width, height, padding, font family, font weight, line height, color, border radius, and shadows.

Your job as a developer is to treat every visual decision in Figma as a **decision made for you** until you have a strong reason to change it. Do not guess `16px` vs `18px`. Read it.

### B. Design tokens

A design token is a named value: `color.surface`, `space.4`, `text.lg`, `radius.md`. Tokens are the bridge between design and code. In Tailwind, tokens map to:

- Colors → `theme.extend.colors`.
- Spacing → `theme.extend.spacing` (and default scale).
- Typography → `theme.extend.fontSize` and the utility classes.
- Radius → `theme.extend.borderRadius`.

If Figma says the surface color is `#FAFAFA`, that becomes `surface: '#FAFAFA'` in your Tailwind config, and you type `bg-surface` in your HTML. The moment a designer changes one token, the whole app updates. This is why tokens exist.

### C. Component thinking

Every repeated pattern in Figma is a candidate component. For BQ Store, expect:

- **Input field** (with label, placeholder, error state).
- **Button** (primary, secondary, destructive).
- **Card** (product tile).
- **Table row** (category list).
- **Modal** (create/edit form).
- **Toast** (success/error notification).

In React you would build these as components. In this course you will build them as **repeatable Tailwind patterns**: either a short JS factory function that returns an element, or a consistent class list you use everywhere.

### D. Spacing scale

A good design uses a small set of spacing values — typically multiples of 4px. If the Figma file uses `4, 8, 12, 16, 20, 24, 32, 40, 48, 64`, your Tailwind `spacing` scale should match that exactly. If Figma uses `17px` anywhere, that is a mistake in the design, not a new token.

---

## How to read a Figma file

Open the provided BQ Store Figma file (your instructor shares the link; if one is not provided, create your own using the reference screens below).

### Step 1 — Understand the frames

In the left panel, expand the Pages list. You should see at least:

- `Cover`
- `Login`
- `Dashboard / Products`
- `Dashboard / Categories`
- `Components`

Click through each one. At this point, do **not** try to measure anything. Just look at the layouts and note what is repeated.

### Step 2 — Extract the color tokens

Open the `Components` page. Find the color swatches. Click a swatch and read its HEX value from the right panel (**Fill** section).

Create a new file in your project: `design/tokens.md`. Fill in a table. Example with reasonable defaults you can adjust to match the actual Figma file:

```markdown
## Colors

| Token           | Hex       | Use                                  |
| --------------- | --------- | ------------------------------------ |
| surface         | #FAFAFA   | Page background                      |
| surface-raised  | #FFFFFF   | Cards, modals                        |
| text-primary    | #111827   | Headings, body                       |
| text-muted      | #6B7280   | Labels, hints                        |
| border          | #E5E7EB   | Dividers, input borders              |
| primary         | #111111   | Primary button background, links     |
| primary-hover   | #000000   | Primary button hover                 |
| danger          | #DC2626   | Destructive actions, errors          |
| success         | #16A34A   | Confirmation toasts                  |
```

Do this for every distinct color in the file. Name them by **role**, not by appearance. `primary` is better than `black`, because if the design later flips to a navy primary, the name still makes sense.

### Step 3 — Extract the typography scale

Select any heading in Figma. The right panel shows `font-family`, `font-weight`, `font-size`, `line-height`, and `letter-spacing`. Record them.

```markdown
## Typography

Font family: **Inter**, system-ui, -apple-system, sans-serif.

| Token    | Size / Line-height | Weight | Use                                  |
| -------- | ------------------ | ------ | ------------------------------------ |
| display  | 40 / 48            | 600    | Login page title                     |
| h1       | 28 / 36            | 600    | Section headers in dashboard         |
| h2       | 20 / 28            | 600    | Card titles                          |
| body     | 14 / 20            | 400    | Body text, labels                    |
| small    | 12 / 16            | 400    | Captions, hints, error messages      |
| button   | 14 / 20            | 500    | Button labels                        |
```

### Step 4 — Extract spacing and radii

Click any component, then **Option/Alt + hover** over adjacent elements to see the pixel distance between them. The **Auto layout** section shows the padding used inside the component.

```markdown
## Spacing (multiples of 4)

| Token | Value | Typical use                         |
| ----- | ----- | ----------------------------------- |
| 1     | 4px   | Icon-to-text gap                    |
| 2     | 8px   | Form field inner spacing            |
| 3     | 12px  | Stack of small elements             |
| 4     | 16px  | Card padding, section gaps          |
| 6     | 24px  | Section-to-section spacing          |
| 8     | 32px  | Major section break                 |
| 12    | 48px  | Page-level top/bottom               |

## Radius

| Token | Value | Use                                 |
| ----- | ----- | ----------------------------------- |
| sm    | 6px   | Inputs, small buttons               |
| md    | 10px  | Cards, modals                       |
| lg    | 16px  | Primary hero elements               |
| full  | 9999px| Avatars, pill badges                |
```

### Step 5 — Identify components

Walk through `Login`, `Dashboard / Products`, and `Dashboard / Categories`. List every repeated UI block:

```markdown
## Components

- **Button / primary** — black bg, white text, 10px radius, 12×20px padding.
- **Button / secondary** — white bg, border, 10px radius.
- **Button / destructive** — danger color text, no bg, underline on hover.
- **Input** — 14px text, 10px radius, 1px border (border token), focus ring 2px primary/20.
- **Product card** — image top, title + price below, 16px padding, 10px radius.
- **Category row** — table row with name, slug, product count, actions.
- **Modal** — 560px max-width, 24px padding, close button top-right.
- **Toast** — bottom-right, auto-dismiss 3s, color by status.
```

This list becomes your implementation checklist for Modules 08–11.

---

## Implementation steps

1. Create `design/tokens.md` with the four tables above, filled in from the actual Figma file you are given or creating.
2. If you are making your own Figma file (no instructor file provided), create it with the pages listed above, and publish a **view-only link**. Put the link in your `README.md` under a new "Design" section.
3. Commit: `docs(design): add design tokens and Figma link`.

If you are using an instructor-provided Figma file:

- Duplicate it to your own account (File → Duplicate). Do not edit the original.
- Put your duplicate's view-only link in `README.md`.

---

## Expected output

- `design/tokens.md` exists, committed, and contains the four tables filled from the actual Figma file.
- `README.md` has a "Design" section linking the Figma file.
- You can answer, without checking: "What is the input field's border radius?" and "Which spacing value is used between form fields?"

---

## Common mistakes

- **Copying color names from the swatch labels without thinking.** If the Figma swatch is named `black`, your token is still `primary` or `text-primary` depending on use. Name by **purpose**.
- **Transcribing `fontWeight: 700` as "bold".** Use the numeric value. Tailwind maps 400/500/600/700 directly.
- **Ignoring line height.** A 14px font with a 24px line height looks completely different from 14px with an 18px line height. Always record both.
- **Measuring adjacent elements by eye.** Use Alt/Option+hover every time. Guessing costs you half a day in Module 08.

---

## Challenge

1. Pick one component from the Figma file that is not in the list above (for example, a search input with a leading icon). Extract its tokens in the same way: spacing, radius, colors, typography.
2. Add it to `design/tokens.md` under a new section: "Additional components."
3. Write a one-paragraph explanation of how this component differs from the plain input. Save it in `design/notes.md`.

This primes you for Module 08, where you will implement the login page's input field from these numbers alone. If you cannot point at the exact tokens now, you cannot build from them later.
