# Publishing Iris to the VS Code Marketplace
### End-to-end guide for `ekadet`

---

## Prerequisites

- Git installed
- Node.js installed (v18+) — check: `node -v`
- A GitHub account: github.com/ekadetov ✓
- A VS Marketplace publisher account: `ekadet` ✓

---

## Step 1 — Create the GitHub repo

Go to: https://github.com/new

Fill in:
- **Repository name:** `iris-eye-science-theme`
- **Description:** `A VSCode theme engineered from ophthalmology research`
- **Visibility:** Public
- **Do NOT** check "Add a README" (we already have one)

Click **Create repository**.

---

## Step 2 — Push the files

Open your terminal, navigate to the project folder, then:

```bash
cd iris-eye-science-theme

git init
git add .
git commit -m "Initial release: Iris Eye Science Theme v1.0.0"
git branch -M main
git remote add origin https://github.com/ekadetov/iris-eye-science-theme.git
git push -u origin main
```

---

## Step 3 — Get your Azure PAT token

This is what lets `vsce` publish on your behalf.

1. Go to: https://dev.azure.com
2. Sign in with the **same Microsoft account** as your Marketplace publisher
3. Top-right → click your avatar → **Personal Access Tokens**
4. Click **+ New Token**
5. Fill in:
   - **Name:** `vsce-publish`
   - **Organization:** All accessible organizations
   - **Expiration:** 1 year
   - **Scopes:** Custom defined → check **Marketplace → Manage**
6. Click **Create** → **copy the token immediately** (you won't see it again)

---

## Step 4 — Install vsce & publish

```bash
# Install the VS Code Extension CLI
npm install -g @vscode/vsce

# Log in with your publisher ID
vsce login ekadet
# Paste your PAT token when prompted

# Publish!
vsce publish
```

That's it. Your extension will be live at:
https://marketplace.visualstudio.com/items?itemName=ekadet.iris-eye-science-theme

It typically appears in search within **5–10 minutes**.

---

## Step 5 — Add the secret for auto-publishing (optional but recommended)

This lets GitHub Actions auto-publish whenever you push a version tag.

1. Go to: https://github.com/ekadetov/iris-eye-science-theme/settings/secrets/actions
2. Click **New repository secret**
3. Name: `VSCE_PAT`
4. Value: paste your PAT token
5. Click **Add secret**

Now whenever you want to release a new version:

```bash
# Bump version (patch = 1.0.0 → 1.0.1, minor = 1.0.0 → 1.1.0)
vsce publish patch
# or
vsce publish minor

# This auto-creates a git tag and triggers the GitHub Action
```

---

## Verify it worked

1. Go to: https://marketplace.visualstudio.com/manage/publishers/ekadet
2. You should see **Iris — Eye Science Theme** listed
3. In VSCode: `⌘⇧X` → search `Iris Eye Science ekadet` → should appear

---

## Quick reference

| Command | What it does |
|---------|-------------|
| `vsce login ekadet` | Authenticate |
| `vsce publish` | Publish current version |
| `vsce publish patch` | Bump 1.0.0 → 1.0.1 and publish |
| `vsce publish minor` | Bump 1.0.0 → 1.1.0 and publish |
| `vsce package` | Build `.vsix` file without publishing |
| `vsce ls` | List files that will be included |

---

## File structure (what's in the repo)

```
iris-eye-science-theme/
├── themes/
│   └── iris-color-theme.json   ← the actual theme
├── .github/
│   └── workflows/
│       └── publish.yml         ← auto-publish on git tag
├── package.json                ← extension manifest
├── README.md                   ← marketplace listing page
├── CHANGELOG.md
├── LICENSE
├── icon.png                    ← 128×128 marketplace icon
├── .vscodeignore               ← files excluded from package
└── .gitignore
```
