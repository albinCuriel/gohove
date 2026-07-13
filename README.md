# GoHove — AI-team voor Belgische KMO's

> GoHove helpt kleine ondernemers sneller reageren op klanten — via WhatsApp, e-mail en website — in het Nederlands of Frans, ook wanneer het druk is.

## Het probleem
KMO's (restaurants, kappers, tandartsen, ...) krijgen veel berichten en hebben weinig tijd. Reservaties, vragen en annulaties komen binnen via WhatsApp, mail en webformulieren en blijven liggen — gemiste omzet en ontevreden klanten.

## De oplossing
Een AI-receptionist die berichten begrijpt, reservaties afhandelt, vragen beantwoordt en alles netjes toont in één dashboard. De mens blijft altijd in controle.

## Wat ik gebouwd heb
- **Multi-agent AI-systeem** (Claude Code, Ollama, LiteLLM, Hermes) verdeeld over meerdere machines (Raspberry Pi + GPU-server) — zelf-hostend voor lage kosten.
- **WhatsApp/e-mail AI-receptionist** voor restaurants: e-mailclassificatie, reservatie-automatisering en een klant-portaal.
- **Live dashboards** (Node.js, SQLite), Cloudflare-tunnels en geautomatiseerde monitoring + deploys.
- **Autonome agent-workflows** die taken uitvoeren, testen en rapporteren wat aandacht nodig heeft.

## Architectuur (op hoofdlijnen)
Kanalen (WhatsApp / e-mail / website) → AI-classificatie & intentieherkenning (lokale LLM's via LiteLLM) → klant-portaal + dashboard, met de mens in de lus. Cloudflare staat ervoor voor DNS, CDN en security.

Zie [ARCHITECTURE.md](ARCHITECTURE.md) voor de volledige architectuur met diagrammen.

## Tech-stack
- **AI:** Claude, Ollama (Gemma/Hermes), LiteLLM, Hermes-agent
- **Backend:** Node.js / Python
- **Data:** SQLite (in uitrol naar Postgres/Supabase met row-level security)
- **Infra:** Raspberry Pi + GPU-server, Cloudflare (Tunnel/DNS/WAF)
- **Frontend:** HTML/CSS/JS (in uitrol naar Vite + React)

## Status
In actieve ontwikkeling. Eerste testcase: een restaurant in Ieper. Doel: betaalbare, betrouwbare AI-automatisering voor Belgische KMO's.

## Over de maker
**Albin Curiel** — student-ondernemer & automatiseringsengineer (HOGENT, elektromechanica met afstudeerrichting automatisering). Bouwt klein, test live en schaaft bij tot het in de praktijk werkt.

---
*Dit is een publieke showcase. Er staat bewust geen gevoelige configuratie, infrastructuur-details of klantdata in deze repo.*
