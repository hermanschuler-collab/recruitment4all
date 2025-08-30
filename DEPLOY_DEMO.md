
# One4All – Demo Deploy (Vercel + Railway)

Deze handleiding zet jouw demo **zonder programmeerkennis** online.

## Overzicht
- **Frontend (Next.js)** → Vercel (gratis plan)
- **Backend (NestJS + Prisma + SQLite dev)** → Railway (gratis tier) of Render
- **E‑mail** → optioneel SMTP (anders wordt mail gelogd in de backend)

---

## 1) Benodigdheden
- Een **GitHub** account (gratis)
- Accounts op **Vercel** en **Railway** (of Render)
- Dit project in een GitHub repository (Upload via GitHub webinterface → "Add file" → "Upload files")

---

## 2) Backend op Railway
1. Ga naar Railway → New Project → Deploy from **GitHub repo** → kies je repo.
2. Bij **Variables** voeg toe (of via `.env`):
   | KEY | VALUE |
   |---|---|
   | PORT | 4000 |
   | DATABASE_URL | file:./dev.db |
   | FILE_STORAGE_DIR | ./storage |
   | SMTP_FROM | no-reply@one4all.local |
   | SMTP_HOST | *(leeg voor demo)* |
   | SMTP_PORT | 587 |
   | SMTP_USER | *(leeg)* |
   | SMTP_PASS | *(leeg)* |

3. **Start command**: `npm run dev`  
   (Railway detecteert Node automatisch; voor productie later `npm run start` na `npm run build`.)

4. Noteer de **Public URL** van de backend, bv: `https://one4all-backend.up.railway.app`

> Tip: Voor Postgres productie later: set `DATABASE_URL` naar een Railway Postgres URL en wijzig `schema.prisma` provider naar `postgresql`.

---

## 3) Frontend op Vercel
1. Ga naar Vercel → New Project → Importeer **dezelfde GitHub repo**.
2. Zet **Environment Variable**:
   - `NEXT_PUBLIC_API_BASE` = jouw Railway backend URL (bijv. `https://one4all-backend.up.railway.app`)
3. Deploy → Vercel geeft je een **Frontend URL**, bijv. `https://one4all.vercel.app`

---

## 4) Testen
- Open de **Frontend URL** en klik op **Dev Login**. Gebruik je eigen e‑mail of: `herman.schuler@fygi.nl`.
- Upload een CV (PDF of DOCX) → je krijgt `originalId` en `anonymizedId` te zien.
- Import een vacature‑URL en solliciteer **anoniem** of **origineel**.
- Zonder SMTP zie je de e‑mail **gelogd** in de backend‑logs (Railway → Logs).

---

## 5) Chrome‑extensie koppelen (optioneel)
- Pas in `extensions/chrome-ext/background.js` het API‑endpoint aan naar je Railway‑URL.
- Laden in Chrome: `chrome://extensions` → **Developer mode** → **Load unpacked** → kies `extensions/chrome-ext`.

---

## 6) DigiD (later)
- Koppel via een **erkende broker** (Logius) aan de OIDC‑endpoints (`/auth/oidc/*`). Voor de demo gebruik je de **Dev Login**.

---

## 7) Branding & doelgroep
- Deze demo is getagd als **One4All** en toont tagline: *“Voor iedereen die een baan óf personeel zoekt.”*

Veel succes met de demo! 🚀
