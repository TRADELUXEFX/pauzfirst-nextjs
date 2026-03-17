# PAUZFIRST — Next.js Migration

## Setup

### 1. Install dependencies
```bash
npm install
```

### 2. Environment variables
Copy `.env.example` to `.env.local` and fill in your values:

```bash
cp .env.example .env.local
```

Then edit `.env.local`:
```
NEXT_PUBLIC_SUPABASE_URL=https://xkjidzrtcedppfbdabqg.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_anon_key_here
GEMINI_PROXY_URL=https://xkjidzrtcedppfbdabqg.supabase.co/functions/v1/gemini-proxy
GEMINI_PROXY_AUTH=your_supabase_anon_key_here
```

### 3. Copy your icons into /public
Copy these files from your original project into the `/public` folder:
- `favicon.png`
- `icon-192.png`
- `icon-512.png`
- `pauzfirst.jpg`

### 4. Run locally
```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000)

---

## Deploy to Netlify

### Option A — Netlify UI (recommended)
1. Push this project to GitHub
2. Go to [app.netlify.com](https://app.netlify.com) → "Add new site" → "Import from Git"
3. Select your repo
4. Build command: `npm run build`
5. Publish directory: `.next`
6. Add your environment variables in **Site settings → Environment variables**

### Option B — Netlify CLI
```bash
npm install -g netlify-cli
netlify login
netlify init
netlify deploy --prod
```

---

## What changed vs the original HTML

### Security improvements
| Before | After |
|---|---|
| Supabase keys visible in source | Anon key in `.env.local`, never in browser source |
| All logic in one HTML file | Split across server/client — API routes run server-side |
| Gemini API calls made from browser | Gemini calls made from `/api/ai/generate` — hidden |
| List/stats DB calls from browser | All DB mutations go through `/api/lists` and `/api/stats` |

### Architecture
```
app/
├── page.tsx              ← main app (client component)
├── layout.tsx            ← root layout
└── api/
    ├── ai/generate/      ← Gemini calls (SERVER — hidden from browser)
    ├── lists/            ← list CRUD (SERVER)
    ├── stats/            ← stats read/write (SERVER)
    └── share/            ← share code logic (SERVER)

components/
├── auth/AuthOverlay      ← login/reset/create-password
├── training/ConfigPanel  ← all settings UI
├── training/TrainingTimer← circular timer + timeline
├── lists/ListsModal      ← saved lists fullscreen
├── lists/ProgressModal   ← stats modal
└── ui/Alert, Toggle      ← reusable UI

lib/
├── supabase/client.ts    ← browser Supabase client
├── supabase/server.ts    ← server-side Supabase client
└── defaultQuestions.ts   ← default question bank
```

### Note on the anon key
The Supabase anon key (`NEXT_PUBLIC_SUPABASE_URL` and `NEXT_PUBLIC_SUPABASE_ANON_KEY`) are still visible to the browser — this is intentional and safe. The anon key is designed to be public; your Row Level Security (RLS) policies are what protect your data. What's now hidden is your Gemini API proxy auth and all your server-side logic.
