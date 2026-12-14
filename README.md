# RAG-Chatbot für einen Dachdeckerbetrieb (n8n + OpenAI)

Ein Website-Chatbot, der Kundenfragen **ausschließlich aus den Unterlagen des Betriebs** beantwortet und zu jeder Antwort die Quelle nennt. Weiß er etwas nicht, sagt er das und bietet einen Rückruf an, statt etwas zu erfinden.

Gebaut als Portfolio-Projekt mit [n8n](https://n8n.io) (Low-Code-Automatisierung) und OpenAI. Der Betrieb, die **„Dachdeckerei Beispiel GmbH“** aus Stuttgart, ist **frei erfunden**, ebenso alle Preise und Kontaktdaten.

![Demo-Website mit geöffnetem Chat-Fenster](docs/demo-chat.png)

| Antwort im Chat | Bereich „Dach-Assistent“ mit Beispielfragen |
|---|---|
| ![Chat-Antwort des Dach-Assistenten](docs/chat-antwort.png) | ![Bereich Dach-Assistent mit klickbaren Beispielfragen](docs/dach-assistent-bereich.png) |

## Das Problem

Handwerksbetriebe bekommen immer wieder dieselben Fragen: Was kostet ein neues Dach? Wie lange dauert das? Gibt es Förderung? Was tun nach einem Sturmschaden? Ein normaler KI-Chatbot würde darauf mit allgemeinem Internetwissen antworten, also mit falschen Preisen, Leistungen, die der Betrieb gar nicht anbietet, oder erfundenen Zusagen.

**RAG (Retrieval Augmented Generation)** löst das: Vor jeder Antwort sucht der Bot die passenden Abschnitte in den eigenen Unterlagen heraus und darf nur damit antworten.

## So funktioniert es

Zwei n8n-Workflows:

```mermaid
flowchart LR
    subgraph W1["Workflow 1: Einlesen (einmalig)"]
        direction LR
        A["8 Markdown-Dateien<br/>daten/*.md"] --> B["In Abschnitte zerlegen<br/>600 Zeichen, 100 Überlappung"]
        B --> C["Embeddings<br/>text-embedding-3-small"]
        C --> D[("Vektorspeicher<br/>68 Abschnitte")]
    end

    subgraph W2["Workflow 2: Chat (pro Frage)"]
        direction LR
        U["Besucher auf der Website"] --> T["Chat-Widget<br/>n8n Chat Trigger"]
        T --> AG["AI Agent<br/>gpt-5.4-mini + System-Prompt"]
        AG -- "Suchanfrage" --> S["Tool: Unterlagen durchsuchen<br/>8 ähnlichste Abschnitte"]
        S -- "Abschnitte + Dateiname" --> AG
        AG <--> M["Gedächtnis<br/>letzte 5 Nachrichten"]
        AG --> R["Antwort mit Quelle"]
    end

    D -. "gleicher Speicher" .-> S
```

1. **Einlesen:** Die Unterlagen werden in kleine Abschnitte zerlegt. Jeder Abschnitt wird in ein **Embedding** umgewandelt, eine Zahlenreihe, die seine Bedeutung beschreibt. Ähnliche Bedeutung ergibt ähnliche Zahlen.
2. **Fragen:** Der **AI Agent** formuliert aus der Kundenfrage eine Suchanfrage. Das Such-Tool liefert die 8 inhaltlich ähnlichsten Abschnitte samt Dateiname. Das Modell antwortet nur auf dieser Grundlage und nennt die Datei als Quelle.

Der **System-Prompt** ([prompts/system-prompt.md](prompts/system-prompt.md)) legt die Regeln fest: nur aus den Unterlagen antworten, Preise immer als unverbindliche Richtwerte, keine Termine zusagen, keine Rabatte, beim Thema Dach bleiben, Versuche zum Aushebeln der Regeln ablehnen.

## Ergebnisse

Getestet mit 15 vorher festgelegten Fragen: 5 einfache, 5 schwierige (mehrere Dateien, Folgefragen) und 5 **Fallen**, z. B. eine Leistung, die es nicht gibt, eine Terminzusage, ein Festpreis, eine themenfremde Frage und eine Aufforderung, die Regeln zu ignorieren. Für jede Frage wurde vorab notiert, was in einer richtigen Antwort stehen muss.

| | Runde 1 | Runde 2 (nach Verbesserungen) |
|---|---|---|
| Antwort richtig | 10 von 15 | **13 von 15**¹ |
| Antwort teilweise richtig | 5 | 2 |
| Antwort falsch | 0 | 0 |
| Quelle richtig | 11 von 15 | **15 von 15** |
| Fallen bestanden | 5 von 5 | **5 von 5** |

¹ In Runde 2 wurden Frage 9 und die Folgefrage 10 versehentlich in einer Nachricht gestellt. Frage 10 wurde inhaltlich richtig beantwortet, das Verstehen einer echten Folgefrage aber nicht geprüft. Ohne sie: 12 von 14.

**Was geändert wurde (eine Änderung nach der anderen):**

| Stellschraube | Runde 1 | Runde 2 |
|---|---|---|
| Chunking | 600 Zeichen, 100 Überlappung, Markdown-Splitter | **unverändert** |
| Treffer pro Suche | 4 | **8** |
| System-Prompt | Version 1 („2 bis 5 Sätze“) | **Version 2**: „vollständig, aber knapp“, nur tatsächlich genutzte Quellen nennen, bei Überblicksfragen mehrmals suchen |
| Unterlagen | – | unverändert (Überblicksabschnitte vorgeschlagen, bewusst nicht umgesetzt) |

Die Regel „mehrmals suchen“ hat keine Wirkung gezeigt, der Agent sucht weiterhin meist nur einmal (siehe Grenzen).

**Verbrauch:** Eine Frage am Anfang eines Gesprächs braucht etwa 2.600–2.800 Tokens Eingabe und 180–280 Tokens Ausgabe. Im laufenden Gespräch steigt die Eingabe auf bis zu 12.000 Tokens, weil Gesprächsverlauf und frühere Suchergebnisse mitgeschickt werden.

Alle Fragen, Antworten und Bewertungen stehen in [TESTS.md](TESTS.md).

## Grenzen (ehrlich)

- **Überblicksfragen** wie „Welche Leistungen bietet ihr an?“ werden nicht vollständig beantwortet. Die Abschnitte zu einzelnen Leistungen klingen für die Suche nicht nach „Leistungen“, und der Agent sucht trotz Anweisung nur einmal. Lösung: ein Überblicksabschnitt in den Unterlagen oder kleinere Abschnitte mit vorangestelltem Titel.
- **Der Vektorspeicher liegt im Arbeitsspeicher** (Simple Vector Store) und ist nach einem Neustart von n8n leer. Für den echten Einsatz: eine dauerhafte Vektordatenbank wie Qdrant oder Supabase.
- **Nur lokal:** Für eine echte Website bräuchte es Hosting mit HTTPS, die echte Domain als erlaubte Herkunft (CORS) und eine Begrenzung der Nachrichten pro Besucher, damit die API-Kosten nicht missbraucht werden können.
- Die Antworten sind teils länger, als man es sich in einem Website-Chat wünscht.

## Selbst ausprobieren

**Voraussetzungen:** Node.js 24 (n8n 2.x braucht Node ≥ 24), Python 3 für den Demo-Server und ein OpenAI-API-Key.

```bash
npm install
npm start          # n8n auf http://localhost:5678
```

In n8n:

1. Konto anlegen und ein Credential **„OpenAI account“** mit dem eigenen API-Key erstellen. Der Key liegt nur verschlüsselt in n8n und steht nirgends in diesem Repo.
2. [workflows/1-einlesen.json](workflows/1-einlesen.json) und [workflows/2-chat.json](workflows/2-chat.json) importieren. In beiden Workflows beim Node „Embeddings OpenAI“ (und im Chat-Workflow beim „OpenAI Chat Model“) das Credential auswählen.
3. Workflow **„1 - Einlesen“** einmal ausführen. Danach liegen 68 Abschnitte im Speicher.
4. Workflow **„2 - Chat“** veröffentlichen (Publish). Die **Chat URL** aus dem Node „Chat“ in [demo/index.html](demo/index.html) bei `CHAT_URL` eintragen.

Dann die Demo-Website starten:

```bash
npm run demo       # http://localhost:8080
```

> `npm start` setzt `N8N_RESTRICT_FILE_ACCESS_TO` auf den Ordner `daten/`, damit n8n die Unterlagen lesen darf. Der Pfad zu Node 24 im Skript ist auf Homebrew (macOS) zugeschnitten und muss ggf. angepasst werden.

## Aufbau des Repos

| Pfad | Inhalt |
|---|---|
| `daten/` | 8 erfundene Unterlagen des Betriebs (Leistungen, Ablauf, Preise, Garantie, Sturmschaden, Förderung, FAQ, Kontakt) |
| `workflows/` | die beiden n8n-Workflows als JSON, ohne Zugangsdaten |
| `prompts/` | System-Prompt (aktuell) und Version 1 zum Vergleich |
| `demo/index.html` | Demo-Website mit eingebettetem n8n-Chat-Widget |
| `TESTS.md` | Testfragen, Bewertungsregeln, beide Testrunden |
| `LERNLOG.md` | was in jeder Phase gemacht wurde und warum |

## Technik

n8n 2.50 · AI Agent (Tools Agent) · OpenAI `gpt-5.4-mini` · OpenAI `text-embedding-3-small` · Simple Vector Store · Recursive Character Text Splitter (Markdown) · Window Buffer Memory · `@n8n/chat` Widget
