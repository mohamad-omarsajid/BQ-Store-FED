# Emmet Cheatsheet

Emmet is a built-in VS Code feature that expands abbreviations into HTML or CSS on Tab. Every HTML file in BQ Store can be scaffolded faster with it. Learn the ones in this list and you will type roughly a third of the characters a beginner types.

Press **Tab** immediately after typing the abbreviation.

---

## Document skeleton

| Type    | Expands to                                              |
| ------- | ------------------------------------------------------- |
| `!`     | Full `<!doctype html>` document with head, body, etc.   |
| `html:5`| Same as above, explicit.                                |

---

## Elements

| Type    | Expands to                                  |
| ------- | ------------------------------------------- |
| `div`   | `<div></div>`                               |
| `p`     | `<p></p>`                                   |
| `a`     | `<a href=""></a>`                           |
| `img`   | `<img src="" alt="">`                       |
| `form`  | `<form action=""></form>`                   |
| `input` | `<input type="text">`                       |
| `link`  | `<link rel="stylesheet" href="">`           |
| `script`| `<script></script>`                         |

---

## IDs, classes, attributes

| Type                    | Expands to                                                |
| ----------------------- | --------------------------------------------------------- |
| `div#app`               | `<div id="app"></div>`                                    |
| `div.card`              | `<div class="card"></div>`                                |
| `div.card.shadow`       | `<div class="card shadow"></div>`                         |
| `a[href="/login"]`      | `<a href="/login"></a>`                                   |
| `input[type="email" required]` | `<input type="email" required>`                    |

---

## Nesting with `>`, siblings with `+`, climb with `^`

| Type                                  | Expands to                                                               |
| ------------------------------------- | ------------------------------------------------------------------------ |
| `ul>li*3`                             | `<ul><li></li><li></li><li></li></ul>`                                   |
| `header+main+footer`                  | Three sibling landmarks.                                                 |
| `div.row>div.col*2`                   | One row with two columns.                                                |
| `ul>li*3^div`                         | Climbs out of `<ul>` and appends a sibling `<div>` after it.             |

---

## Multiplication and placeholders

| Type                                  | Expands to                                                               |
| ------------------------------------- | ------------------------------------------------------------------------ |
| `li*5`                                | 5 empty `<li>`s.                                                         |
| `li.item$*5`                          | `.item1 .item2 .item3 .item4 .item5`. `$` is the running number.         |
| `li{Item $}*3`                        | `<li>Item 1</li><li>Item 2</li><li>Item 3</li>`. Braces set content.     |
| `a[href="/p/$"]*3`                    | Links `/p/1 /p/2 /p/3`.                                                  |

---

## BQ Store scaffolds you will actually use

**Login form field (label + input + error):**

```text
div>label[for="email"]{Email}+input#email[type="email" required]+p.error[data-error="email"][hidden]
```

Expands to:

```html
<div>
  <label for="email">Email</label>
  <input type="email" id="email" required>
  <p class="error" data-error="email" hidden></p>
</div>
```

**Dashboard shell skeleton:**

```text
body>a.skip-link[href="#main"]{Skip}+div.app-shell>(header.topbar>div.brand+nav.user)+(aside.sidebar>nav>ul>li*2>a[href="#"])+main#main[tabindex="-1"]
```

Expands to the whole shell from Module 09.

**Product card (roughly):**

```text
article.card>div.image>img[src alt loading="lazy"]^div.body>h3+p.price
```

---

## Formula: think in trees

Every HTML tree is:

1. The element you want.
2. `>` its children.
3. `+` its siblings.
4. Multiply with `*N`.

Write the tree out loud, then translate the words to symbols. Practice by rewriting one file per week from the booklet using pure Emmet. Within three weeks you will not want to type HTML any other way.
