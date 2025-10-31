# ColorBurst — Vibrant Next.js Website (5 Pages)

A colorful, responsive multi-page website built with Next.js App Router.

## Pages
- Home (`/`)
- About (`/about`)
- Services (`/services`)
- Portfolio (`/portfolio`)
- Contact (`/contact`)

## Prerequisites
- Node.js 18+ and npm 9+ installed. Check with:
```bash
node -v
npm -v
```

## Install & Run Locally
```bash
# 1) Install dependencies
npm install

# 2) Start the dev server
npm run dev
# Visit http://localhost:3000
```

## Build & Start (Production)
```bash
npm run build
npm start
```

## Free Deployment Options

### Option A: Vercel (Recommended)
1. Create a free account: https://vercel.com/signup
2. Push this project to a GitHub repository.
3. On Vercel, click "New Project" → Import your repo.
4. It will auto-detect Next.js. No extra config needed.
5. Click Deploy. Your site will be live on a `vercel.app` URL.

### Option B: Netlify (Adapter-free using Next 14)
1. Create a free account: https://app.netlify.com/signup
2. New Site from Git → Pick your GitHub repo.
3. Build Command: `npm run build`  | Publish Directory: `.next`
4. Add environment variable: `NETLIFY_NEXT_PLUGIN_SKIP = true` (optional for faster builds)
5. Deploy. Netlify will host your site on a free URL.

### Option C: Static Export (Limited Next.js features)
> Not recommended for this starter (uses dynamic routing features), but for simple static-only pages:
```bash
# next.config.mjs would need: output: 'export'
# then
npm run build
npx next export
```

## Project Structure
```
app/
  about/page.tsx
  contact/page.tsx
  layout.tsx
  page.tsx
  portfolio/page.tsx
  services/page.tsx
  globals.css
components/
  Footer.tsx
  NavBar.tsx
public/
  favicon.ico
```

## Customization Tips
- Update colors in `app/globals.css` CSS variables.
- Edit navigation in `components/NavBar.tsx`.
- Change meta in `app/layout.tsx` via `export const metadata`.

---
Built with ❤️ using Next.js 14.
"# U-Element-work" 
