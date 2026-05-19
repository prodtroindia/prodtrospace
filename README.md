# Prodtro Space

A trusted partner-channel website for Indian manufacturers and entrepreneurs to register and sell on Prodtro.

**Live site:** _add your domain here once deployed_

---

## What's included

A complete static website with:

- **Landing page** (`index.html`) — Hero, value props, process, audience cards
- **About page** (`about.html`) — Story, values, seller policies
- **Register page** (`register.html`) — Full seller registration form (Netlify Forms)
- **Login page** (`login.html`) — Email magic-link auth via Netlify Identity
- **Dashboard** (`dashboard.html`) — Protected page for logged-in sellers
- **Contact page** (`contact.html`) — Contact form (Netlify Forms)
- **Success / 404 pages**

Design: Editorial, business-credible, warm Indian palette (cream + forest green + burnt amber). Fraunces + DM Sans typography.

---

## Deployment — Step by Step

### 1. Push to GitHub

```bash
cd prodtro-space
git init
git add .
git commit -m "Initial commit: Prodtro Space"
git branch -M main
git remote add origin https://github.com/prodtroindia/prodtro-space.git
git push -u origin main
```

> If the repo doesn't exist yet, create one at https://github.com/new under the `prodtroindia` account first.

### 2. Connect to Netlify

1. Go to https://app.netlify.com
2. Click **Add new site → Import an existing project**
3. Choose **GitHub** and authorize Netlify
4. Pick the `prodtro-space` repo
5. Build settings (already configured via `netlify.toml`):
   - Build command: _(leave empty)_
   - Publish directory: `.`
6. Click **Deploy**

In ~30 seconds you'll have a `https://random-name.netlify.app` URL.

### 3. Attach your custom domain

1. In Netlify: **Site settings → Domain management → Add custom domain**
2. Enter your domain (e.g. `prodtrospace.in`)
3. Netlify will guide you through one of two options:
   - **Option A (easiest):** Point your domain's nameservers to Netlify DNS
   - **Option B:** Add an A record (`75.2.60.5`) and CNAME (`www → your-site.netlify.app`) at your current DNS provider
4. Netlify auto-provisions a free SSL certificate via Let's Encrypt

### 4. Enable Netlify Identity (email login)

This is what powers the email authentication.

1. In Netlify: **Site → Integrations → Identity → Enable Identity**
2. Under **Registration**, choose:
   - **Open** — anyone can sign up themselves, OR
   - **Invite only** — you invite each seller manually
3. Under **Emails → Confirmation template**, customize the email message (optional)
4. (Optional) Under **External providers** add Google/GitHub login

The website's login page is already wired up to this — no code changes needed.

### 5. Enable Notifications for form submissions

1. In Netlify: **Site settings → Forms → Notifications**
2. Click **Add notification → Email notification**
3. Enter the email where you want to receive form submissions (e.g. `rajakagr@gmail.com`)
4. Choose forms to subscribe to:
   - `seller-registration`
   - `contact`

Now every time someone submits the register or contact form, you'll get an email. All submissions are also viewable in the Netlify dashboard.

---

## File structure

```
prodtro-space/
├── index.html          ← Landing page
├── about.html          ← About / story / policies
├── register.html       ← Seller registration form
├── login.html          ← Email auth login
├── dashboard.html      ← Protected seller dashboard
├── contact.html        ← Contact form
├── success.html        ← Form submission confirmation
├── 404.html            ← Not found page
├── styles.css          ← Shared design system
├── main.js             ← Nav + auth + form helpers
├── netlify.toml        ← Netlify config (build, redirects, headers)
├── _redirects          ← URL redirect rules (backup)
├── robots.txt          ← Search engine config
└── README.md           ← This file
```

---

## Editing content

Everything is plain HTML. Open any `.html` file in your editor and change the text — that's it.

Common edits:

- **Brand name / tagline:** Search for `Prodtro Space` across files
- **Contact email:** Search for `hello@prodtro.in` and replace
- **Phone / address:** Search for `Salem, Tamil Nadu` and `Suramangalam`
- **Colors:** Edit CSS variables at the top of `styles.css` (`--forest`, `--amber`, `--bg`, etc.)
- **Fonts:** Change the Google Fonts link in each HTML `<head>` and the `--display` / `--body` vars in `styles.css`

---

## How the forms work

Forms use Netlify's built-in form handling. No backend needed.

The forms have:
```html
<form name="seller-registration" method="POST" data-netlify="true" ...>
  <input type="hidden" name="form-name" value="seller-registration" />
  ...
</form>
```

When you deploy to Netlify, the platform auto-detects these forms during build and starts capturing submissions immediately. You can view them in **Netlify Dashboard → Forms**.

Free tier limits: 100 form submissions per month. After that, submissions still go through but you're charged ($19/mo for 1,000 submissions).

---

## How the email login works

Powered by **Netlify Identity** (free for up to 1,000 active users).

When a user clicks "Sign in with email":

1. The Netlify Identity widget opens (modal)
2. User enters their email
3. Netlify sends them a confirmation/magic link email
4. User clicks the link → they're logged in
5. The site redirects them to `/dashboard.html`

The `dashboard.html` page has `data-require-auth="true"` on the body, which `main.js` uses to redirect unauthenticated users back to `/login.html`.

---

## Local preview

Just open `index.html` in your browser. All pages work offline — only the Netlify Identity widget and form submission require the deployed site.

For a more realistic preview with redirects working, install Netlify CLI:

```bash
npm install -g netlify-cli
netlify dev
```

This serves the site at `http://localhost:8888` with all redirects active.

---

## Going further

Ideas for v2:

- Add seller blog (`/blog/`) for SEO and content marketing
- Build a real seller dashboard with order data (will need a backend or Netlify Functions)
- Replace static seller list with a verified-seller showcase page
- Add WhatsApp Business chat widget for instant inquiries
- Set up Google Analytics or Plausible for traffic insights

---

Made in Salem, India.
