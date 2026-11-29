# Creative Lab: Web-Programmierung (DLBUXPWP01)

Im Rahmen des Creative Labs „Web-Programmierung“ für den B.A. UX-Design an der IU Internationale Hochschule wurde eine responsive Website für die Künstlerpersona [jen](https://www.youtube.com/@xunreachablee) umgesetzt. Das Gestaltungskonzept orientiert sich an einem Album-Booklet und verbindet Inhalte mit Illustrationen mittels eines Bento-Grids.

Technologien: Figma, Git/GitHub, Media Queries, HTML, CSS, JavaScript und HTMX <br>
[Live-Pages](https://iu-webprogrammierung.github.io/2026-09-website-jendoescoding-ui/) · [Figma-Datei](https://www.figma.com/design/ebjMQUW34owW2KuN6oWJDJ/Web-Programmierung?node-id=0-1&t=KXtZlQXSAG1KD8rG-1)

#### Projektstruktur
```
├── index.html, about.html, persona.html, music.html, videos.html,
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

#### git-Workflow
- Versionsverwaltung erfolgte mittels Git/GitHub
- Für jedes Feature, jede Abwandlung o.ä. wurde ein Commit definiert und dieser direkt im main-Branch gepusht.
- Änderungen aufgrund vom gegebenen Feedback oder der Barrierefreiheitanalyse wurde gesondert dokumentiert, committet und gepushed. 
___

### Inhaltsverzeichnis

- [Konzeptionsphase](https://github.com/IU-Webprogrammierung/2026-09-website-jendoescoding-ui#Konzeptionsphase)
- [Erarbeitungsphase](https://github.com/IU-Webprogrammierung/2026-09-website-jendoescoding-ui#Erarbeitungsphase)
- [Finalisierungsphase](https://github.com/IU-Webprogrammierung/2026-09-website-jendoescoding-ui#Finalisierungsphase)
- [Projektübersicht](https://github.com/IU-Webprogrammierung/2026-09-website-jendoescoding-ui#Projektübersicht)

___

## Konzeptionsphase
In dieser Phase wurden für die Erarbeitung eines Konzepts die folgenden Schritte durchlaufen: Recherche, Entwurf, Umsetzung.

### Verlauf der Phase
**Recherche**
- Sammlung bisheriger Release-Illustrationen und Auswahl eines stilprägenden Hero-Bildes (heroimagejen.avif)
- Brainstorming in Notion (z. B. infrage kommende Inhalte wie u.a. Fotogalerie, FAQ zum kreativen Prozess, Inspiration, ...) und Priorisierung nach Relevanz für Fans, Business Partner und Interessierte
- Layout-Recherche über Pinterest -> daraus entstand die Idee des Album-Booklets inkl. Recherche bzw. Auswahl des Bento-Grids als passende Umsetzung

**Entwurf**
- Entwicklung eines eigenen Logos. Wichtig dabei: Das Logo muss auch in kleinen Größen lesbar sein (bspw. als Wasserzeichen und/oder auf Album-Covern)
- Erstellung einer Sitemap -> Netzstruktur, um von jeder Seite aus beliebig zu springen.
- Erstellung von Skizzen, die anschließend in Wireframes in Figma (zunächst lediglich für Desktop) abgeleitet wurden

Erkenntnis aus den Wireframes: Ideen wie die Galerie lassen sich passiv über einen Hero-Frame auf (fast) jeder Seite einbringen, um so jede Seite zu individualisieren

**Umsetzung**
- Einrichtung von GitHub und GitHub Pages mithilfe von Live-Tutorium
- Grobe Überführung in HTML und CSS in Visual Studio Code

### Seitenübersicht

| Page | File-Name | Content
|------|-----|-----|
| Start | `index.html` | Startpunkt und Übersicht aktueller Projekte |
| About Me | `about.html` | Inhalte über die Künstlerpersona: Anfänge, Meilensteine, künftige Ziele |
| Persona | `persona.html` | Übersicht erstellter Illustrationen sowie Charakterreferenzen zur eigenen Erstellung |
| Music | `music.html` | Übersicht aktueller Streaming Dienste und neuster Uploads |
| Videos | `video.html` | Persönliche Favoriten mit Angabe von Rolle innerhalb des kreativen Prozesses |
| Lyrics | `lyrics.html` | Übersicht von eigenen Translyrics |
| Equipment | `equipment.html` | Übersicht verwendeter Hard- und Software innerhalb des kreativen Prozesses |
| Contact | `contact.html` | Kontaktformular |
| Privacy Policy | `policy.html` | Aufklärung bzgl. Erhebung von persönlichen Daten durch Kontaktformular |
| Error | `404.html` | Fehlerseite für nicht vorhandene Inhalte |
| Success | `success.html` | Proof of Concept für Nutzerfeedback, sobald Kontaktformular abgeschickt wurde |
___

## Erarbeitungsphase
In dieser Phase wurde das erarbeitete Konzept verfeinert und mithilfe der folgenden Schritte umgesetzt: Iteration, Umsetzung & Evaluation.

### Verlauf der Phase
**Iteration**
Inklusion und Umsetzung von Feedback aus Abgabe 1
- Angepasst der Dateigrößen der Assets
- Korrektur YouTube-Embed & Pfeilnavigation
- footer-Element in body eingefasst
- Bereinigung der Metadaten und Texte
- Umwandlung von Radiobutton zu Checkbox (`contact.html`)

**Umsetzung**
- Weitere Planung der Workload mittels 80/20-Methode
- Implementierung von Komponenten mittels HTMX (als Teil des dritten Live-Tutorium)
- Auf- und Ausbau von Navigation inkl. Dropdowns Transitions, Footer und Pfeilnavigation
- Weiterer Auf- und Ausbau von allen noch fehlenden Seiten inkl. Iterationen von Ideen (siehe Seitenübersicht II)
- Implementierung einer einzelnen Lyrics-Seite (`goodguy.html`) als Proof of Concept
- Aufteilung der styles.css in Seiten spezifische css-Dateien
- Umsetzung eines Breakpoints (800px / Tablet)

**Evaluation**
- Die in der Konzeptionsphase erarbeiteten Layouts für videos, lyrics, equipment und contact passten nur bedingt zum wirklich umgesetzten Stil. Somit wurden diese Seiten allesamt iterativ überarbeitet

### Seitenübersicht II

| Page | Content
|------|-----|
| *NEU* Good Guy | Ausarbeitung einer Lyric-Seite inkl. YouTube-Video Embed. Bei der Erarbeitung kam die Idee auf, dass ein Read-/Sing-Along möglich sein soll. Somit wurde das Video zunächst sticky gemacht, um sowohl das Video als auch den Lyrics beim Scrollen sehen zu können |
| Music | Implementierung von einem thematisch passenden Hintergrundvideo inkl. Pause-/Play-Button sowie YouTube-Embed mit Titel und Rolle |
| Lyrics | Neue Gestaltunglösung zur Vereinheitlichung der Stilrichtung, inkl. „coming soon“ statt Weiterleitung auf `404.html` |
| Equipment | Neu Gestaltunglösung in Anlehnung an `lyrics.html` & `persona.html` |
| Kontakt | Neue Gestaltunglösung zur Vereinheitlichung der Stilrichtung |

*Verworfen:* Pause-/Play-Button, mit dem über die Startseite Vogelgesang abgespielt wurde.
Dieser wurde letztendlich für `music.html` so angepasst, dass das Hintergrundvideo pausiert werden kann.

___

## Finalisierungsphase
In dieser Phase wurde das Konzept und die damit verknüpfte Webpräsenz finalisiert und mittels WAVE und Lighthouse auf Barrierefreiheit geprüft. Dabei wurden folgende Schritte durchlaufen: Iteration, Brainstorming, Umsetzung & Evaluation.

### Verlauf der Phase
**Iteration**
Inklusion und Umsetzung von Feedback aus Abgabe 2
- Unwandlung von div-tags in passenderere tags
- Umwandlung von img in figure
- Anpassung der verwedeten Dateitypen in modernere Formate (AVIF)
- Implementierung von defer
- Formularvalidierung
- Umwandlung von Größen: von px auf rem
- Verwendung von CSS Nesting
- Bereinigung von Assets und Code

**Brainstorming**
- Recherche und Priorisierung von weiteren Features

**Umsetzung**
- Implementierung von Dark Mode
- Implementierung von Mehrsprachigkeit
- Implementierung von vergrößerbaren Illustrationen
- Erstellung und Implementierung eines Favicons

**Evaluation**
- Barrierefreiheitsanalyse mit WAVE und Lighthouse

### Seitenübersicht III

| Page | Content
|------|-----|
| Alle Seiten | Implementierung von einem Dark Mode. Assets wie u.a. das Logo sowie die Pfeile der Navigation werden farblich per Filter angepasst |
| Alle Seiten | Implementierung einer Spracheinstellung -> DE/EN. Die Übersetzung wurde mit Schlüsseln und JavaScript realisiert |
| Persona & Equipment | Subtiler Hover für Illustrationen, um diese zu erweitern |
| Good Guy | Verfeinerung des Layouts -> Anstatt das Video lediglich sticky zu machen wurde dieses nun an das Layout von Persona / Equipment in Form eines Hero-Frames angelehnt |
| Music | Aufgrund der Barrierefreiheitsanalyse wurde der Kontrast hier angepasst |
| Videos | Verfeinerung des Layouts -> Implementierung von einem "Videoplayer", wo das ausgewählte Video sichtbar und erkenntlich markiert wird, während die anderen jederzeit (separat) ausgewählt werden können |
| Kontakt | Implementierung von Errortexten bei fehlenden Eingaben und der Anforderung, die Checkbox abzuhaken |

*Verworfen:* Zunächst war die Erweiterung der Illustrationen als Drag-and-Drop Feature angedacht. Dabei stellte sich die Umsetzung komplizierter heraus als gedacht. Als Workaround wurde dieses Feature umgewandelt in einen Point-and-Click extend.

## Ergebnisse der Barrierefreiheitsanalyse
Für diese Barrierefreiheitsanalyse wurden die Browserextension "WAVE" in einem Zen Browser und Lighthouse in Edge verwendet. Die Werte, die unten aufgeführt sind, sind die finalen Werten nach insgesamt 2 Überprüfungen und Iterationszyklen.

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
Dieser Abschnitt greift den finalen Stand der Webpräsenz auf und dient als Überblick über das gesamte Projekt und dessen Eigenschaften.

### Layout
Das angestrebte Bento-Grid wurde mittels eines Desktop-Raster mit 12.5rem 1fr 1fr (Navigation, Inhalt, Hero-Frame) und Zeilen mit minmax(0, 1fr) realisiert

**Besonderheiten**
- Innerhalb des Grids scrollt lediglich der Inhalt der jeweiligen Page und nicht die gesamte Seite (100dvh + overflow)
- Custom Properties (--content-row und --footer-row) steuern, in welcher Zeile Inhalt und Footer liegen. Seiten ohne Hero-Frame setzen nur die Variablen neu, statt jede Regel zu duplizieren
- Fast jede Seite verfügt über einen Hero-Frame mit einer individuellen Illustration, die für bereits existierende Musik Releases verwendet wurde

### Responsivität
Für die Webpräsenz wurden insgesamt zwei Breakpoints per Media Query definiert:
Tablet: max-width: 50em (800 px) und Mobile: max-width: 25em (400 px)

**Besonderheiten**
- Die Breakpoints umfassen zwei Spalten mit auto-Zeilen für Logo, Navigation, Hero und Footer sowie einer flexiblen Inhaltszeile (minmax(0, 1fr))
- Die Navigation ist für beide Breakpoints als horizontal umbrechenden Leiste realisiert. Dabei sind die Dropdowns aufgrund fehlendem Hover bei Mobile-Geräten dauerhaft sichtbar
- Die Position von Spracheinstellung und Dark-Mode variiert von 800px und 400px, sodass die beiden Feature sich nicht überlagern
- Typografie und Abstände sind durch rem skalierbar, Videohöhe über clamp()
- Insgesamt vier Seiten haben ein gesondertes Layout erhalten:
    - About: Um eine verbesserte Lesbarkeit zu gewährleisten, wurde aus einem zweispaltigen Layout ein einspaltiges
    - Videos: Um die Auswahl der Videos zu vereinfachen, wurden aus einem zweispaltigen Layout ein einspaltigs inkl. stage, info und thumbnails
    - Good Guy: Um die Lesbarkeit für Read-/Sing-Along zu gewährleisten, wurde das Video als Hero-Frame verankert, sodass der Lyrics darunter scrollt.
    - Equipment: Um die Lesbarkeit zu gewährleisten wurden das Equipment und der Name untereinander aufgelistet

### Überblick aller Features
| Feature | Beschreibung
|------|-----|
| "Durchblättern" | Mithilfe der Pfeiltasten kann die Webpräsenz ähnlich wie ein Booklet durchgeblättert werden. Die Steuerung ist für contact.html gesondert, um das ungewollte Wechseln der Seite zu vermeiden. |
| Dropdown | Hauptmenüpunkte, die über Unterpunkte verfügen über eine Dropdown Transition, die per per Hover und Tastaturfokus (:focus-within) aktiviert wird |
| Theme Toggle | Toggle, um zwischen Light und Dark Mode zu wechseln. Dabei wird erkannt, welche Systemeinstellungen beim ersten Besuch präferiert sind |
| Mehrsprachigkeit | Toggle, um zwischen Englisch und Deutsch zu wechseln. Das ganze wurde mit JavaScript und Schlüssel (data-trans) realisiert |
| Illustrationen erweitern | In den Seiten `persona.html` und `equipment.html` kann per klick das Hero-Bild erweitert werden. Dabei wird der Textbereich ausgeblendet. Der Cursor wechselt zwischen zoom-in und zoom-out |
| Hintergrundvideo | Die Seite `music.html` verfügt über einen Pause/Play-Button, um das Hintergrundvideo (passend zum Musik Release) zu pausieren oder abzuspielen |
| Videoplayer | Die Seite `videos.html` verfügt über einen Videoplayer, welcher das ausgewählte Video hervorhebt und die weiteren per Thumbnail weiterhin auflistet. Es kann beliebig zwischen den Videos gewechselt werden und sogar auf die Streaming-Service Releases geklickt werden. |
| Read-/Sing-Along | Die Seite `goodguy.html` verfügt über ein sinniges Layout, wo sowohl Video als auch Lyrics gleichzeitig sichtbar sind, sodass man beides verfolgen kann |
| Kontaktformular | Die Seite `contact.html` verfügt über Pflichtfelder, einer verpflichtenden Datenschutz-Einwilligung sowie einer Validierung mit Fehlertexten und einer Weiterleitung auf `success.html` |

**Verworfene Interaktionen**
- Drag-and-Drop für `persona.html` (siehe Seitenübersicht III)
- Vogelgesang-Button für `index.html` (Seitenübersicht II)

### JavaScript-Funktionalität
Für die JavaScript logiken wurde lediglich Vanilla JS verwendet.

- Pfeiltasten-Navigation mit Ausnahme für Eingabefelder
- Theme-Toggle inkl. Erkennung der Systemeinstellung
- Spracheinstellung: Übersetzungen über data-trans-Schlüssel, Zustand über aria-pressed
- Point-and-Click Extend: Vergrößern und Verkleinern der Illustrationen von `persona.html` und `equipment.html` (aria-expanded)
- Pause-/Play-Button des Hintergrundvideos in `music.html`
- Videoauswahl im Videoplayer in `videos.html`
- Formularvalidierung mit Fehlertexten und Weiterleitung auf `success.html` in `contact.html`

### Refactorings
- Teilung von styles.css in Erarbeitungsphase. Dabei erhielten alle Seiten unter css/pages/ individuelle css-Dateien.
- Nachträgliche Einführung von CSS Nesting
- Umwandlung von px zu rem
- Bereinigung von HTML (passendere Tags, figure statt img, footer im body), Metadaten und Texten
- Anpassung der Dateiformate -> moderner (AVIF) inkl. Anpassung von Dateigrößen und Bereinigung ungenutzter Assets
- Zentrale Steuerung des Rasters über Custom Properties statt duplizierter Regeln
- Wiederverwendbare Komponenten über HTMX statt Duplikaten in jeder Seite
- Icons und Logo im Dark Mode über einen Filter statt separater Grafiken

### Eigenschaften für Barrierefreiheit
- Semantisches HTML und eindeutige Überschriftenstruktur
- Tastaturbedienbarkeit: Dropdowns über :focus-within, Pfeiltasten-Navigation, alle Aktionen über Buttons und Links erreichbar
- Sichtbarer Fokus: :focus-visible mit Outline und zusätzlichem Schatten in Textfarbe, damit der Fokus auf hellen und dunklen Hintergründen erkennbar bleibt
- ARIA: aria-current="page" in der Navigation, aria-pressed beim Sprachumschalter, aria-expanded und aria-controls beim Vergrößern der Illustrationen, aria-label am Dialog, aria-labelledby an den Bereichen
- visually-hidden für Texte, die nur Screenreader benötigen (z. B. Namen der Streaming-Dienste neben den Icons)
- Alternativtexte für alle Bilder
- Wahrung von Kontrast
- Bewegliche Elemente individualisierbar bzw. pausierbar
- Theme Toggle wahrt Systemeinstellung
- Eindeutige IDs
- Geprüft mit WAVE und Lighthouse

## Fazit
Das Ergebnis des 3-monatigen Creative Labs ist, wie in der Konzeptionsphase angestrebt, eine Webpräsenz für die Künstlerpersona jen. Aus dem ursprünglichen Konzept ist eine vollwertige Website entstanden, die neben den geplanten Funktionen weitere umfasst, die erst durch das hinzugewonnene Wissen möglich wurden.

Da zu Beginn des Labs nur grundlegende Kenntnisse in HTML, CSS und JavaScript vorlagen, war das Projekt eine große Herausforderung, die ich mit viel Motivation und Liebe für das gewählte Thema gemeistert habe. Dabei habe ich gelernt, dass ich meine Arbeitsweise grundlegend strukturierter gestalten muss, um auch bei großen und (mir noch fremd vorkommenden) komplexen Projekten den Überblick zu behalten und die Qualität des Ergebnisses zu sichern. Zugleich hat mir das Projekt gezeigt, wie vielseitig Programmieren ist und wie viel Freude es machen kann; auch wenn zuvorderst viel schief geht.

Als nächsten Schritt plane ich, mein eigenes Portfolio ebenfalls mit HTML, CSS und JavaScript umzusetzen, um das Erlernte in einem neuen Kontext direkt anzuwenden und zu festigen, in der Hoffnung, dass mich diese Skills sowohl persönlich als auch beruflich weiterbringen.