# Deploy

How to put the floor planner online. It is the reference, for you and for your AI assistant. In Gallop, connect your host in the Publish view and ask the AI to follow this page.

## Put your own address in

The demo's address is written into the page for search engines. Replace `https://2d-3d-floor-planner.gallop.software` with your own address in `index.html`, `cad/index.html`, `public/robots.txt` and `public/sitemap.xml`, or Google will credit your planner to the demo.

## Deploy to Cloudflare Workers

See it live: **[2d-3d-floor-planner-cloudflare.gallop.software](https://2d-3d-floor-planner-cloudflare.gallop.software)** — the same template, deployed exactly the way this section describes.

**Step 1 — Connect Cloudflare in the Publish view** (`Cmd+6`). Once saved, the editor puts your Cloudflare credentials (`CLOUDFLARE_API_TOKEN` and `CLOUDFLARE_ACCOUNT_ID`) into the terminal environment and makes them available to the AI chat. Wrangler reads those variables automatically, which means **nobody has to run `npx wrangler login`, and no token is ever pasted into a file.**

**Step 2 — Paste this prompt into the AI chat:**

```
Deploy this floor planner to Cloudflare Workers. My Cloudflare account is
already connected, so CLOUDFLARE_API_TOKEN and CLOUDFLARE_ACCOUNT_ID are in
the terminal environment — do not run `wrangler login`.

Please:
1. Rename the Worker in wrangler.jsonc to match my project, and ask me what
   to call it
2. The `routes` block in wrangler.jsonc points at the demo's custom domain,
   which is not on my account — ask me for my own domain, or remove the block
   so the Worker gets a workers.dev URL
3. Run `npm run cf:deploy` to build both pages and create the Worker
4. Tell me the live URL when it's done, including the /cad/ page
```

There are no secrets and no environment variables to collect, so the whole thing runs unattended. The first deploy takes a couple of minutes.

**Step 3 — Follow-up prompts** for anything after the first deploy:

```
Deploy my latest changes to Cloudflare
```

```
Rename my Cloudflare Worker to my-house-plan and redeploy
```

```
My /cad/ page 404s on Cloudflare — check the asset config in wrangler.jsonc
```

**If a prompt fails,** paste the error back into the chat. The most common cause is a Cloudflare account that isn't connected yet, so wrangler has no credentials — the AI can diagnose that from the error text.

### Reference: How the Cloudflare Deployment Works

Everything below is **reference material for your AI assistant** — what files Cloudflare needs and what has to change when you rename things. You don't need to read or run any of it yourself; the prompts above cover the whole process. It's here so the AI has accurate ground truth, and so you have something to point at if a deploy goes wrong.

**The floor planner is a static site.** `npm run build` type-checks, then bundles both pages into `dist/`. Cloudflare serves that folder straight from its edge network — there is **no server code, no adapter, and no runtime secrets**, which is why this deployment has fewer moving parts than most.

#### The Files Cloudflare Uses

This template ships Cloudflare-ready. **If you forked or generated this repo, every config file already exists — you do not create any of them.**

| File | What it does for Cloudflare |
|---|---|
| `wrangler.jsonc` | The Worker manifest. Names the Worker and points `assets.directory` at `dist/`. Wrangler reads this on every command. |
| `public/_headers` | Header rules Cloudflare applies to the deployed assets — here, a one-year immutable cache on Vite's fingerprinted `/assets/*` files. Vite copies it into `dist/` on build. |
| `package.json` | Holds the `cf:*` scripts plus `wrangler` as a devDependency. |

Generated paths, all gitignored, none of them committed: `dist/` (the build output that gets uploaded) and `.wrangler/` (wrangler's local state and cache). `dist/` does not exist until you build, which is why `cf:deploy` and `cf:preview` always build first.

#### The Deployment Sequence

This is what the AI runs on your behalf:

```bash
npm run cf:deploy    # build + deploy — creates the Worker on first run
```

That's the entire process. No `wrangler login` step is needed: connecting Cloudflare in the editor already put `CLOUDFLARE_API_TOKEN` in the environment, and wrangler picks it up automatically. If your account can't be inferred from the token, `CLOUDFLARE_ACCOUNT_ID` covers it — the editor sets that too. Working outside the editor? Run `npx wrangler login` once for OAuth instead; wrangler ships as a dev dependency, so `npx` runs the local copy with no global install.

#### Renaming the Worker

`wrangler.jsonc` ships with the Worker named `2d-3d-floor-planner`. Change `name` to whatever you want the Worker (and its `*.workers.dev` subdomain) to be called, then redeploy. There is no self-reference binding to keep in sync, unlike adapter-based setups.

The `name` must match the Worker's actual name in your Cloudflare dashboard. If a Git-connected deploy created it under a different name, update `wrangler.jsonc` to match.

#### The Custom Domain

`wrangler.jsonc` also declares the demo's custom domain:

```jsonc
"routes": [
  { "pattern": "2d-3d-floor-planner-cloudflare.gallop.software", "custom_domain": true }
]
```

`custom_domain: true` means Cloudflare creates and manages the DNS record for that hostname on deploy. **This is the one thing you must change** — the domain has to be on *your* Cloudflare account, or the deploy fails. Point it at a hostname you own, or delete the whole `routes` block to fall back to the free `<worker-name>.<your-subdomain>.workers.dev` URL.

#### SPA Fallback and the Two Pages

`assets.not_found_handling` is set to `single-page-application`, so any URL that doesn't match a built file serves `index.html` instead of a bare 404. `/cad/` still resolves to its own `cad/index.html`, because that file really exists in the build.

#### Git-Connected Builds

If you connect the repo in the Cloudflare dashboard instead of deploying from your machine:

- **Build command:** `npm run build`
- **Deploy command:** `npx wrangler deploy`
- **Environment variables:** none — nothing in this template is read from the environment at build or run time.

Custom domains live under the Worker's **Settings → Domains & Routes**.

#### Quick Reference

| Command | What it does |
|---|---|
| `npm run cf:build` | Build both pages into `dist/` (same as `npm run build`) |
| `npm run cf:preview` | Build, then run the real Workers runtime locally |
| `npm run cf:deploy` | Build and deploy to Cloudflare |
| `npm run cf:upload` | Build and upload a new Worker version without making it live (staged rollouts) |

## Deploy to Vercel

Prefer Vercel? Connect your Vercel account in the Publish view, then paste this into the AI chat:

```
Deploy this floor planner to Vercel. My Vercel account is already connected.

Please:
1. Push my latest changes to GitHub
2. Link this project to Vercel and deploy it to production
3. Tell me the live URL when it's done
```

Vercel detects Vite automatically — the build command is `npm run build` and the output directory is `dist`. It redeploys every time you push, so from here on your changes go live by asking the AI to push them.

Congratulations! Your floor planner is now live to the world. Share your new URL and start growing your audience. Ready for a custom domain? See [Cloudflare's](https://developers.cloudflare.com/workers/configuration/routing/custom-domains/) or [Vercel's](https://vercel.com/docs/projects/domains) domain setup guide.
