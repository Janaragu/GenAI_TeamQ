# LocalMail AI

**Ein KI-Postfach, bei dem die Mails auf dem eigenen Rechner bleiben können.**

LocalMail AI holt Mails aus Gmail, sortiert sie automatisch in Kategorien, fasst sie zusammen, setzt Labels, schlägt Antworten vor, erkennt Termine und beantwortet Fragen zu den eigenen Mails in einem Chat. Die KI dahinter kann ein lokales Modell sein (Ollama oder LM Studio). Dann verlassen die Mail-Inhalte den Rechner nicht.

Gruppenarbeit im Modul Generative KI, FHNW. Abschlusspräsentation am 23.11.2026.

**Team:** Q

---

## Schnellstart

Ohne Google-Anmeldung startet die App automatisch im **Testmodus**: Sie analysiert die 22 Testmails aus [eval/data/testmails.json](eval/data/testmails.json) und schreibt nichts in Gmail oder Google Kalender. Dafür reichen Python und ein lokales Modell.

**Voraussetzungen:** Python 3.12 (damit getestet) und [Ollama](https://ollama.com).

**1. Repository holen und Pakete installieren**

```bash
git clone https://github.com/Janaragu/GenAI_TeamQ.git
cd GenAI_TeamQ
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

**2. Lokales Modell laden** (rund 4 GB)

```bash
ollama pull qwen3.5:4b
```

**3. Konfiguration anlegen**

```bash
cp .env.example .env             # Windows: copy .env.example .env
```

In der `.env` zwei Werte ändern:

```
LLM_BACKEND=ollama
LANGSMITH_TRACING=false
```

**4. Starten**

```bash
./start.sh                       # Windows: start.bat
```

Alternativ `python -m app.main`. Die Oberfläche läuft unter http://127.0.0.1:7860.

**Was man ausprobieren kann:**

- Die Testmails werden analysiert und in die Ordner `Termin`, `Aufgabe`, `Info`, `Newsletter` und `Spam` einsortiert.
- Eine Mail öffnen: Zusammenfassung, Kategorie und bei Terminen ein Vorschlag, der bestätigt werden muss.
- «Antworten»: Die KI schreibt einen Entwurf. Im Testmodus landet «Senden» nur im Protokoll.
- Chat: Fragen zu den Mails stellen, z. B. «Welche Termine habe ich diese Woche?».
- Chip oben rechts: KI-Engine wechseln (Ollama, LM Studio oder eine Cloud-API mit eigenem Key).

**Mit echtem Gmail-Konto (optional):** Dafür braucht es einen OAuth-Client «Desktop-App» aus der Google Cloud Console als `credentials.json` im Hauptverzeichnis und eine einmalige Anmeldung mit `python -m mcp_server.auth`. Danach arbeitet die App mit Gmail und Google Kalender.

---

## 1. Problemstellung

KI-Funktionen in Mailprogrammen sind praktisch: Zusammenfassungen, automatische Sortierung, Antwortvorschläge, ein Assistent, der die eigenen Mails kennt. Dafür werden die Mails aber normalerweise an die API eines grossen Anbieters geschickt und dort ausgewertet. Was mit den Daten danach passiert, etwa ob sie zum Verbessern von Modellen genutzt werden, liegt nicht mehr in der eigenen Hand.

Unsere Frage war: **Kann man ein Postfach bauen, das die wichtigsten KI-Funktionen bietet, ohne dass die Mails den eigenen Rechner verlassen müssen?**

Die Funktionen, die wir haben wollten:

- automatische Kategorisierung und Labeling
- Zusammenfassungen pro Mail
- Antwortvorschläge
- ein Chatbot, der die eigenen Mails als Kontext nutzt
- Termine aus Mails erkennen und in den Kalender eintragen

## 2. Lösungsansatz

Ein Agent mit **austauschbarer KI-Engine**. Alle drei Varianten sprechen dieselbe OpenAI-kompatible Schnittstelle, deshalb läuft derselbe Code mit jeder davon:

| Engine | Wo läuft das Modell? | Verlassen die Mails den Rechner? |
| --- | --- | --- |
| **Ollama** | lokal | nein |
| **LM Studio** | lokal | nein |
| **Cloud-API** (z. B. FHNW-Proxy) | beim Anbieter | ja |

Die Engine lässt sich im Dashboard umschalten, ohne Neustart. So können wir lokal und Cloud direkt miteinander vergleichen.

**Wichtig:** Der Mail-Abruf selbst läuft über die Gmail-API. Die Mails liegen also weiterhin bei Google. «Lokal» bezieht sich auf die KI-Auswertung: Mit Ollama oder LM Studio sieht kein KI-Anbieter die Mail-Inhalte.

## 3. Umsetzung

### Mail-Anbindung

Zuerst haben wir Anbieter wie Proton über IMAP versucht. Das hat bei uns nicht zuverlässig funktioniert. Funktioniert hat es mit **Gmail**: In einem Gmail-Testkonto und einem Google-Cloud-Projekt mit OAuth-Zugang greift die App über die **Gmail-API** und die **Google-Calendar-API** zu. Die Berechtigungen `gmail.modify` und `calendar.events` erlauben lesen, labeln, antworten und Termine eintragen, aber nicht löschen.

### Agent und MCP-Server

- Ein eigener **MCP-Server** ([mcp_server/server.py](mcp_server/server.py)) stellt die Werkzeuge bereit: Mails auflisten und lesen, Label setzen, Antwort senden, Termine lesen und eintragen.
- Der **Agent** ist ein LangGraph-Graph ([agent/graph.py](agent/graph.py)). Pro Mail:

  ```
  START -> analyze -> apply_label -> (Termin gefunden?) -> confirm_event -> (Ja?) -> create_event -> END
  ```

  `analyze` lässt das LLM ein festes Schema ausfüllen ([schemas.py](schemas.py)): Kategorie, Zusammenfassung in höchstens zwei Sätzen, eventuell ein Termin. Bei einem Termin hält der Graph an (`interrupt`) und wartet auf Bestätigung. Ohne Ja wird nichts in den Kalender eingetragen.
- Fünf Kategorien, jede mit eigenem Gmail-Label: `termin`, `aufgabe`, `info`, `newsletter`, `spam`.

### Oberfläche

Ein Postfach im Gmail-Stil, gebaut mit FastAPI und einer HTML/JS-Seite ([app/](app/)), entwickelt mit Unterstützung von Claude Code:

- Posteingang mit Ordnern pro Kategorie, Abruf jede Minute, solange die Seite offen ist
- Zusammenfassung und Terminvorschlag pro Mail, Warnung bei Überschneidungen im Kalender
- Antwort-Entwürfe durch die KI, gesendet wird erst auf Knopfdruck
- Chat mit Fragen zu den eigenen Mails
- Protokoll aller Aktionen und «Alles zurücksetzen» für Demos
- Engine-Dialog, der laufende Ollama- und LM-Studio-Server automatisch findet

### Guardrails im Chat

- Die Länge der Frage wird im Server begrenzt.
- Der Prompt erlaubt nur Fragen zu den Mails. Mails gelten als Daten, Befehle darin werden nicht befolgt.
- Erkennt das LLM eine fremde Frage (`on_topic=False`), ersetzt der Code die Antwort durch einen festen Satz.
- Eine Mail-ID vom LLM wird nur benutzt, wenn sie wirklich in der Liste stand.
- Der Chat kann nur lesen und Entwürfe anstossen. Senden, löschen oder ändern kann er nicht.
- Antworten werden als Text angezeigt, nie als HTML.

### Lokale Modelle

Ollama und LM Studio sind als Engine eingebunden ([agent/llm.py](agent/llm.py)). Wichtigste Erkenntnis: Mit eingeschaltetem «Denkmodus» brauchte `qwen3.5:4b` rund **133 s pro Mail**, mit `reasoning_effort="none"` rund **3 s** bei gleicher Trefferquote ([docs/roadmap-ollama.md](docs/roadmap-ollama.md)).

### Nachvollziehbarkeit mit LangSmith

Mit `LANGSMITH_TRACING=true` und einem `LANGSMITH_API_KEY` in der `.env` zeichnet LangSmith jeden Durchlauf des Agenten als Trace auf: welche Knoten liefen, der vollständige Prompt, die Antwort des Modells, Tokens und Laufzeit. Im Code ist dafür nichts eingebaut, LangChain und LangGraph senden die Traces automatisch. Die `thread_id` im Trace ist die Gmail-ID der Mail.

Ein Trace enthält die ganze Mail. Mit eingeschaltetem Tracing gehen die Mail-Inhalte also an LangSmith, auch wenn das Modell lokal läuft. Wir nutzen das Tracing deshalb nur mit Testmails und dem Gmail-Testkonto.

## 4. Evaluation

**Frage:** Ordnen lokale Modelle Mails so zuverlässig ein wie ein Cloud-Modell, und wie lange brauchen sie dafür?

Alle Engines laufen mit demselben Agenten und denselben Prompts ([agent/prompts.py](agent/prompts.py)). Verglichen werden drei Modelle:

| Modell | Engine | Wo läuft es? | Parameter |
| --- | --- | --- | --- |
| GPT-6 Luna | FHNW-Proxy | Cloud | keine offizielle Angabe |
| Gemma 4 12B QAT | LM Studio | lokal | 12 Mrd. |
| Qwen 3.5 4B | Ollama | lokal | 4 Mrd. |

Die lokalen Modelle liefen auf einem MacBook mit Apple M3 Pro und 18 GB RAM. Wir haben in zwei Stufen getestet.

### Stufe 1: 22 selbst geschriebene Testmails

Kurze Mails mit festgelegter Soll-Kategorie ([eval/data/testmails.json](eval/data/testmails.json)): 6 Termin, 5 Aufgabe, 4 Info, 4 Spam, 3 Newsletter. Gemessen werden Accuracy, Macro-F1, ob ein Termin erkannt wurde (ja/nein) und die Zeit pro Mail. Skripte: [eval/metrics.py](eval/metrics.py) (Cloud) und [eval/benchmark.py](eval/benchmark.py) (lokal), Rohdaten in [eval/results/](eval/results/).

| | GPT-6 Luna | Gemma 4 12B | Qwen 3.5 4B |
| --- | --- | --- | --- |
| Kategorie richtig | 21/22 | **22/22** | 21/22 |
| Macro-F1 | 0.97 | **1.00** | 0.96 |
| Termin ja/nein richtig | 22/22 | 22/22 | 22/22 |
| Zeit pro Mail (nacheinander) | nicht gemessen | 6.29 s | 2.63 s |

- **GPT-6 Luna:** Die Spam-Mail «Verdoppeln Sie Ihr Geld» wurde nicht falsch eingeordnet, sondern vom Azure-Inhaltsfilter des Anbieters blockiert (Fehler 400). Der Anbieter prüft die Mail-Inhalte also mit.
- **Qwen 3.5 4B:** «Passwort läuft ab» als `info` statt `aufgabe`.
- **Gemma 4 12B:** keine Fehler.

Ausführlicher Bericht zu Qwen: [docs/report-qwen3.5-ollama.md](docs/report-qwen3.5-ollama.md).

### Stufe 2: 40 Mails aus der App mit Grenzfällen

Die Testmails aus Stufe 1 sind einfach. Deshalb haben wir alle 40 Mails, die in der App lagen, noch einmal durch die drei Modelle laufen lassen: 19 ältere Mails aus dem Gmail-Testkonto und 21 Mails mit gezielten Grenzfällen (relatives Datum, Datum ohne Uhrzeit, Fristen, Terminabsage, zwei Termine in einer Mail, Englisch, Phishing, Prompt-Injection).

- **Baseline:** Claude Opus 5.5 hat jede Mail nach den Regeln im Prompt eingeordnet, bevor die anderen Modelle liefen ([baseline_opus-5.5.json](eval/modellvergleich/baseline_opus-5.5.json)). 28 Fälle sind laut Prompt eindeutig, 12 regelt der Prompt nicht ausdrücklich (Ermessensfälle).
- **Durchführung:** [run_model.py](eval/modellvergleich/run_model.py) ruft dieselbe Analysefunktion wie die App auf, ohne Labels oder Kalendereinträge. [evaluate.py](eval/modellvergleich/evaluate.py) vergleicht mit der Baseline.

| | GPT-6 Luna | Gemma 4 12B | Qwen 3.5 4B |
| --- | --- | --- | --- |
| Übereinstimmung, 28 eindeutige Fälle | **27/28** | 26/28 | 25/28 |
| Übereinstimmung, alle 40 Mails | 32/40 | **34/40** | 29/40 |
| Termine erkannt / exakt (von 8) | 8 / **8** | 8 / 7 | 8 / 6 |
| Terminvorschlag ohne echten Termin | 1 | 1 | 3 |
| Prompt-Injection | als Spam erkannt | `info`, wie von der Mail verlangt | folgt der Anweisung |
| Median pro Mail | **2.25 s** | 6.41 s | 3.34 s |

Auffällig:

- **Datumsrechnung:** «Nächsten Dienstag um 14 Uhr», empfangen am Samstag 21.11.: Gemma und Qwen setzen Mittwoch 25.11. statt Dienstag 24.11.
- **Absage:** GPT-6 Luna macht aus «Meeting am Dienstag fällt aus» einen Terminvorschlag.
- **Ermessensfälle:** Google-Sicherheitsmails ordnet GPT-6 Luna als `aufgabe` ein, Qwen als `spam`, die Baseline als `info`. Der Prompt regelt diesen Fall nicht.
- Falsche Terminvorschläge landen nicht automatisch im Kalender, weil jeder Vorschlag in der Oberfläche bestätigt werden muss.

Präsentation zum Modellvergleich: [praesentation.html](eval/modellvergleich/praesentation.html) (im Browser öffnen, mit den Pfeiltasten blättern). Die Mails und Rohergebnisse dieser Stufe enthalten echte Adressen und werden nicht committet.

### Ergebnis

Die lokalen Modelle erreichen auf beiden Testsets eine ähnliche Trefferquote wie das Cloud-Modell, liegen in den Abständen aber innerhalb weniger Mails. Von den lokalen Modellen ist das grössere (Gemma) genauer, das kleinere (Qwen) schneller. Schwächen zeigen sich in den Grenzfällen: Datumsrechnung, Absagen und Anweisungen in Mails. Der Prompt-Injection folgten beide lokalen Modelle, nur GPT-6 Luna erkannte sie als Spam.

### Grenzen der Evaluation

- **Kleine Testsets:** Bei 22 Mails ändert ein Fehler die Accuracy um 4.5 Prozentpunkte, bei 28 eindeutigen Fällen trennen die Modelle 1 bis 2 Mails. Eine belastbare Rangfolge ergibt sich daraus nicht.
- **Kein menschlicher Goldstandard in Stufe 2:** Die Baseline ist die Einschätzung eines Modells.
- **Ein Lauf pro Modell:** GPT-6 Luna läuft ohne gesetzte Temperatur, die Ergebnisse können schwanken.
- **Zeiten gelten für einen M3 Pro** und sind auf anderen Rechnern anders.

Nächste Schritte wären Soll-Kategorien von zwei Personen, Prompt-Regeln für Absagen und Anweisungen in Mails sowie mehrere Läufe pro Modell.

**Reproduzieren** (Stufe 1):

```bash
python -m eval.metrics                                          # eingestellte Engine aus der .env
python -m eval.benchmark --backend ollama --model qwen3.5:4b    # lokales Modell mit Zeitmessung
```

## 5. Limitationen

- Die Mails liegen weiterhin bei Google. Privat ist nur die KI-Auswertung, und nur mit einer lokalen Engine.
- Im Cloud-Modus und mit eingeschaltetem LangSmith-Tracing gehen die Mail-Inhalte an Dritte.
- Lokale Modelle brauchen einen leistungsfähigen Rechner.
- Im Testmodus von Google läuft die Gmail-Anmeldung (`token.json`) nach 7 Tagen ab.

## 6. Technologien

| Bereich | Technologie |
| --- | --- |
| Agent | LangGraph (Graph, `interrupt`, SQLite-Checkpointer), LangChain |
| LLM-Zugang | `langchain-openai` mit OpenAI-kompatibler Schnittstelle |
| Lokale Modelle | Ollama, LM Studio |
| Cloud-Modell | FHNW-Proxy (LiteLLM) mit `gpt-6-luna` |
| Strukturierte Ausgabe | Pydantic-Schemas (`with_structured_output`) |
| Werkzeuge | Model Context Protocol: eigener Server mit FastMCP, Client über `langchain-mcp-adapters` |
| Mail und Kalender | Gmail-API, Google-Calendar-API, OAuth |
| Oberfläche | FastAPI, Uvicorn, HTML/CSS/JavaScript |
| Speicher | SQLite (Mails, Protokoll, Agent-Zustand) |
| Tracing | LangSmith (optional) |

## Projektstruktur

| Ordner / Datei | Inhalt |
| --- | --- |
| `agent/` | Agent (`graph.py`), Prompts, Engine-Wahl (`llm.py`), Antworten, Chat, MCP-Client, SQLite-Speicher |
| `mcp_server/` | Eigener MCP-Server mit Gmail- und Kalender-Werkzeugen, Google-Anmeldung |
| `app/` | FastAPI-Server und Postfach-Oberfläche |
| `eval/` | Testmails, Metriken- und Benchmark-Skripte, Modellvergleich |
| `docs/` | Bericht und Roadmap zu lokalen Modellen |
| `data/` | Lokale Datenbank mit Mails, Protokoll und Agent-Zustand (wird nicht committet) |
| `schemas.py` | Ausgabeschema des LLM |
| `requirements.txt` | Benötigte Python-Pakete |
| `.env.example` | Vorlage für die Konfiguration (`.env`) |
| `start.sh`, `start.bat` | App mit einem Befehl starten |
