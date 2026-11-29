# Creative Lab: Web-Programmierung (DLBUXPWP01)

Eine responsive Website für die Künstlerpersona [jen](https://www.youtube.com/@xunreachablee), umgesetzt im Rahmen des Creative Labs „Web-Programmierung“ für den B.A. UX-Design an der IU Internationale Hochschule. Das Gestaltungskonzept orientiert sich an einem Album-Booklet und verbindet Inhalte mit Illustrationen mittels eines Bento-Grids.

Technologien: Figma, Git/GitHub, Media Queries, HTML, CSS, JavaScript und HTMX <br>
[Live-Pages](https://iu-webprogrammierung.github.io/2026-09-website-jendoescoding-ui/) · [Figma-Datei](https://www.figma.com/design/ebjMQUW34owW2KuN6oWJDJ/Web-Programmierung?node-id=0-1&t=KXtZlQXSAG1KD8rG-1)

#### Projektstruktur
```├── index.html, about.html, persona.html, music.html, videos.html,
│   lyrics.html, goodguy.html, equipment.html, contact.html,
│   policy.html, success.html, 404.html
├── script.js
├── css/
│   ├── base.css            Grid, Farben, Typografie, gemeinsame Komponenten
│   ├── responsive.css      Breakpoints für Tablet und Smartphone
│   └── pages/              Seitenspezifische Stile
|       └──about.css, persona.css, music.css, videos.css,
│          lyrics.css, goodguy.css, equipment.css, contact.css,
│          policy.css, success.css, 404.css
├── htmx-components/        header.html, footer.html
└── assets/                 Illustrationen, Hintergrundvideo
    ├── icons/              Icons
    ├── thumbs/             Vorschaubilder (Thumbnails)
```
___

### Inhaltsverzeichnis

- [Konzeptionsphase](https://github.com/IU-Webprogrammierung/2026-09-website-jendoescoding-ui#Konzeptionsphase)
- [Erarbeitungsphase](https://github.com/IU-Webprogrammierung/2026-09-website-jendoescoding-ui#Erarbeitungsphase)
- [Finalisierungsphase](https://github.com/IU-Webprogrammierung/2026-09-website-jendoescoding-ui#Finalisierungsphase)
- [Finale Abgabe](https://github.com/IU-Webprogrammierung/2026-09-website-jendoescoding-ui#Projektübersicht)

___

## Konzeptionsphase
In dieser Phase wurde für die Erarbeitung eines Konzepts die folgenden Schritte durchlaufen: Recherche, Entwurf, Umsetzung.

#### Verlauf der Phase
**Recherche**
- Sammlung bisheriger Release-Illustrationen und Auswahl eines stilprägenden Hero-Bildes (heroimagejen.avif)
- Brainstorming in Notion (z. B. infrage kommende Inhalte wie u.a. Fotogalerie, FAQ zum kreativen Prozess, Inspiration) und Priorisierung nach Relevanz für Fans, Business Partner und Interessierte
- Layout-Recherche über Pinterest -> daraus entstand die Idee des Album-Booklets inkl. Recherche bzw. Auswahl des Bento-Grids als passende Umsetzung

**Entwurf**
- Entwicklung eines eigenen Logos. Wichtig dabei: Das Logo muss auch in kleinen Größen lesbar sein (bspw. als Wasserzeichen und/oder auf Album-Covern)
- Erstellung einer Sitemap -> Netzstruktur, um von jeder Seite aus beliebig zu springen.
- Erstellung von Skizzen, die anschließend in Wireframes in Figma (zunächst lediglich für Desktop) abgeleitet wurden
- Erkenntnis aus den Wireframes: Ideen wie die Galerie lassen sich passiv über einen Hero-Frame auf (fast) jeder Seite einbringen, um so jede Seite zu individualisieren

**Umsetzung**
- Einrichtung von GitHub und GitHub Pages
- Überführung in HTML und CSS in Visual Studio Code

#### Seitenübersicht

| Page | File-Name | Content
|------|-----|-----|
| Start | `index.html` | Startpunkt und Übersicht aktueller Projekte  |
| About Me | `about.html` | Inhalte über die Künstlerpersona: Anfänge, Meilensteine, künftige Ziele |
| Persona | `persona.html` | Übersicht erstellter Illustrationen sowie Charakterreferenzen zur eigenen Erstellung |
| Music | `music.html` | Übersicht aktueller Streaming Dienste und neuster Uploads |
| Videos | `video.html` | Persönliche Favoriten mit Angabe von Rolle innerhalb des kreativen Prozesses |
| Lyrics | `lyrics.html` | Übersicht erarbeiteter Lyrics |
| Equipment | `equipment.html` | Übersicht verwendeter Hard- und Software innerhalb des kreativen Prozesses |
| Contact | `contact.html` | Kontaktformular |
| Privacy Policy | `policy.html` | Aufklärung bzgl. Erhebung von persönlichen Daten durch Kontaktformular |
| Error | `404.html` | Fehlerseite für nicht vorhandene Inhalte |
| Success | `success.html` | Proof of Concept für Nutzerfeedback, sobald Kontaktformular abgeschickt wurde |
___

## Erarbeitungsphase
In dieser Phase wurde das erarbeitete Konzept verfeinert und mithilfe der folgenden Schritte umgesetzt: Iteration, Umsetzung & Evaluation.

#### Verlauf der Phase
**Iteration**
- Inklusion und Umsetzung von Feedback aus Abgabe 1
    - Dateigrößen angepasst
    - YouTube-Embeds korrigiert
    - footer-Element in body eingefasst
    - Metadaten und Texte bereinigt
    - Radiobutton in Checkbox umgewandelt (`contact.html`)
    - Pfeilnavigation korrigiert

**Umsetzung**
- Planung der Workload mit 80/20-Methode
- Implementierung von Komponenten mittels HTMX
- Auf- und Ausbau von Navigation, Footer, Dropdowns und Pfeilnavigation
- Seitenweiser Auf- und Ausbau von allen weiteren Seiten inkl. Einbringung von Ideen (siehe Seitenübersicht)
- Aufteilung der styles.css in Seiten spezifische css-Dateien
- Umsetzung eines Breakpoints (800px / Tablet)

**Evaluation**
- Die in der ersten Phase erarbeiteten Gestaltungslösungen für videos, lyrics, goodguy, equipment und contact passten nur bedingt zum umgesetzten Stil der Seite und wurden iterativ überarbeitet

#### Seitenübersicht

| Page | Content
|------|-----|
| *NEU* Good Guy | Ausarbeitung einer neuen Seite mit Translyrics und YouTube-Video Embed. Bei der Erarbeitung kam die Idee auf, dass Read-/Sing-Along möglich sein sollte. Somit wurde das Video zunächst sticky gemacht, um sowohl das Video als auch den Lyrics gleichzeitig sehen zu können |
| Music | Thematisch passendes Hintergrundvideo mit Pause-/Play-Button inkl. eingebettetes YouTube-Video mit Titel und Rolle |
| Lyrics | Neue Gestaltunglösung zur Vereinheitlichung der Stilrichtung, inkl. „coming soon“ statt Weiterleitung auf `404.html` |
| Equipment | Neu Gestaltunglösung in Anlehnung an `lyrics.html` & `persona.html` |
| Kontakt | Neue Gestaltunglösung zur Vereinheitlichung der Stilrichtung |

Verworfen: Pause-/Play-Button, mit dem über die Startseite Vogelgesang abgespielt wurde.
Dieser wurde letztendlich für `music.html` so angepasst, dass das Hintergrundvideo pausiert werden kann.

___

## Finalisierungsphase
In dieser Phase wurde das Konzept und die damit verknüpfte Webpräsenz finalisiert und mittels Tools auf Barrierefreiheit geprüft. Dabei wurden folgende Schritte durchlaufen: Iteration, Brainstorming, Umsetzung & Evaluation.

#### Verlauf der Phase
**Iteration**
- Inklusion und Umsetzung von Feedback aus Abgabe 2
    - Umwandlung von div-tags in passenderere tags
    - Umwandlung von img in figure
    - Anpassung der verwedeten Dateitypen in modernere Formate
    - Implementierung von defer
    - Formularvalidierung inkl. Fehlertexte
    - Von px auf rem
    - CSS Nesting
    - Assets und Code bereinigt

**Brainstorming**
- Recherche und Priorisierung von weiteren Features

**Umsetzung**
- Implementierung von Dark Mode
- Implementierung von Mehrsprachigkeit
- Implementierung von vergrößerbaren Illustrationen

**Evaluation**
- Barrierefreiheitsanalyse mit WAVE und Lighthouse

#### Seitenübersicht inkl. Abwandlungen

| Page | Content
|------|-----|
| Persona & Equipment | Subtiler Hover für Illustrationen, um diese zu erweitern |
| Good Guy | Verfeinerung des Layouts -> Anstatt das Video sticky zu machen wurde nun das Layout an Persona / Equipment angelehnt |
| Music | Aufgrund der Barrierefreiheitsanalyse wurde der Kontrast hier angepasst |
| Videos | Verfeinerung des Layouts -> Implementierung von einem "Videoplayer", wo das ausgewählte Video sichtbar und erkenntlich markiert wird, während die anderen jederzeit (separat) ausgewählt werden können |
| Kontakt | Implementierung von einer Validierung inkl. Errortexte bei fehlenden Eingaben |

## Ergebnisse der Barrierefreiheitsanalyse
Für diese Barrierefreiheitsanalyse wurden WAVE (Browsererweiterung) in einem Zen Browser und Lighthouse in Edge verwendet.

**Desktop (1920 x 1080px)**

| Page | WAVE | Lighthouse (Leistung / Barrierefreiheit / Best Practices)
|------|-----|-----|
| Start | 7,6 | 97 / 100 / 100 |
| About Me | 7,9 | 97 / 100 / 100 |
| Persona | 7,9 | 97 / 94 / 100 |
| Music | 6,4 | 99 / 100 / 100 |
| Videos | 7,9 | 99 / 100 / 100 |
| Lyrics | 5,5 | 100 / 100 / 100 |
| Good Guy | 5,5 | 100 / 100 / 100 |
| Equipment | 8,2 | 97 / 94 / 96 |
| Contact | 7,6 | 98 / 100 / 100 |
| Privacy Policy | 8,2 | 100 / 100 / 100 |
| Error | 7,6 | 98 / 100 / 100 |
| Success | 7,6 | 98 / 100 / 100 |

**Mobile (375 x 800px)**

| Page | WAVE | Lighthouse (Leistung / Barrierefreiheit / Best Practices)
|------|-----|-----|
| Start | 10 | 64 / 100 / 100 |
| About Me | 10 | 55 / 100 / 100 |
| Persona | 10 | 56 / 94 / 100 |
| Music | 7,6 | 78 / 100 / 100 |
| Videos | 10 | 71 / 100 / 100 |
| Lyrics | 10 | 69 / 100 / 100 |
| Good Guy | 10 | 74 / 100 / 100 |
| Equipment | 10 | 52 / 94 / 96 |
| Contact | 9,4 | 59 / 100 / 100 |
| Privacy Policy | 10 | 84 / 100 / 100 |
| Error | 10 | 65 / 100 / 100 |
| Success | 10 | 65 / 100 / 100 |
___

## Projektübersicht
Der finale Stand der Webpräsenz, gegliedert nach Layout, Interaktion, Technik und Qualitätssicherung.

#### Layout
- Angestrebtes Bento-Grid wurde mittels eines Desktop-Raster mit 12.5rem 1fr 1fr (Navigation, Inhalt, Hero-Frame) und Zeilen mit minmax(0, 1fr) realisiert
- Innerhalb des Grids scrollt lediglich der Inhalt der Pages und nicht die gesamte Seite (100dvh, overflow)
- Custom Properties (--content-row und --footer-row) steuern, in welcher Zeile Inhalt und Footer liegen. Seiten ohne Hero-Frame setzen nur die Variablen neu, statt jede Regel zu duplizieren
- Jede Seite folgt über einen Hero-Frame einem eigenen dekorativen Thema (Booklet-Gedanke)

#### Responsivität
Tablet: max-width: 50em (800 px) /// Mobile: max-width: 25em (400 px)
- Die Breakpoints umfassen zwei Spalten mit auto-Zeilen für Logo, Navigation, Hero und Footer sowie einer flexiblen Inhaltszeile (minmax(0, 1fr))
- Die Navigation wird zur horizontal umbrechenden Leiste. Die Dropdowns sind dauerhaft aufgeklappt
- Die Position von Sprachumschalter und Dark-Mode-Schalter wurde für Mobile verschoben, sodass sie sich nicht überlagern
- Spezifische Seiten haben individuelle Layouts erhalten:
    - Videos: einspaltig mit den Bereichen stage, info, thumbs
    - Good Guy: Video oben, scrollende Lyrics darunter
    - Equipment: Typ und Name untereinander
    - About: einspaltiger Text (auf Desktop zweispaltig)
- Typografie und Abstände sind durch rem skalierbar, Videohöhe über clamp()

#### Features
| Feature | Umsetzung
|------|-----|
| Durchblättern | Navigation mit Pfeiltasten inkl. gesonderter Steuerung für contact.html, damit Tippen im Textfeld nicht die Seite wechselt |
| Pfeil-Buttons | Zurück/Weiter auf jeder Seite |
| Dropdown-Navigation | About und Music, per Hover und Tastaturfokus (:focus-within) |
| Dark Mode | Toggle, erkennt beim ersten Besuch die Systemeinstellung |
| Mehrsprachigkeit | Toggle für Englisch und Deutsch |
| Illustrationen vergrößern | Klick auf das Hero-Bild blendet den Textbereich aus, Cursor wechselt zwischen zoom-in und zoom-out (Persona, Equipment) |
| Hintergrundvideo | Pause/Play-Button auf music.html |
| Videoplayer | Auswahl über Thumbnails auf videos.html, aktives Video wird markiert |
| Read-/Sing-Along | Video und Lyrics gleichzeitig sichtbar auf goodguy.html |
| Kontaktformular | Pflichtfelder, Datenschutz-Einwilligung, Validierung mit Fehlertexten, Weiterleitung auf success.html |

**Verworfene Interaktionen**
- Drag-and-Drop für persona.html: zusätzliche Icons wiesen nur bedingt auf die Interaktion hin und waren teils störend. Ersetzt durch Point-and-Click direkt auf den Illustrationen mit subtilem Hover-Effekt
- Vogelgesang-Button auf der Startseite: wegen Doppelung zum Hintergrundvideo auf music.html verworfen

#### Barrierefreiheit
- Semantisches HTML und eindeutige Überschriftenstruktur
- Tastaturbedienbarkeit: Dropdowns über :focus-within, Pfeiltasten-Navigation, alle Aktionen über Buttons und Links erreichbar
- Sichtbarer Fokus: :focus-visible mit Outline und zusätzlichem Schatten in Textfarbe, damit der Fokus auf hellen und dunklen Hintergründen erkennbar bleibt
- ARIA: aria-current="page" in der Navigation, aria-pressed beim Sprachumschalter, aria-expanded und aria-controls beim Vergrößern der Illustrationen, aria-label am Dialog, aria-labelledby an den Bereichen
- visually-hidden für Texte, die nur Screenreader benötigen (z. B. Namen der Streaming-Dienste neben den Icons)
- Alternativtexte für alle Bilder
- Erhöhter Kontrast auf music.html, Hintergrundvideo pausierbar
- Dark Mode respektiert die Systemeinstellung
- Eindeutige IDs


## Fazit
Das Ergebnis des 3-monatigen Creative Labs ist, wie in der Konzeptionsphase angestrebt, eine Webpräsenz für die Künstlerpersona jen. Aus dem ursprünglichen Konzept ist eine vollwertige Website entstanden, die neben den geplanten Funktionen weitere umfasst, die erst durch das hinzugewonnene Wissen möglich wurden.

Da zu Beginn des Labs nur grundlegende Kenntnisse in HTML, CSS und JavaScript vorlagen, war das Projekt eine große Herausforderung, die ich mit viel Motivation und Liebe für das gewählte Thema gemeistert habe. Dabei habe ich gelernt, dass ich meine Arbeitsweise grundlegend strukturierter gestalten muss, um auch bei großen und (mir noch fremd vorkommenden) komplexen Projekten den Überblick zu behalten und die Qualität des Ergebnisses zu sichern. Zugleich hat mir das Projekt gezeigt, wie vielseitig Programmieren ist und wie viel Freude es machen kann; auch wenn zuvorderst viel schief geht.

Als nächsten Schritt plane ich, mein eigenes Portfolio ebenfalls mit HTML, CSS und JavaScript umzusetzen, um das Erlernte in einem neuen Kontext direkt anzuwenden und zu festigen, in der Hoffnung, dass mich diese Skills sowohl persönlich als auch beruflich weiterbringen.