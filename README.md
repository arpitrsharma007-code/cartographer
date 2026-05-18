# Process Cartographer — Vercel Deploy

Production deploy on Vercel. One URL, serverless API proxy, your key stays on the server.

## Structure

```
cartographer-vercel/
├── public/
│   └── index.html       ← the app (served at /)
├── api/
│   └── analyze.js       ← serverless function (called at /api/analyze)
├── vercel.json          ← function config (60s timeout)
├── package.json
└── README.md
```

## Deploy in ~10 minutes

### Option 1: Deploy via GitHub (recommended — auto-redeploys on push)

#### 1. Push to GitHub

```powershell
cd path\to\cartographer-vercel
git init
git add .
git commit -m "Initial: process cartographer"
gh repo create cartographer --public --source=. --push
```

(Or create the repo manually on github.com and `git push` the standard way.)

#### 2. Import to Vercel

- Go to **https://vercel.com/new**
- Sign in (use your GitHub account — same one you log into Claude.ai with works fine)
- Click "Import" next to your `cartographer` repo
- Vercel auto-detects it as a static + serverless project. Don't change framework presets — leave as "Other".

#### 3. Set the environment variable BEFORE deploying

- On the Vercel import screen, expand **"Environment Variables"**
- Add:
  - **Key:** `ANTHROPIC_API_KEY`
  - **Value:** your `sk-ant-...` key from https://console.anthropic.com/settings/keys
  - **Environment:** check all three (Production, Preview, Development)
- Click "Deploy"

You'll get a URL like `https://cartographer-xyz.vercel.app` in about 60 seconds.

#### 4. Test it

Open the URL in Chrome. **Make sure PowerToys Mouse Highlighter is enabled** (Win+Shift+H). Record a process, get the flowchart, export PDF.

### Option 2: Deploy via Vercel CLI (no GitHub needed)

```powershell
npm install -g vercel
cd path\to\cartographer-vercel
vercel login
vercel
```

Follow the prompts. When asked, choose to deploy. After it finishes:

```powershell
vercel env add ANTHROPIC_API_KEY production
```

Paste your key when prompted. Then:

```powershell
vercel --prod
```

You'll get your production URL.

## Updating later

If you used Option 1 (GitHub): just `git push` and Vercel auto-redeploys.

If you used Option 2 (CLI): run `vercel --prod` after edits.

## Costs

- **Vercel Hobby tier**: free. Plenty for personal use. Hobby has a 10-second function timeout though, which can be a problem if you record a workflow with many frames. If you hit timeout errors, upgrade to Pro ($20/mo) for 60-second timeout, or reduce frames captured (increase the interval slider in the app).
- **Anthropic API**: ~$0.04–0.08 per recording. Free tier gives $5 credit.

## Custom domain (optional)

Once deployed, in Vercel dashboard → Project → Settings → Domains → add a custom domain. If you own `cartographer.vibelabsintelligence.com` or similar, point a CNAME to `cname.vercel-dns.com`. Free.

## Troubleshooting

**Function timeout on Hobby tier** — recording too long or too many frames. Bump the capture interval slider to 7–10s, or upgrade to Vercel Pro.

**"ANTHROPIC_API_KEY env var not set"** — you forgot step 3 or set it for wrong environment. Vercel dashboard → Settings → Environment Variables.

**Screen-share permission denied** — you must access via HTTPS (Vercel gives this automatically). Doesn't work over HTTP.

**Clicks not showing in frames** — PowerToys Mouse Highlighter isn't enabled. Win+Shift+H to toggle.

**Hitting Anthropic rate limit** — your account needs credit added. Console → Plans & Billing.
