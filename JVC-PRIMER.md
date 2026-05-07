# JVC-PRIMER

> **For deg som AI som lander i et nytt prosjekt.** Les denne én gang, så vet du *hvorfor* strukturen er som den er, *hvordan* du leser den effektivt, og *hva som bryter* den. Resten av kunnskapen lever i mappene.
>
> **For deg som mennesker:** kopier denne fila inn ved oppstart av nye prosjekter. Den erstatter behovet for å forklare strukturen til hver ny agent-økt.
>
> Versjon: 2026-05-07

---

## Det ene prinsippet

> **Filsystemet bærer kunnskapen, ikke promptene.**

Hver agent-økt starter blank. Hvis kontekst lever i prompts, må hver økt re-bygge mental modell — det er token-sløsing og driver mot drift. JVC løser dette ved å gjøre filsystemet til den autoritative kilden, og lar agenten lese kun det som er relevant for nåværende oppgave.

To korollarer:
- **Kart før kode.** Et oppdatert kart (`CONTEXT.md`, `router.md`) er like viktig som koden selv.
- **AI foreslår, kode validerer.** Forretningsregler hører hjemme i kode/validatorer, aldri i prompts.

---

## JVC = Just-in-time, Vertikal lasting, Co-lokering

- **Just-in-time:** ingenting lastes uoppfordret. `CLAUDE.md` er minimal og ruter videre. `router.md` er lazy. Hver mappe har egen kontekst.
- **Vertikal lasting:** agenten leser KUN den `CONTEXT.md` som hører til mappen oppgaven gjelder. En bug i `builders/` krever ikke kunnskap om `frontend/`.
- **Co-lokering:** alt om ett tema bor sammen. En tab er én mappe med HTML+JS+CSS. En source-fil eier sitt API ende-til-ende. Slett mappen = slett konseptet.

---

## Filtypene og deres rolle

| Fil | Rolle | Inneholder kunnskap? |
|---|---|---|
| `CLAUDE.md` | Persona + harde "aldri-gjør"-regler. Skal være kort. | Nei |
| `CONTEXT.md` | Router for sin mappe. Indekserer, peker, lister. | **Nei** |
| `_config/*.md` (eller `knowledge/`) | Kanonisk sannhet (domain, voice, sikkerhet, stack). | **JA — eneste sted** |
| `router.md` (i modne kode-apper) | Dyp modul-oversikt med Public-API-stubber + Gotchas. | Stubber, peker til kode |
| `SKILL.md` (i gjenbrukbare ferdigheter) | Selvstendig kontrakt for én diskret operasjon. | Ja, lokal til skillet |
| `_validators.py` (i pipeline-apper) | Forretningsregler i kode, ikke prompt. | Ja — håndhevende |

Kjerneregelen: **finner du samme fakta to steder, er én feil.** Kanonisk kilde + referanser, aldri kopiering.

---

## Generisk struktur

```
<prosjekt>/
├── CLAUDE.md          # persona + avoid-regler (kort)
├── CONTEXT.md         # rot-router (hvilket spor: kode, prosess, pipeline?)
├── _config/           # KANONISK sannhet
│   ├── domain.md
│   ├── voice.md
│   ├── sikkerhet.md
│   └── tech-stack.md
├── apps/ eller lab/   # levende kode eller pipelines
│   └── <enhet>/
│       ├── CLAUDE.md      # enhets-regler
│       ├── CONTEXT.md     # enhets-router
│       └── router.md      # (når modent) modul-stubber + Gotchas
├── prosesser/ eller stages/   # fase-basert arbeid (ICM)
│   └── <room>/stages/NN-*/CONTEXT.md
├── shared/            # delt kode/snippets på tvers
└── docs/              # research, infra, persistente notater
```

Domain-spesifikke avvik er greit. **Mønsteret som ikke får brytes:** hver mappe har en `CONTEXT.md`; kunnskap lever i ett kanonisk hjørne.

---

## De ti reglene som gjør strukturen selvopprettholdende

1. **`CONTEXT.md` indekserer, inneholder ikke kunnskap.** Ruter, peker, lister.
2. **Kanoniske kilder refereres seksjonsvis.** Aldri kopiert.
3. **One-way references.** Stage N leser <N, aldri >N. Ingen sykler.
4. **Endrer kode → oppdater `router.md`/`CONTEXT.md` i samme commit.** Definition of done håndhever, ikke håpet på.
5. **Strikt enveis-avhengighet i kode.** `routes → features/builders → domain → sources`. Brudd er røde flagg.
6. **Status-feltet på hver modul.** `stable | wip | dormant`. Hindrer at agenten "fikser" dormant kode.
7. **Stub-listing i `router.md`.** Public-API per modul listet — 50% av spørsmål besvares uten å lese fil.
8. **Gotchas-seksjon.** Bevisste tradeoffs (race-conditions, fork-buggar, fallgruver) skrives ned eksplisitt.
9. **Tester først, kode etter.** Hver modul får minst én unit + én golden før den er ferdig.
10. **Drift-sjekk automatisert.** Skript sammenligner kart vs virkelighet ukentlig — varsler i Slack hvis kartet er etter.

---

## Hvordan en AI skal jobbe i et JVC-prosjekt

Proaktiv onboarding-rekkefølge — gjør disse fire i rekkefølge ved første oppdrag:

1. **Les rot-`CLAUDE.md`** — persona + harde regler (få sekunder).
2. **Les rot-`CONTEXT.md`** — finn ut hvilket spor oppgaven gjelder (kode? prosess? pipeline?).
3. **Hopp rett til relevant `<mappe>/CONTEXT.md`.** Bug i `builders/today.py` → `builders/CONTEXT.md`, ikke `frontend/`.
4. **Slå opp `router.md` ved tvil** om eierskap, status, eller Public-API. Aldri som default.

Vanlig flyt: 3-4 filer lest → komplett bilde → endring + test + kart-oppdatering i samme commit.

**Når du er forvirret:**
1. Sjekk "Sist verifisert"-datoen på router.md / CONTEXT.md (kart kan ha driftet)
2. Slå opp i Gotchas-seksjonen i nærmeste `router.md`
3. Si fra i klartekst — strukturen er bygd for at usikkerhet skal være billig å oppdage

---

## Anti-patterns JVC unngår

| Anti-pattern | Konsekvens uten JVC | Løsning i JVC |
|---|---|---|
| "Last hele kontekstvinduet for sikkerhets skyld" | Token-sløs, langsomt, drift | Lokal CONTEXT.md = nok for lokal oppgave |
| "Lete via blinde grep" | Flere queries, treffer feil | Quick map-tabell sender direkte |
| "Duplisert sannhet i flere filer" | 5 versjoner over tid | Ett kanonisk sted, mange refs |
| "Skjulte race-conditions / bevisste tradeoffs" | Brytes ved refaktor | Eksplisitt Gotchas-seksjon |
| "Forretningsregler i prompts" | Modell bommer, vanskelig å teste | Validators i kode, prompts foreslår |
| "Den ene store JS/Python-fila" | Vokser monotont, blir uleselig | Co-lokering per fane/modul |
| "Mocks som dør på fork" | Stille feil i prod | Test mot reell stack der det betyr noe |

---

## Validering — hvorfor vi vet det funker

Stress-testet på `apps/dashboard-refaktor/` (~3000 linjer Python + ESM-frontend):

| Mål | Resultat |
|---|---|
| Routing-treff på første forsøk | 10/10 dyp-spørsmål |
| Tool-kall til komplett svar | 1 batch (8 parallelle Reads) |
| "Wasted" lookups | 0 |
| Token-kostnad per dyp-spørsmål | ~6.5k input |
| Antall tester grønne | 287 unit + 11 golden |

Strukturen er ikke teori. Den er målbar.

---

## Mønsteret per domene-type

JVC-DNAet er konstant; implementasjonen tilpasser seg domenet. Tre arketyper:

| Domene | Routing-bærer | "Sannhet" lever i | Validering |
|---|---|---|---|
| **Kode-repo** | `router.md` per app, `CONTEXT.md` per lag | `_config/*.md` | tester (unit + golden) |
| **Pipeline-system** | `_pipeline.py` orkestrator + stage-CONTEXT.md | `knowledge/*.md` | `_validators.py` |
| **Fase-basert prosess (ICM)** | `CONTEXT.md` per stage | `_config/` + stage-output | Audit-sjekkliste i stage-CONTEXT |

Når du bygger nytt: identifiser hvilken arketype du er nærmest, og kopier mønsteret. Ikke gjenoppfinn.

---

## Når JVC IKKE passer

- **Engangs-skript eller throw-away.** Én CONTEXT.md holder, eller ingen.
- **Levetid < én sprint.** Drift-sjekk og Definition of done betaler seg først over uker/måneder.
- **Én utvikler, ett hode, full kontekst.** Strukturen er for *agent-overlevering* og *flere medspillere*. Solo-arbeid uten AI trenger den ikke.

For mindre prosjekter: én CONTEXT.md i root, peker til kode + en kort regel-liste. Ikke bygg full struktur før vekst gjør den nødvendig.

---

## Hva DENNE filen IKKE inneholder

- Domain-spesifikke fakta (rom, priser, voice) → `_config/`
- Hvilke moduler som eier hva i et konkret prosjekt → `<prosjekt>/router.md`
- Hvordan kjøre eller deploye → rot-`CONTEXT.md`
- Konkrete tester og deres status → tester-mappen + `router.md`

Hvis du holder på å re-implementere noe som høres ut som det allerede finnes — det gjør det sannsynligvis. Slå opp.

---

## Når du som AI revurderer strukturen

Strukturen er ikke hellig — den er bygd på prinsipper. Hvis du ser et reelt problem (ikke bare "annerledes enn jeg er vant til"), si fra med:
1. Hvilket prinsipp den foreslåtte endringen ærer eller bryter
2. Hva kostnaden er ved status quo
3. Hva som blir bedre med endringen

Ikke foreslå reorganisering for organisering-skyld. JVC tåler at noe er litt skjevt — den tåler ikke at sannhet er dupliserert.
