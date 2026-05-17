# ⬡ JSON Studio Pro

A media-grade desktop tool to view, visualize, and export JSON files.

Built with Electron. Supports Windows, Mac, and Linux.

---

## Features

- Tree View with collapsible nodes and syntax highlighting
- JSONCrack-style card Visualizer with bezier connectors
- Metadata panel with auto-generated stat cards
- JSON to CSV export with deep flattening of nested objects
- Drag & drop or native file browser to open JSON files
- Pan-able visualizer canvas

---

## Step-by-Step: Build the EXE via GitHub

### Step 1 — Create a GitHub account
Go to https://github.com and sign up (free).

### Step 2 — Create a new repository
1. Click the **+** icon (top right) → **New repository**
2. Name it: `json-studio-pro`
3. Set it to **Public**
4. Click **Create repository**

### Step 3 — Upload the project files
In your new repo, create the following files by clicking **Add file → Create new file**:

```
json-studio-pro/
├── package.json
├── .gitignore
├── src/
│   ├── main.js
│   ├── preload.js
│   └── index.html
└── .github/
    └── workflows/
        └── build.yml
```

Copy-paste the contents of each file from the files provided.

### Step 4 — Trigger the build
1. Go to your repo → **Actions** tab
2. You will see **Build JSON Studio Pro** workflow
3. Click **Run workflow** → **Run workflow** (green button)
4. Wait 3–5 minutes for it to finish

### Step 5 — Download your EXE
1. Go to **Actions** tab → click the completed workflow run
2. Scroll down to **Artifacts**
3. Click **JSON-Studio-Pro-Windows** to download a `.zip`
4. Unzip it — inside is your `.exe` installer
5. Double-click the installer and follow the setup wizard

---

## Run locally (for developers)

```bash
# 1. Clone your repo
git clone https://github.com/YOUR_USERNAME/json-studio-pro.git
cd json-studio-pro

# 2. Install dependencies
npm install

# 3. Run in development mode
npm start

# 4. Build EXE manually
npm run build:win    # Windows
npm run build:mac    # Mac
npm run build:linux  # Linux
```

Built files will appear in the `dist/` folder.

---

## Requirements (local build only)
- Node.js 18 or later — https://nodejs.org
- npm (comes with Node.js)

No requirements needed if you use GitHub Actions to build.
