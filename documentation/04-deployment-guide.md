# CipherStack — Deployment Guide

CipherStack is a single `index.html` file. No build process, no package manager, no server required. Deployment takes under 2 minutes on any static hosting platform.

---

## Option 1: Vercel (Recommended — Free, Instant)

### Method A: Drag & Drop (No account setup needed)

1. Go to [vercel.com](https://vercel.com)
2. Sign in with GitHub, GitLab, or email
3. From the dashboard, click **"Add New → Project"**
4. At the bottom of the page, look for **"Or deploy from your computer"** and drag your folder containing `index.html` onto the drop zone
5. Vercel auto-detects it as a static site and deploys in ~10 seconds
6. You get a live URL like: `https://cipherstack-abc123.vercel.app`

### Method B: Vercel CLI

```bash
# Install Vercel CLI globally
npm install -g vercel

# Navigate to your project folder
cd path/to/your/folder

# Deploy
vercel

# Follow the prompts:
# - Set up and deploy? → Yes
# - Which scope? → Your account
# - Link to existing project? → No
# - Project name? → cipherstack (or anything)
# - Directory? → ./  (press Enter)
# - Override settings? → No

# Done — you get a live URL printed in the terminal
```

### Custom Domain on Vercel
1. In your Vercel project dashboard, go to **Settings → Domains**
2. Add your domain (e.g. `cipherstack.yourdomain.com`)
3. Add the CNAME record shown to your DNS provider
4. Vercel auto-provisions an SSL certificate

---

## Option 2: Netlify (Free, Also Great)

### Method A: Drag & Drop

1. Go to [netlify.com](https://netlify.com) and sign in
2. From the dashboard, scroll to the bottom: **"Want to deploy a new site without connecting to Git?"**
3. Drag your folder containing `index.html` onto the deploy drop zone
4. Done — live URL in seconds (e.g. `https://cipherstack-abc123.netlify.app`)

### Method B: Netlify CLI

```bash
npm install -g netlify-cli
cd path/to/your/folder
netlify deploy --prod --dir .
```

---

## Option 3: GitHub Pages (Free, Good for Open Source)

1. Create a new GitHub repository (public)
2. Upload your `index.html` to the root of the repo
3. Go to **Settings → Pages**
4. Under "Source", select **"Deploy from a branch"**
5. Choose branch: `main`, folder: `/ (root)`
6. Click Save — GitHub builds and deploys in ~1 minute
7. Your site is live at: `https://yourusername.github.io/repo-name`

---

## Option 4: Local / Offline Use

No internet? No problem (except CDN-loaded fonts/icons won't work).

### Simple local run:
Just double-click `index.html` — it opens in your default browser.

> ⚠️ Some browsers restrict local file behaviour. If icons don't appear, use a local server instead.

### Local server (Python):
```bash
cd path/to/your/folder
python3 -m http.server 8080
# Open http://localhost:8080 in your browser
```

### Local server (Node.js):
```bash
npx serve .
# Opens automatically at http://localhost:3000
```

---

## Offline / Self-Hosted Icons & Fonts

If you need the app to work **completely offline** (e.g. an internal network with no internet access), replace the CDN links at the top of `index.html`:

### Find these lines in `<head>`:
```html
<link href="https://fonts.googleapis.com/icon?family=Material+Icons" rel="stylesheet">
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@400;600&family=JetBrains+Mono&display=swap" rel="stylesheet">
```

### Replace with self-hosted versions:
1. Download Material Icons from [fonts.google.com/icons](https://fonts.google.com/icons) → click "Download family"
2. Download fonts from [fonts.google.com](https://fonts.google.com) → select font → Download family
3. Place font files in a `/fonts` folder next to `index.html`
4. Replace the `<link>` tags with `@font-face` declarations pointing to local files

---

## Environment Checklist Before Deploying

- [ ] `index.html` opens correctly in Chrome, Firefox, and Edge locally
- [ ] Icons render (requires CDN access or self-hosted fonts)
- [ ] Default 3 nodes appear on load
- [ ] Encrypt runs without errors with default settings
- [ ] Decrypt recovers original text (round-trip test)
- [ ] No browser console errors (open DevTools → Console tab)
- [ ] Tablet layout works (resize browser to ~800px wide)

---

## Post-Deployment

### Updating the app
- **Vercel/Netlify drag-and-drop:** Just drag the updated `index.html` again — it re-deploys automatically
- **GitHub Pages:** Commit and push the updated file to the `main` branch — deploys in ~1 minute
- **Vercel CLI:** Run `vercel --prod` again from the project folder

### Sharing
Once deployed, share the URL directly. No installation required for end users — it runs in any modern browser.
