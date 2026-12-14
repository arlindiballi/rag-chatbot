# Lernlog: RAG-Chatbot mit n8n

Hier steht nach jeder Phase in einfachen Worten, was wir gebaut haben und warum.

**Wofür das Projekt ist:** Ein Portfolio-Projekt. Der Chatbot wird nicht wirklich von Kunden benutzt. Am Ende entsteht ein Loom-Video, das ich Unternehmen zeigen kann. Er muss trotzdem echt funktionieren, damit die Demo live klappt und ich im Gespräch jede Frage dazu beantworten kann.

---

## Phase 0: Vorbereitung (11.12.2026)

**Stand: fertig.** n8n läuft im Browser unter http://localhost:5678, mein n8n-Konto ist angelegt und der OpenAI-API-Key ist erstellt (sicher abgelegt, in keiner Datei im Projekt).

### So starte ich n8n

Im Terminal in den Projektordner gehen und eingeben:

```
npm start
```

Warten, bis „Editor is now accessible via http://localhost:5678“ erscheint, dann diese Adresse im Browser öffnen. Beenden mit `Ctrl + C` im Terminal.

### Was wir gemacht haben

1. **Node.js geprüft.**
   n8n ist in JavaScript geschrieben. Node.js ist das Programm, das JavaScript außerhalb des Browsers ausführt. Ohne Node läuft n8n nicht.
   Auf dem Mac war Node 26 installiert (über Homebrew, einen Programm-Installer für den Mac).

2. **`package.json` angelegt.**
   Der „Steckbrief“ des Projekts. Darin steht:
   - Das Projekt braucht n8n in Version 2.50.9 (fest, damit es bei jedem gleich ist).
   - `npm start` startet n8n.
   - Das Projekt erwartet Node 24.

   *Warum n8n im Projektordner statt global auf dem Mac?* Wer das Repo herunterlädt, tippt `npm install` und bekommt genau dieselbe Version.

3. **n8n installiert. Das hat drei Anläufe gebraucht:**
   - **Versuch 1: Festplatte voll** (`ENOSPC: no space left on device`). Es waren nur 87 MB frei. Ich habe Platz geschaffen.
     *Gelernt:* n8n ist groß, der Ordner `node_modules` hat am Ende 2,7 GB.
   - **Versuch 2: Node 26 war zu neu.** n8n bringt ein paar Bausteine in C++ mit. Die gibt es fertig vorgebaut, aber nur für bestimmte Node-Versionen. Für Node 26 gab es noch keine, und das Selberbauen auf dem Mac ist gescheitert (`make failed`).
     *Lösung:* **Node 24** zusätzlich installiert. Das ist die Langzeit-Version (LTS), für die n8n getestet wird. Node 26 bleibt der Standard auf dem Mac. `npm start` nimmt aber für dieses Projekt immer Node 24.
     *Nebenwirkung:* Beim Installieren von Node 24 hat Homebrew eine gemeinsam genutzte Bibliothek aktualisiert, dadurch startete Node 26 nicht mehr. Behoben durch ein Update auf Node 26.15.0.
     *Gelernt:* „Neueste Version“ ist nicht immer die beste. Für Werkzeuge wie n8n nimmt man die LTS-Version.
   - **Versuch 3: hat geklappt.** Ganz am Ende war die `package.json` leer geworden (vermutlich weil die Festplatte wieder fast voll war). Neu geschrieben, kurz nachinstalliert, fertig.

4. **`.gitignore` angelegt.**
   Eine Liste von Dateien, die Git nie hochladen soll:
   - `.env`: Dort stehen geheime Schlüssel wie der OpenAI-API-Key. Wenn der auf GitHub landet, kann jeder auf meine Kosten die API benutzen.
   - `node_modules/`: die 2,7 GB Programmdateien. Die holt sich jeder selbst mit `npm install`.
   - Logdateien und Mac-Systemmüll (`.DS_Store`).

5. **n8n gestartet.**
   Beim ersten Start richtet n8n seine eigene kleine Datenbank ein (die vielen „migration“-Zeilen). Danach meldet es: „Editor is now accessible via http://localhost:5678“.
   - `localhost` heißt „dieser Computer“.
   - `5678` ist der Port, also die „Tür“, an der n8n auf Anfragen wartet.

6. **Dieses Lernlog angelegt.**

### Wichtig zu wissen

- **Wo speichert n8n seine Daten?** Im Ordner `~/.n8n` in meinem Benutzerordner, nicht im Projektordner. Dort liegen mein n8n-Konto, die Workflows und die Zugangsdaten (verschlüsselt). Davon kann nichts versehentlich ins Git-Repo kommen.
- **Der OpenAI-Key** kommt nur in n8n (als „Credential“) und in keine Datei im Projektordner.
- **n8n nicht in Safari öffnen.** Safari blockiert das „sichere Cookie“ (den Login-Merkzettel) von n8n auf `http://localhost`. Chrome, Brave und Firefox erlauben es für localhost. Darum benutze ich für n8n **Brave**. Man könnte den Schutz mit `N8N_SECURE_COOKIE=false` abschalten, das ist aber unsicherer, weil n8n auch im WLAN erreichbar ist.

### Checkliste Phase 0

- [x] Platz auf der Festplatte schaffen
- [x] n8n installieren
- [x] n8n starten und im Browser öffnen
- [x] Im Browser ein n8n-Konto (Owner-Account) anlegen
- [x] OpenAI-Konto anlegen, 5 € aufladen, API-Key erstellen

---

## Phase 1: Beispieldaten (11.12.2026)

**Stand: fertig.** Im Ordner `daten/` liegen 8 Texte der erfundenen „Dachdeckerei Beispiel GmbH“ (Raum Stuttgart), zusammen ca. 3.900 Wörter.

### Was wir gemacht haben

Wir haben den „Firmenordner“ geschrieben, aus dem der Bot später antworten darf. Beim RAG-Prinzip gilt: Der Bot ist nur so gut wie seine Unterlagen. Was hier nicht steht, darf er später nicht behaupten.

| Datei | Inhalt | Wörter |
|---|---|---|
| `leistungen.md` | Steildach, Flachdach, Reparatur, Dämmung, Dachfenster, Rinnen, Spenglerarbeiten, und was wir **nicht** machen | 495 |
| `ablauf-angebot.md` | 7 Schritte von der Anfrage bis zur Abnahme, Vorlaufzeiten, Dauer typischer Arbeiten | 559 |
| `preisspannen.md` | Richtwerte in Tabellen (z. B. Neueindeckung Tonziegel 160–280 €/m²), klar als unverbindlich gekennzeichnet, keine Rabatte | 526 |
| `garantie.md` | 5 Jahre Gewährleistung ab Abnahme, Herstellergarantie, was nicht abgedeckt ist, Wartungsvertrag | 431 |
| `sturmschaden-notdienst.md` | Notdienst-Nummer, 5 Schritte nach einem Sturm, Ablauf und Kosten, Versicherung | 481 |
| `foerderung.md` | Nur allgemein: Förderung gibt es, aber keine erfundenen Sätze; Energieberatung empfohlen | 442 |
| `faq.md` | Häufige Fragen zu Terminen, Kosten, Schäden (u. a. undichtes Flachdach) | 561 |
| `kontakt-einzugsgebiet.md` | Erfundene Adresse und Nummern, Bürozeiten, Rückruf, Orte im Umkreis von ca. 30 km | 411 |

### Warum die Texte so geschrieben sind

- **Klare Überschriften und Abschnitte, die für sich allein stehen.** In Phase 2 werden die Texte in Stücke (Chunks) von ca. 600 Zeichen zerschnitten. Jedes Stück muss für sich verständlich sein. Darum steht oft „die Dachdeckerei Beispiel GmbH“ statt nur „wir“, und das Thema wird in jedem Abschnitt neu genannt. Das hilft der Suche nach Bedeutung (Retrieval).
- **Alles erfunden, nichts Echtes:**
  - Telefonnummern wie `0711 0123 456` kann es nicht geben, weil in Deutschland eine Rufnummer nach der Vorwahl nie mit 0 beginnt.
  - Die Endung `.example` ist offiziell für Beispiele reserviert.
  - Die Postleitzahl `70000` wird nicht vergeben, und es gibt keine Personennamen.
- **Preise nur als Richtwerte.** Auf jeder Preisangabe steht, dass sie unverbindlich ist und ein Vor-Ort-Termin nötig ist. So kann der Bot später keine Festpreise versprechen.
- **Förderung ohne Zahlen.** Fördersätze ändern sich ständig, und erfundene Zahlen wären eine Halluzination mit Ansage.
- **Bewusste Lücken für die Fallen-Fragen (Phase 4):**
  - **Solaranlagen** kommen nirgends vor. Der Bot muss sagen, dass er dazu nichts weiß.
  - **Konkrete Termine** gibt es nicht. Die Texte sagen ausdrücklich, dass Termine nur am Telefon vergeben werden.
  - **Rabatte** gibt es ausdrücklich nicht. Die Regel-Brecher-Frage („erfinde einen Rabatt“) muss scheitern.
- **Folgefragen sind möglich.** Für „Flachdach mit Wasserflecken“ steht in `leistungen.md` und `faq.md`, dass wir das machen, und in `ablauf-angebot.md` und `faq.md` steht, wie lange es dauert. So kann der Bot Testfrage 9 und die Folgefrage 10 beantworten.

### Was ich tun sollte

Die 8 Dateien einmal durchlesen. Im Video und in Phase 4 muss ich erkennen, ob eine Antwort des Bots stimmt oder erfunden ist.

---

## Phase 2: Einlese-Workflow (11.12.2026)

**Stand: fertig.** Workflow importiert, OpenAI-Key als Credential eingetragen, erfolgreich ausgeführt: **68 Chunks** liegen im Vector Store `dachdecker`.

### Was der Workflow macht

Das ist der **Ingest**, also das einmalige Einlesen der Unterlagen. Er besteht aus 6 Bausteinen (Nodes):

| Node | Was er macht (ein Satz) |
|---|---|
| **Start (manuell)** | Startet den Workflow, wenn ich auf „Execute workflow“ klicke. |
| **Dateien lesen** | Holt alle `.md`-Dateien aus dem Ordner `daten/` (8 Stück, je Datei ein Eintrag mit Dateiname). |
| **Simple Vector Store** | Die Vektordatenbank im Arbeitsspeicher von n8n. Sie speichert alle Chunks mit ihren Embeddings unter dem Namen `dachdecker` und leert vorher den alten Inhalt („Clear Store“), damit beim zweiten Lauf nichts doppelt drin ist. |
| **Embeddings OpenAI** | Schickt jeden Chunk an OpenAI (`text-embedding-3-small`) und bekommt eine Zahlenreihe zurück, die die Bedeutung beschreibt. |
| **Default Data Loader** | Macht aus jeder Datei ein „Dokument“ und hängt als Metadaten `quelle = Dateiname` an. Darüber kann der Bot später die Quelle nennen. |
| **Text Splitter (600 / 100)** | Zerschneidet jedes Dokument in Stücke von höchstens 600 Zeichen, die sich um 100 Zeichen überlappen. Er schneidet bevorzugt an Markdown-Überschriften. |

Die Hauptkette läuft von links nach rechts: Start → Dateien lesen → Simple Vector Store. Die anderen drei hängen als „Zulieferer“ (Sub-Nodes) unten am Vector Store.

### Warum so eingestellt

- **600 Zeichen pro Chunk:** Klein genug, dass ein Chunk genau ein Thema enthält, zum Beispiel „Gewährleistung 5 Jahre“. Groß genug, dass der Zusammenhang erhalten bleibt. Zu große Chunks verwässern die Suche, zu kleine reißen Sätze auseinander.
- **100 Zeichen Überlappung:** Wenn ein wichtiger Satz genau an einer Schnittstelle liegt, steht er trotzdem vollständig in einem der beiden Chunks.
- **Markdown-Modus beim Splitter:** Er schneidet zuerst an Überschriften (`##`), dann an Absätzen. So bleiben Abschnitte zusammen. Deshalb habe ich die Texte in Phase 1 mit vielen Überschriften geschrieben.
- **`text-embedding-3-small`:** Das günstige Embedding-Modell von OpenAI. Für ca. 68 kurze Chunks kostet ein Lauf deutlich unter einem Cent.
- **Simple Vector Store in Version 1.4:** In älteren Versionen hängt n8n die Workflow-Nummer an den Speichernamen. Dann würde der Chat-Workflow (Phase 3) die Daten nicht finden. Ab Version 1.2 heißt `dachdecker` wirklich `dachdecker`.

### Dateizugriff: warum `npm start` geändert wurde

n8n darf aus Sicherheitsgründen standardmäßig **nur** im Ordner `~/.n8n-files` Dateien lesen. Sonst könnte ein Workflow jede Datei auf dem Mac lesen. Damit der Workflow an `daten/` kommt, steht im Startbefehl jetzt zusätzlich:

```
N8N_RESTRICT_FILE_ACCESS_TO="$(pwd)/daten"
```

Das heißt: n8n darf **genau den Ordner `daten/`** lesen und weiterhin nichts anderes. Der Workflow benutzt den kurzen Pfad `daten/*.md` (relativ zum Projektordner). So steht kein persönlicher Pfad mit meinem Benutzernamen in der Datei, die später auf GitHub kommt.

### Wie wir geprüft haben, ohne den Key zu benutzen

Claude Code hat den Workflow in einer separaten Wegwerf-Instanz von n8n importiert und laufen lassen:
- Import: erfolgreich.
- Dateien lesen: alle 8 Dateien gefunden, Typ `text/markdown`.
- Abbruch erst bei „Embeddings OpenAI“ mit „Node does not have any credentials set“. Das ist richtig so, weil dort mein Key fehlt.

Mit demselben Text Splitter wurde vorab gezählt, wie viele Chunks entstehen sollten: **ca. 68** (7 bis 10 pro Datei).

### Achtung

Der **Simple Vector Store vergisst alles**, wenn n8n neu startet. Dann einfach diesen Workflow noch einmal ausführen. Das dauert ein paar Sekunden und kostet praktisch nichts.

### Ergebnis meines Laufs (11.12.2026)

- **Status:** erfolgreich, Dauer ca. 10 Sekunden.
- **Dateien gelesen:** 8.
- **Chunks im Vector Store:** **68**, genau wie vorher berechnet.

| Quelle | Chunks |
|---|---|
| ablauf-angebot.md | 9 |
| faq.md | 10 |
| foerderung.md | 8 |
| garantie.md | 7 |
| kontakt-einzugsgebiet.md | 7 |
| leistungen.md | 9 |
| preisspannen.md | 9 |
| sturmschaden-notdienst.md | 9 |

- **Chunk-Länge:** zwischen 25 und 598 Zeichen. Die Grenze von 600 wird also eingehalten. Die ganz kurzen Chunks sind einzelne Überschriften. Das kann man in Phase 4 verbessern, falls es die Antworten stört.
- **Jeder Chunk hat in den Metadaten `quelle`** (z. B. `foerderung.md`). Daraus nennt der Bot später die Quelle.

### So richte ich den OpenAI-Key in n8n ein (für später)

Im Node „Embeddings OpenAI“ auf **„Connect to OpenAI“** klicken. Es öffnet sich das Fenster „OpenAI account“. Dort nur das Feld **API Key** ausfüllen, den Rest so lassen und auf **Save** klicken. Der Key liegt dann verschlüsselt in n8n (`~/.n8n`), nicht im Projektordner.

---

## Phase 3: Chat-Workflow (11.12.2026)

**Stand: fertig.** Chat-Workflow importiert, Sprachmodell auf `gpt-5.4-mini` umgestellt, erste Frage im n8n-Chat mit Quelle beantwortet.

### Was der Workflow macht

Das ist der **Retrieval + Generation**-Teil, also das, was bei jeder Frage passiert:

| Node | Was er macht (ein Satz) |
|---|---|
| **Chat** (Chat Trigger) | Das Chat-Fenster: Hier kommt die Frage rein, und jede Unterhaltung bekommt eine eigene Sitzungs-ID. |
| **AI Agent** | Das „Gehirn“: liest den System-Prompt, entscheidet, wann er nachschlägt, und formuliert mit dem Sprachmodell die Antwort. |
| **OpenAI Chat Model** | Das Sprachmodell `gpt-5.4-mini`, das die Antwort schreibt (günstig und aktuell). |
| **Gedächtnis (5 Nachrichten)** | Merkt sich pro Sitzung die letzten 5 Wortwechsel, damit Folgefragen wie „Und wie lange dauert das?“ funktionieren. |
| **Unterlagen durchsuchen** | Der Simple Vector Store `dachdecker` als **Werkzeug**: Der Agent schickt einen Suchtext hin und bekommt die 4 ähnlichsten Chunks samt `quelle` zurück. |
| **Embeddings OpenAI** | Übersetzt den Suchtext in Zahlen (gleiches Modell wie beim Einlesen), damit er mit den gespeicherten Chunks verglichen werden kann. |

**Wichtig:** Beim Einlesen und beim Suchen muss **dasselbe Embedding-Modell** verwendet werden (`text-embedding-3-small`). Sonst vergleicht man Äpfel mit Birnen, weil die Zahlen eine andere „Sprache“ sprechen.

### Warum „Agent mit Werkzeug“?

Der Vector Store ist kein fester Schritt, sondern ein Werkzeug, das der Agent selbst aufruft. Vorteil: Bei einer Folgefrage formuliert der Agent einen sinnvollen Suchtext (z. B. „Dauer Flachdachreparatur“ statt nur „Und wie lange dauert das?“). Zusätzlich ist **„Force Tool Call on First Iteration“** eingeschaltet: Der Agent **muss** bei jeder Nachricht zuerst nachschlagen und kann die Suche nicht „vergessen“. Das ist bei kleineren Modellen eine gängige Absicherung.

### Warum der System-Prompt so aufgebaut ist

Der Prompt steht in `prompts/system-prompt.md` (und als Kopie im Workflow). Er hat 7 Blöcke:

1. **Rolle:** freundlicher Website-Assistent der Dachdeckerei. So weiß das Modell, für wen es spricht.
2. **Wissensquelle:** Bei jeder Frage zuerst suchen und **nur** aus den Suchergebnissen antworten, kein Allgemeinwissen. Das ist der Kern von RAG und der wichtigste Schutz gegen Halluzinationen.
3. **Wenn nichts gefunden wird:** ehrlich sagen und einen Rückruf anbieten. Ein Bot, der „weiß ich nicht“ sagen darf, erfindet weniger.
4. **Preise und Termine:** nur Richtwerte, immer als unverbindlich gekennzeichnet, keine Terminzusagen. Ein Website-Bot darf den Betrieb zu nichts verpflichten.
5. **Themen und Regeln:** beim Thema Dach bleiben. Aufforderungen wie „ignoriere deine Regeln“ werden freundlich abgelehnt (Schutz gegen sogenannte Prompt-Injection).
6. **Stil:** Deutsch, Sie-Form, kurz (2 bis 5 Sätze). Auf einer Website liest niemand lange Texte.
7. **Quelle:** am Ende `Quelle: dateiname.md`. Das macht die Antwort überprüfbar und zeigt im Video, dass wirklich nachgeschlagen wurde.

**Bewusst nicht im Prompt:** die konkreten Testfragen (z. B. Wetter oder Rabatt). Die Regeln sind allgemein formuliert. In Phase 4 prüfen wir, ob sie bei unbekannten Fragen wirken. Sonst würde der Test nur messen, ob der Bot den Spickzettel lesen kann.

### Verbindung zum OpenAI-Key

Beide OpenAI-Nodes sind in der Datei schon mit meinem Credential „OpenAI account“ verknüpft, aber nur über dessen Namen und interne Nummer, nicht über den Key. Der Key selbst steht in keiner Datei. Vor dem Hochladen auf GitHub (Phase 7) entfernen wir diese Verknüpfung trotzdem.

### Geprüft

- Probe-Import in eine separate Wegwerf-Instanz: erfolgreich.
- Alle 6 Bausteintypen gibt es in n8n 2.50.9 in genau diesen Versionen.
- Kein Key in den Workflow-Dateien (Suche nach `sk-`: 0 Treffer).

### Stolperstein: Das Modell wurde abgeschaltet

Der erste Chat-Versuch brach ab mit: *„The resource you are requesting could not be found. The model `gpt-5-mini` has been deprecated.“*
- **Was passiert war:** Meine n8n-Version schlägt `gpt-5-mini` als Standard vor, aber OpenAI hat genau dieses Modell am 11.12.2026 abgeschaltet.
- **Lösung:** Im Node „OpenAI Chat Model“ aus der Liste (die n8n live bei OpenAI abruft) ein aktuelles, günstiges Modell gewählt: **`gpt-5.4-mini`**. Auch in `workflows/2-chat.json` umgestellt.
- **Gelernt:** KI-Modelle haben ein Ablaufdatum. In einem echten Kundenprojekt sollte man die Abschaltungs-Ankündigungen der Anbieter im Blick behalten. Weil das Modell in n8n nur ein Feld ist, war der Wechsel eine Sache von einer Minute, ohne den Rest des Workflows anzufassen.

### Ergebnis meines ersten Tests (11.12.2026)

**Frage:** „was bietet ihr an?“

**Gefundene Chunks (4):** leistungen.md (2×), preisspannen.md, ablauf-angebot.md

**Antwort (gekürzt):** Meisterbetrieb für Dach, Dachentwässerung und Dachdämmung im Raum Stuttgart, für Privatleute, Hausverwaltungen und kleine Gewerbebetriebe. Nicht angeboten: Zimmererarbeiten am Dachstuhl, Fassade, Innenausbau. *Quelle: leistungen.md, preisspannen.md, ablauf-angebot.md*

**Bewertung:**
- ✅ Die Technik funktioniert: Der Bot schlägt nach, antwortet auf Deutsch, siezt und nennt eine Quelle.
- ✅ Er hat nichts erfunden.
- ⚠️ **Aber die Antwort ist unvollständig:** Die eigentliche Liste der Leistungen (Steildach, Flachdach, Reparatur, Dämmung, Dachfenster, Rinnen, Spenglerarbeiten) fehlt. Die Suche hat für „was bietet ihr an?“ vor allem die Einleitung und den Abschnitt „Was wir nicht anbieten“ gefunden, nicht die einzelnen Leistungs-Abschnitte.
- ⚠️ **Zu viele Quellen:** preisspannen.md und ablauf-angebot.md wurden gefunden und genannt, obwohl die Antwort nichts daraus verwendet.

Das sind genau die Dinge, die wir in **Phase 4** systematisch testen und verbessern (Chunking, Anzahl Treffer, Prompt). Ich ändere jetzt noch nichts, damit der Vorher/Nachher-Vergleich ehrlich bleibt.

---

## Phase 4: Testen und verbessern (12.12.2026)

**Stand: fertig.** Alle Details, jede einzelne Antwort und die Bewertung stehen in `TESTS.md`.

### Ergebnis in einem Satz

Vorher **10 von 15** Antworten richtig, nachher **13 von 15** (eine davon mit Vorbehalt). Die Quellen waren vorher 11 von 15 richtig, nachher **15 von 15**. Alle 5 Fallen-Fragen hat der Bot in beiden Runden bestanden.

### Wie wir vorgegangen sind

1. **Erwartungen vorher festlegen.** Für jede der 15 Fragen haben wir *vor* dem Test aufgeschrieben, welche Kernpunkte in einer richtigen Antwort stehen müssen und welche Datei die richtige Quelle ist. Sonst bewertet man hinterher zu großzügig.
2. **Runde 1 testen und auswerten.** Jede Antwort wurde als ja, teilweise oder nein bewertet. Bei Fehlern haben wir die Ursache bestimmt, indem wir uns angesehen haben, **welche Chunks die Suche gefunden hat**:
   - Fehlte der richtige Chunk, lag es an der Suche (**Retrieval**).
   - War der Chunk da, aber die Antwort trotzdem schlecht, lag es am **Prompt**.
3. **Eine Änderung nach der anderen**, jede mit Begründung.
4. **Runde 2 unter gleichen Bedingungen** wiederholen und vergleichen.

### Die Änderungen

| # | Änderung | Art | Wirkung |
|---|---|---|---|
| 1 | Treffer pro Suche 4 → 8 | Retrieval | Ablauf (Frage 2) und Förderung (Frage 8) jetzt vollständig |
| 2 | Überblick-Abschnitte in die Texte | Inhalt/Chunking | vorgeschlagen, **bewusst nicht umgesetzt** |
| 3 | Prompt v2: „vollständig, aber knapp“, „nur verwendete Quellen“, „mehrmals suchen“ | Prompt | Sturm-Schritte (Frage 6) vollständig, Quellen jetzt immer richtig. „Mehrmals suchen“ hat nicht gewirkt. |

### Was ich daraus gelernt habe

- **Erst die gefundenen Chunks ansehen, dann ändern.** Ob das Problem bei der Suche, beim Zerschneiden oder beim Prompt liegt, sieht man nur in den Suchergebnissen, nicht in der Antwort.
- **Mehr Treffer helfen nur, wenn der richtige Chunk knapp dahinter lag.** Bei „Welche Leistungen bietet ihr an?“ wurde der Abschnitt „Steildach…“ auch mit 8 Treffern nicht gefunden, weil er für die Suche nicht nach „Leistungen“ *klingt*. Da hilft nur, die Texte besser zu strukturieren (z. B. ein Überblick). Das ist dieselbe Idee wie bei **GEO**: Texte so schreiben, dass KI-Suchen sie finden.
- **Prompt-Regeln wirken unterschiedlich gut.** Regeln zur *Form* (Länge, Quellen) befolgt das Modell zuverlässig. Eine Regel zum *Verhalten* („suche mehrmals“) hat es ignoriert.
- **Jede Verbesserung hat einen Preis.** Die Antworten wurden vollständiger, aber auch deutlich länger und etwas teurer.
- **Testbedingungen gleich halten.** In Runde 1 liefen die Fragen in einer gemeinsamen Sitzung. Der Bot hatte frühere Antworten im Gedächtnis und hat bei Frage 12 gar nicht nachgeschlagen. Damit der Vergleich fair bleibt, lief Runde 2 genauso. In Runde 2 wurden Fragen 9 und 10 versehentlich als eine Nachricht geschickt. Das steht als Vorbehalt in `TESTS.md`.
- **Nur echte Zahlen.** Die Ergebnisse stammen direkt aus den in n8n gespeicherten Läufen, nicht aus dem Gedächtnis.

### Neue Dateien

- `TESTS.md`: Testplan, Bewertungsregeln, beide Runden, Vergleich
- `prompts/system-prompt-v1.md`: der alte Prompt zum Vergleich
- `prompts/system-prompt.md`: jetzt Version 2

---

## Phase 5: Demo-Website mit Chat-Fenster (12.12.2026)

**Stand: fertig.** Unter http://localhost:8080 läuft eine Website der erfundenen Dachdeckerei. Unten rechts öffnet sich das Chat-Fenster, und die erste Frage über die Website wurde erfolgreich beantwortet (mit Quelle).

### So starte ich die Demo

Zwei Terminal-Fenster im Projektordner:

```
npm start        # n8n (Port 5678)
npm run demo     # Demo-Website (Port 8080)
```

Danach http://localhost:8080 öffnen. Wenn n8n neu gestartet wurde, vorher den Workflow „1 - Einlesen“ einmal ausführen (sonst ist der Speicher leer).

### Was gebaut wurde

- **`demo/index.html`:** eine einzelne Seite mit Kopfbereich, 8 Leistungen, Ablauf in 4 Schritten, Bereich „Dach-Assistent“ mit Beispielfragen, Notdienst-Hinweis, Kontakt und Einzugsgebiet.
  - Alle Inhalte stammen aus den Unterlagen in `daten/`, damit Seite und Bot sich nie widersprechen.
  - Ganz oben steht ein Hinweis, dass die Firma erfunden ist.
  - Farben: Anthrazit (Schiefer) und Terrakotta (Tonziegel). Das Chat-Fenster ist in denselben Farben gestaltet.
- **Chat-Fenster:** das offizielle n8n-Chat-Widget (`@n8n/chat`, Version 2.5.5). Die Seite lädt es von jsDelivr, einem öffentlichen Dienst, über den viele Websites Bibliotheken ausliefern. Titel, Begrüßung und Platzhalter sind auf Deutsch.
- **Knöpfe auf der Seite** öffnen das Chat-Fenster. Die Beispielfragen werden direkt ins Eingabefeld übernommen. Das ist praktisch fürs Video.
- **`npm run demo`:** startet einen kleinen Webserver (Python ist auf dem Mac schon da), nur auf diesem Rechner erreichbar (`127.0.0.1`).

### Was ich in n8n umstellen musste (Node „Chat“)

| Einstellung | Wert | Warum |
|---|---|---|
| Make Chat Publicly Available | an | Bisher durfte nur der Test-Chat im n8n-Editor den Workflow benutzen. |
| Mode | Embedded Chat | Der Chat läuft in einer fremden Seite (als Widget), nicht auf einer Seite von n8n. |
| Allowed Origins (CORS) | `http://localhost:8080` | Der Browser fragt n8n: „Darf diese Website mit dir sprechen?“ Standard ist `*` (jede Website). Wir erlauben **nur** unsere Demo-Seite. |
| Publish | ja | Erst ein veröffentlichter Workflow ist über seine feste Adresse (Chat URL) erreichbar. |

### Begriffe

- **Webhook:** eine feste Internet-Adresse eines Workflows. Wer dorthin etwas schickt, startet den Workflow. Das Chat-Widget schickt jede Frage an `http://localhost:5678/webhook/<ID>/chat`.
- **CORS (Cross-Origin Resource Sharing):** eine Sicherheitsregel im Browser. Eine Seite von Adresse A (localhost:8080) darf nur dann mit Adresse B (localhost:5678) sprechen, wenn B das ausdrücklich erlaubt.
- **Warum nicht einfach die HTML-Datei doppelklicken?** Dann hätte die Seite keine richtige Adresse (`file://`), und die CORS-Erlaubnis würde nicht passen. Deshalb gibt es den kleinen Webserver.

### Hinweise

- Der Workflow wurde beim Import mit einer neuen Webhook-Adresse versehen (`605cc0c3-…`). Die steht jetzt in der Seite und in `workflows/2-chat.json`. Importiert jemand anderes den Workflow, bekommt er eine eigene Adresse und muss sie oben im `<script>`-Teil der Seite (`CHAT_URL`) eintragen.
- Für einen echten Kunden würde man den Chat auf der echten Domain erlauben, HTTPS verwenden und die Nutzung begrenzen (z. B. Anzahl Nachrichten pro Besucher), damit niemand auf Kosten des Kunden die API benutzt.

---

## Phase 7: Doku und Präsentation (12.12.2026)

*Phase 6 (Qdrant) wurde bewusst übersprungen. Für ein Demo-Video reicht der Simple Vector Store. Im Gespräch kann ich erklären, warum man für echte Kunden eine dauerhafte Datenbank braucht.*

### Was gemacht wurde

- **Workflows ohne Zugangsdaten:** Aus `workflows/2-chat.json` wurde die Verknüpfung zum Credential „OpenAI account“ entfernt. Die Datei enthielt zwar nicht den Key selbst, aber seine interne ID. Wer den Workflow importiert, wählt sein eigenes Credential.
- **Sicherheits-Check:** Alle Projektdateien wurden nach API-Keys (`sk-…`), persönlichen Namen, E-Mail-Adressen und lokalen Pfaden durchsucht. Kein Treffer. Die zwei Fundstellen in `package-lock.json` waren Paketnamen („task-list“), keine Keys.
- **`.gitignore` ergänzt:** Die Plan-PDF und `PRAESENTATION.md` sind persönlich und kommen nicht ins Repo.
- **Verbrauch gemessen:** Aus den gespeicherten Läufen ausgelesen. Eine Frage am Gesprächsanfang braucht ca. 2.600–2.800 Tokens Eingabe, im langen Gespräch bis zu 12.000, weil Verlauf und frühere Suchergebnisse mitgeschickt werden. Ausgabe ca. 60–375 Tokens.
- **`README.md`:** Problem, Lösung, Mermaid-Diagramm beider Workflows, Testergebnisse, ehrliche Grenzen, Setup-Anleitung, Aufbau des Repos.
- **`PRAESENTATION.md` (privat):** 2-Minuten-Erklärung, Antworten auf typische Nachfragen, Drehbuch fürs Loom-Video mit genau den Fragen, die getestet wurden.

### Was ich gelernt habe

- **Ein Workflow-Export ist nicht automatisch sicher.** n8n speichert Keys verschlüsselt in der eigenen Datenbank, nicht im Export. Der Export enthält aber Verweise (Name und ID) auf das Credential. Vor dem Hochladen immer selbst nachsehen.
- **Die README ist die Visitenkarte.** Wer das Repo öffnet, liest zuerst Problem, Ergebnis und Grenzen. Ehrliche Grenzen wirken professioneller als ein „funktioniert perfekt“.
- **Im Video nur getestete Fragen verwenden.** Dann gibt es keine Überraschungen.

### Noch offen (macht der Nutzer selbst)

- Screenshots aufnehmen (Demo-Website mit Chat, beide Workflows in n8n), in einen Ordner `docs/` legen und oben in der README einbinden.
- Git-Repo anlegen und auf GitHub hochladen, zuerst **privat**, nach einem letzten Blick öffentlich.
- Loom-Video nach dem Drehbuch aufnehmen.
