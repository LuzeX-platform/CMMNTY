# LuzeX CMMNTY

Een web app onder het LuzeX-merk voor zorgprofessionals: artikelen over innovatie in de zorg
(gratis en Pro), een netwerk met praktijkprofielen van leden en een automatische nieuwsbrief.

Dezelfde stack en huisstijl als ACCRD, maar **volledig los** daarvan: eigen database, eigen
deployment, eigen geheimen.

| Onderdeel   | Keuze (gelijk aan ACCRD) |
|-------------|--------------------------|
| Backend     | Node 22, Fastify 5, TypeScript |
| Database    | PostgreSQL 16 via Prisma 5 |
| Frontend    | Losse HTML/CSS/JS, geserveerd door dezelfde server (geen build-stap) |
| Inloggen    | E-mail + wachtwoord (Argon2id), sessie in een httpOnly-cookie |
| Mail        | SMTP via nodemailer — werkt met Mailgun én SendGrid |
| Hosting     | Render (Blueprint in `render.yaml`), regio Frankfurt |

## Wat zit erin

- **Artikelen** — Markdown, gratis of Pro, categorie, cover, auteur, publicatiedatum (concept /
  nu / ingepland). Pro-artikelen tonen aan wie geen toegang heeft alleen titel en samenvatting.
- **Leden** — registreren met bevestigingsmail, inloggen, wachtwoord vergeten, account
  wijzigen of verwijderen (AVG).
- **Netwerk** — leden publiceren zelf een profiel (specialismen, regio, contact, bio van
  max. 250 tekens). Openbaar, filterbaar op specialisme en regio (filters staan in de URL, dus
  een zoekopdracht is te delen). Staat voorop: eerste item in de balk, zoekvak en drie
  willekeurige profielen op de homepage, en een uitnodiging op het dashboard en onder elk
  artikel voor wie er nog niet in staat.
- **Nieuwsbrief** — wekelijks (maandag) of maandelijks (de 1e), in te stellen door Job.
  Gratis-leden krijgen alleen gratis artikelen, Pro-leden alles. Met voorbeeld, testmail,
  handmatig versturen en afmeldlink (ook één-klik in Gmail/Apple Mail).
- **Admin** (alleen Job) — artikelen beheren met live voorvertoning, gebruikers bekijken,
  handmatig op Pro zetten, bevestigen of verwijderen (niet wie via Stripe betaalt), nieuwsbrief
  beheren. Onder *E-mail* staat ook waar de links in mails naartoe wijzen.

**Pro zonder betaling:** zolang Stripe er niet is, zet Job iemand in *Admin → Gebruikers* op Pro.

**Kruisproduct-Pro:** wie bij het bevestigen van zijn e-mailadres een actief, betalend ACCRD- of
SCRNN-account blijkt te hebben (zelfde adres), krijgt automatisch gratis Pro. Een dagelijkse
cron controleert dit opnieuw en trekt het in als dat account niet meer actief is — een
handmatige toekenning door Job raakt die cron nooit aan. Zie `src/luzexEntitlement.ts`,
`src/kruisproductCron.ts` en hub/CLAUDE.md, "Kruisproduct-Pro".

## Pagina's

| Pad | Wat |
|-----|-----|
| `/` | Homepage: netwerk (zoekvak, uitgelichte profielen) en de nieuwste artikelen |
| `/artikelen.html`, `/artikelen/<slug>` | Overzicht en artikel |
| `/netwerk.html` | Netwerk: praktijkprofielen van leden (oud adres `/directory.html` stuurt door) |
| `/registreren.html`, `/inloggen.html` | Lid worden, inloggen |
| `/dashboard/` | Mijn artikelen, netwerkprofiel, account |
| `/admin/` | Artikelen, gebruikers, nieuwsbrief |

## Artikelen importeren uit bestanden

Artikelen kunnen ook als Markdown-bestand met frontmatter in `content/artikelen/` staan (zie
`content/artikelen/zorginnovaties-2026/`). Het importscript zet ze in de database:

```bash
npm run artikelen:importeren            # lokaal (in backend/)
node dist/importeerArtikelen.js         # op Render, via de Shell (hoeft niet meer, zie hieronder)
```

**Op Render gaat dit vanzelf:** sinds december 2026 draait de import bij elke start van de
webservice (zie de `CMD` in `backend/Dockerfile`). Na het samenvoegen naar `main` en de uitrol
staan nieuwe artikelen dus als concept klaar; alleen publiceren in het adminpanel blijft over.
Mislukt de import, dan start de site gewoon en staat de fout in de log van Render.

- Nieuwe slug → aangemaakt als **concept**. Met `cover: afbeeldingen/naam.jpg` in de frontmatter
  (pad naast het artikel, JPG/PNG/WebP, max. 2 MB) krijgt het die afbeelding meteen mee.
- Bestaande slug → overgeslagen (aanpassingen in het adminpanel blijven staan).
- `--afbeeldingen-aanvullen` → een bestaand artikel dat nog **geen** afbeelding heeft, krijgt
  alsnog de cover uit zijn bestand. Verder verandert er niets aan dat artikel; een bestaande
  afbeelding wordt nooit vervangen. Alleen met
  `--force` wordt overschreven; afbeelding en publicatiestatus blijven ook dan ongemoeid.
- Er wordt nooit iets gepubliceerd en nooit een nieuwsbrief verstuurd.
- Bronnen uit de frontmatter komen als sectie "Bronnen" onderaan de tekst. Tags, reeks,
  volgorde en `gecontroleerd_op` blijven alleen in het bestand (het datamodel kent ze nog niet).

Concepten zijn voor de admin te bekijken via *Admin → Artikelen → Voorbeeld*; bezoekers zien ze niet.
Publiceren kan per artikel in de editor, of in één keer: *Admin → Artikelen → Alle concepten
selecteren → Publiceer nu*. De nieuwste import komt dan bovenaan, en binnen een import het eerste
bestand. Een artikel dat al online stond, houdt zijn datum. *Terug naar concept* haalt een selectie
weer van de site.

## Lokaal draaien

```bash
docker compose up -d                  # PostgreSQL 16 (of gebruik een eigen Postgres)
cd backend
cp .env.example .env
npm install
npx prisma migrate deploy
npm run seed                          # admin@luzex.local / wijzig-dit-meteen
npm run dev                           # http://localhost:4100
```

Zonder `SMTP_HOST` worden mails niet verstuurd maar in de console gelogd — kopieer de
bevestigingslink daaruit.

## Tests

```bash
cd backend
npm run typecheck
npm test                              # unit tests
# Plus integratietests (maken de tabellen leeg — gebruik een aparte database!):
TEST_DATABASE_URL=postgresql://…/community_test npx prisma migrate deploy
TEST_DATABASE_URL=postgresql://…/community_test npm test
```

GitHub Actions draait beide bij elke push (`.github/workflows/test.yml`).

## Naar Render

1. Render → **New + → Blueprint** → kies deze repository → **Apply**.
2. Vul bij het aanmaken in: `SEED_ADMIN_EMAIL` en `SEED_ADMIN_WACHTWOORD` (Jobs login) en de
   `SMTP_*`-waarden (voor beide services: web én nieuwsbrief-cron).
3. `APP_URL` (het adres in links in mails):
   - **webservice**: mag leeg blijven zolang er geen eigen domein is — dan gebruikt de app
     automatisch `https://luzex-community.onrender.com`;
   - **nieuwsbrief-cron**: altijd invullen, met hetzelfde adres als de webservice.
4. Eigen domein: in Render *Settings → Custom Domains* `cmmnty.luzex.nl` toevoegen, bij Vimexx
   een CNAME `cmmnty` → `luzex-community.onrender.com.` aanmaken, en daarna `APP_URL` op beide
   services op `https://cmmnty.luzex.nl` zetten.

### Mailgun of SendGrid

Beide via SMTP; kiezen is alleen andere waarden invullen.

| | Mailgun (EU) | SendGrid |
|---|---|---|
| `SMTP_HOST` | `smtp.eu.mailgun.org` | `smtp.sendgrid.net` |
| `SMTP_PORT` | `587` | `587` |
| `SMTP_USER` | `postmaster@mg.luzex.nl` | `apikey` |
| `SMTP_WACHTWOORD` | SMTP-wachtwoord van het domein | de API-key |
| `SMTP_AFZENDER` | `LuzeX CMMNTY <cmmnty@mg.luzex.nl>` | idem, geverifieerd adres |

Zet SPF/DKIM voor het afzenddomein goed (staat in het Mailgun/SendGrid-dashboard), anders
belandt de nieuwsbrief in spam. Mailgun EU houdt de data in de EU (AVG).

### Kruisproduct-Pro

`LUZEX_INTERN_SLEUTEL` moet letterlijk gelijk zijn aan die in ACCRD, SCRNN en RSLNT —
genereer 'm één keer (bijv. `openssl rand -hex 32`) en zet dezelfde waarde in alle vier.
`ACCRD_INTERN_URL` en `SCRNN_INTERN_URL` zijn de publieke adressen van die twee producten
(`https://accrd.luzex.nl`, en SCRNN's adres zodra dat een eigen domein heeft). Ontbreekt een
van de drie waarden, dan doet CMMNTY gewoon niet mee aan de controle — niets gaat stuk, er
wordt alleen nooit gratis Pro toegekend via die weg.

### Kosten (Render, indicatief)

Web service *starter* ± $7, cron *starter* ± $1 (draait een paar seconden per dag),
database *basic-256mb* ± $6 per maand. Mailgun/SendGrid: gratis tot een paar duizend mails per maand.
