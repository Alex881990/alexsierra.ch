# alexsierra.ch

Meine persönliche Website: [alexsierra.ch](https://alexsierra.ch)

Eine einzige, selbst geschriebene HTML-Datei, ohne Framework, ohne Baukasten und ohne Server-Logik. Gehostet als statische Seite bei Infomaniak.

![Startseite](screenshot.jpg)

## Was drin steckt

- **Werdegang als Sendungsverfolgung:** Die Route füllt sich beim Scrollen.
- **Zeitraffer einer SAP-Werkserweiterung:** animierter Ablauf mit Cursor, Pause, Tempo und Neustart (async/await mit abbrechbaren Wartezeiten, startet per IntersectionObserver)
- **Drei interaktive Demos mit Beispieldaten:**
  - *Material anlegen:* Prüfregeln werden bei jeder Eingabe neu ausgewertet, Korrekturvorschläge, Sichern nur bei erfüllten Regeln
  - *Materialien vergleichen:* Abweichungen markieren und einzeln oder gesamthaft übernehmen
  - *Prüfregel formulieren:* Ein Parser übersetzt deutsche Sätze wie „Wenn die Materialart FERT ist, muss eine Fertigungsversion vorhanden sein“ in strukturierte Regeln und testet sie sofort, mit Tippfehler-Toleranz über die Levenshtein-Distanz
- Barrierearm: Tastatursteuerung der Tabs, `aria`-Attribute, Unterstützung für `prefers-reduced-motion`, eigenes Druck-Layout

## Technik

HTML, CSS (Custom Properties, Grid, variable Schrift „Archivo“), Vanilla JavaScript (ES5/ES2017).

## Entstehung

Erstellt Ende September 2026 und seither laufend erweitert. Seit Dezember 2026 versioniere ich die Seite hier.
