# PDF-Werkstatt

Ein PDF-Editor, der **komplett auf dem eigenen Rechner** arbeitet – ohne Upload, ohne Online-Dienst, ohne Konto.

Das Projekt gibt es in zwei Varianten:

| | **Web-App** (empfohlen) | **Desktop-Programm** |
|---|---|---|
| Start | im Browser, als App in Edge/Chrome installierbar | Python-Programm mit Fenster |
| Installation | keine (oder 1 Klick in Edge) | Python nötig |
| Funktionen | alles unten Genannte | Komprimieren, Teilen, Zusammenfügen, Seiten, Beschriften, Passwort |
| Ordner | Hauptverzeichnis | [`desktop/`](desktop/README.md) |

![PDF-Werkstatt Web-App](screenshots/web-app.png)

## Web-App starten

**Online:** <https://willy-art-ai.github.io/pdf-werkstatt/>

**Als Programm installieren (Microsoft Edge oder Chrome):**
1. Die Adresse oben öffnen.
2. Rechts in der Adressleiste auf das App-Symbol klicken („App verfügbar – installieren“) oder Menü **…** → **Apps** → **PDF-Werkstatt installieren**.
3. Optional als Standard-App für PDFs festlegen: Rechtsklick auf eine PDF → **Öffnen mit** → **Andere App auswählen** → **PDF-Werkstatt** → **Immer**.

Danach läuft die App in einem eigenen Fenster, auch **ohne Internet**. Deine PDFs werden nie hochgeladen.

## Funktionen der Web-App

- **Anzeigen:** schnelles Öffnen auch großer Dateien, Seitenminiaturen (Seiten- und Lesezeichenleiste wie die rechte Leiste in der Breite ziehbar, Doppelklick = Standardbreite), Einzelseiten- oder Fließansicht, Blättern mit ▲▼ / Tastatur, Zoom, Volltextsuche, Lesezeichen (anlegen, verschachteln, mehrere oder alle auf einmal löschen) und **automatische Lesezeichen**: erkennt in Akten, wo ein neues Schriftstück beginnt (Brief, E-Mail, Gutachten, Beschluss, Rechnung, Anlage …), und schlägt Titel wie „Schreiben Kanzlei Berger vom 12.03.2026 – Betreff“ vor; gescannte Seiten auf Wunsch per Texterkennung
- **Text markieren und kopieren:** über Text ziehen, Strg+C – auch über mehrere Zeilen, ganze Seite mit Strg+A, auch auf gescannten Seiten nach der Texterkennung
- **Kommentieren:** Textmarker (rastet auf Textzeilen ein), Notizen, Freihand, Linien, Pfeile, Formen, Stempel (auch eigene, auch aus Bildern), Unterschrift – als echte PDF-Kommentare, wahlweise **löschbar** oder **fest eingebrannt**
- **Bearbeiten:** vorhandenen Text ändern, Text und Bilder einfügen, abdecken, zuschneiden, Wasserzeichen, Kopf-/Fußzeilen und Seitenzahlen (Formate wie „- 1 -“ oder „Seite 1 von 9“, auf Wunsch ab Seite 2)
- **Seiten organisieren:** per Drag & Drop sortieren, drehen, löschen, duplizieren, einfügen, extrahieren, PDFs und Bilder zusammenführen – auch per Bereichsangabe wie `1-3, 7, 10-`
- **Doppelte und leere Seiten finden:** z. B. Gutachten, die mehrfach als E-Mail-Anhang in einer Akte stecken – Vergleich nach Text (Wortfolge, alle Zahlen exakt); gescannte Seiten wahlweise per Texterkennung (nur verdächtige Seiten), nur optisch oder gar nicht prüfen; Ergebnisliste mit Vorschau, das erste Vorkommen bleibt immer erhalten
- **Komprimieren & teilen:** 3 Stufen (+ „Extrem“), optional Graustufen; Teilen **nach Größe** (z. B. max. 15 MB pro Mail, Mail-Kodierung eingerechnet), **in gleich große Teile** oder **nach Seiten** (z. B. alle 100 Seiten)
- **Stapelverarbeitung:** mehrere PDFs oder einen ganzen Ordner auf einmal komprimieren und/oder teilen
- **Formulare:** ausfüllen, eigene Felder anlegen, reduzieren – Felder bleiben auch nach Teilen und Zusammenführen ausfüllbar
- **Schützen:** Passwortschutz mit AES-256 setzen oder entfernen, Schwärzen (endgültig), Metadaten bearbeiten/entfernen
- **Texterkennung (OCR):** gescannte Seiten durchsuchbar machen (Deutsch/Englisch, läuft lokal)
- **Exportieren:** als Bilder (PNG/JPG), als Text; Bilder (JPG, PNG, GIF, WEBP …) zu PDF – Handyfotos werden automatisch richtig gedreht

## Automatische Sicherung

**Speichern und Speichern unter:** „Speichern“ (Strg+S) schreibt direkt in die geöffnete Datei zurück – in Edge und Chrome, wenn die PDF über „Öffnen“, per Doppelklick (als installierte App) oder per Ziehen ins Fenster geöffnet wurde. Beim ersten Mal fragt der Browser einmal, ob die App die Datei ändern darf. „Speichern unter“ (Strg+Umschalt+S) legt eine neue Datei an; danach speichert Strg+S dorthin. In Firefox und in der Claude-Ansicht wird stattdessen heruntergeladen.

Die App sichert deine Arbeit nach jeder Änderung automatisch auf deinem Rechner (im Browser-Speicher, nicht im Internet). Stürzt sie ab oder wird das Fenster geschlossen, ohne zu speichern, fragt sie beim nächsten Start: **„Nicht gespeicherte Arbeit gefunden – wiederherstellen?“** Die Original-PDF wird dabei nie automatisch überschrieben. Oben neben dem Dateinamen siehst du den Stand („✓ gesichert 10:58“). Passwortgeschützte PDFs werden verschlüsselt gesichert.

## Datenschutz

Alles läuft im Browser auf deinem Gerät. Von GitHub wird nur das Programm selbst geladen; deine Dateien verlassen den Rechner nicht. Selbst prüfen: Internet ausschalten, PDF öffnen, bearbeiten, speichern – es funktioniert.

## Getestet

Die Web-App wurde mit **45 automatisierten Szenarien** sowie Absturz- und Speichertests geprüft – u. a. eine 90-MB-Foto-PDF, 250- und 400-seitige PDFs, Handyfotos in allen Drehlagen, 16-Bit-PNG, animierte GIFs, HEIC/TIFF, CMYK-Bilder, Formulare, vier Verschlüsselungsarten, defekte Dateien, Umlaute und chinesische Zeichen im Dateinamen sowie eine Akte mit mehrfach enthaltenen Gutachten. Ergebnisse: [PRUEFBERICHT-WEBAPP.md](PRUEFBERICHT-WEBAPP.md)

## Verwendete Bibliotheken

[pdf.js](https://github.com/mozilla/pdf.js) (Apache-2.0) · [pdf-lib](https://github.com/Hopding/pdf-lib) (MIT) · [JSZip](https://github.com/Stuk/jszip) (MIT) · [Tesseract.js](https://github.com/naptha/tesseract.js) mit Sprachdaten von [tessdata](https://github.com/tesseract-ocr/tessdata) (Apache-2.0) · Schriften Inter, Dancing Script, Caveat (SIL Open Font License)

## Lizenz

[MIT](LICENSE) – frei nutzbar, veränderbar und weitergebbar.
