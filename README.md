<div align="center">

<img src="public/logo.svg" width="76" alt="EXIT Toys">

# Google Indexing Dashboard

**Volg de indexering van al je webshops in één overzicht.**<br>Vergelijk landen, onderzoek individuele URL’s en ontvang een rapport op vaste dagen.

[Installatie](#4-installatie) · [Google Indexing Tool](https://github.com/Dutchtoysgroup/google-indexing-tool) · [Changelog](CHANGELOG.md) · [Bijdragen](#9-ontwikkeling) · [Beveiliging](SECURITY.md)

![Next.js 16](https://img.shields.io/badge/Next.js-16-000000?logo=nextdotjs) ![React 19](https://img.shields.io/badge/React-19-20232A?logo=react) ![TypeScript 6](https://img.shields.io/badge/TypeScript-6-3178C6?logo=typescript&logoColor=white) ![Tailwind CSS 4](https://img.shields.io/badge/Tailwind_CSS-4-0B1120?logo=tailwindcss) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white) ![Azure App Service](https://img.shields.io/badge/Azure-App_Service-0078D4) [![Licentie MIT](https://img.shields.io/badge/Licentie-MIT-557536)](LICENSE)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/overzicht-donker.png">
  <img src="docs/overzicht.png" alt="Dashboard met de indexeringstrend over 30 dagen en een verdeling van 3.700 fictieve URL’s over drie statussen." width="100%">
</picture>

</div>

<sub>Beide schermafbeeldingen tonen de echte interface met fictieve webshops en voorbeeldcijfers.</sub>

## Inhoudsopgave

| Kennismaken | Aan de slag | Naslag |
|---|---|---|
| [1. Rondleiding](#1-rondleiding) | [4. Installatie](#4-installatie) | [7. E-mailrapporten](#7-e-mailrapporten) |
| [2. Cijfers lezen](#2-cijfers-lezen) | [5. Database](#5-database) | [8. Automatisering](#8-automatisering) |
| [3. Projectstructuur](#3-projectstructuur) | [6. Eigen webshops](#6-eigen-webshops) | [9. Ontwikkeling](#9-ontwikkeling) |

---

## 1. Rondleiding

De [Google Indexing Tool](https://github.com/Dutchtoysgroup/google-indexing-tool) leest sitemaps en vraagt de indexstatus op bij Google. Dit dashboard leest de resultaten uit dezelfde PostgreSQL-database. Je hebt dus geen Google-sleutel nodig in de webapp.

| Pagina | Wat kun je er doen? |
|---|---|
| **Dashboard** | Volg de trend over 30 dagen, vergelijk webshops en bekijk welke redenen Google geeft voor ontbrekende pagina’s. |
| **Webshop** | Filter de URL-lijst op paginatype en resultaat. Controleer wanneer een URL voor het laatst is geïnspecteerd. |
| **Prioriteit** | Plak URL’s of upload een lijst. Bekijk de wachtrij en de ingestelde volgorde per paginatype. |
| **Instellingen** | Beheer ontvangers, kies rapportmomenten, controleer verzendingen en start desgewenst een pipeline via GitHub Actions. |
| **Uitleg** | Zoek de betekenis van begrippen en statussen op. |

### Van een dalende grafiek naar één pagina

1. Kijk of het aantal URL’s is gestegen. Een nieuwe collectie kan het percentage tijdelijk laten dalen.
2. Open de webshop met de grootste verandering. Vergelijk **Niet gecheckt** met **Niet geïndexeerd**.
3. Filter de tabel op het relevante paginatype en bekijk de laatste inspectie. Zoek bij twijfel de reden en canonical op in het [runrapport van de tool](https://github.com/Dutchtoysgroup/google-indexing-tool#6-eerste-meting).

<details>
<summary><b>Bekijk het detail van de Nederlandse voorbeeldwinkel</b></summary>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/winkel-donker.png">
  <img src="docs/winkel.png" alt="Nederland met 1.420 geïndexeerde URL’s, 104 andere resultaten en 76 nog niet gecontroleerde URL’s." width="100%">
</picture>

</details>

## 2. Cijfers lezen

Het openingsscherm telt alle actieve sitemap-URL’s samen. De grootste webshop weegt daardoor zwaarder mee dan de kleinste.

| Voorbeeld | Hoe lees je dit? |
|---|---|
| **3.700 URL’s** | URL’s die nog in de sitemaps staan. Verdwenen URL’s tellen niet mee. |
| **3.080 geïndexeerd** | De laatst bekende inspectie gaf `PASS`. |
| **340 niet geïndexeerd** | Er is een ander resultaat dan `PASS`. Controleer de reden, bijvoorbeeld een andere canonical. |
| **280 niet gecheckt** | Er ontbreekt nog een inspectieresultaat. |
| **83,2% coverage** | 3.080 gedeeld door 3.700. Ook de 280 nog niet gecontroleerde URL’s tellen mee in de noemer. |

**Laatste update** is het laatste tijdstip uit `api_log`. De trend gebruikt opgeslagen dagstanden. Een dagstand kan inspecties van eerdere dagen bevatten. Raadpleeg voor het slagen van een volledige run het rapport van de pipeline.

> [!NOTE]
> Een API-verzoek telt als activiteit. Alleen URL Inspection levert de gemeten indexstatus. Prioriteit geeft geen garantie op opname in Google. De gekoppelde tool sluit productpagina’s uit van meldingen via de [Indexing API](https://developers.google.com/search/apis/indexing-api/v3/using-api).

## 3. Projectstructuur

| Onderdeel | Waar vind je het? |
|---|---|
| Overzicht, detailpagina’s en instellingen | [src/app/](src/app) |
| Grafieken, filters en formulieren | [src/components/](src/components) |
| PostgreSQL-verbinding en metingen | [src/lib/db.ts](src/lib/db.ts) |
| Winkelinstellingen | [src/lib/shops.ts](src/lib/shops.ts) |
| Prioriteitslijst | [src/lib/priority.ts](src/lib/priority.ts) |
| Rapporten, SMTP en afleverstatus | [src/lib/email/](src/lib/email) |
| Handmatige start | [src/lib/github-trigger.ts](src/lib/github-trigger.ts) |
| Azure-taak voor e-mail | [webjobs/email-scheduler/](webjobs/email-scheduler) |

## 4. Installatie

Gebruik Node.js 22, npm, Git en een PostgreSQL-server met een vertrouwd TLS-certificaat. Start met de [pipeline-installatie](https://github.com/Dutchtoysgroup/google-indexing-tool#4-installatie) als je nog geen metingen hebt.

```sh
git clone https://github.com/Dutchtoysgroup/google-indexing-dashboard.git
cd google-indexing-dashboard
npm ci
npm test
umask 077
cp .env.example .env.local
```

Vervang in `.env.local` de voorbeeldverbinding en authenticatiemethode uit [`.env.example`](.env.example) door die van je eigen database. Onderstaand voorbeeld gebruikt wachtwoordauthenticatie en één winkel.

```dotenv
DATABASE_URL="postgresql://gebruiker:wachtwoord@db.example.org:5432/indexing"
DATABASE_AUTH=""
NEXT_PUBLIC_BRAND_NAME="Mijn winkel"
NEXT_PUBLIC_BRAND_SHORT="Winkel"
NEXT_PUBLIC_BASE_URL="http://localhost:3000"
NEXT_PUBLIC_SHOPS_CONFIG='[{"id":"voorbeeld_nl","name":"Nederland","flag":"🇳🇱","domain":"www.example.org"}]'
```

Richt [de database](#5-database) in en start de app.

```sh
npm run dev -- --hostname 127.0.0.1
```

Open [het lokale dashboard](http://127.0.0.1:3000) en controleer [de databaseverbinding](http://127.0.0.1:3000/api/health). De gezondheidscontrole telt alle rijen in `urls`, inclusief eerder verwijderde URL’s. Het overzicht filtert die laatste groep weg.

> [!IMPORTANT]
> De app heeft geen eigen inlogscherm. Scherm de volledige installatie en de beheer-API’s af met toegangscontrole op je hostingplatform. `CRON_SECRET` beschermt alleen de mailtaak. Gebruik `NEXT_PUBLIC_` uitsluitend voor gegevens die bezoekers mogen zien.

## 5. Database

Het dashboard gebruikt altijd het PostgreSQL-schema **`app_indexing`**. De verbinding controleert het TLS-certificaat. Voor Azure met `DATABASE_AUTH=entra` gebruik je een wachtwoordloze URL en een identiteit met toegang tot dit schema.

| Functie | Benodigde tabellen | Herkomst |
|---|---|---|
| Overzicht en trends | `urls`, `api_log`, `daily_snapshots` | Python-pipeline |
| Prioriteit | `priority_urls`, `push_priority` | [004](migrations/004_priority_urls.sql) en [005](migrations/005_push_priority.sql) |
| Instellingen | `email_schedules`, `email_log`, `email_subscribers`, `email_subscriber_schedules` | [001](migrations/001_email_tables.sql), [002](migrations/002_email_subscribers.sql) en [003](migrations/003_subscriber_schedules.sql) |
| Geplande aflevering | `email_runs` en `email_deliveries` | Platformmigratie V135 |

### Nieuwe, eigen installatie

1. Laat de Python-tool de basistabellen in `app_indexing` aanmaken. Voer een scan en inspectie uit. Voor de trend heb je ook een volledige `run` nodig.
2. Voer voor de extra tabellen onderstaande opdrachten uit vanuit de dashboardmap. De shellvariabele `DATABASE_URL` moet je apart instellen. `psql` leest `.env.local` niet.
3. Schakel de mailtaak pas in als ook de tabellen voor aflevering aanwezig zijn.

```sh
# Alleen voor een eigen database, nadat app_indexing is aangemaakt.
export PGOPTIONS='-c search_path=app_indexing'
for file in migrations/00[1-5]_*.sql; do
  psql "${DATABASE_URL:?Stel DATABASE_URL in}" -v ON_ERROR_STOP=1 -f "$file" || break
done
```

<details>
<summary><b>V135 voor geplande e-mail en bestaande productieomgevingen</b></summary>

Op het centrale DTG-dataplatform worden schemawijzigingen beheerd via platformmigraties. Voer de historische bestanden uit `migrations/` daar niet opnieuw uit. Voor geplande mail moet `V135__indexing_email_deliveries.sql` vóór de app-deploy zijn toegepast.

Voor een eigen installatie staat de [SQL-definitie van V135](tests/fixtures/V135__indexing_email_deliveries.sql) als testfixture in deze repository. Neem voor een nieuw schema de tabel- en indexdefinities over na 001–003. Vervang de afsluitende organisatiespecifieke `GRANT` door rechten voor je eigen applicatierol. De [databasetest](tests/email-deliveries.test.mjs) laat zien hoe een lege testdatabase wordt ingericht.

</details>

## 6. Eigen webshops

Voeg per webshop een object toe aan `NEXT_PUBLIC_SHOPS_CONFIG`. De lijst bepaalt de weergavenaam, vlag en domeinkoppeling. De metingen zelf komen uit de database.

```json
[
  {"id":"voorbeeld_nl","name":"Nederland","flag":"🇳🇱","domain":"www.example.org"},
  {"id":"voorbeeld_de","name":"Duitsland","flag":"🇩🇪","domain":"www.example.de"}
]
```

Gebruik exact dezelfde `id` als `shop_id` in de pipeline. Geef bij `domain` de hostnaam zonder protocol of pad op. Herstart de ontwikkelserver na wijzigingen. Voor een productieversie stel je de publieke variabelen al tijdens de build in.

<details>
<summary><b>Merknaam, logo en kleuren vervangen</b></summary>

- `NEXT_PUBLIC_BRAND_NAME` en `NEXT_PUBLIC_BRAND_SHORT` bepalen onder meer de paginatitel en appnaam.
- Vervang [het logo](public/logo.svg), de [mailafbeelding](public/logo-email.png), de app-iconen in [public/](public) en [het favicon](src/app/favicon.ico).
- Bewerk de kleurvariabelen voor beide thema’s in [globals.css](src/app/globals.css). Bekijk ook de grafieken en een voorbeeldmail.
- Gebruik als `NEXT_PUBLIC_BASE_URL` de volledige URL van je eigen installatie. Controleer of rapportlinks en afmeldlinks vanaf het apparaat van de ontvanger werken.

</details>

## 7. E-mailrapporten

1. Configureer `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER` en `SMTP_PASSWORD`. Normaal gebruikt poort 587 STARTTLS en 465 impliciete TLS. Met `SMTP_SECURE` kun je dit expliciet instellen.
2. Stel `EMAIL_FROM` en eventueel `EMAIL_FROM_NAME` in. Zonder eigen waarden gebruikt de app het SMTP-account en de merknaam als terugval.
3. Maak bij **Instellingen** een planning aan en koppel je testadres. Controleer de testmail voordat je meer ontvangers toevoegt.
4. Configureer de scheduler met `NEXT_PUBLIC_BASE_URL` en een eigen geheim in `CRON_SECRET`.

De [Azure WebJob](webjobs/email-scheduler/settings.job) roept elk kwartier `GET /api/cron/email-scheduler` aan met `Authorization: Bearer <CRON_SECRET>`. De planning volgt `Europe/Amsterdam`. Voor een rapport van 07.10 uur komt de eerste controle normaal om 07.15 uur. Het verzendvenster blijft één uur open.

<details>
<summary><b>Mislukte of onzekere leveringen onderzoeken</b></summary>

Eén rapport per planning en kalenderdag wordt vastgelegd in `email_runs`. De inhoud en status per ontvanger staan in `email_deliveries`. Een tweede proces slaat een actieve planning over met `busy`.

| Status | Afhandeling |
|---|---|
| `sent` | Afgeleverd aan de mailserver. Deze ontvanger krijgt geen tweede poging. |
| `failed` | Aantoonbare afwijzing of mislukking vóór verzending. Na minimaal vijf minuten kan de volgende taak dezelfde inhoud opnieuw aanbieden. |
| `sending` of `uncertain` | De server kan de mail al hebben aangenomen. Bij herstel wordt een onvoltooide verzending onzeker en volgt geen automatische herhaling. |
| `cancelled` | De ontvanger is afgemeld. |

```sql
SELECT schedule_id, period, recipient, status, attempts, attempted_at, error
FROM app_indexing.email_deliveries
WHERE status NOT IN ('sent', 'cancelled')
ORDER BY period DESC, schedule_id;
```

Controleer bij `uncertain` de logs van de mailprovider. Alleen bij bewezen acceptatie zet beheer de levering op `sent` met `sent_at`. Alleen bij bewezen weigering mag deze terug naar `failed`. Gebruik bij handmatig herstel dezelfde transactievergrendeling `pg_advisory_xact_lock(20261013, schedule_id)` en leg het bewijs vast in `error`. Zonder bewijs blijft de status onzeker.

Herhalingen kunnen ook buiten het eerste uur plaatsvinden. Een uitgeschakelde planning pauzeert ze. De rapportperiode schuift pas door als alle ontvangers zijn verwerkt of afgemeld.

</details>

## 8. Automatisering

### De pipeline starten vanuit het dashboard

De knop **Start nu** bij Instellingen vraagt GitHub Actions om een workflow te starten. Deze functie is optioneel.

| Variabele | Waarde |
|---|---|
| `GITHUB_PAT` | Fine-grained token voor de pipeline-repository met Actions-lees- en schrijfrechten |
| `GITHUB_TRIGGER_REPO` | `eigenaar/repository` |
| `GITHUB_TRIGGER_WORKFLOW` | Standaard `daily-indexing.yml`, met `workflow_dispatch` |
| `GITHUB_TRIGGER_REF` | Standaard `main` |

Bij de [bijbehorende workflow](https://github.com/Dutchtoysgroup/google-indexing-tool/blob/main/.github/workflows/daily-indexing.yml) start GitHub een Azure WebJob. Raadpleeg het pipeline-rapport om te zien of alle webshops zijn verwerkt.

### Publiceren

De [Azure-workflow](.github/workflows/deploy-azure.yml) bouwt op Node.js 22 en bundelt de standalone app, statische bestanden, publieke assets en mailtaak. Een push naar `main` kan de deployment starten. Pas bij een eigen fork eerst de Azure-doelen, de publieke URL, `INDEXING_SHOPS_CONFIG` en `AZURE_WEBAPP_PUBLISH_PROFILE` aan. [vercel.json](vercel.json) bevat doorverwijzingen naar de bestaande Azure-omgeving.

## 9. Ontwikkeling

```sh
npm run lint
npm run typecheck
npm test
npm run build
```

De basistests sturen geen echte mail. Met `INDEXING_TEST_DATABASE=1 npm test` test je ook gelijktijdige verzendingen en herstel. De suite maakt hiervoor een tijdelijke database op de lokale PostgreSQL-socket `/tmp:5432` met de huidige OS-gebruiker en ruimt die na afloop op.

### Problemen oplossen

| Signaal | Controle |
|---|---|
| `Database niet beschikbaar` | Controleer de host, het vertrouwde certificaat, `DATABASE_AUTH`, de rechten en het schema. Test `/api/health`. |
| `Nog geen data` | Controleer of de pipeline actieve URL’s heeft opgeslagen in dezelfde database en hetzelfde schema. |
| Grafiek verandert nog niet | Controleer `daily_snapshots`. De metingen kunnen vijf minuten in de cache blijven. |
| Shop-ID in plaats van een naam | Vergelijk `NEXT_PUBLIC_SHOPS_CONFIG` met de sleutel uit de pipeline. Bouw opnieuw na een wijziging. |
| Mailtaak geeft 503 of 401 | Buiten development betekent 503 bij ontbrekende configuratie dat het cron-geheim ontbreekt. Controleer bij 401 de Bearer-header. |
| Handmatige start lukt niet | Controleer tokenrechten, repository, branch, bestandsnaam en `workflow_dispatch`. |

**Bijdragen** — Beschrijf in een pull request wat er voor de gebruiker verandert. Voeg bij visuele wijzigingen beelden in beide thema’s toe met fictieve data. Meld beveiligingsproblemen privé volgens [SECURITY.md](SECURITY.md).

---

[MIT](LICENSE) · [Changelog](CHANGELOG.md) · [Google Indexing Tool](https://github.com/Dutchtoysgroup/google-indexing-tool) · [Alle projecten](https://www.svendijk.com/open-source)
