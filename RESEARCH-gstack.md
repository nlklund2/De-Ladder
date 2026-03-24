# gstack - Onderzoeksrapport

> Onderzoek naar [garrytan/gstack](https://github.com/garrytan/gstack) — een skills-framework voor AI-agents (Claude Code, Codex, Kiro).

---

## Wat is gstack?

gstack is een open-source project van Garry Tan dat **AI-agents uitrust met een persistente browser en gestructureerde workflow-skills**. Het biedt Claude Code (en Codex/Kiro) een reeks slash-commands die het hele software-ontwikkelproces begeleiden: van product-idee tot productie-release.

De kernfilosofie: *"Een AI-agent die met een browser werkt, heeft razendsnelle responstijden en een blijvende sessie nodig."*

---

## Architectuur

### Daemon-model (altijd-aan browser)

```
CLI-commando → HTTP Server → Chromium (draait continu)
```

- Eerste commando start alles op (~3 seconden)
- Elk volgend commando duurt ~100-200ms via localhost HTTP
- Browsersessie blijft actief (cookies, tabs, inlogstatus)
- Sluit automatisch af na 30 minuten inactiviteit

### Technische keuzes

| Keuze | Reden |
|-------|-------|
| **Bun** (niet Node.js) | Gecompileerde binary (~58MB), ingebouwde SQLite, native TypeScript, ingebouwde HTTP-server |
| **HTTP** (niet WebSocket) | Simpeler, snel genoeg voor het gebruik |
| **Geen MCP-protocol** | Plain HTTP + tekst is lichter qua tokens |
| **Localhost-only** | Beveiligingsmodel: server onbereikbaar via netwerk |

### Het Ref-systeem

Elementen op webpagina's krijgen referenties (`@e1`, `@e2`, `@c1`):

1. Accessibility-snapshot van de pagina (ARIA-boom)
2. Elk element krijgt een volgnummer
3. AI geeft commando's als `click @e3`
4. Staleness-detectie: refs worden gewist bij navigatie, foutmelding bij verouderde refs

Voordelen t.o.v. CSS-selectors: werkt door Shadow DOM heen, niet afhankelijk van framework-internals.

### State Management

- **State-bestand** (`.gstack/browse.json`): PID, port, auth-token, binary-versie
- **Willekeurige poort** (10000-60000): voorkomt conflicten bij meerdere workspaces
- **Versie auto-restart**: binary SHA wordt bij build geschreven, CLI doodt verouderde servers automatisch

---

## Beveiligingsmodel

- **Localhost-only binding** — server onbereikbaar via netwerk
- **Bearer token authenticatie** — elk HTTP-verzoek vereist `Authorization: Bearer <uuid>`
- **Cookie-handling**: decryptie in geheugen, nooit onversleuteld naar schijf, alleen-lezen toegang
- **Shell-injectie preventie** — hardcoded browser-register, expliciete argument-arrays via `Bun.spawn()`
- **Keychain-toegang** vereist expliciete gebruikersgoedkeuring

---

## Skills-overzicht

### Planning & Strategie

| Skill | Beschrijving |
|-------|-------------|
| `/office-hours` | YC-stijl product-review. Twee modes: startup (streng vragend) of builder (creatief). Levert een ontwerpdocument op. |
| `/plan-ceo-review` | "Wat is het 10-sterren-product?" Vier scope-modes: uitbreiden, selectief uitbreiden, vasthouden, verkleinen. |
| `/plan-eng-review` | Technische architectuurbeoordeling met diagrammen om verborgen aannames bloot te leggen. |
| `/plan-design-review` | Ontwerp-audit op 10 dimensies (0-10 score), signaleert AI-slop risico's. |

### Ontwerp

| Skill | Beschrijving |
|-------|-------------|
| `/design-consultation` | Compleet ontwerpsysteem: typografie, kleuren, creatieve + veilige keuzes. Genereert interactieve preview-pagina's. |
| `/design-review` | Visuele audit met 80-punten checklist, automatische fixes met before/after screenshots. |

### Review & Debugging

| Skill | Beschrijving |
|-------|-------------|
| `/review` | "Paranoide staff engineer" modus. Zoekt naar N+1 queries, race conditions, trust boundaries, completeness gaps. |
| `/investigate` | Systematisch debuggen met IJzeren Wet: geen fix zonder oorzaak. Stopt na 3 mislukte pogingen. |

### Testing

| Skill | Beschrijving |
|-------|-------------|
| `/qa` | Volledige QA met echte browser. Modes: diff-aware, volledig, smoke test, regressie. Auto-genereert regressietests. |
| `/qa-only` | Zelfde als `/qa` maar rapporteert alleen, geen codewijzigingen. |

### Release & Operations

| Skill | Beschrijving |
|-------|-------------|
| `/ship` | Synct met main, draait tests, controleert coverage, pusht, opent PR. Bootstrapt test-frameworks indien nodig. |
| `/cso` | Beveiligingsaudit: OWASP Top 10 + STRIDE threat modeling. |
| `/document-release` | Update alle documentatie zodat het overeenkomt met geshipte code. |
| `/retro` | Weekelijkse retrospective met per-persoon statistieken en shipping streaks. |

### Browser & Navigatie

| Skill | Beschrijving |
|-------|-------------|
| `/browse` | Geeft de AI een echte Chromium-browser (~100ms per actie). |
| `/setup-browser-cookies` | Importeert cookies vanuit Chrome/Arc/Brave/Edge voor testen van ingelogde pagina's. |

### Multi-AI Coordinatie

| Skill | Beschrijving |
|-------|-------------|
| `/codex` | Onafhankelijke review door een ander AI-model. Drie modes: code review gate, adversarial challenge, open consultation. |

### Veiligheidstools

| Skill | Beschrijving |
|-------|-------------|
| `/careful` | Waarschuwt bij destructieve commando's (rm -rf, DROP TABLE, force-push). |
| `/freeze` | Vergrendelt bestanden buiten een enkele directory. |
| `/guard` | Combineert `/careful` + `/freeze` voor maximale veiligheid. |
| `/unfreeze` | Verwijdert `/freeze` begrenzing. |

---

## Workflow: de sprint-volgorde

```
Denken → Plannen → Bouwen → Reviewen → Testen → Shippen → Reflecteren
```

Skills voeden elkaar:
- `/office-hours` → ontwerpdocument →
- `/plan-eng-review` → architectuur →
- bouwen →
- `/review` → code-audit →
- `/qa` → testen →
- `/ship` → release →
- `/retro` → reflectie

---

## Test-infrastructuur (3 lagen)

| Laag | Wat | Kosten | Snelheid |
|------|-----|--------|----------|
| 1. Statisch | Parse commando's, valideer tegen register | Gratis | ~2 sec |
| 2. E2E | Echte Claude-sessies als subproces | ~$3,85 | ~20 min |
| 3. LLM-als-rechter | Sonnet beoordeelt documentatie op helderheid | ~$0,15 | ~30 sec |

Laag 1 draait bij elke test. Laag 2+3 alleen met `EVALS=1`.

---

## Beperkingen (bewuste keuzes)

- Geen WebSocket-streaming
- Geen MCP-protocol
- Geen multi-user support (1 server per workspace)
- Geen iframe-support (meest gevraagde ontbrekende feature)
- Cookie-decryptie alleen op macOS (nog niet Windows/Linux)

---

## Relevantie voor De-Ladder

### Mogelijke toepassingen

1. **Workflow-skills overnemen**: Skills als `/review`, `/qa`, en `/ship` kunnen direct waarde toevoegen aan ons ontwikkelproces
2. **Browser-automatisering**: Het ref-systeem en de persistente browser zijn een sterk patroon voor UI-testing
3. **Veiligheidstools**: `/careful`, `/freeze`, en `/guard` zijn nuttig voor productie-omgevingen
4. **Planning-skills**: `/office-hours` en `/plan-eng-review` geven structuur aan het begin van elk feature-traject

### Aandachtspunten

- gstack is sterk gekoppeld aan macOS (cookie-decryptie)
- De architectuur gaat uit van lokale development (localhost-only)
- Installatie vereist Bun als runtime
- Skills zijn Markdown-gebaseerd — makkelijk aan te passen aan eigen behoeften

---

*Onderzoek uitgevoerd op 2026-03-24*
