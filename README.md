# One4All – MVP

Een werkende basis voor jouw app: DigiD‑klaar (stub), CV‑upload + **automatische anonieme kopie**, en **1‑klik solliciteren**.
- **Frontend:** Next.js (App Router) + Tailwind (PWA‑klaar)
- **Backend:** NestJS + Prisma + SQLite (dev). Klaar voor Postgres in productie.
- **Extensie:** Chrome (Manifest v3) “Solliciteer met 1‑klik” (stuurt URL/Titel naar backend).
- **E‑mail:** Nodemailer (logt lokaal), SMTP in `.env` voor productie.
- **Auth:** OIDC/DigiD **placeholder** + Dev Login. Vervang door echte DigiD via broker.

> ⚠️ DigiD vereist een erkende broker en aansluiting bij Logius. Deze MVP bevat een **OIDC‑interface** die je later koppelt aan DigiD.
> Voor nu zit er een **Dev Login** in om lokaal te testen.

---

## Snel starten (lokaal, zonder Docker)

1) Vereisten: Node.js 18+, pnpm of npm, Git
2) Backend
```bash
cd backend
cp .env.example .env
pnpm install   # of: npm install
pnpm prisma:generate
pnpm prisma:migrate
pnpm dev
```
- Backend draait op `http://localhost:4000`

3) Frontend (nieuw terminalvenster)
```bash
cd frontend
cp .env.local.example .env.local
pnpm install   # of: npm install
pnpm dev
```
- Frontend draait op `http://localhost:3000`

4) Chrome extensie
- Open `chrome://extensions`, zet **Developer mode** aan, kies **Load unpacked** en selecteer de map `extensions/chrome-ext`.

---

## Basisflows
- **Login:** klik “Dev Login” (vervangbaar door DigiD‑OIDC).
- **CV upload:** Upload PDF/DOCX → backend maakt **anonieme PDF** (PII verwijderd).
- **Vacature delen:** via Chrome‑extensie of handmatig URL plakken.
- **One4All:** Kies **Anoniem** of **Origineel** → verstuurt e‑mail (lokaal gelogd).

---

## .env voorbeelden
**Backend** (`backend/.env`)
```
PORT=4000
DATABASE_URL="file:./dev.db" # Prisma SQLite dev
FILE_STORAGE_DIR="./storage"
# SMTP (optioneel, anders wordt gelogd):
SMTP_HOST=
SMTP_PORT=587
SMTP_USER=
SMTP_PASS=
SMTP_FROM="no-reply@1klik.local"
# OIDC placeholders (voor latere DigiD-koppeling via broker)
OIDC_ISSUER=
OIDC_CLIENT_ID=
OIDC_CLIENT_SECRET=
OIDC_REDIRECT_URI=http://localhost:4000/auth/oidc/callback
```

**Frontend** (`frontend/.env.local`)
```
NEXT_PUBLIC_API_BASE=http://localhost:4000
```

---

## Productie (korte aanwijzingen)
- Zet Postgres + S3‑compatible storage (MinIO) neer; vervang `DATABASE_URL` en `FILE_STORAGE_DIR`.
- Configureer **echte OIDC** via broker (DigiD‑route), verwijs naar backend `/auth/oidc/*` endpoints.
- Activeer SMTP met dedicated IP en DMARC/SPF/DKIM.

---

## Licentie
MIT – Gebruik, pas aan en rol uit.


> Deze versie is gepersonaliseerd voor **One4All** (demo) en gebruikt **herman.schuler@fygi.nl** als standaard demo‑adres.
