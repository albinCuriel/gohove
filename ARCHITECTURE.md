# Architectuur — hoe GoHove werkt

> Publieke showcase op hoofdlijnen. Bewust zonder gevoelige configuratie, adressen of klantdata.

## Overzicht

```mermaid
flowchart LR
    subgraph Kanalen
        WA[WhatsApp]
        MAIL[E-mail]
        WEB[Website / reviews]
        TEL[Telefoon]
    end

    subgraph AI-laag
        CLS[Classificatie & intentie<br/><i>lokale LLM's via LiteLLM</i>]
        LOOP[Leerloop<br/><i>feedback verbetert de classifier</i>]
    end

    subgraph Product
        PORTAL[Klant-portaal<br/><i>reservaties, inbox, facturen</i>]
        UNIFIED[Unified tijdlijn<br/><i>alle kanalen per klant</i>]
        DASH[Intern dashboard<br/><i>health & operations</i>]
    end

    HUMAN((Mens in de lus))

    WA --> CLS
    MAIL --> CLS
    WEB --> CLS
    TEL --> CLS
    CLS --> PORTAL
    CLS --> UNIFIED
    PORTAL --> HUMAN
    UNIFIED --> HUMAN
    HUMAN --> LOOP
    LOOP --> CLS
    PORTAL -.-> DASH
```

Elk bericht — WhatsApp, mail, webformulier of telefoon — gaat door dezelfde trechter: **begrijpen** (taal, intentie, urgentie), **structureren** (reservatie? vraag? annulatie?) en **tonen** waar de ondernemer het verwacht. De AI handelt het routinewerk af; alles wat twijfelachtig is, gaat expliciet naar een mens.

## Componenten

| Component | Wat het doet | Stack |
|---|---|---|
| **Klant-portaal** | Multi-tenant portaal per zaak: reservaties, inbox, openingsuren, menu/FAQ, statistieken, facturen met Belgische BTW, abonnementsbeheer (Starter/Pro/Business) | Node.js, SQLite → Postgres |
| **Mail-pijplijn** | Classificeert inkomende klantmails (reservatie, wijziging, vraag) met een leerloop: menselijke correcties worden regels | Python, lokale LLM's |
| **Unified tijdlijn** | Eén chronologisch beeld per eindklant over alle kanalen heen (mail + WhatsApp + reviews) | Node.js |
| **WhatsApp-receptionist** | Consent-flow, reservatie-afhandeling en vraag-beantwoording in natuurlijke taal; achter een feature-flag tot de zakelijke WhatsApp-koppeling live is | Python (pywa) |
| **Voice-receptionist** | Telefoon → spraakherkenning → intentie → gesproken antwoord, volledig op eigen hardware (lage kost per gesprek) | faster-whisper, lokale LLM, Piper TTS |
| **Landing** | Meertalige site (NL/FR/EN) met live productdemo, Lighthouse-100 SEO | Vite + React |
| **Monitoring & support-scan** | Heartbeats per service, dagelijkse per-klant gezondheidsscan (backlogs, afwijkende boekingen, churn-signalen) met alleen geaggregeerde meldingen | Python, cron |

## Infrastructuur

```mermaid
flowchart TB
    CF[Cloudflare<br/><i>DNS · Tunnel · WAF · CDN</i>]
    subgraph Zelf-gehost
        PI[Edge-server<br/><i>portaal, dashboards, pijplijnen</i>]
        GPU[GPU-werkstation<br/><i>lokale LLM's, agents, benchmarks</i>]
    end
    BK[(Versleutelde off-site backups)]

    Internet --> CF --> PI
    PI <-->|privaat mesh-netwerk| GPU
    PI --> BK
```

- **Zelf-gehost by design:** lokale LLM's (Ollama) doen het meeste werk; cloudmodellen alleen waar ze aantoonbaar beter/goedkoper zijn. Zo blijft de kostprijs per klant laag en blijft klantdata op eigen hardware.
- **Publiek verkeer** loopt uitsluitend via Cloudflare-tunnels; er staan geen poorten open naar de servers zelf.
- **Backups:** dagelijkse versleutelde off-site backups met maandelijkse restore-test.

## Autonome ontwikkel-loop

Het systeem wordt grotendeels gebouwd en bewaakt door AI-agents met strikte spelregels:

- **Staging-first:** elke portaal-wijziging eerst op een gescheiden staging-omgeving met eigen database; promotie naar live pas na groene tests én een aparte verificatie.
- **Bewijs-plicht:** een taak telt pas als af met reproduceerbaar bewijs (testuitslagen, screenshots, live checks) — geen bewijs, geen vinkje.
- **Mens in de lus:** klantgerichte acties (mails versturen, problemen "oplossen") gebeuren nooit autonoom; de agent detecteert, diagnosticeert en stelt voor.
- **Zelfverbetering:** agents reviewen hun eigen werk, leggen herbruikbare patronen vast en verbeteren hun eigen tooling per sessie.

## Privacy-principes

- **Per-tenant-isolatie:** elke query in het portaal is gebonden aan één klant-id; dit wordt afgedwongen met geautomatiseerde isolatie-tests op alle routes.
- **Aggregaten, geen inhoud:** monitoring en alerts bevatten uitsluitend tellingen en categorieën — nooit berichtinhoud of persoonsgegevens.
- **Data blijft lokaal:** klantdata verlaat de eigen servers niet voor AI-verwerking; de scan- en classificatielaag draait waar de data staat.
