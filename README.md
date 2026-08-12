# MarginIQ — Deployment Package (Concept Prototype)

**Confidential — Empower PE Concept Prototype.** This folder is a deployment-ready
copy of the approved MarginIQ leadership prototype. It has **not** been deployed —
follow the steps below when you're ready.

This is a single self-contained static HTML file. There is no build step, no
server code, and no database — Vercel just needs to serve `index.html`.

---

## What's in this folder

| File | Purpose |
|---|---|
| `index.html` | The MarginIQ app (deployment copy of the approved prototype) |
| `vercel.json` | Tells Vercel to send a `X-Robots-Tag: noindex, nofollow` header on every response |
| `robots.txt` | Tells well-behaved crawlers not to index anything in this deployment |
| `README.md` | This file |

The original working file (`marginiq.html`, in the parent folder) was left
**untouched** — this deployment copy is separate. On top of the original
deployment pass (noindex tag, "CONFIDENTIAL" banner text, and the two sentences
noting decisions/calibration are saved only in your browser), this round added
mobile-responsive CSS/HTML/JS: a slide-out navigation drawer below 768px, and
reflowed cards/tables/forms/charts. All additions are scoped to new CSS rules
and new markup — no desktop (≥768px) rule was modified, and no calculation,
recommendation logic, or data changed. See "Mobile support" below.

---

## Mobile support (added this round)

Below 768px, the permanent sidebar is replaced by a compact header (MarginIQ
name + a 44px menu button) and a slide-out navigation drawer with a close
button and tap-outside-to-close. KPI cards, the Daily Brief, Top Actions,
recommendation governance controls, filters, and the membership funnel stack
to a single column; wide tables keep their existing contained horizontal-
scroll wrapper rather than causing page-level scrolling; buttons, decision
controls, and inputs target ~44px tap heights; and the confidentiality/
synthetic-data banner reflows instead of getting clipped. Desktop (≥768px)
is visually and functionally unchanged.

**How this was verified:**
- A new automated suite, `marginiq.mobile.test.js` (in the parent folder,
  18/18 passing), checks that the responsive CSS rules and drawer markup/JS
  actually exist and behave correctly, that every data table stays inside its
  contained-scroll wrapper, and that no un-media-queried CSS rule declares a
  fixed width that would force horizontal overflow on a 320px screen.
- **What wasn't possible in this environment:** a genuine, agent-captured,
  real-browser screenshot pass at 320/375/390/430/768px. The available
  browser-automation tooling only navigates to http(s) URLs (it rejects local
  `file://` paths) as an intentional safety restriction, so an actual
  rendered screenshot of this local file couldn't be captured here.
- **60-second manual check (recommended before presenting):** open
  `index.html` directly in a browser, open DevTools → Toggle Device Toolbar,
  and step through 320 / 375 / 390 / 430 / 768px. Confirm: no horizontal
  scrollbar, the hamburger opens/closes the drawer (including tapping outside
  it), Overview/Providers/Membership/Labor/Discounts/Ask all look right, and
  expanding an action's governance detail plus its Accept/Delegate/Modify/
  Reject/Defer/Record Outcome controls are all usable with a thumb.

---

## 1. Host it on Vercel

You can deploy this exact folder without connecting a GitHub repo, using the
Vercel CLI:

```bash
npm install -g vercel      # one-time, if you don't already have it
cd marginiq-deploy
vercel                     # first deploy — creates the project, asks a few setup questions
```

When prompted:
- "Set up and deploy?" → **Yes**
- "Link to existing project?" → **No** (unless you're redeploying to one you already made)
- "What's your project's name?" → e.g. `marginiq-prototype`
- "In which directory is your code located?" → `./` (this folder)
- Framework preset → **Other** (it's a static file, no framework needed)

This creates a **preview deployment** first. When you're ready to publish it to
your project's production URL, run:

```bash
vercel --prod
```

You can also drag-and-drop this folder onto [vercel.com/new](https://vercel.com/new)
if you'd rather not use the CLI — same result.

**Do not run `vercel --prod` (or connect this to a shared team) until you've
enabled access protection in step 2** — per your instructions, nothing should be
published live yet regardless.

---

## 2. Enable Vercel's strongest available access protection

Vercel calls this **Deployment Protection**, configured per-project under
**Project → Settings → Deployment Protection**. It has two independent settings:
which URLs are protected (**scope**), and how visitors authenticate
(**method**). You can combine more than one method at once.

**What's strongest depends on your Vercel plan:**

### If you're on a Vercel Pro or Enterprise plan (recommended for this prototype)

This gives you the strongest realistic protection for sharing outside your own
Vercel team:

1. Go to **Settings → Deployment Protection**.
2. Under **Protection Scope**, choose **All Deployments** (Pro/Enterprise only —
   this is the only option that also protects your production URL; "Standard
   Protection" leaves the production domain public).
3. Under **Protection Methods**, enable **Password Protection**.
   - On Pro, this is part of the paid **Advanced Deployment Protection** add-on
     (currently $150/month, billed to your team, minimum 30-day commitment
     before you can turn it off). It's available by default on Enterprise.
   - Set a password and share it with leadership through a separate channel
     (Slack DM, not email, and not in this repo).
4. Also enable **Vercel Authentication** at the same time (no extra cost) —
   Vercel lets both methods be active together, so anyone without the password
   *and* without a permitted Vercel login is blocked.
5. If you're on **Enterprise**, you additionally have **Trusted IPs** (restrict
   to your office/VPN IP ranges) and **Passport** (SSO via Okta/Auth0-style
   identity provider) — either is stronger still if your infrastructure team
   wants to lock this down to only company devices.

### If you're on a Vercel Hobby (free) plan

Password Protection and "All Deployments" scope are **not available** on
Hobby — Vercel doesn't offer a way to fully lock a Hobby production domain.
The strongest option available to you is:

1. Go to **Settings → Deployment Protection**.
2. Set **Protection Scope** to **Standard Protection** (the only option on
   Hobby) and enable **Vercel Authentication**.
3. **Do not assign/promote a custom production domain.** Standard Protection
   only protects preview and generated `*.vercel.app` deployment URLs — a
   published production domain on Hobby stays public. Share only the
   protected deployment URL, not a production domain.
4. If leadership needs this properly access-gated (which, given it's marked
   confidential, they likely do), upgrading to Pro for this project and using
   the steps above is the more defensible option.

Either way — **verify it worked** by opening the deployment URL in a private/
incognito browser window (logged out of your own Vercel account) and
confirming you're prompted for a password or blocked outright.

---

## 3. What's already handled for you

- **No indexing:** `index.html` includes `<meta name="robots" content="noindex, nofollow, noarchive, nosnippet">`, `vercel.json` adds the same instruction as an `X-Robots-Tag` HTTP header (so it applies even if a crawler ignores the meta tag), and `robots.txt` disallows all crawling. Deployment Protection (step 2) is still the real access control — the noindex tags only ask search engines not to list the page; they don't block a person with the direct link.
- **Confidentiality banner:** every screen shows "CONFIDENTIAL — Empower PE Concept Prototype" alongside the existing synthetic-data disclosure, in the same fixed top banner used throughout the approved prototype.
- **No external dependencies:** confirmed zero CDN scripts, zero external fonts/analytics/trackers, zero absolute local file paths, and zero API keys or secrets anywhere in `index.html` (see verification below).
- **No real data:** every location, company, provider, and member name is generated from fixed fictional name lists in the file's own data generator — there are no real patient, employee, company, credential, or financial records anywhere in this package.

---

## 4. Important: how "decisions" and "outcomes" are actually stored

MarginIQ's governance features (Accept/Delegate/Modify/Reject/Defer on each
recommendation, recorded outcomes, and the Learning & Calibration approvals)
are saved using your **browser's local storage** — a small amount of data the
browser keeps on your own device for that specific web address.

That means, concretely:

- Nothing is sent to a server. There is no backend, database, or API in this
  app — it's a single static HTML file.
- **Decisions made by one person, on one browser, on one device, are not
  visible to anyone else** — not other leadership viewers, not you on a
  different browser or computer, not even you in an incognito window.
- Clearing browser data/cookies for that site, or opening the link in a
  different browser, starts with a clean slate.
- This is appropriate for a demo/concept prototype used for individual
  exploration, but it means the tool **cannot currently be used to
  collaboratively track real decisions across a leadership team** — anyone
  who wants that would need each governance action to be written to a shared
  backend, which is a real feature addition, not a deployment change, and is
  out of scope for this prototype per your "no additional major features"
  instruction.

---

## 5. Verification already performed

Before this folder was created, the following were confirmed (see the parent
folder's `marginiq.smoketest.js`, `marginiq.calc.test.js`, and
`marginiq.recengine.test.js` for the underlying automated suites):

- **79/79 automated checks pass** against this exact `index.html` — 31
  route/render + browser-UI checks, 14 calculation/unit-integrity checks, 16
  recommendation-engine checks, and 18 mobile-responsiveness contract checks.
- **The original 61/61 (pre-mobile) checks still pass against the original,
  untouched `marginiq.html`**, confirming the approved working file was not
  modified by this round either.
- Every one of the app's 6 nav screens plus all 20 location detail pages
  render without errors; every date-range control, filter, table sort, and
  the Ask MarginIQ chat all function correctly in the deployment copy.
- No external URLs, `<script src>`/`<link href>` references, analytics/
  tracking code, absolute local file-system paths, API keys, or secrets exist
  anywhere in `index.html`.
- No real patient, employee, company, credential, or financial data exists
  anywhere in the file — all names, companies, and figures are synthetically
  generated from fixed fictional data lists.

---

**Status: not deployed.** Nothing has been published or made live. When you're
ready, follow steps 1–2 above, and confirm Deployment Protection is working
*before* sharing the link with anyone.
