# Workshop: Local Standup Assistant (Java/Kotlin + Gradle + MCP + lokale LLMs)

> **Dauer:** 2h (30 min Intro/Slides + 90 min Hands-on)  
> **Zielgruppe:** Java-Entwickler:innen (Kotlin & Gradle ok)  
> **Rahmen:** **lokal / privat / offline-first**, begrenztes Internet  
> **LLM-Optionen:** **SKaiNET** (Kotlin DL Framework) + **Plan B: Ollama** (kleine Modelle)  
> **Kernidee:** „Daily Standup Optimizer“ — sammelt *jüngste Entwicklungsaktivitäten* (Issues + Commits), fasst zusammen, schlägt nächste Schritte vor und liest vor (TTS optional).

---

## Lernziele

Teilnehmende lernen, wie man:

- LLMs **lokal** effizient betreibt (offline-first, kleine Modelle, Cache/Preload).
- **Agenten-Architekturen** praktisch einsetzt (Tool-Calling, Plan/Act, Guardrails).
- **MCP (Model Context Protocol)** nutzt, um Datenquellen/Tools **standardisiert** anzubinden (modulare Architektur, Zukunftssicherheit).

---

## Internet-Realität & Offline-Strategie

**Problem:** Location hat evtl. schwaches Internet → große Modell-Downloads riskant.

**Empfehlung (Trainer-Prep):**
1. **USB-Stick / lokaler Fileshare** mit allem Material:
   - Gradle Wrapper, Dependencies (optional: lokaler Maven/Gradle Cache)
   - Beispiel-Repo (Skeleton) + Testdaten (JSON)
   - **Ollama Model-Files** (klein) oder Pull vorab im Hotel/Office
2. **Modelle klein halten** (Plan B):
   - `llama3.2:1b` (sehr klein)
   - `phi3:mini` (immer noch „lightweight“)
3. **No-Cloud** Default; OpenAI API nur als *Option* (wenn Internet/Policy passt).

**SKaiNET Kontext:** SKaiNET ist ein Kotlin-basiertes DL-Framework zum Bauen moderner AI Apps.

---

## Workshop-Agenda (2 Stunden)

### 0:00–0:30 — Intro + Theorie (Slides + Live Demo)

1. **Problem-Szenario**: Daily Standups „zu lang / zu vage / zu viele Themen“
2. **Ziel-App**: Standup Assistant (lokal) → „Was ist seit gestern passiert? Was blockiert? Was als nächstes?“
3. **Konzeptüberblick**
   - Agent + Tools (Issue-Tracker, Git, Notizen)
   - MCP als standardisierte Tool-Schnittstelle
   - Offline-first Patterns (Caching, Preload, Small Models)
4. **Architektur-Preview** (Mermaid, siehe unten)
5. **Hands-on Plan & Rollen**

### 0:30–2:00 — Hands-on (90 min)

Wir bauen bewusst nur die **interessantesten Teile**, die in 90 Minuten realistisch sind:

- ✅ Daten sammeln (Commits + Issues) via lokale Tool-Adapter
- ✅ Agent Prompting + Tool-Calling Loop (minimal)
- ✅ Zusammenfassung + „Next Steps“ Output (Markdown/Console)
- ✅ Optional: MCP-Server *oder* MCP-ähnliches JSON-RPC Tooling (vereinfachte Übung)

**Optionale Add-ons (wenn Zeit):**
- (A) TTS lokal (z.B. OS-Level „say“ / einfache Lib)
- (B) kleines Web-UI (Spring Boot + Thymeleaf oder Ktor)
- (C) RAG light: „Team-Notizen“ als lokale Datei

---

## App-Scope (MVP)

**Input (lokal):**
- Git Commits der letzten 24h (oder seit letztem Standup)
- Issues (Mock JSON / lokale Export-Datei, oder GitHub/Jira API wenn erreichbar)
- Optional: „Team Notizen“ (`notes.md`)

**Output:**
- Standup Summary:
  - *Gestern* (Commits/Issues)
  - *Heute* (Issue next actions)
  - *Blocker* (heuristisch + LLM)
  - *Risiken & nächste Schritte*

---

## Architekturvorschlag

### Komponenten (high level)

```mermaid
flowchart LR
  UI[CLI / Mini-UI] --> ORCH[Orchestrator / Agent Runner];
  ORCH --> CTX[Context Builder];
  CTX -->|commits| GIT[Git Adapter];
  CTX -->|issues| ISS[Issue Adapter];
  CTX -->|notes| NOTES[Local Notes Adapter];
  ORCH --> LLM[Local LLM Runtime];
  LLM --> ORCH;
  ORCH --> OUT[Summary Renderer - Markdown];
  OUT --> TTS[Optional: Local TTS];
```

### Data Flow

```mermaid
sequenceDiagram
  participant U as User
  participant OR as Orchestrator
  participant G as GitTool
  participant I as IssueTool
  participant L as LLM
  participant R as Renderer

  U->>OR: "Generate standup summary"
  OR->>G: getRecentCommits(since)
  G-->>OR: commits[]
  OR->>I: getOpenIssues(project)
  I-->>OR: issues[]
  OR->>L: Prompt + context (commits+issues)
  L-->>OR: summary + nextSteps + questions
  OR->>R: renderMarkdown(summary)
  R-->>U: standup.md (console output)
```

### MCP Integration (Concept)

MCP ist ein Standard, um AI-Apps mit Tools/Datenquellen zu verbinden.  
Im Workshop nutzen wir MCP als **Design-Referenz** und implementieren wahlweise:

- **Lightweight MCP-style** Tool-Registry (JSON-RPC-like)
- oder (wenn vorhanden) einen echten MCP Server/Client Wrapper

```mermaid
flowchart TB
  subgraph App
    AR[Agent Runner] --> TR[Tool Registry];
  end

  subgraph MCP_Server_Side
    T1[git-tool]:::tool;
    T2[issue-tool]:::tool;
    T3[notes-tool]:::tool;
  end

  TR <--> |JSON-RPC messages| T1;
  TR <--> |JSON-RPC messages| T2;
  TR <--> |JSON-RPC messages| T3;

  classDef tool fill:#f6f6f6,stroke:#999,stroke-width:1px;
```

*(Hinweis: MCP-Implementierungen nutzen häufig JSON-RPC 2.0; für das Workshop-Ziel reicht uns eine vereinfachte Variante.)*

---

## Repo-Struktur (Skeleton)

```
standup-assistant/
  build.gradle.kts
  settings.gradle.kts
  src/main/kotlin/
    app/Main.kt
    orchestration/AgentRunner.kt
    orchestration/PromptTemplates.kt
    context/ContextBuilder.kt
    tools/ToolRegistry.kt
    tools/git/GitTool.kt
    tools/issues/IssueTool.kt
    tools/notes/NotesTool.kt
    llm/LlmClient.kt
    render/MarkdownRenderer.kt
  data/
    issues.json
    notes.md
  scripts/
    prep_offline_cache.sh
```

**Warum Kotlin?** Schnelles Prototyping + gute Interop mit Java. Java-only Teams können die Interfaces in Java implementieren.

---

## Kern-Building-Blocks (die wir wirklich implementieren)

### Block 1 — Context Builder (10–15 min)

**Aufgabe:** Sammle Daten aus Tools (Git/Issues/Notes) in ein gemeinsames `StandupContext` Objekt.

- `since: Instant`
- `commits: List<Commit>`
- `issues: List<Issue>`
- `notes: String?`

**Definition-of-done:**
- Läuft offline mit `data/issues.json` + lokaler Git Repo.

### Block 2 — Tool Adapter (20–25 min)

**GitTool (lokal, schnell):**
- `git log --since=... --pretty=...` via `ProcessBuilder`
- parse to `Commit(hash, author, msg, time)`

**IssueTool (offline):**
- read `data/issues.json`
- Filter: `status in ["OPEN","IN_PROGRESS"]`

**NotesTool (offline):**
- read `data/notes.md` (optional)

### Block 3 — Agent Runner (30–35 min)

**Minimaler Agent-Loop (pragmatisch):**
1. Baue Prompt aus Kontext
2. Rufe LLM auf
3. Parse Output in `StandupSummary` (z.B. als JSON oder Markdown Sections)

**Prompt Template (Beispiel):**
- Rolle: „Agile Team Assistant“
- Input: commits/issues/notes
- Output: Markdown mit festen Überschriften:
  - `## Gestern`
  - `## Heute`
  - `## Blocker`
  - `## Nächste Schritte`
  - `## Rückfragen`

### Block 4 — Renderer (10 min)

- Schreibe `standup.md` + Console Output
- Optional: „copy-to-clipboard“

### Optional Block 5 — TTS (wenn Zeit, 10 min)

- OS-level:
  - macOS: `say`
  - Linux: `espeak-ng` (wenn installiert)
  - Windows: Powershell `SAPI.SpVoice`

---

## LLM Runtime Optionen (lokal)

### Option A — SKaiNET (Kotlin DL Framework)

- Ideal, wenn ihr ein lokales Inference-Setup vorbereitet habt.
- Im Workshop behandeln wir SKaiNET als „Engine“-Kandidat und fokussieren auf **App-Architektur & Tooling**.

### Option B — Ollama als Plan B (robust, einfach)

- Nutzt lokale Modelle über HTTP (`localhost:11434`).
- Empfehlung wegen Internet: **kleine Modelle** vorab bereitstellen:
  - `llama3.2:1b`
  - `phi3:mini`

---

## Gruppenarbeit (falls Event 2 oder schneller Fortschritt)

Wenn ihr 2+ Gruppen habt, teilt bewusst nach Integrationspfad:

### Gruppe A — „MCP & Tooling“
- Implementiert Tool-Registry als JSON-RPC-like (MCP-inspiriert)
- Tools: `git`, `issues`, `notes`
- Fokus: saubere Interfaces & Erweiterbarkeit

### Gruppe B — „LLM & Prompting“
- Prompt-Engineering + Output Parsing (robust)
- „Guardrails“: max tokens, deterministic mode, fallback summary
- Fokus: stabile Ergebnisse trotz kleinem Modell

### Gruppe C — „UI & UX“ (Optional)
- CLI Flags (`--since`, `--project`, `--speak`)
- Mini-Web-UI (optional)

**Integration-Checkpoint (letzte 10–15 min):**
- Alle Gruppen liefern in `main` eine Funktion: `generateStandupSummary()`

---

## Trainer-Material: Slides (30 min) — Outline + Speaker Notes

### Slide 1 — Warum Standups scheitern
- Symptome: Status-Reporting, zu lang, fehlende nächste Schritte
- Ziel: „Intentional Standups“

### Slide 2 — Zielbild der App (MVP)
- Input: Commits + Issues + Notes
- Output: klare Struktur + Next Steps

### Slide 3 — Agenten in 1 Bild
- Orchestrator + Tools + LLM
- „Tool-Calling“ statt „LLM rät alles“

### Slide 4 — MCP: Standardisierte Tool-Anbindung
- MCP als „USB-C für AI Apps“ (Datenquellen/Tools)
- Warum Standard? Austauschbarkeit, Governance, Security
- Hinweis: Wir implementieren Workshop-light

### Slide 5 — Offline-first Patterns
- Preload, Caches, kleine Modelle
- Keine Cloud-Logs, keine Telemetrie
- Determinismus & Observability (Logs)

### Slide 6 — Live-Demo: Output-Beispiel
- Beispiel `standup.md` (strukturierter Output)

---

## Hands-on Ablauf: Schritt-für-Schritt (90 min)

### Schritt 0 — Projektstart (5 min)
- Repo öffnen, `./gradlew test` (oder `run`)
- Check: Java 17 + Gradle Wrapper

### Schritt 1 — Datenmodelle (10 min)
- `Commit`, `Issue`, `StandupContext`, `StandupSummary`

### Schritt 2 — GitTool (15 min)
- `getRecentCommits(since)`
- Demo im eigenen Repo oder Sample repo

### Schritt 3 — IssueTool (10 min)
- JSON lesen, filtern

### Schritt 4 — Prompt + LLM Client (20 min)
- LLM Client Interface:
  - `fun chat(prompt: String): String`
- Implementierung:
  - SKaiNET stub *oder*
  - Ollama HTTP call (Plan B)

### Schritt 5 — Agent Runner + Renderer (20 min)
- `generateStandupSummary(context)`
- `renderMarkdown(summary)`

### Schritt 6 — Polish & Demo (10 min)
- Output verbessern
- Edge cases: keine Commits, keine Issues
- Mini-Retrospektive: was war schwer? was next?

---

## Testdaten (Beispiel-Schema)

`data/issues.json` (vereinfachtes Format):
```json
[
  {"id":"PROJ-123","title":"Fix login redirect","status":"IN_PROGRESS","assignee":"Alex","labels":["bug"]},
  {"id":"PROJ-124","title":"Add standup export","status":"OPEN","assignee":"Sam","labels":["feature"]}
]
```

---

## Definition of Done (MVP)

- `./gradlew run` erzeugt eine **Standup-Zusammenfassung** aus lokalen Daten.
- Keine externen Services nötig (IssueTool offline).
- LLM kann „mocked“ werden, wenn Modell nicht verfügbar.
- Architektur: Tools austauschbar, klar getrennte Module.

---

## Troubleshooting (Offline & Dev Setup)

- **Kein Modell verfügbar** → `MockLlmClient` nutzen (liefert Template + heuristische Next Steps)
- **Git parsing tricky** → vorgegebenes `--pretty=format:` nutzen
- **Ollama nicht installiert** → nur Gruppe B verwenden, Rest mit Mock
- **Dependencies** → Trainer bringt `.gradle` Cache oder `~/.m2` Cache

---

## Anhang: Beispiel Output (standup.md)

```markdown
# Daily Standup Summary (2026-02-05)

## Gestern
- [commit] abc123: Fix login redirect
- [issue] PROJ-123: Fix login redirect (IN_PROGRESS)

## Heute
- Weiterarbeit an PROJ-123, Tests ergänzen
- PR erstellen und Review anfragen

## Blocker
- Unklares Acceptance-Kriterium für PROJ-124

## Nächste Schritte
1. Tests für Redirect-Edgecases
2. PR mit kurzer Demo-Notiz
3. Klärung mit PO zu PROJ-124

## Rückfragen
- Gibt es ein Target-Date für PROJ-124?
```

---

## Links (für Trainer-Prep)

- SKaiNET Repo: https://github.com/SKaiNET-developers/SKaiNET  
- MCP (Model Context Protocol): https://modelcontextprotocol.io/  
- Ollama: https://ollama.com/  
- Ollama Models:
  - https://ollama.com/library/llama3.2:1b
  - https://ollama.com/library/phi3:mini
