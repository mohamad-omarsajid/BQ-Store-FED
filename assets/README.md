# Booklet assets

This folder is reserved for supporting assets referenced by the modules — diagrams, screenshots, annotated Figma exports, and sample images.

## Recommended contents

```
assets/
├── diagrams/
│   ├── architecture-overview.png      # One-page system diagram (Module 01)
│   ├── data-model.png                 # Firestore collections (Module 12)
│   └── render-loop.png                # State → render → DOM (Module 14)
├── figma-exports/
│   ├── login.png                      # Final login screen export
│   ├── dashboard-products.png         # Products view
│   └── dashboard-categories.png       # Categories view
└── screenshots/
    ├── lighthouse-login.png           # Passing audit proof
    └── lighthouse-dashboard.png
```

## Why this lives in `bq-store-booklet/assets/` and not in `design/`

The project that students build has its own `design/` folder at the project root. That folder belongs to the student. The booklet's own illustrative assets live here, inside the booklet, so copying the booklet into a new course instance is one step.

## Adding assets

1. Keep images under 300KB each. Use WebP or optimized PNG.
2. Reference with relative markdown links: `![Architecture](../assets/diagrams/architecture-overview.png)`.
3. Commit the source file alongside (an `.excalidraw`, `.fig`, or `.drawio` file) so future instructors can edit.
