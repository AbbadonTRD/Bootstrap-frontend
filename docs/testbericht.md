# Testbericht: Validierung und PageSpeed Insights

**Website:** <https://bootstrap.duneify.com>
**Datum:** 10.12.2026
**Werkzeuge:** W3C Nu Html Checker, W3C CSS Validator, Google PageSpeed Insights (Lighthouse 13.7.0)

Die Rohdaten der Validatoren liegen im Ordner [`docs/testbericht/`](testbericht/).

---

## Aufgabe 1: Validierung mit dem W3C-Validator

### 1.1 HTML – vorher

Geprüft mit <https://validator.w3.org/nu/?doc=https://bootstrap.duneify.com/> (Stand Commit `40749b1`).

| Art | Anzahl |
|---|---|
| **Fehler** (error) | **6** |
| Warnungen (warning) | 11 |
| Hinweise (info) | 32 |

#### Fehler

| # | Zeile | Meldung des Validators | Was das bedeutet | Behebung |
|---|---|---|---|---|
| 1 | 152 | `Bad value "" for attribute src on element img: Must be non-empty.` | Das Katzenbild hatte `src=""`. Ein leeres `src` ist laut HTML ungültig; manche Browser laden dann sogar die Seite selbst nochmals als „Bild“. | Platzhalter: ein durchsichtiges 1×1-GIF als `data:`-URL. JavaScript ersetzt es durch das echte Bild. |
| 2 | 812 | `Element img is missing one or more of the following attributes: src, srcset.` | Das Luftbild im Ladestationen-Dialog hatte gar kein `src`. Jedes `<img>` braucht eine Bildquelle. | Gleicher Platzhalter wie bei Fehler 1. |
| 3 | 226 | `The aria-label attribute must not be specified on any div element unless the element has a role …` | Ein normales `<div>` hat keine Rolle, darum lesen Screenreader sein `aria-label` nicht vor. Die Beschriftung war also wirkungslos. | Kursverlauf (Krypto): `role="figure"`. |
| 4 | 320 | gleiche Meldung | Stundenverlauf beim Wetter (scrollbarer Bereich) | `role="region"`. Jetzt ist es ein benannter Bereich, den Screenreader ansagen. |
| 5 | 508 | gleiche Meldung | 3D-Karte | `role="region"` |
| 6 | 559 | `Element h2 not allowed as child of element span in this context.` | Eine Überschrift (Block-Element) stand in einem `<span>` (Inline-Element). Das ist ein Verschachtelungsfehler. Der Validator hat danach weitere Fehler in diesem Bereich unterdrückt. | `<span class="ps-title">` wurde zu `<div class="ps-title">`. |

#### Warnungen

| Anzahl | Meldung | Behebung |
|---|---|---|
| 10 | `Section lacks heading.` Ein `<section>` soll eine Überschrift haben, sonst ist ein `<div>` passender. | **Krypto-Karte:** Der Name der Währung ist jetzt eine echte Überschrift (`<h2>`) wie bei allen anderen Karten. Das Aussehen bleibt gleich. **9 Wetter-Kacheln:** von `<section>` zu `<div>`, weil sie nur kleine Bausteine sind und keine eigenen Abschnitte. |
| 1 | `Empty heading.` Die Überschrift im Ladestationen-Dialog war leer, bis JavaScript sie füllte. | Platzhaltertext „Ladestation“. |

#### Hinweise

32 × `Trailing slash on void elements has no effect …`: Bei leeren Elementen wie `<meta>`, `<link>`, `<img>` und `<input>` hat der Schrägstrich in `<input … />` in HTML keine Wirkung. Er stammt aus XHTML. Er wurde bei allen 32 Elementen entfernt. Die SVG-Elemente behalten ihn, denn in SVG ist er richtig.

### 1.2 HTML – nachher

Behoben in Commit `42cc74f` („fixed the w3c validator errors …“), veröffentlicht über GitHub Pages und danach live erneut geprüft:

| Art | vorher | nachher |
|---|---|---|
| Fehler | 6 | **0** |
| Warnungen | 11 | **0** |
| Hinweise | 32 | **0** |

> Ergebnis des Validators: *„Document checking completed. No errors or warnings to show.“*

Nach den Änderungen wurde auf der Seite geprüft, dass alles gleich aussieht und funktioniert: Krypto-Titel (gleiche Schrift, kein Abstand), Wetter-Kacheln, Terminal-Titelleiste und Katzenbild.

### 1.3 CSS (W3C CSS Validator)

Geprüft mit <https://jigsaw.w3.org/css-validator/> (Profil CSS3 + SVG): **37 Fehler, 81 Warnungen.**

Alle 37 Fehler sind **Fehlalarme (false positives)**. Der CSS-Validator kennt einige neuere, gültige CSS-Funktionen noch nicht, die alle aktuellen Browser unterstützen:

| Anzahl | Meldung | Warum es kein echter Fehler ist |
|---|---|---|
| 21 | `Unrecognized at-rule @property` | `@property` (CSS Properties and Values API) registriert eigene Eigenschaften, damit sich Farbverläufe animieren lassen. Es läuft in Chrome, Edge, Safari und Firefox. |
| 4 | `transition` mit `--pg1`, `--mw-top` | Mit `@property` registrierte Variablen dürfen animiert werden. Der Validator kennt das nicht. |
| 4 | `too few values for linear-gradient` | `linear-gradient(#000 0 0)` ist die gültige Kurzform „eine Farbe mit zwei Stopps“ aus CSS Images Level 4. Sie wird für die Glasränder als Maske verwendet. |
| 3 | `Property vector-effect doesn't exist` | Eine SVG-Eigenschaft (gleich dicke Linien beim Skalieren) und gültig. |
| 2 | `var(--ray-rot) is not a repeating-conic-gradient value` | Variablen werden erst im Browser ausgewertet; der Validator kann sie nicht prüfen. |
| 1 | `container-type doesn't exist` und 1 × `Parse Error` (Einheit `cqw`) | Container Queries, seit 2023 in allen Browsern. |
| 1 | `Property d doesn't exist` | `d: path(…)` animiert SVG-Pfade per CSS (Animation des Kopier-Symbols). |

Die 81 Warnungen sind vor allem **Herstellerpräfixe** wie `-webkit-backdrop-filter`. Safari braucht sie für den Glas-Effekt, darum bleiben sie. Dazu kommen Hinweise, dass Variablen nicht statisch geprüft werden können. **Entscheidung:** keine Änderung am CSS, weil keine echten Fehler vorliegen.

---

## Aufgabe 2: PageSpeed Insights (Lighthouse)

Bericht: <https://pagespeed.web.dev/analysis/https-bootstrap-duneify-com/buuq1x31aelo7bonsj3x1q>
(geprüft nach den Validierungs-Korrekturen, Stand `42cc74f`)

### 2.1 Punktzahlen

| Kategorie | Mobil | Desktop |
|---|---|---|
| Performance | **93** | **93** |
| Accessibility (Barrierefreiheit) | **96** | **96** |
| Best Practices | **100** | **100** |
| SEO | **91** | **91** |
| Agentic Browsing (neu in Lighthouse 13) | – | 1/2 |

0–49 ist rot, 50–89 orange, 90–100 grün. Alle vier Hauptkategorien sind grün.

**Felddaten (echte Nutzer):** „No Data“. PageSpeed zeigt zuerst Messungen echter Chrome-Nutzer aus dem *Chrome UX Report*. Dafür hat die Seite zu wenige Besucher. Alle Werte unten sind darum **Labordaten**, also eine simulierte Messung: Mobil mit einem gedrosselten Mittelklasse-Handy und langsamem 4G, Desktop mit schneller Verbindung.

### 2.2 Messwerte (Core Web Vitals und weitere)

| Messwert | Was er misst | Mobil | Desktop | „Gut“ ab |
|---|---|---|---|---|
| **First Contentful Paint (FCP)** | Wann erscheint das erste Stück Inhalt (Text oder Bild)? | 2.4 s | 0.8 s | ≤ 1.8 s |
| **Largest Contentful Paint (LCP)** | Wann ist das grösste sichtbare Element fertig? Das ist das Gefühl „die Seite ist da“. | 2.4 s | 0.8 s | ≤ 2.5 s |
| **Total Blocking Time (TBT)** | Wie lange ist der Browser durch JavaScript blockiert und reagiert nicht auf Klicks? | 20 ms | 10 ms | ≤ 200 ms |
| **Cumulative Layout Shift (CLS)** | Wie stark springt der Inhalt während des Ladens? Ohne Einheit, 0 = nichts springt. | 0 | **0.123** | ≤ 0.1 |
| **Speed Index (SI)** | Wie schnell füllt sich der sichtbare Bereich insgesamt? | 3.8 s | 1.4 s | ≤ 3.4 s (mobil) |

LCP, CLS und INP (Reaktionszeit, gibt es nur in den Felddaten) sind Googles **Core Web Vitals**. TBT ist im Labor der Ersatz für INP.

### 2.3 Analyse der Hinweise

#### Performance (93)

| Hinweis | Was dahintersteckt | Bei dieser Seite | Mögliche Korrektur (nicht umgesetzt) |
|---|---|---|---|
| **Render-blocking requests** (mobil ca. 1.45 s, Desktop 0.53 s) | Stylesheets im `<head>` blockieren das Zeichnen; normale `<script>`-Tags ohne `defer`/`async` halten den HTML-Parser an, bis sie geladen und ausgeführt sind. | `styles.css`, `app.js`, Highcharts, GSAP/ScrollTrigger. Die Skripte stehen am Ende des `<body>`, werden aber synchron geladen. | Skripte mit `defer` laden; CSS für den ersten Bildschirm direkt einbetten („Critical CSS“). |
| **Reduce unused JavaScript** (≈ 174 KiB) | Code, der beim ersten Aufruf gar nicht läuft | Highcharts ist zu 107 von 128 KiB ungenutzt (es wird beim Start für die Wetterdiagramme gebraucht, aber nur teilweise), `app.js` zu 44 von 72 KiB, Leaflet zu 23 von 36 KiB. | Bibliotheken erst bei Bedarf laden (Lazy Loading), Code aufteilen |
| **Reduce unused CSS** (≈ 58 KiB) | CSS-Regeln, die auf der Startansicht nicht greifen | `bootstrap.min.css` ist zu 21 von 22 KiB ungenutzt, weil fast alles eigenes Design ist. `styles.css` ist zu 37 von 49 KiB ungenutzt, weil vieles erst bei Dialogen, im hellen Modus usw. gebraucht wird. | Ungenutztes Bootstrap-CSS beim Build entfernen (z. B. PurgeCSS) |
| **Minify CSS / JavaScript** (12 + 23 KiB) | Kommentare und Leerzeichen kosten Bytes. | `styles.css` und `app.js` sind absichtlich lesbar mit deutschen Kommentaren, weil es ein Schulprojekt ist. | Beim Veröffentlichen eine verkleinerte Kopie erzeugen |
| **Use efficient cache lifetimes** (166 KiB) | Wie lange darf der Browser Dateien zwischenspeichern, ohne neu zu fragen? | GitHub Pages erlaubt nur 10 Minuten. Bei den Esri-Kartenkacheln ist es 1 Tag. | Wegen `?v=…` in den Links wären lange Cachezeiten unproblematisch. GitHub Pages erlaubt aber keine eigenen Header; dafür bräuchte es ein CDN wie Cloudflare. |
| **Layout shift culprits** (nur Desktop, CLS 0.123) | Inhalt verschiebt sich, nachdem er schon sichtbar war. | Die erste Kartenreihe (Katze, Krypto, Wetter) springt, wenn der Kryptopreis geladen ist und die Preis-Pillen ihre endgültige Grösse bekommen. | Platz vorab reservieren (`min-height` für die Preiszeile) |
| **Forced reflow** | JavaScript liest eine Grösse aus, direkt nachdem es das Layout geändert hat. Der Browser muss dann sofort neu rechnen. | jQuery (32 ms) und `app.js` Zeile 3594 (31 ms) | Zuerst alles lesen, dann alles schreiben, z. B. gebündelt in `requestAnimationFrame` |
| **Network dependency tree** | Ketten von Anfragen, die nacheinander statt parallel laufen | HTML → Google-Fonts-CSS → Schriftdateien. `preconnect` ist schon gesetzt. | Schriften selbst hosten oder mit `preload` vorladen |
| **Improve image delivery** (4 KiB) / **Modern HTTP** | Bilder in modernen Formaten (WebP, AVIF) und HTTP/2 | Betrifft nur die Esri-Kartenkacheln (JPEG über HTTP/1.1), also einen fremden Server. | Nicht beeinflussbar, höchstens einen anderen Kartenanbieter wählen |

13 Performance-Prüfungen sind bestanden, z. B. kaum blockierendes JavaScript (TBT 20 ms) und kein Layout-Sprung auf dem Handy.

#### Accessibility (96)

- **Nicht bestanden: Farbkontrast.** Der Link „Streamline Core Solid“ in der Fusszeile (Quellenangabe der Icons) ist auf dem Hintergrund zu wenig kontrastreich. WCAG verlangt für normalen Text mindestens **4.5 : 1**. *Korrektur:* den Link dunkler bzw. heller färben oder unterstreichen.
- **72 Prüfungen bestanden**, u. a. Alternativtexte, `lang`-Attribut, Beschriftungen von Formularfeldern und Buttons, gültige ARIA-Attribute und Überschriften-Reihenfolge. Die Korrekturen aus Aufgabe 1 (ARIA-Rollen, Überschriften) helfen hier direkt.
- **10 Punkte zur manuellen Prüfung.** Lighthouse sagt selbst, dass es diese Punkte nicht automatisch prüfen kann: Tastaturbedienung, logische Tab-Reihenfolge, sichtbarer Fokus, kein „gefangener“ Fokus, Fokus auf neuen Inhalten, Landmarks und anderes. Das passt zur SELFHTML-Aussage, dass sich Barrierefreiheit nur schwer automatisch testen lässt.

#### Best Practices (100)

Alle 14 Prüfungen bestanden:

- HTTPS, und HTTP wird auf HTTPS umgeleitet
- keine Fehler in der Konsole und keine Meldungen im Issues-Panel
- keine veralteten Schnittstellen und keine Drittanbieter-Cookies
- keine Abfrage von Standort oder Benachrichtigungen beim Laden
- Einfügen in Eingabefelder erlaubt
- Bilder im richtigen Seitenverhältnis und in passender Auflösung
- Doctype und Zeichensatz korrekt

#### SEO (91)

- **Nicht bestanden: Meta-Description fehlt.** Suchmaschinen zeigen `<meta name="description" content="…">` als kurzen Text unter dem Link in den Suchergebnissen. Ohne diese Angabe nimmt Google irgendeinen Text von der Seite. *Korrektur:* eine Zeile im `<head>`, z. B. „Dashboard mit Live-Daten: Katzenbilder, Kryptopreise, Zürcher Wetter, Ladestationen, Karte und ÖV“.
- 10 Prüfungen bestanden:
  - `<title>` vorhanden, Seite indexierbar, HTTP-Status OK, `robots.txt` gültig
  - Links sind aussagekräftig beschriftet und für Suchmaschinen verfolgbar
  - Bilder haben `alt`-Attribute
  - `hreflang`, `rel=canonical` und strukturierte Daten sind gültig bzw. ohne Fehler

#### Agentic Browsing (neu)

Diese neue Kategorie prüft, ob KI-Agenten die Seite gut bedienen können. In der Desktop-Messung: 1 von 2. Die Kategorie ist nicht Teil der Aufgabe.

### 2.4 Fazit

Die Seite ist schnell und reagiert sofort (TBT 10–20 ms, Best Practices 100). Das grösste Potenzial liegt bei der **Ladekette auf dem Handy**: Render-blockierende Dateien und ungenutzter Code, vor allem in Highcharts. Accessibility und SEO lassen sich mit je einer kleinen Änderung auf 100 bringen: Kontrast des Fusszeilen-Links und Meta-Description.

---

## Was die beiden SELFHTML-Artikel erklären (Kurzfassung)

**Validator** (<https://wiki.selfhtml.org/wiki/Validator>): Ein Validator prüft die **formale Gültigkeit** eines Dokuments. Er findet unter anderem:

- fehlende Pflicht-Elemente, z. B. `title` in `head`
- falsche Elemente am falschen Ort, z. B. `span` direkt in `ul`
- fehlende oder falsche Attribute, z. B. `alt` bei `img`
- unbekannte Elemente
- Verschachtelungsfehler

Wichtig: Valides HTML heisst nur, dass die Elemente *richtig geschrieben* sind. Ob es die *passenden* Elemente sind (Semantik), prüft er nicht. Für HTML gibt es den W3C-Validator (Nu, nicht mehr DTD-basiert), für CSS den W3C CSS Validator.

**Webseiten auf Barrierefreiheit testen** (<https://wiki.selfhtml.org/wiki/Barrierefreiheit/Webseiten_auf_Barrierefreiheit_testen>):

- **Regeln:** WCAG 2.2 mit 4 Prinzipien, 13 Richtlinien und 86 Erfolgskriterien; in Deutschland gilt das Barrierefreiheitsstärkungsgesetz seit 28.06.2025.
- **Automatische Werkzeuge:** W3C-Validator, WAVE, Google Lighthouse und axe. Sie sind ein erster Schritt, liefern aber viele Fehlalarme. Ein Tool merkt, *dass* ein `alt` fehlt, aber nicht, *ob* ein Alternativtext das Bild gut beschreibt.
- **Manuelle Checks nach W3C „Easy Checks“:**
  - **HTML:** Alternativtexte, `lang`-Attribut, Seitentitel, Skip-Links, Überschriften-Struktur
  - **CSS:** Ist die Seite ohne CSS verständlich? Lässt sie sich drucken? Ist der Kontrast ausreichend? Funktioniert sie mit Zoom?
  - **Formulare:** Fokus mit der Tab-Taste, sichtbare Hervorhebung, Labels für alle Bedienelemente, Pflichtfelder kennzeichnen
- **Grundsatz:** wo immer möglich Standard-HTML verwenden und *progressive enhancement*: Ältere Browser dürfen Neues ignorieren, ohne dass die Bedienung leidet.
