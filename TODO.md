# TODO

Offene Punkte, nach Themen gruppiert.

## Development

- [x] Traffic inspection: Verschlüsseltes Reasoning (`reasoning.encrypted`) ebenfalls wie Base64-Blobs kürzen.

## Build & Deployment

## Conversation List

## Conversations Settings

- [ ] Konversations-Settings: festlegen, wer beginnt (User oder AI) inkl. Default.
- [ ] Überlegung: User-Kontext ebenfalls in den Konversation-Start verschieben und dort auch mehrere User-Persona ermöglichen
- [x] Situation/Persona per KI erzeugen lassen (🪄-Button im „Eigene Eintrag“-Formular) — FR-064/T134
  - Die App würfelt strukturierte Seed-Elemente (Art der Begegnung, Ort, konkretes Anliegen bzw. Beruf,
    ca. 1/3 mal eine latente Wendung, plus zwei weiche Zusatzwörter) und der Prompt zwingt das Modell,
    diese wörtlich zu verwenden — so ist die Vielfalt garantiert statt dem Modell überlassen. Der
    Entwurf füllt die Formularfelder (erneutes Drücken überschreibt), wird vor dem Befüllen validiert
    (ein fehlerhafter Entwurf überschreibt nichts) und das Formular ist während des Requests gesperrt.
  - Offen: `keyMoments` werden weiterhin nirgends ausgewertet (tote Daten) — der Szenenbogen könnte
    später in den Dialog-Prompt aufgenommen werden, das wäre aber eine eigene Änderung mit
    Regressionstests, weil es jede Session betrifft.

## Conversation

- [ ] Beendetes Gespräch: entweder die Beenden-Funktion entfernen oder das Wiedereröffnen erlauben.
- [ ] Eingabe-Hilfe (Button-Zeile) für Akzente und Zeichen wie ¿ und ¡
- [ ] Eingabe-Hilfe für eine Gap/Lücke `???`
- [ ] Emoji für Stimmungen/Mimik?
- [x] HTML5-Attribut für Input-Sprache? (ja: `lang` am Konversations-Input setzt die Sprachkontext inkl. iOS-Tastaturauswahl — 7a22f56)
- [x] HTML5-Attribut für Deaktivierung von Rechtschreibprüfung. (`spellcheck="false"` + `autocorrect="off"` am Konversations-Input — 7a22f56)
- [x] Untersuchen; möglicher BUG: Situation/Persona und auch User-Kontext ist für eine Konversation fix. Auch wenn sich zwischenzeitlich z.B. die Infos zum User geändert haben, muss die Konversation stets mit den urspünglichen Settings laufen. Sicherstellen, dass die Settings nicht live herausgezogen werden, sondern direkt an den Metadaten der Konversation inkl. Persistenz stecken. Andere Settings wie z.B. Modell etc. sollen hingegen live herangezogen werden.
  - Bestätigt: der System-Prompt wurde live aus `useSettings()` gebaut — bei jedem `load()` (also
    bei jedem Reload) neu, also mit dem Profil von _jetzt_ statt dem von damals (FR-065/T136). Der
    Kontext (Lernender + Feedback-Sprache) wird jetzt beim Start der Konversation am Session-Datensatz
    eingefroren und persistiert; Prompt, `Turn.feedbackLanguage` und der Szenen-Prompt der Illustration
    lesen nur noch den Session-Datensatz. Die Service-Konfiguration (Modell, Adresse, Key) bleibt live.
    Alte Konversationen ohne Snapshot frieren beim ersten Öffnen den aktuellen Stand ein (ohne
    `updatedAt` zu ändern). Der Kontext wandert mit dem Export (Version 4) mit.
- [x] Streamed responses mit unserem structured JSON überhaupt sinnvoll bzw. partielles Rendern der Chunks möglich?
  - Die Partnerline wird jetzt progressiv gerendert (der SSE-Frame war nie bis zum Model-Text extrahiert
    worden — T127). Der Bewertungsblock selbst wird weiterhin als ein Block geliefert; Abschnitt für
    Abschnitt wäre machbar (die JSON-Feldreihenfolge entspricht der Blockreihenfolge), ist aber
    bewusst offen — siehe D15 in `research.md`.
- [x] Bei AI-Response-Fehler die eigene Nachricht nicht 2x anhängen. Schien passiert zu sein "Du wiederholst aber exakt deinen vorherigen Satz"
- [ ] Für Token-Cache erwägen, die Hinweise "The learner answered — this is the answer you assess:" und "Earlier in the conversation the learner said (already assessed …):" nicht mit aufzunehmen, sondern über die Regel "nur letzte Message". Prüfen, ob sich das negativ auf das Bewertungsverhalten ausübt.
- [ ] Mini-Tool: Kurze Frage an AI zu Rechtschreibung/Grammatik/Vokablar stellen, die nicht ins Gespräch eingeht. Kontext ist das bisherige Gespräch/Situation.

### Darstellung

- [ ] Lücken visuell hervorgehoben rendern
- [ ] "Was du verbessern kannst": Die mit `whitespace-nowrap` gestylten Korrekturen fließen bei langen Texten aus dem Layout. Gibt es eine Klasse, die Umbrüche vermeidet, aber nicht verbietet?
- [ ] Dropdowns im Darkmode schwer lesbar, da hellgrauer Hintergrund

### Feedback & Bewertung

- [ ] Bewertung: Akzente explizit mitbewerten; Typografie nur als Anmerkung. Ggf. konfigurierbar machen.
- [x] Zu klären: Bewertung geht häufig bereits auf die AI-Antwort ein. Unsicher, ob wir das wollen.
  - [ ] Nochmals erwägen, die Evaluation in einen separaten Request zu machen, um das zu verhindern.
- [ ] Bei schwachen Modellen (?) ist die Explanation hin und wieder immer noch aus der Perspektive der AI-Persona. Es soll jedoch objektiv bzw. aus Erzählerperspektive bzw. von Lehrer aus dem Off kommen. Negativbeispiel: "Du fragst höflich nach meiner Herkunft,"

## TTS / Audio

- [ ] TTS Voices auswählbar (männlich/weiblich, jung/alt); in Settings jeweils konfigurierbar für male/female/other und dann anhand Kontext entscheiden?
- [ ] TTS auch für die eigene (User-)Message? Ggf. als Einstellung.
- [ ] Option für lokales TTS (browser-feature oder local model).

## Image Generation

- [ ] Prüfen: Bekommt Image-Gen den vollen Kontext, inkl. Aussehen der Personen? Negativbeispiel: Persona-Kontext "blaue Jeans und weißes Oberteil", und (schwaches?) Bild-Modell macht ein Blumenkleid daraus.
- [ ] Bildstil (Illustrationen) festlegen. Notiz: Teils bereits gegeben. Stil einmalig mit LLM aus gespeicherten/auserlesenen Bildern als JSON beschreiben lassen.
- [ ] Konsistente Images (also bei Folge-Bildern)
- [ ] "<model> does not support explicit pixel sizes. Use resolution and aspect_ratio instead." (model: Sourceful V2, xAI...)

## Sonstiges AI

- [ ] Kosten, sofern in Responses geliefert, aufaddieren und anzeigen.

## Profil & Persona

- [ ] Zielgruppe einstellbar (Kind vs. Erwachsener) oder automatisch aus dem Alter ableiten. Hinweis: Ableitung aus dem Alter schließt ein „Alter-Ego“ aus.

## Settings & Konfiguration
