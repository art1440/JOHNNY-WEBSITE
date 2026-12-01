# Verion Life website

Static site: `index.html` (home + qualifying form), shared `styles.css` / `main.js`.
Host anywhere static (GitHub Pages: Settings → Pages → Deploy from `main`).

## Connect your CRM (one file: `config.js`)

1. **Leads:** in your CRM, create an automation triggered by an *Inbound Webhook* (GoHighLevel),
   or a Zapier/Make "Catch Hook" that creates the contact in your CRM. Paste its URL into `LEAD_WEBHOOK_URL`.
2. **Calendar:** paste your CRM booking-calendar link (or Calendly) into `BOOKING_URL`.
   After submitting, leads get a "Pick a time for your call" button with name/email/phone prefilled.
3. Submit a test lead, then map the fields in your CRM workflow.

Each submission sends **one** form-encoded POST with these fields:

| Field | Example |
|---|---|
| `first_name`, `last_name`, `full_name` | Jane / Smith / Jane Smith |
| `phone`, `email` | (555) 123-4567 / jane@example.com |
| `interest` (also sent as `protecting`) | life-insurance · grow-savings · living-benefits · all-3 |
| `age_range` | 18-34 · 35-49 · 50-64 · 65+ |
| `savings_monthly` (also sent as `coverage_amount`) | 100-200 · 200-300 · 300-400 · 500+ |
| `priority` | 1–10: how important building a more secure financial future is |
| `call_date`, `call_time`, `call_day` | 2026-11-20 / 10:30 / viernes |
| `call_at`, `call_timezone`, `call_local` | ISO UTC time / America/New_York / viernes, 20 de noviembre, 10:30 am |
| `source`, `tags` | Verion Life website / website-lead,savings:200-300,priority:8 |
| `page`, `referrer`, `submitted_at` | page URL, referring site, ISO timestamp |
| `utm_*`, `gclid`, `fbclid` | only when present in the page URL (ad tracking) |

Build in the CRM: pipeline stages, new-lead email/SMS alert, follow-up reminders, reporting.

## Client dashboard (`crm.html`)

Overview, Leads (filters, search, stage, notes, "Mark booked"), Calendar, Inbox, Reviews, Settings.
Linked from the site footer ("Panel del agente"), hidden from search engines.

**Two modes**
- **Demo** (`DASHBOARD_API_URL` empty): sample leads, *Live demo* button simulates a new lead. Nothing is saved anywhere but the viewer's browser.
- **Live** (`DASHBOARD_API_URL` set): every quote sent from the website is saved to a Google Sheet and appears on the
  dashboard within 20 seconds (click the green *Live* pill to refresh right away). Stage, notes and call times are saved back
  to the sheet, so any device sees the same thing. Sign in with a username and password; each device stays signed in.
  Texts and review requests are still demo only: nothing is actually sent.

### Leads on the dashboard: one-time Google Sheet setup (about 5 minutes)

1. Create a new Google Sheet (name it e.g. *Verion Life leads*).
2. In the sheet: **Extensions → Apps Script**. Delete what's there, paste all of `apps-script/Code.gs`, click **Save**.
3. In the function menu at the top pick **setup**, click **Run**, and allow access when Google asks.
   Open **Execution log**: it prints `Your dashboard key: …`. Save that key somewhere safe.
4. **Deploy → New deployment →** gear icon **→ Web app**. *Execute as:* **Me**. *Who has access:* **Anyone**. Click **Deploy** and copy the **Web app URL** (ends in `/exec`).
   ("Anyone" is needed so website visitors can submit the form. Reading leads always needs the key.)
5. Paste that URL into `DASHBOARD_API_URL` in `config.js`, commit and push.
6. Reload the Sheet. A **Verion dashboard** menu appears: **Add or change a login** → pick a username and password.
7. Open `crm.html` and sign in. Done: submit a test quote on the website and watch it arrive.

**Logins** (Sheet menu *Verion dashboard*): add or change a login, remove one, list them, or *Sign out every device*
(issues a new internal key, so everyone has to sign in again). Passwords are stored only as salted hashes in the
script's properties, never in the sheet. 5 wrong passwords lock that username for 10 minutes.

**New-lead email alerts:** every new lead is emailed right away (to the Sheet owner by default), with tap-to-call,
priority, the call time they picked and a link to the dashboard. Sheet menu *Verion dashboard* → **Set alert emails**
(several addresses with commas, or OFF) and **Send a test alert**. A failed email never stops the lead being saved.

**Deleting leads:** *Delete lead* (bottom of a lead's details) or *Clear used* (Leads header: lost leads and booked
calls that already happened). You get 6 seconds to Undo. Deleted rows move to a **Deleted** tab in the sheet, never
destroyed: paste a row back into *Leads* to restore it. Needs the current `Code.gs` (redeploy as below).

If you change `Code.gs` later, use **Deploy → Manage deployments → Edit → New version** so the URL stays the same.
Keep the `id` column in the sheet; you can add, hide or reorder other columns freely.

## Privacy Policy, Terms and contact consent

- `privacy.html` and `terms.html` (linked in every footer and from the form's last step).
- **Fill in `BUSINESS` in `config.js`** (legal name, email, phone, address, license/NPN, state). Empty lines are hidden,
  but a privacy policy needs at least one real way to reach you (email is best).
- The form's last step shows a short consent line under *Enviar* (calls/texts, STOP to opt out, not required to buy).
  Each lead carries `consent`, `consent_at`, `consent_text` (the exact words shown) and `user_agent`, sent to the CRM
  webhook and saved in the Sheet (new columns are added automatically after you redeploy `Code.gs`). Keep these: they
  are your proof of permission if anyone ever disputes a call or text.
- No cookie banner: the site sets no tracking/analytics cookies. If you add a Meta pixel, Google Analytics or similar,
  update the policy's *Cookies* section first.
- These pages are a solid plain-language starting point, not legal advice. Have an insurance-licensed attorney or your
  compliance/IMO contact read them once, especially before running paid ads.

## Photos
See `images/README.md`. Drop files with the listed names and they appear automatically.
Testimonials marked "Sample — replace" are placeholders. Publish only real, permissioned reviews.
