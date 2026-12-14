<div align="center">
  <img src=".github/assets/banner.png" alt="Bijli Wala banner" width="100%" />
</div>

<h1 align="center">Bijli Wala</h1>

<p align="center"><b>Solar installation management, from quote to warranty.</b></p>

<p align="center">
  <img src="https://img.shields.io/badge/Frontend-Vanilla%20JS-F7DF1E?logo=javascript&logoColor=20232A" alt="Vanilla JS" />
  <img src="https://img.shields.io/badge/Backend-Supabase-3ECF8E?logo=supabase&logoColor=white" alt="Supabase" />
  <img src="https://img.shields.io/badge/Database-Postgres-4169E1?logo=postgresql&logoColor=white" alt="Postgres" />
  <img src="https://img.shields.io/badge/Payments-Razorpay-0C2451" alt="Razorpay" />
  <img src="https://img.shields.io/badge/Email-Resend-000000" alt="Resend" />
</p>

<p align="center">
  <a href="#what-it-covers">Coverage</a> ·
  <a href="#quick-start">Quick start</a> ·
  <a href="#backend">Backend</a> ·
  <a href="#security">Security</a>
</p>

---

One codebase, two portals. A **customer portal** takes a rooftop-solar buyer from enquiry to quote, payment, installation and warranty. A **staff workspace** runs the same job from the office: survey, design, stock, pricing, fulfilment, service tickets and reports.

Vanilla HTML, CSS and ES modules on the front. The hosted **Supabase API v10** on the back: Postgres, Auth and Edge Functions. The repo root is the front end.

## At a glance

| | |
|---|---|
| **Type** | Two-portal business app |
| **Frontend** | Plain HTML/CSS/ES modules, no build step |
| **Backend** | `backend/bijli-wala-backend-v10` — Supabase Edge Function `api` |
| **Integrations** | Razorpay payments, Resend email |
| **Local dev** | Supabase CLI |

## What it covers

| Stage | Customer portal | Staff workspace |
|---|---|---|
| Enquiry and quote | See issued quotes, accept or reject | Create enquiry, survey, design, price, issue |
| Survey | Read the site survey | Schedule it, record roof and load data |
| Checkout | Pay the quote, place the order | Check stock, reserve items, confirm payment |
| Fulfilment | Follow the order status | Pick, dispatch, install, hand over |
| After sales | Raise tickets, view warranty | Assign technicians, handle tickets, report |

## Highlights

- **Two portals, one login.** The gate `/v1/me?portal=customer|staff` decides what an account can see. A customer token cannot open staff pages.
- **Quote to cash.** Quotes are issued as documents, emailed with a deep link, then accepted or rejected before checkout.
- **Stock and holds.** Checkout reserves stock, so two orders cannot sell the same panel.
- **Safe retries.** Every POST sends an `Idempotency-Key` UUID.
- **Session handling.** Tokens live in `sessionStorage`, never the password, and refresh before expiry with a single-flight refresh.
- **Demo mode.** Shared seed accounts and fill buttons for every role.

## Quick start

The pages load ES modules, so serve them over HTTP. Opening `index.html` from disk will not work.

```bash
python -m http.server 8765        # or: npx serve -l 8765 .
```

Open http://localhost:8765/ and sign in on the **Customer** or **Staff** tab. Accounts live in Supabase Auth.

**Fill Sample Customer** uses the pre-confirmed `customer@bijliwala.in` account. The Staff tab has fill buttons for Admin, Sales, Tech and Inventory. All five use `Bijli@123` and authenticate against Supabase. Use these shared accounts only in the demo environment.

### Backend

```bash
cd backend/bijli-wala-backend-v10
supabase start                         # Postgres, Auth, Storage on :54321
supabase db reset                      # apply migrations, seed demo accounts
supabase functions serve api --env-file supabase/.env.local
```

`supabase/.env.local` (git-ignored) holds the function secrets: `RAZORPAY_KEY_ID`, `RAZORPAY_KEY_SECRET`, `RAZORPAY_WEBHOOK_SECRET`, `RESEND_API_KEY`, `QUOTE_EMAIL_FROM`, `QUOTE_PORTAL_URL`.

Deploy, as the project owner:

```bash
cd backend/bijli-wala-backend-v10
supabase link --project-ref ngutqpqlmzgxpwkamilj
supabase db push
supabase functions deploy api
supabase secrets set RAZORPAY_KEY_ID=… RAZORPAY_KEY_SECRET=… RAZORPAY_WEBHOOK_SECRET=… \
  RESEND_API_KEY=… QUOTE_EMAIL_FROM=… QUOTE_PORTAL_URL=https://<frontend-host>/pages/customer-quotations.html
```

For the hosted demo, turn off **Confirm email** under **Authentication → Sign In / Providers → Email**, and set the minimum password length to six. Run `supabase/seed.sql` from the SQL Editor to add staff accounts.

### Point the front end at a local stack

By default the front end uses the hosted project. To test locally, set an override in the console:

```js
localStorage.setItem("bw_supabase_override", JSON.stringify({
  url: "http://127.0.0.1:54321",
  publishableKey: "<key printed by supabase status>"
}));
location.reload();
```

`await BW.auth.backend()` shows the active target. Remove the key to go back to hosted.

## Connection

| Setting | Value (from `js/core/identity-client.mjs`) |
|---|---|
| `SUPABASE_URL` | `https://ngutqpqlmzgxpwkamilj.supabase.co` |
| `PUBLISHABLE_KEY` | Browser-safe publishable key |
| `API_BASE` | `…supabase.co/functions/v1/api` |

Sign-in is a Supabase Auth password grant, then `GET /v1/me?portal=…`. Every call sends `apikey` and `Authorization: Bearer <access token>`.

## Quotation deep link

Set `QUOTE_PORTAL_URL` to the HTTPS quotation page, with no fragment:

```text
https://<frontend-host>/pages/customer-quotations.html
```

The email worker appends `?quote_id=<uuid>`. The page accepts `?quote_id=` and `?quote=`. A signed-out visitor is sent to login with `?next=…` and lands on the quote after sign-in. Another customer gets a 404 with an access-denied message.

## Security

- Tokens in `sessionStorage`, never the password.
- Portal gate on the server, not just in the UI.
- Idempotency keys on every write.
- Overrides accepted only for `localhost`, `127.0.0.1` or the hosted project.
- Credential `.txt` files, `.env*`, keys, `node_modules/`, Supabase `.temp/` folders and handoff docs are git-ignored.

## Project structure

```text
.                                     ← repo root is the frontend
├── index.html                        ← login (Customer / Staff)
├── pages/*.html
├── css/
├── js/
│   ├── core/                         ← identity client, auth, utils, catalogue, demo store
│   ├── ui/                           ← components, layout
│   └── pages/
│       ├── customer.js               ← quotes, checkout, installation, warranty
│       ├── workflow.js               ← survey, design, stock check, pricing
│       └── operations.js             ← fulfilment, service, reporting
└── backend/bijli-wala-backend-v10/
    └── supabase/
        ├── config.toml
        ├── functions/api/*.ts
        └── migrations/*.sql
```

The front end never imports backend files. It talks over HTTP only.
