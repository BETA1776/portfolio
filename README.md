# Krish Rajput — Portfolio

Dark mode portfolio. Single HTML file. Zero build step. Deploys in under 2 minutes.

---

## STEP-BY-STEP: Push to GitHub + Deploy on Vercel

### PART 1 — Set up Git on your machine (one time only)

**Check if Git is already installed:**
```bash
git --version
```
If you see a version number, skip to Part 2.
If not, download from: https://git-scm.com/downloads → install → restart terminal.

**Set your identity (one time only):**
```bash
git config --global user.name "Krish Rajput"
git config --global user.email "krishrajput1776cosmic@gmail.com"
```

---

### PART 2 — Create the GitHub repo

1. Go to https://github.com and sign in (or create a free account if you don't have one)
2. Click the **+** icon (top right) → **New repository**
3. Name it: `portfolio` (or `krishrajput-portfolio` — whatever you like)
4. Set it to **Public**
5. **Do NOT** tick "Add README" or "Add .gitignore" — leave everything unchecked
6. Click **Create repository**
7. GitHub will show you a page with setup commands. Keep this tab open.

---

### PART 3 — Push your files to GitHub

Open Terminal (Mac/Linux) or Command Prompt / PowerShell (Windows).

**Navigate to your portfolio folder:**
```bash
cd path/to/your/portfolio-folder
```
For example: `cd Downloads/portfolio-files`

**Initialise Git and push:**
```bash
git init
git add .
git commit -m "Initial commit — portfolio"
git branch -M main
git remote add origin https://github.com/BETA1776/portfolio.git
git push -u origin main
```

> Replace `portfolio` in the URL with whatever you named your repo in Step 6 above.

**You'll be asked to log in.** GitHub no longer accepts passwords in the terminal.
Use a **Personal Access Token** instead:
1. Go to https://github.com/settings/tokens
2. Click **Generate new token (classic)**
3. Give it a name, set expiry to 90 days, tick **repo** scope
4. Click Generate — copy the token immediately (you won't see it again)
5. When the terminal asks for your password, paste the token

Once pushed, refresh your GitHub repo page — you should see all your files there.

---

### PART 4 — Deploy on Vercel

1. Go to https://vercel.com and click **Sign Up**
2. Choose **Continue with GitHub** — this links your account
3. Click **Add New... → Project**
4. Under "Import Git Repository", find your portfolio repo and click **Import**
5. On the config screen:
   - Framework Preset: **Other**
   - Root Directory: leave as `/`
   - Build Command: leave blank
   - Output Directory: leave blank
6. Click **Deploy**

Vercel will build and deploy in about 30 seconds.
Your site will be live at: `https://portfolio-yourusername.vercel.app`

---

### PART 5 — Update your site in the future

Every time you make changes to `index.html` (or any file), just run:
```bash
git add .
git commit -m "describe what you changed"
git push
```
Vercel auto-detects the push and redeploys. Live in ~20 seconds. No dashboard needed.

---

## Checklist: Files to add before or after deploying

### resume.pdf
1. Drop `resume.pdf` into the same folder as `index.html`
2. Open `index.html`, find this comment:
   ```
   <!-- TODO: swap href to "resume.pdf" and add download attribute once resume.pdf is in the repo root -->
   ```
3. Replace the `<a>` tag below it with:
   ```html
   <a class="dlbtn reveal" href="resume.pdf" download>
     <svg width="14" height="14" viewBox="0 0 14 14" fill="none">
       <path d="M7 1v8M4 7l3 3 3-3M2 12h10" stroke="currentColor" stroke-width="1.5" stroke-linecap="round"/>
     </svg>
     Download resume
   </a>
   ```
4. Delete the TODO comment line
5. `git add . && git commit -m "Add resume" && git push`

### og.png (social share preview image)
When you share your URL on LinkedIn/WhatsApp, this is the preview card image.
1. Create a 1200×630px image in Figma (free) or Canva
2. Dark background (#080810), your name in gold (#c8941e), your tagline below
3. Export as `og.png`, drop it in the repo root
4. Push — the meta tag already points to it, nothing else to change

### Custom domain (optional, later)
1. Buy a domain on Namecheap (~₹800/year for .dev or .in)
2. In Vercel dashboard → your project → Settings → Domains
3. Add your domain and follow the DNS instructions
4. Update `og:url` in `index.html` from `krishrajput.vercel.app` to your real domain

---

## Adding project GitHub links (when repos are ready)

Each project row in `index.html` is a `<div class="proj-row">`.
Change `div` → `a` and add the href:

```html
<!-- BEFORE -->
<div class="proj-row">

<!-- AFTER -->
<a class="proj-row" href="https://github.com/BETA1776/YOUR-REPO" target="_blank" rel="noopener noreferrer">
```

Also change the closing `</div>` → `</a>`.

Then add this one CSS line inside the `<style>` block (after `.parr { ... }`):
```css
a.proj-row { text-decoration: none; display: grid; }
```

Project → repo table (fill in when ready):

| # | Project | Repo |
|---|---------|------|
| 01 | Parkinson's Disease Detector | `https://github.com/BETA1776/___` |
| 02 | Legal Clause Detector | `https://github.com/BETA1776/___` |
| 03 | SecureVault | `https://github.com/BETA1776/___` |
| 04 | DevPulse Dashboard | `https://github.com/BETA1776/___` |
| 05 | Local Wi-Fi Ad Blocker | `https://github.com/BETA1776/___` |
| 06 | Smart Home Automation | `https://github.com/BETA1776/___` |

Private repo? Link to your profile instead: `https://github.com/BETA1776`

---

## File structure
```
index.html     ← Entire portfolio — edit this
og.png         ← ADD: 1200×630 social preview image
resume.pdf     ← ADD: your resume PDF
robots.txt     ← Already there — tells Google to index your site
vercel.json    ← Already there — security headers + clean URLs
.gitignore     ← Already there
README.md      ← This file
```
