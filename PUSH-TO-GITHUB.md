# Push code to GitHub + auto-deploy with Vercel

This guide gets your code into `github.com/saripratiwi-blip/batasreportgenerator`, then wires Vercel to it so every future update auto-deploys.

## Part 1 — Upload to GitHub (5 min, no terminal needed)

1. Open https://github.com/saripratiwi-blip/batasreportgenerator
2. If the repo is empty, you'll see a "uploading an existing file" link. Click it.
   - If the repo already has files: click **Add file → Upload files**
3. Drag the entire contents of this `github-bundle/` folder onto the page
   - **Important:** drag the *contents*, not the folder itself, so files land at the repo root
4. Wait for all files to finish uploading (you'll see green checkmarks)
5. At the bottom, in **"Commit changes"**:
   - Title: `Initial commit — BATAS Report Generator`
   - Click **"Commit changes"** (green button)

Your code is now on GitHub. ✅

---

## Part 2 — Connect GitHub to Vercel (3 min)

1. Go to https://vercel.com/new
2. Click **"Import Git Repository"**
3. If you haven't yet, click **"Install"** to authorize Vercel to read your GitHub repos
4. Find `batasreportgenerator` in the list → click **Import**
5. **Configure Project:**
   - Project Name: `batas-reports` (becomes your URL)
   - Framework Preset: **Other**
   - Leave Build Command / Output Directory blank
6. **Environment Variables** (click to expand):
   - Name: `ANTHROPIC_API_KEY`
   - Value: paste your key from https://console.anthropic.com
7. Click **Deploy**

In ~30 seconds you'll have a live URL like `batas-reports.vercel.app`. **Open it on your phone and test it.**

---

## Part 3 — Future updates (the magic part)

Every time I (or anyone) updates the code in this chat:
1. I'll give you an updated `github-bundle/` folder
2. Go to your repo → **Add file → Upload files** → drag the new files (they'll overwrite the old ones)
3. Commit changes
4. **Vercel sees the new commit and rebuilds automatically.** The live URL updates within ~30 seconds.

No terminal, no git commands, ever.

---

## (Optional) For developers who prefer the terminal

```bash
# Clone the empty repo
git clone https://github.com/saripratiwi-blip/batasreportgenerator.git
cd batasreportgenerator

# Copy this bundle's contents in (everything except this README if you want)
cp -r /path/to/github-bundle/* .

# Commit and push
git add .
git commit -m "Initial commit — BATAS Report Generator"
git push origin main
```

Vercel will pick up the push automatically (after you've completed Part 2 once).

---

## What's in this bundle

```
github-bundle/
├── index.html                ← the entire app, ready to serve
├── api/
│   └── generate.js           ← Anthropic AI proxy (Vercel serverless function)
├── manifest.webmanifest      ← lets the app install to home screen
├── vercel.json               ← Vercel config
├── .gitignore                ← keeps node_modules etc. out of the repo
├── README.md                 ← repo description, shown on GitHub
└── PUSH-TO-GITHUB.md         ← you are here
```

Nothing else needed. No package.json, no build step, no node_modules.

---

## Troubleshooting

**"GitHub says my upload is too big"**
→ `index.html` is ~1.5MB bundled. GitHub allows 25MB per file via web upload, so this should be fine. If you somehow hit it, use the terminal instructions above.

**"Vercel deployed but my report is just a template"**
→ The `ANTHROPIC_API_KEY` env var isn't set. Vercel dashboard → Settings → Environment Variables → add it → **Deployments → Redeploy**.

**"I want to use a custom domain like reports.batas.study"**
→ Vercel → Project → Settings → Domains → Add. It'll show you a CNAME record to add at your DNS provider.

**"How do I let other teachers use this without giving them my API key?"**
→ They just open the URL. The API key is server-side only (never sent to the browser). You pay for everyone's AI generations from your one Anthropic account (~$0.001 per report).
