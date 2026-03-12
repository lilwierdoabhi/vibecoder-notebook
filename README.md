# Vibecoder's Notebook

Every AI tool for developers — web dev, app dev, design, deploy, APIs, video, audio, and music — in one minimal, fast, searchable page.

## Deploy to Vercel (get vibecoder.dev live in 3 minutes)

### Option A — Drag & Drop (no Git needed)
1. Go to https://vercel.com/new
2. Log in or create a free account
3. Click **"Deploy from template"** → skip, go to **"Browse"** tab → pick **"Upload"**
4. Drag the entire `vibecoder/` folder onto the page
5. Click **Deploy** — you'll get a URL like `vibecoder-xyz.vercel.app`

### Option B — GitHub (recommended for updates)
1. Create a new GitHub repo (private or public)
2. Push this folder:
   ```bash
   cd vibecoder
   git init
   git add .
   git commit -m "init"
   git remote add origin https://github.com/YOUR_USERNAME/vibecoder
   git push -u origin main
   ```
3. Go to https://vercel.com/new → **Import Git Repository**
4. Select your repo → click **Deploy**

### Add custom domain (vibecoder.dev)
1. Buy `vibecoder.dev` on Namecheap (~$10/yr) or Porkbun (~$8/yr)
2. In Vercel dashboard → your project → **Settings → Domains**
3. Add `vibecoder.dev` and `www.vibecoder.dev`
4. Vercel shows you 2 DNS records to add (A record + CNAME)
5. Add them in your domain registrar's DNS settings
6. Wait 5–30 mins → your site is live at vibecoder.dev ✅

## Project structure
```
vibecoder/
├── index.html    ← entire app (single file)
├── vercel.json   ← deployment config
└── README.md     ← this file
```

## Monetize
- **Affiliate links**: Replace tool URLs with affiliate links (Cursor, ElevenLabs, Vercel, Supabase all have programs)
- **Sponsored slots**: Charge tools $200–500/mo to be featured first in their category
- **Sell as template**: List on Gumroad at $19–49
- **Newsletter**: Add an email capture, send weekly "new AI tools" digest, monetize with sponsors
