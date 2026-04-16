# Module 00 — Environment Setup

**Estimated time:** 60–90 minutes.
**Goal:** a dev machine that is ready for every later module. When you finish, you should be able to open a folder in VS Code, edit HTML, preview it in a browser on save, commit to Git, push to GitHub, and open the Firebase console.

---

## Prerequisites

- A computer with Windows, macOS, or Linux.
- Administrator permission to install software.
- A working internet connection.
- A Google account (for Firebase) and a GitHub account.

You do **not** need Node.js for the first half of this course. You only need it in Module 05 *if* you choose the Tailwind CLI path, and in Module 16 if you deploy with the Firebase CLI. The booklet will tell you exactly when.

---

## Concepts to understand before starting

Before installing anything, make sure you know the following. You do not need to memorize syntax yet — just the role of each tool.

- **Editor vs. browser:** VS Code is where you write files. The browser is where you preview them. They are different processes that communicate only through the file system.
- **File vs. URL:** Opening `index.html` by double-clicking it uses the `file://` protocol. This breaks JavaScript modules, relative fetches, and service workers. Always serve files through a dev server like **Live Server**, which uses `http://`.
- **Git vs. GitHub:** Git is the tool on your machine that tracks changes. GitHub is a hosting service for Git repositories. You can use Git without GitHub, but in this course you will use both.
- **Firebase:** A Google-hosted bundle of services. You will use only **Authentication** (to log admins in) and **Cloud Firestore** (to store data). Everything else is off.

---

## Implementation steps

### 1. Install VS Code

Download from <https://code.visualstudio.com> and install with default options.

**Why VS Code:** it has first-class Tailwind support, a built-in terminal, Emmet support baked in, and a huge library of extensions. You can use other editors but the shortcuts and screenshots in this booklet assume VS Code.

Install these extensions inside VS Code (Extensions panel on the left sidebar, or `Ctrl+Shift+X` / `Cmd+Shift+X`):

| Extension | Publisher | Why |
| --------- | --------- | --- |
| Live Server | Ritwick Dey | Serves your HTML on a real local URL and reloads on save. |
| Tailwind CSS IntelliSense | Tailwind Labs | Autocompletes utility classes and shows the generated CSS on hover. |
| Error Lens | Phil Hindle | Shows errors and warnings inline instead of forcing you into the Problems panel. |
| Prettier - Code formatter | Prettier | Consistent formatting on save. |
| GitLens | GitKraken | Shows who changed which line and when, inline. |

Open Settings (`Ctrl+,` / `Cmd+,`), search `format on save`, and enable it. Search `default formatter` and set it to Prettier.

### 2. Install Git

- **Windows:** download from <https://git-scm.com> and accept defaults, except pick VS Code as the default editor when asked.
- **macOS:** run `xcode-select --install` in Terminal, which installs Git along with other command-line tools.
- **Linux:** `sudo apt install git` or the equivalent for your distro.

Verify:

```bash
git --version
```

You should see something like `git version 2.45.0`. If you see a "command not found" error, the install did not finish — re-run it.

Set your identity once:

```bash
git config --global user.name "Your Name"
git config --global user.email "your-github-email@example.com"
```

These values go into every commit you make. Use the same email as your GitHub account so GitHub links commits to your profile.

### 3. Create a GitHub account and set up SSH (optional but recommended)

- Sign up at <https://github.com>.
- Follow the GitHub guide "Generating a new SSH key" if you want passwordless pushes. If you skip this, HTTPS with a personal access token also works. Either is fine for this course.

### 4. Create the project folder

Make a folder on your computer:

- **Windows:** `C:\dev\bq-store`
- **macOS/Linux:** `~/dev/bq-store`

Open it in VS Code:

```bash
cd ~/dev/bq-store   # or your Windows path
code .
```

`code .` opens the current directory in VS Code. If the `code` command is not found on macOS, open VS Code, then press `Cmd+Shift+P` and run **Shell Command: Install 'code' command in PATH**.

Inside VS Code, create a minimal file tree. Use the Explorer panel, right-click, New File / New Folder.

```text
bq-store/
├── index.html
├── dashboard.html
├── .gitignore
└── src/
    ├── css/
    ├── js/
    └── assets/
```

Leave the HTML files empty for now. We will fill them in Module 04.

### 5. Initialize Git

Open the VS Code terminal (`Ctrl+` \` `).

```bash
git init
git branch -M main
```

Why `-M main`: some older Git installs default to `master`. GitHub uses `main`. Align with GitHub.

Create `.gitignore` with this content:

```gitignore
# OS
.DS_Store
Thumbs.db

# Editor
.vscode/
.idea/

# Env & secrets
.env
.env.local
*.log

# Build output (if you use Tailwind CLI later)
dist/
node_modules/

# Firebase
.firebase/
firebase-debug.log
```

Why each line: `.DS_Store` is macOS junk. `.env` files contain secrets. `node_modules` is gigabytes of dependencies that anyone can re-install from `package.json`. Never commit derived or secret files.

### 6. Create the GitHub repo and push

On GitHub, click **New repository**. Name it `bq-store`. Do **not** initialize it with a README or `.gitignore` — you already have those locally.

Back in VS Code terminal:

```bash
git add .
git commit -m "chore: initial project scaffold"
git remote add origin git@github.com:YOUR-USERNAME/bq-store.git
git push -u origin main
```

If the push fails with an authentication error, your SSH key or personal access token is not set up. Read the GitHub docs for your chosen method and try again. Do not force-push to work around auth failures.

### 7. Verify Live Server works

Paste this placeholder into `index.html`:

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <title>BQ Store</title>
  </head>
  <body>
    <h1>BQ Store — setup verified.</h1>
  </body>
</html>
```

Right-click `index.html` → **Open with Live Server**. A browser tab opens at `http://127.0.0.1:5500/` (or similar). Change the text inside `<h1>` and save. The browser should reload automatically.

If it does not reload, check the bottom-right corner of VS Code for a **Port: 5500** indicator. If Live Server did not start, the extension did not install correctly.

### 8. Create a Firebase project

1. Go to <https://console.firebase.google.com>.
2. Click **Add project**. Name it `bq-store-<your-initials>`. Disable Google Analytics (not needed for this course).
3. Inside the project, click **Build → Authentication → Get started**, then enable **Email/Password** as a sign-in method.
4. Click **Build → Firestore Database → Create database**. Start in **production mode**. Pick the region closest to you.
5. Click **Project settings (gear icon) → General → Your apps → Add app → Web** (`</>`). Register a nickname like `bq-store-web`. Copy the Firebase config object — you will need it in Module 12.

Store the config values in a file called `.env.example` at the root of your project. This file is committed to Git as a template and contains **placeholder** values only:

```dotenv
# .env.example — safe to commit; contains placeholders only.
# Copy this file to `.env` (not committed) and fill in your real values.
FIREBASE_API_KEY=
FIREBASE_AUTH_DOMAIN=
FIREBASE_PROJECT_ID=
FIREBASE_STORAGE_BUCKET=
FIREBASE_MESSAGING_SENDER_ID=
FIREBASE_APP_ID=
```

> Because this course ships pure HTML/JS to the browser, your Firebase config will eventually be visible to anyone who views the site. Security comes from **Firestore rules**, not from hiding the config. We cover this in Module 12.

---

## Expected output

- Running `git status` in your project folder shows a clean working tree.
- Running `git log --oneline` shows at least one commit.
- Opening `index.html` in Live Server displays "BQ Store — setup verified." in the browser.
- Your Firebase console shows a project with Authentication enabled and Firestore created.

---

## Common mistakes

- **"I double-clicked index.html and it opened."** That is `file://`. You need `http://` via Live Server or later modules will break silently.
- **Committing `.env` to GitHub.** Once a secret is in Git history, it is effectively public. Rotate the keys immediately in the Firebase console and remove the file with a follow-up commit.
- **Using two different GitHub emails.** Your commits will not link to your profile. Set `user.email` once and stick with it.
- **Picking a Firestore region far from your users.** This adds latency. For this course, pick the region closest to you.

---

## Challenge

1. Add a second commit that changes the `<h1>` to your name. Push it.
2. In a new terminal, clone the repo into a different folder and open `index.html`. Prove that Git tracked your change.
3. Create a second branch called `sandbox`, push it, and open a Pull Request from `sandbox` into `main` with the title `chore: sandbox branch`. Do not merge it — we will use it in later modules.

If you cannot do all three from memory after reading this module once, re-read step 5 and 6. Every module in this booklet assumes you can round-trip a change through Git and GitHub without looking it up.
