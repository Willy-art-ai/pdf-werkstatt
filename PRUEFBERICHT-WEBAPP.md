# Prüfbericht Web-App

Automatisierte Testreihe: Die App wird in einem Browser (Chromium) bedient, jedes Ergebnis wird unabhängig geprüft – Seitenzahl und -reihenfolge (pdfinfo/pdftotext), Gültigkeit (qpdf --check), Größenlimits, Darstellung (Pixelanalyse), Formularfelder (pypdf) und Verschlüsselung (qpdf).

**Ergebnis: 45 von 45 Szenarien bestanden, dazu 5 von 5 Absturz- und Speichertests (A1–A5, mit echtem Neustart des Browsers).** Fehler im Browser während des Laufs: keine.

| Nr. | Szenario | Ergebnis | Details |
|---|---|---|---|
| S01 | Große Foto-PDF (90 MB) öffnen | ✅ bestanden | 26 Seiten, 1.0 s bis zur Anzeige |
| S02 | Komprimieren „leicht“ | ✅ bestanden | 90,7 → 20.1 MB, Text durchsuchbar: true, qpdf ok |
| S03 | Komprimieren „mittel“ | ✅ bestanden | 90,7 → 5.2 MB, Text durchsuchbar: true, qpdf ok |
| S04 | Komprimieren „stark“ | ✅ bestanden | 90,7 → 1.5 MB, Text durchsuchbar: true, qpdf ok |
| S04b | Stufen werden kleiner | ✅ bestanden | leicht 20.1 > mittel 5.2 > stark 1.5 |
| S05 | Graustufen (Mittel + Graustufen) | ✅ bestanden | mittlere Farbsättigung 0 (0 = grau), Datei 4_gross_fotos_graustufen.pdf |
| S06 | Teilen nach Größe (15 MB, Mail-Kodierung) | ✅ bestanden | 9 Teile, max. 10.4 MB (Limit 10,9), 26 Seiten, Startseiten 1,4,7,10,13,16,19,22, |
| S07 | Teilen in 3 gleich große Teile | ✅ bestanden | 31.1 MB / 31.2 MB / 28.4 MB |
| S08 | Komprimieren + nach Seiten (alle 10) | ✅ bestanden | Vorschau „→ 3 Teile“, Teile mit 10/10/6 Seiten, Teil 3 beginnt mit Seite 21 |
| S09 | 250 Seiten nach Seiten teilen (alle 100) | ✅ bestanden | 100/100/50 Seiten, Anfang: Seite 1 / Seite 101 / Seite 201 |
| S10 | Nach Seiten bei kurzer PDF → kein Teilen nötig | ✅ bestanden | Das Dokument hat nicht mehr als 100 Seiten – kein Teilen nötig. |
| S11 | Seitenbereich „1-3, 7, 10-“ auswählen | ✅ bestanden | 245 Seiten ausgewählt (erwartet 3 + 1 + 241 = 245) |
| S12 | Bereich löschen („10-“) und drehen („1-2“) | ✅ bestanden | 9 Seiten übrig, Drehung [90, 90, 0, 0, 0, 0, 0, 0, 0] |
| S13 | Seiten extrahieren per Bereich („2-3“) | ✅ bestanden | 25_250_seiten_Seiten_2-3.pdf: 2 Seiten (Seite 2 und 3) |
| S14 | Handyfotos mit EXIF-Drehung (1, 3, 6, 8) | ✅ bestanden | quer-oben-rot quer-oben-rot quer-oben-rot quer-oben-rot (alle müssen quer mit rotem Balken oben sein) |
| S15 | 16-Bit-PNG wird korrekt dargestellt | ✅ bestanden | Helligkeit links 24, rechts 230 (Verlauf dunkel → hell) |
| S16 | Animiertes GIF → genau 1 Seite | ✅ bestanden | 1 Seite(n) |
| S17 | Transparentes PNG und WEBP | ✅ bestanden | 2 Seiten, Pixel Mitte/Ecke (79, 149, 227) (255, 255, 255) |
| S18 | HEIC und TIFF: verständliche Meldung statt Absturz | ✅ bestanden | „foto.heic“: Das Bildformat HEIC kann der Browser nicht lesen. Bitte vorher als JPG oder PNG speichern (z. B. mit der Windows-Fotos-App: „Speichern unter“). / „ |
| S19 | Leere und gefälschte PDF: klare Meldung | ✅ bestanden | „leer.pdf“ ist leer (0 Byte) und wurde übersprungen. / „text_als.pdf“ konnte nicht geöffnet werden: Die Datei ist keine gültige PDF oder ist beschädigt. |
| S20 | CMYK-Bild: Komprimieren bricht nicht | ✅ bestanden | gültige PDF, 78 KB, Hinweis: ja |
| S21 | Dateiname mit Umlauten und chinesischen Zeichen | ✅ bestanden | geöffnet: 3 Seiten, Speichername „Rechnung Müller – Größe 文件.pdf“ (Download-Name im Test-Browser nicht prüfbar) |
| S22 | Formular bleibt nach Teilen ausfüllbar | ✅ bestanden | Teil 1 (formular_1.pdf) hat Felder: Name,Zustimmung |
| S23 | Formular bleibt nach Zusammenführen ausfüllbar | ✅ bestanden | 253 Seiten, Felder: Name,Zustimmung, Ausfüllen mit pypdf: Test |
| S24 | Seitenzahlen „- n -“ ab Seite 2 (Deckblatt ohne Nummer) | ✅ bestanden | S.1: "Seite 1" · S.2: "Seite 2\n\n-2-" · S.250: "Seite 250\n\n- 250 -" · Hinweis: Seite 1 (z. B. Deckblatt) ohne Nummer. Seite 2 bek… |
| S25 | Wasserzeichen auf gedrehter Seite | ✅ bestanden | Seite 2 (gedreht): Text "Hallo Welt Seite 2 – Rechnung Müller H C LI U A TR R VE Vert", 42 rötliche Pixel in der Seitenmitte |
| S26 | Passwort setzen (AES-256) | ✅ bestanden | R6/AES-256, richtiges Passwort ok, falsches abgelehnt |
| S27 | Passwort entfernen (AES-256 von qpdf) | ✅ bestanden | 35_aes_256_qpdf_ohne_Passwort.pdf: unverschlüsselt, Text und Formular erhalten |
| S28 | Ältere Verschlüsselung (AES-128) mit Passwort | ✅ bestanden | angezeigt, gespeichert als ungeschützte Kopie (Seiten als Bild) · Hinweis: ja |
| S29 | PDF nur mit Rechte-Passwort (ohne Öffnen-Passwort) | ✅ bestanden | öffnet ohne Abfrage, Kopie ohne Schutz, Text erhalten |
| S30 | Stapelverarbeitung (5 Dateien, 2 davon defekt) | ✅ bestanden | 3 von 5 Datei(en) verarbeitet · zusammen 91,1 MB → 5,6 MB · 3 neue Datei(en) · ZIP: gross_fotos_komprimiert.pdf, 400_seiten_komprimiert.pdf, formular_komprimiert.pdf |
| S31 | Stapel: Teilen nach Größe (10 MB, ohne Komprimieren) | ✅ bestanden | 14 Teile, max. 6.9 MB (Limit 7,3) |
| S32 | Texterkennung (gescannte Seite) | ✅ bestanden | erkannter Text im Ergebnis: „180 Euro. Die Kaution von drei Monatsmieten ist vor Einzug zu“ |
| S33 | Kommentare: löschen und fest einbrennen | ✅ bestanden | verbleibende Anmerkungen: ['/Widget', '/Widget', '/Text'] (nur Notiz + Formularfelder) |
| S34 | Zusammenführen: Reihenfolge per Maus ziehen | ✅ bestanden | Seite 3, Seite 1, Seite 2 |
| S35 | Neue leere PDF + Text + Speichern | ✅ bestanden | 2 Seiten, Page size:       841.89 x 595.28 pts (A4), Text: "Neu erstellt äöü" |
| S36 | Doppelte und leere Seiten in einer Akte finden | ✅ bestanden | 13 doppelte Seiten in 3 Blöcken und 2 leere Seiten → 34 − 15 = 19 Seiten, Gutachten noch 5×1 Seite, alle 3 Rechnungen erhalten |
| S37 | Doppelte Seiten: gescannte Seiten „nicht prüfen“ | ✅ bestanden | 10 doppelte Seiten in 2 Blöcken und 2 leere Seiten – in 1.3 s (Scans ausgelassen) |
| S38 | Große Akte (74 S., 46 Scans): nur verdächtige Scans lesen | ✅ bestanden | 13 doppelte Seiten in 3 Blöcken und 2 leere Seiten · gelesen 6 von 46 Scans · 33 s |
| S39 | Mehrere / alle Lesezeichen löschen | ✅ bestanden | nach Strg-Auswahl + Entf: K2,K3,K5 · alle gelöscht: „“ · Strg+Z: K2,K3,K5 · gespeichert: K2,K3,K5 |
| S40 | Text markieren und kopieren (Text-PDF und Scan) | ✅ bestanden | Text-PDF: „Vertraulicher Betrag:“ · Scan, ganze Seite: 6 Zeilen, „Mietvertrag Wohnung Gartenstraße 12“ … |
| S41 | Objekte per Maus: anklicken, verschieben, Doppelklick, Entf | ✅ bestanden | verschoben um 72 pt, Text nach Doppelklick: „Testtext ergänzt“, Entf löscht: true |
| S42 | Automatische Lesezeichen (Briefe, E-Mail, Gutachten, Anlage, Beschluss, Scan per Texterkennung) | ✅ bestanden | 6 Vorschläge; gespeicherte Lesezeichen: Schreiben Kanzlei Berger & Partner vom 12.03.2026 – Bauvorhaben Gartenweg 12 – Mängel an der Dachentwässerung@1/E-Mail Huber (umbenannt)@3/Gutachten zur Bausubstanz (Ingenieurbüro Schmidt GmbH) vom 02.02.2026@4/Anlage K3 |
| S43 | Seiten-/Lesezeichenleiste in der Breite ziehen | ✅ bestanden | Breite 190 → 390 px (Lesezeichen-Tab 390 px), Miniatur 120 → 241 px, Doppelklick → 190 px |
| S44 | Speichern (überschreibt geöffnete Datei) und Speichern unter | ✅ bestanden | Strg+S überschreibt Original: 10 → 9 Seiten · Speichern unter → „Kopie.pdf“ · danach Strg+S schreibt in Kopie (8 Seiten), Original bleibt bei 9 · Downloads: 0 |
| A1 | Speicher: 400 Seiten durchscrollen | ✅ bestanden | Seitenbilder im Speicher: vorher 67 (587 MB) → jetzt 1 (9 MB) |
| A2 | Nur öffnen, ohne Änderung schließen | ✅ bestanden | keine Wiederherstellungsfrage beim Neustart |
| A3 | Absturz nach Änderungen → Wiederherstellen | ✅ bestanden | Text, Bild, Lesezeichen und gelöschte Seite vollständig wiederhergestellt |
| A4 | Nach dem Speichern schließen | ✅ bestanden | keine Wiederherstellungsfrage beim Neustart |
| A5 | Absturz bei passwortgeschützter PDF | ✅ bestanden | Sicherung liegt verschlüsselt vor; Passwort wird beim Wiederherstellen erneut abgefragt; Änderung (Drehung) erhalten |

## Während der Prüfung gefundene und behobene Fehler

1. **PDFs, die von anderen Programmen verschlüsselt wurden** (z. B. qpdf, Acrobat), ließen sich öffnen, aber nicht speichern: Ihre Objekt-Container wurden beim Entschlüsseln nicht ausgepackt. Behoben; zusätzlich übernimmt die App bei einer unvollständigen Entschlüsselung die Seiten automatisch als Bild statt abzubrechen.
2. **Formularfelder** waren nach Teilen, Extrahieren oder Zusammenführen nicht mehr ausfüllbar. Behoben.
3. **Doppelte Seiten (Entwicklung):** Ein reiner Bildvergleich verwechselte gescannte Seiten mit gleichem Aufbau, aber anderen Zahlen. Deshalb gilt jetzt: Seiten sind nur doppelt, wenn ihr Text übereinstimmt – alle Zahlen exakt; gescannte Seiten werden dafür per Texterkennung gelesen. Nur optisch ähnliche Treffer werden nie automatisch vorausgewählt.
4. **Doppelte Seiten in großen Akten:** Der Textvergleich verglich zunächst nur, welche Wörter vorkommen – Seiten mit ähnlichem Wortschatz galten fälschlich als doppelt (27 statt 13 Treffer). Jetzt werden Wortfolgen verglichen; außerdem liest die Texterkennung nur noch verdächtige Scans (6 statt 46 Seiten, 33 statt 135 Sekunden).
5. **Objekte per Maus:** Kommentare, Formen und Texte ließen sich nicht anklicken, verschieben oder per Doppelklick bearbeiten – eine unsichtbare Zeichenebene fing die Klicks ab, und der Doppelklick wurde über eine Eigenschaft erkannt, die der Browser bei diesem Ereignis nicht setzt. Behoben; Szenario S41 prüft das jetzt per echter Mausbedienung.
6. **Abstürze bei großen Dokumenten:** Gezeichnete Seiten blieben nach dem Weiterscrollen im Speicher (bei 400 Seiten mehrere Gigabyte), bis der Browser die App beendete. Jetzt werden Seiten außerhalb des Sichtbereichs freigegeben; der Rückgängig-Verlauf hat eine Speichergrenze. Zusätzlich gibt es eine automatische Sicherung mit Wiederherstellung.

## Hinweise

- Ältere Verschlüsselungen (RC4, AES-128) werden angezeigt; beim Speichern werden die Seiten als Bild übernommen.
- HEIC- und TIFF-Bilder kann ein Browser in der Regel nicht lesen – die App zeigt dann einen Hinweis, wie man sie als JPG speichert.
- Download-Namen mit Umlauten konnte die Testumgebung nicht prüfen (deren Browser ersetzt sie durch „download“); geprüft wurde, dass die App den korrekten Namen übergibt.
