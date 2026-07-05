# Projekt: OpenClaw Market Analyst
### 24/7 Multi-Agenten-Analysesystem für Aktien, ETFs und Krypto

**Version:** 0.2
**Stand:** Juli 2026
**Betreiber:** Olus
**Hardware:** T8 Pro Mini-PC (Celeron N5095/N100, 8–16 GB RAM, ~15 W, Dauerbetrieb)
**Laufende Kosten:** ~4 €/Monat Strom + 0 € API (Free-Tier-Stack), optional 4–8 €/Monat für Claude Opus

---

## 1. Was ist das Projekt? (Kurzfassung)

Ein digitaler Analysten-Assistent, der rund um die Uhr auf dem Mini-PC läuft und stündlich den Markt beobachtet:

1. **Daten sammeln** — Kurse der Watchlist (~30 Assets), News, SEC-Meldungen, GitHub-Aktivität bei Krypto-Projekten
2. **Marktphase erkennen** — Trend, Seitwärts, Panik oder Euphorie? (das eigene NN-Lernprojekt)
3. **Stündlicher Schnell-Check** — Kleines LLM prüft: "Ist etwas Relevantes passiert?"
4. **Tägliche Analysten-Konferenz** — Mehrere KI-Agenten (Bulle, Bär, Risiko-Sucher, Makro-Analyst) diskutieren; ein Risk Manager entscheidet
5. **Benachrichtigen** — Discord-Alert bei starken Signalen, täglicher Report, lokales Dashboard
6. **Aus Fehlern lernen** — Jedes Signal wird historisiert und später gegen die Realität geprüft (Selbstkritik-Loop)

**Was es NICHT ist:** kein Geldautomat, (zunächst) kein automatischer Händler. Es kauft nichts — es ist Frühwarnsystem und Rechercheteam. Kaufentscheidungen bleiben beim Betreiber.

> ⚠️ **Ehrliches Erwartungsmanagement:** Wenn Millionen Nutzer dieselben LLMs mit denselben öffentlichen Daten prompten, werden Signale homogen und jeder Vorteil wird schnell wegarbitriert ("Alpha Decay"). Ziel dieses Projekts ist nicht, den Markt zu schlagen, sondern: (a) ML/Systemarchitektur praktisch lernen, (b) ein persönliches Frühwarnsystem für die eigenen Positionen, (c) 60–250 $/Monat für kommerzielle Tools sparen, deren Kern man selbst bauen kann.

### Marktumfeld / Vorbilder
- **Kommerziell:** Tickeron, TrendSpider, Token Metrics, Cryptohopper (60–250 $/Monat, oft Blackbox)
- **Open Source (vor Phase 1 studieren!):**
  - `virattt/ai-hedge-fund` (~45k Sterne) — Multi-Agenten mit Investoren-Personas, Risk Manager, Portfolio Manager, nur Simulation
  - `TauricResearch/TradingAgents` — sauber architektiertes Multi-Agenten-LLM-Framework
  - `FinRL` — Reinforcement-Learning-Ansatz inkl. Alpaca-Live-Anbindung
- **Eigene Nische:** selbst gehostet auf 15-W-Hardware, 0-€-API-Stack, eigenes Regime-NN, deutsche + englische Quellen, persönliche Watchlist

---

## 2. Ziele & Nicht-Ziele

### Ziele
- Stündlicher, vollautomatischer Analyse-Zyklus (Aktien, ETFs, Krypto)
- Market Regime Detection als Kern des NN-Lernprojekts
- Tägliche Multi-Agenten-Tiefenanalyse mit Risk-Manager-Instanz
- Portfolio-Logik: Positionsgrößen, Korrelationen, Verlustgrenzen (deterministisch, ohne KI)
- Selbstkritik-Loop: automatische Auswertung der eigenen Trefferquote + monatlicher Postmortem
- Alerts über Discord, E-Mail und lokales Dashboard
- Gesamtkosten nahe 0 €

### Nicht-Ziele
- Kein High-Frequency-Trading (Stundentakt)
- Kein "Markt schlagen"-Anspruch — Lern- und Assistenzsystem
- Keine bezahlten Datenfeeds
- Keine automatische Ausführung ohne monatelange Paper-Phase und harte Schranken
- **Verschoben (bewusst):** Lernende Strategie-Gewichtung — erst nach 6–12 Monaten Signalhistorie sinnvoll, vorher nur Rauschen und Regime-Chasing-Gefahr

---

## 3. Systemarchitektur

```
┌───────────────────────────────────────────────────────────────┐
│                    SCHEDULER (stündlich / täglich)             │
└──────┬──────────────────────┬──────────────────────┬──────────┘
       ▼                      ▼                      ▼
┌──────────────┐    ┌──────────────────┐    ┌──────────────────┐
│ MARKTDATEN   │    │ NEWS & EVENTS    │    │ FRÜH-SIGNALE     │
│ yfinance,    │    │ RSS-Feeds,       │    │ SEC EDGAR (8-K), │
│ ccxt, FRED   │    │ Google Trends    │    │ GitHub-Aktivität │
└──────┬───────┘    └────────┬─────────┘    └────────┬─────────┘
       └─────────────────────┼───────────────────────┘
                             ▼
              ┌──────────────────────────────┐
              │   REGIME DETECTION (NN)      │
              │   Trend / Seitwärts / Panik  │
              │   / Euphorie / Hohe Vola     │
              └──────────────┬───────────────┘
                             ▼
       ┌─────────────────────┴─────────────────────┐
       ▼ (stündlich)                    (1x täglich)▼
┌──────────────────┐            ┌────────────────────────────┐
│ TRIAGE (LLM)     │            │ MULTI-AGENTEN-KONFERENZ    │
│ Gemini Flash:    │            │ Bulle | Bär | Risiko-Agent │
│ "Relevant j/n?"  │            │ Makro-Agent (versch. LLMs!)│
└──────┬───────────┘            │ → RISK MANAGER entscheidet │
       │                        └──────────────┬─────────────┘
       └─────────────────┬─────────────────────┘
                         ▼
              ┌──────────────────────┐
              │   SIGNAL-FUSION      │
              │   Score je Asset &   │
              │   Horizont, regime-  │
              │   abhängig gewichtet │
              └──────────┬───────────┘
                         ▼
      ┌──────────────────┼──────────────────────┐
      ▼                  ▼                      ▼
┌────────────┐   ┌──────────────┐   ┌─────────────────────┐
│ ALERTING   │   │ DASHBOARD    │   │ PORTFOLIO-LOGIK     │
│ Discord,   │   │ (Heimnetz)   │   │ Positionsgrößen,    │
│ E-Mail     │   │              │   │ Korrelation, Limits │
└────────────┘   └──────────────┘   └──────────┬──────────┘
                         │                     ▼
                         │          ┌─────────────────────┐
                         │          │ EXECUTION (Phase 5) │
                         │          │ Monte-Carlo-Check → │
                         │          │ Paper → Live-Limits │
                         │          └─────────────────────┘
                         ▼
              ┌──────────────────────┐
              │ SQLITE + SELBSTKRITIK│
              │ Signal-Historie,     │
              │ Trefferquoten,       │
              │ Monats-Postmortem    │
              └──────────────────────┘
```

---

## 4. LLM-Strategie (der 0-€-Stack)

Der T8 Pro ist zu schwach für gute lokale LLMs — er **orchestriert nur**. Die Intelligenz kommt aus kostenlosen API-Tiers, verbunden über einen Routing-Layer (LiteLLM), der bei Rate-Limits (HTTP 429) automatisch zum nächsten Anbieter wechselt.

| Rolle | Modell | Free-Tier-Limit (Stand Mitte 2026, ändern sich oft!) |
|---|---|---|
| Stündliche Triage | Gemini 2.5 Flash / Flash-Lite | 1.500 Requests/Tag, 1M TPM |
| Tägliche Tiefenanalyse | Gemini 2.5 Pro | 50 Requests/Tag |
| Zweitmeinung Multi-Agent | Groq (Llama 3.3 70B) | 1.000 Req/Tag, aber nur 100K Tokens/Tag |
| Volumen-Reserve | Cerebras | ~1M Tokens/Tag (Modellkatalog volatil — nie fest verdrahten!) |
| Fallback-Router | OpenRouter (:free-Modelle) | Ein Key, viele Modelle |
| Optionales Upgrade | Claude Opus 4.8 via Batch-API ($2,50/$12,50 pro MTok) | ~4–8 €/Monat für 1 Tiefenanalyse/Tag |
| Billig-Fallback | DeepSeek (~$0,14/MTok Input) | ~1–2 €/Monat |

**Rechenbeispiel Stundentakt:** ~50 Triage-Calls/Stunde nur für Assets mit neuen Headlines → deutlich unter 1.200 Calls/Tag → passt in Geminis Free Tier.

**Regeln:**
- Öffentliche Daten only in die Free Tiers (Google darf Free-Tier-Prompts fürs Training nutzen — bei News/Kursen unkritisch)
- Jeder LLM-Output ist erzwungenes, validiertes JSON (Retry bei Parse-Fehler)
- LLM bekommt NUR die tatsächlich geladenen Headlines/Daten — kein "Wissen" über aktuelle Kurse abfragen (Halluzinationsschutz)
- `confidence`-Feld bei dünner Nachrichtenlage niedrig
- Claude.ai-Abos (Pro/Max) enthalten KEINEN API-Zugang — nicht verwechseln

---

## 5. Multi-Agenten-Tiefenanalyse (1× täglich)

Statt eines einzelnen Modells diskutiert ein Analystenteam. **Wichtig:** Agenten auf *verschiedene* Basismodelle verteilen — fünf Instanzen desselben Modells teilen dieselben blinden Flecken.

| Agent | Auftrag | Modell (Vorschlag) |
|---|---|---|
| Bulle | Bestes Argument FÜR das Asset | Gemini Pro |
| Bär | Bestes Argument DAGEGEN | DeepSeek / Groq-Llama |
| Risiko-Sucher | Nur Risiken: Events, Klumpen, Liquidität | Gemini Flash |
| Makro-Agent | Nur Zinsen, Inflation, Konjunktur, Sektor-Rotation | Groq-Llama |
| **Risk Manager** | Wägt alle vier ab, entscheidet Signal + Konfidenz | Gemini Pro (oder Opus) |

**Ablauf:** Jeder Agent erhält dieselben Fakten (Kursdaten, Regime, Headlines, EDGAR-Filings) und liefert JSON. Der Risk Manager sieht alle vier Outputs und entscheidet. Bei starkem Dissens → kein Signal, sondern "Review"-Alert an den Betreiber (das sind oft die interessantesten Fälle).

**Kriterienkatalog jedes Agenten (Skala −5 bis +5):** News-Sentiment, Event-Risiko, Makro-Umfeld, Sektor-Momentum, Fundamentale Lage, Trend-Narrativ, Krypto-Spezifika (On-Chain, ETF-Flows, Regulierung), Widerspruchs-Check gegen Chartdaten.

---

## 6. Market Regime Detection (das NN-Lernprojekt)

**Strategiewechsel gegenüber v0.1:** Das NN sagt nicht mehr Kursrichtung einzelner Assets voraus (kaum lernbar), sondern klassifiziert die **Marktphase** — statistisch deutlich robuster und direkt nützlich, weil die Signal-Fusion regimeabhängig gewichtet.

### Klassen
`trend_up` | `trend_down` | `seitwärts` | `panik` | `euphorie` (+ Vola-Level als Zusatzoutput)

### Stufenplan
1. **Regelbasierte Baseline (Pflicht, zuerst!):** VIX-Level, Kurs vs. SMA200, realisierte 20-Tage-Volatilität, Marktbreite. Ein Nachmittag Arbeit. **Das NN muss diese Baseline schlagen, sonst ist es wertlos** — die wichtigste Lektion des Lernprojekts.
2. **Features:** Log-Returns von Indizes (S&P 500, DAX, BTC), realisierte Vola, Korrelationsstruktur (rollierende Korrelationsmatrix), Volumen-Anomalien, RSI/ADX auf Indexebene, VIX
3. **Modelle (aufsteigend):** Logistische Regression → MLP → 1D-CNN → LSTM (PyTorch, CPU reicht für Inferenz auf dem T8 Pro; Training ggf. auf stärkerem Rechner)
4. **Labels:** Regime historisch halbautomatisch labeln (Vola-/Drawdown-Schwellen), manuell nachprüfen
5. **Evaluation:** Walk-Forward-Split (Training 2010–2021, Validierung 2022–2024, Test 2025+), niemals zufällig mischen (Look-Ahead-Bias!), Confusion Matrix statt nur Accuracy

### Bekannte Fallstricke (dokumentieren!)
Overfitting (niedriges Signal-Rausch-Verhältnis), Survivorship Bias, Regime-Definitionen sind unscharf, Data Snooping bei zu vielen Experimenten auf dem Testset.

---

## 7. Datenquellen (100 % kostenlos)

### Kursdaten
- **yfinance** — Aktien/ETFs/Indizes (Rate-Limits: Watchlist ≤ 50, aggressives Caching, Delays)
- **ccxt** — Krypto über öffentliche Endpunkte (Binance/Kraken, kein Key nötig für Marktdaten)
- **CoinGecko Free Tier** — Market Cap, BTC-Dominanz

### News & Trends
- RSS: tagesschau Wirtschaft, Yahoo Finance (pro Ticker), Investing.com, CoinDesk, CoinTelegraph, Handelsblatt/n-tv
- **pytrends** — Google-Trends-Interesse
- **FRED API** (Key gratis) — Zinsen, Inflation, Arbeitsmarkt

### Früherkennung (neu in v0.2)
- **SEC EDGAR API** (kostenlos) — 8-K-Filings erscheinen oft VOR der Presseberichterstattung; Watchlist-CIKs pollen
- **GitHub API** (kostenlos) — Commit-/Contributor-Aktivität der Krypto-Projekte auf der Watchlist als Gesundheitsindikator
- *Bewusst gestrichen:* Satelliten-/Lieferkettendaten, Wallet-Tracking großer Player — institutionell bzw. nur mit teuren Diensten

### Event-Kalender
- Earnings via yfinance (`ticker.calendar`), FOMC-Termine als gepflegte Jahresliste

---

## 8. Signal-Fusion & Portfolio-Logik

### Fusion (regimeabhängig!)
```
Score(asset, horizont) = w_nn·Regime_Anpassung + w_llm·RiskManager_Score + w_tech·Regel_Signale
```
- Startgewichte `0.3 / 0.4 / 0.3`, als Konfiguration, nicht Code
- Regime moduliert: In `panik` werden Kaufsignale gedämpft und Konfidenz-Anforderungen erhöht; in `trend_up` zählen Momentum-Signale mehr
- Konflikt-Flag: NN und LLM stark widersprüchlich → "Review"-Alert statt Signal
- Schwellen: |Score| ≥ 3 → Alert; ≥ 4 → Priority

### Portfolio-Logik (deterministisch, KEINE KI nötig)
Reines pandas/numpy, läuft in Millisekunden:
- Positionsgrößen-Vorschlag (z. B. Fixed-Fractional / Volatilitäts-Targeting)
- Rollierende Korrelationsmatrix der Watchlist → Klumpenrisiko-Warnung (relevant: bestehende Halbleiter-/Tech-Konzentration ~57–65 %)
- Maximale Verlustgrenzen je Position und gesamt
- Hedging-Hinweise (z. B. "Portfolio zu 80 % mit NASDAQ korreliert")

---

## 9. Selbstkritik-Loop (neu in v0.2)

Der Teil, den fast alle Hobby-Systeme weglassen:

1. **Jedes Signal wird gespeichert** mit vollständiger Begründung (welcher Agent sagte was, welches Regime, welche Headlines)
2. **Automatische Nachprüfung** nach 5 / 20 / 120 Handelstagen: War die Richtung korrekt?
3. **Monatlicher Postmortem** (LLM-generiert): "Signale mit Kriterium X waren systematisch falsch", "Der Bär-Agent war in Euphorie-Phasen zuverlässiger als der Bulle", Muster wiederkehrender Fehler
4. **Konsequenz:** Erkenntnisse fließen als Prompt-Anpassungen und (nach 6+ Monaten Daten) als Gewichtsanpassungen zurück
5. Bausteine aus dem vorhandenen `trading-skills`-Paket (Journal/Postmortem) wiederverwenden

---

## 10. Alerting & Dashboard

- **Discord** (Hauptkanal): Webhooks, Kanäle `#signale` `#priority` `#daily-report` `#review` `#system-status`; Embeds mit Score, Horizont, Kurzbegründung, Chart-PNG
- **E-Mail** (SMTP): nur Daily Report + Priority — kein Spam
- **Dashboard** (FastAPI, Heimnetz): Watchlist mit Scores, aktuelles Regime, Score-Historie, letzte Agenten-Begründungen, Trefferquoten-Statistik, System-Health

---

## 11. Order-Ausführung (Phase 5, optional)

**Erst Paper, dann Live — Live nur mit harten Schranken.**

### Vorstufe: Monte-Carlo-Check (neu in v0.2)
Vor jeder (Paper-)Order simuliert das System ~10.000 Kurspfade auf Basis historischer Volatilität. **Klarstellung:** MC sagt nichts über die Zukunft — es quantifiziert Risiko unter Annahmen. Einsatz nur für Positionsgrößen und Stop-Abstände, nicht als Orakel. Order nur, wenn Chance-Risiko-Verhältnis über Schwelle.

### Stufe 1: Paper-Trading (Pflicht, min. 3 Monate)
Simuliertes Portfolio inkl. Gebühren/Slippage, wöchentlicher Vergleich gegen FTSE All-World.

### Stufe 2: Live (nur wenn Paper überzeugt)
- **Krypto:** ccxt (Kraken/Binance) — API-Keys OHNE Auszahlungsrechte!
- **Aktien/ETFs:** nur API-Broker (Alpaca = US, IBKR). Trade Republic hat keine API → bleibt manuell.
- **Hart codierte Schranken (nicht per Config abschaltbar):** max. Positionsgröße (50 €), max. Bot-Exposure (300 €), max. 3 Trades/Tag, Tages-Verlustlimit → Auto-Stopp, Kill-Switch per Datei-Flag oder Discord-Kommando, kein Nachkaufen im Verlust ohne manuelle Bestätigung

---

## 12. Tech-Stack

| Bereich | Wahl |
|---|---|
| Sprache | Python 3.11+ |
| Scheduler | APScheduler + systemd (Autostart, Watchdog) |
| ML | PyTorch, scikit-learn, pandas, numpy |
| Daten | yfinance, ccxt, feedparser, pytrends, requests (EDGAR, GitHub, FRED) |
| LLM-Routing | LiteLLM (Gemini → Groq → Cerebras → OpenRouter Fallback-Kette) |
| Orchestrierung | OpenClaw |
| DB | SQLite |
| Dashboard | FastAPI + Jinja2/HTMX |
| Alerts | Discord-Webhooks, smtplib |
| Betrieb | Linux auf T8 Pro, Log-Rotation |
| Versionierung | Git |

---

## 13. Roadmap

### Phase 0 — Fundament (Woche 1–2)
- [ ] T8 Pro aufsetzen (Linux, Python, Git, systemd)
- [ ] `ai-hedge-fund` und `TradingAgents` auf GitHub studieren (Architektur-Anleihen, Fehler vermeiden)
- [ ] Projektstruktur + SQLite-Schema
- [ ] Watchlist (~30 Assets) definieren, stündlicher Kurs-Abruf mit Caching
- [ ] RSS-Ingestion (5–8 Feeds) mit Deduplizierung

### Phase 1 — Analyse-Kern (Woche 3–6)
- [ ] Regelbasierte Regime-Baseline (VIX, SMA200, Vola)
- [ ] Regel-Signale (SMA, RSI, MACD)
- [ ] LiteLLM-Routing-Layer mit Fallback-Kette und 429-Handling
- [ ] Stündliche Triage über Gemini Flash (JSON-validiert)
- [ ] Signal-Fusion + regimeabhängige Gewichtung
- [ ] Discord-Webhooks + Daily-Report-Mail

### Phase 2 — Multi-Agenten & Früherkennung (Woche 5–9)
- [ ] Tägliche Agenten-Konferenz (Bulle/Bär/Risiko/Makro auf verschiedenen Modellen, Risk Manager)
- [ ] SEC-EDGAR-Polling für Watchlist-CIKs
- [ ] GitHub-Aktivitäts-Tracking für Krypto-Watchlist
- [ ] Portfolio-Logik (Korrelationsmatrix, Positionsgrößen, Klumpen-Warnung)

### Phase 3 — NN-Lernprojekt: Regime Detection (Woche 6–14, parallel)
- [ ] Datensatz: Index-Features, halbautomatische Regime-Labels
- [ ] Baseline dokumentiert schlagen: LogReg → MLP → CNN → LSTM
- [ ] Walk-Forward-Evaluation, Confusion Matrix
- [ ] Bestes Modell ersetzt/ergänzt die regelbasierte Regime-Erkennung

### Phase 4 — Dashboard & Selbstkritik (Woche 10–16)
- [ ] FastAPI-Dashboard
- [ ] Trefferquoten-Auswertung (5/20/120 Tage)
- [ ] Monatlicher LLM-Postmortem-Report
- [ ] Erste datenbasierte Justierung der Fusion-Gewichte

### Phase 5 — Execution (optional, frühestens nach 3 Monaten stabilem Betrieb)
- [ ] Monte-Carlo-Modul für Positionsgrößen/Stops
- [ ] Paper-Trading-Engine (min. 3 Monate)
- [ ] Live-Anbindung Krypto mit allen hart codierten Schranken

### Später (bewusst verschoben)
- Lernende Strategie-Gewichtung (erst ab 6–12 Monaten Signalhistorie)
- Vision-Modell für Chart-Screenshot-Analyse

---

## 14. Verzeichnisstruktur

```
openclaw-market-analyst/
├── config/
│   ├── watchlist.yaml         # Assets, CIKs, GitHub-Repos, Horizonte
│   ├── weights.yaml           # Fusion-Gewichte, Schwellen, Regime-Modulation
│   ├── feeds.yaml             # RSS-Quellen
│   └── llm_routing.yaml       # Anbieter-Kette, Limits, Modelle
├── ingestion/
│   ├── prices.py              # yfinance + ccxt + Caching
│   ├── news.py                # RSS + Dedup
│   ├── edgar.py               # SEC 8-K Polling
│   ├── github_activity.py     # Krypto-Projekt-Gesundheit
│   └── macro.py               # FRED, Kalender
├── regime/
│   ├── baseline.py            # Regelbasiert (VIX, SMA200, Vola)
│   └── nn/                    # dataset.py, models.py, train.py, evaluate.py
├── agents/
│   ├── triage.py              # Stündlich, Gemini Flash
│   ├── conference.py          # Bulle/Bär/Risiko/Makro/RiskManager
│   ├── router.py              # LiteLLM-Fallback-Logik
│   └── prompts/               # Kriterienkatalog je Agent
├── fusion/
│   └── scoring.py             # regimeabhängige Gewichtung, Konflikt-Flag
├── portfolio/
│   └── risk.py                # Korrelation, Positionsgrößen, Limits
├── critique/
│   ├── tracker.py             # Signal-Nachprüfung 5/20/120 Tage
│   └── postmortem.py          # Monatsreport
├── alerting/
│   ├── discord.py
│   └── email.py
├── dashboard/
│   └── app.py
├── execution/                 # Phase 5
│   ├── montecarlo.py
│   ├── paper.py
│   └── live.py                # Kill-Switch & hart codierte Limits
├── db/schema.sql
├── main.py
└── README.md
```

---

## 15. Risiken & offene Punkte

- **Free-Tier-Volatilität:** Limits/Modelle ändern sich ohne Vorwarnung → Routing-Layer mit Fallbacks ist Pflichtbestandteil, kein Nice-to-have; Modellnamen nie hart verdrahten
- **Scope Creep (größte Projektgefahr!):** Phasen strikt nacheinander; nichts aus Phase 5 anfassen, bevor Phase 1 stabil läuft
- **Alpha Decay:** öffentliche Daten + öffentliche Modelle = homogene Signale; Wert liegt in Lernen + persönlichem Frühwarnsystem
- **NN-Erwartung:** Das NN schlägt die Baseline vielleicht nicht — das ist ein valides Lernergebnis, kein Scheitern
- **Datenqualität > Modellintelligenz:** Jede Quelle mit Retry, Fallback und Health-Monitoring
- **T8-Pro-Grenzen:** kein lokales LLM einplanen; NN-Training ggf. auf anderem Rechner, nur Inferenz auf dem Server
- **Rechtliches:** Bot handelt nur eigenes Geld → unproblematisch; API-Nutzungsbedingungen der Börsen und Datenanbieter beachten
- **Offene Frage:** RAM-Ausstattung des T8 Pro (8 oder 16 GB) — relevant nur für die Frage, ob ein Mini-Modell lokal als Not-Fallback laufen kann
