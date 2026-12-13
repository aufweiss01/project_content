# Produktrepo (Modul A – document_content)

Modul A aus dem modularisierten DITA-Dokumentenmanagement
(Konfigurationsprotokoll, Abschnitt 7 A). Enthält den produktspezifischen
DITA-Content und muss eigenständig funktionieren – auch ohne eingebundenes
Modul B (`shared_content`). Der Name dieses Repos ist frei wählbar
(Vorbelegung `[kennzeichen]_content` bzw. `project_content`).

## Wofür dieses Repo zuständig ist – und wofür nicht

- **Zuständig:** Produktspezifische Topics (`contents/to.*/`), produkt-
  bezogene Schlüssel (`contents/maps/`), eigene Default-Werte für
  Metadaten (`metadata/valuelists.xml`) und Gestaltung
  (`publishing/design-values.xml`), produktspezifische Terminologie
  (eine Datei `*.tbx` im Repo-Root), Zusammenführen der Namen aus A und B
  (`merge_names.py`) bei eingebundenem B.
- **Nicht zuständig:** DTD-/Referenzprüfung (Modul C), Linkprüfung (D),
  Metadaten-Regelprüfung (E), Terminologieprüfung (F), Benennungsprüfung
  (Q), PDF-/HTML-Publikation (G/H) – A ruft diese Module auf,
  implementiert ihre Logik aber nicht selbst. Titelseite, Impressum und
  kundenweite Warnhinweise liegen in B.

## Struktur

```
[kennzeichen]_content/              bzw. project_content/ (Name frei änderbar)
├── .github/
│   ├── workflows/validate.yml      Pipeline (Module C, D; optional E, F, Q)
│   ├── workflows/branch_guard.yml  Aufruf des Wächters aus Modul J
│   └── CODEOWNERS
├── contents/
│   ├── filters/project.ditaval     Filterregeln für Produktvarianten
│   ├── images/                     Bilder im.[nnn].[thema].[endung]
│   ├── maps/
│   │   ├── reference_collection.ditamap  Sammel-Map (alle Schlüssel)
│   │   ├── project.names.ditamap         produktbezogene Namen
│   │   ├── images.ditamap                Bild-Schlüssel
│   │   ├── links.external.ditamap        externe Links
│   │   ├── links.internal.ditamap        interne Links
│   │   └── relationship_table.ditamap    Beziehungstabelle
│   ├── to.concept/                 c.000.vorlage.dita
│   ├── to.machinery_task/          mt.000.vorlage.dita
│   ├── to.reference/               r.000.vorlage.dita
│   ├── to.task/                    t.000.vorlage.dita
│   ├── to.troubleshooting/         ts.000.vorlage.dita
│   ├── shared/                     B als Submodul (optional, siehe unten)
│   └── project_content.ditamap     Hauptmap (Name frei, weitere möglich)
├── metadata/valuelists.xml         Default-Wertelisten für Modul E
├── publishing/design-values.xml    Default-Gestaltungswerte für G und H
├── .ditaotrc                       Schutz vor dem Überschreiben durch DITA-OT
├── .gitignore
├── merge_names.py                  Namen aus A und B zusammenführen
├── README.md
└── termbase.[kennzeichen].tbx      bzw. termbase.tbx (Name frei änderbar)
```

Offene Punkte werden nicht im Repo geführt, sondern als Tickets im
Projekt. Datei-für-Datei-Dokumentation: `modul_a_struktur.md` (außerhalb
des Repos gepflegt).

## Benennung

Punktnotation wie in B: Kategorien werden durch Punkt getrennt. Leer- und
Sonderzeichen (außer Bindestrich) innerhalb einer Ebene werden durch
Unterstrich ersetzt. Nur ASCII (keine Umlaute, kein ß), durchgehend
Kleinschreibung – Linux-Runner unterscheiden Groß-/Kleinschreibung,
Windows nicht.

| Was | Muster | Beispiel |
|---|---|---|
| Topic | `[typ].[nnn].[thema].dita`, `id` = `[typ].[nnn]` | `t.004.filter_wechseln.dita`, `id="t.004"` |
| Bild | `im.[nnn].[thema].[endung]` | `im.012.pumpe.png` |
| Map | ohne Präfix, in `contents/maps/` | `links.external.ditamap` |

- **Typ-Kürzel:** `c` Concept, `t` Task, `mt` Machinery Task,
  `r` Reference, `ts` Troubleshooting. Das Kürzel muss zum `to.*`-Ordner
  passen.
- **Nummer:** dreistellig (`001`–`999`), getrennt je Typ, eindeutig je Typ
  im Repo, nie wiederverwendet. `000` ist den Vorlagen vorbehalten.
- **`[thema]`** ist frei wählbar und darf später umbenannt werden.
  Eindeutig ist eine Datei allein über Typ und Nummer. Dateien aus B
  tragen zusätzlich `.sh` und unterscheiden sich daher immer von denen
  aus A.
- **Fragmentsammlungen** legt A standardmäßig nicht an; Bausteine kommen
  vom Ursprungsort (B oder ein Topic in A). Bei Bedarf darf A einen
  Ordner `contents/fr.[thema]/` anlegen, Benennung wie Topics.

## Neue Datei anlegen

1. Passende Vorlage kopieren (`contents/to.*/[typ].000.vorlage.dita`).
2. Nächste freie Nummer für diesen Typ wählen und in Dateiname **und**
   `id` eintragen.
3. Titel und Inhalt ausfüllen; Platzhaltertexte ersetzen.
4. In der Hauptmap `contents/project_content.ditamap` per `topicref`
   eintragen (Pfad relativ zur Hauptmap, z. B.
   `<topicref href="to.task/t.004.filter_wechseln.dita"/>`).

Die Vorlagen selbst (Nummer `000`) sind reine Kopiervorlagen und stehen
bewusst in keiner Map. Tragen Sie eine Vorlage nie selbst in eine Map ein
– erst die Kopie mit eigener Nummer.

**PDF erst mit eigenem Topic:** Eine frisch angelegte Hauptmap enthält
noch kein Topic. Die Prüfung (Modul C) läuft fehlerfrei, ein PDF (Modul
G) entsteht aber erst, wenn mindestens ein eigenes Topic eingetragen ist.

## Hauptmap und Sammel-Map

- **`contents/project_content.ditamap`** ist der Einstieg für Prüfung und
  Publikation. Sie enthält `doc-id` und `doc-type` (Pflicht, Modul G
  zeigt sie auf Titelseite und Impressum), die Verweise auf Titelseite
  und Impressum aus B (auskommentiert, siehe unten), die Sammel-Map,
  die Beziehungstabelle und Ihre Topics.
- **Mehrere Dokumente (Hauptmaps):** Jede `.ditamap` direkt unter
  `contents/` ist eine Hauptmap, also ein eigenes Dokument (z. B.
  Betriebs- und Wartungsanleitung aus gemeinsamen Topics). Ein weiteres
  Dokument legen Sie als Kopie der vorhandenen Hauptmap mit neuem Namen
  an. Der Name ist frei; erlaubt sind Buchstaben, Ziffern, `.`, `_` und
  `-` (keine Leerzeichen). Teil-Maps gehören nach `contents/maps/`, nicht
  direkt unter `contents/`. Die Pipeline findet alle Hauptmaps selbst
  und prüft jede einzeln im Mapkontext (Modul C); eine Liste müssen Sie
  nicht pflegen.
- **Test-Maps** für eigene Probeläufe legen Sie als
  `contents/test.[name].ditamap` an. Sie gelten nicht als Hauptmap und
  werden von der Pipeline übersprungen. Vor dem Commit löschen.
- **`contents/maps/reference_collection.ditamap`** bündelt alle Maps mit
  Schlüsseln: Namen, Bilder und Links aus A, dazu die Maps aus B
  (auskommentiert). Neue Schlüssel-Maps hier eintragen, nicht in der
  Hauptmap.
- **`relationship_table.ditamap`** hängt direkt an der Hauptmap, weil
  sie die Querverweise in der Ausgabe steuert und keine Schlüssel
  enthält.

## Namen (`project.names.ditamap`)

- Enthält die produktbezogenen Namen `productname`, `productversion`,
  `businessunit`, `docdate`. Werte eintragen, Platzhaltertexte ersetzen.
- Die kundenweiten Namen (`companyname`, `legalname`, Anschrift,
  `website`, `email`) werden in B gepflegt (`sh.names.ditamap`). In A
  stehen sie nur als auskommentiertes Muster. Kommentieren Sie einen
  davon nur ein,
  - wenn das Produkt abweicht (z. B. Tochterfirma) – dann gewinnt A, oder
  - wenn A ohne B diesen Namen im Fließtext verwendet.
- **Wer gewinnt bei gleichem Namen in A und B:** immer A. In der Pipeline
  sorgt `merge_names.py` dafür (siehe unten); lokal (z. B. in Oxygen)
  ergibt sich dasselbe aus der Reihenfolge in der Sammel-Map, in der
  `project.names` vor `sh.names` steht. Diese Reihenfolge nicht ändern.

## B einbinden (`shared_content` als Submodul)

B liegt immer unter `contents/shared/`. So liegen alle Dateien unterhalb
der Hauptmap; DITA-OT meldet dann kein `[DOTJ036W]` und überschreibt bei
Läufen über die Hauptmap keine Quelldateien.

1. Im Repo-Ordner von A (Eingabeaufforderung):
   ```cmd
   git submodule add https://github.com/[konto]/shared_content.git contents/shared
   ```
   Git legt `.gitmodules` an (`path = contents/shared`).
2. In `contents/project_content.ditamap` die beiden Zeilen für
   Titelseite und Impressum einkommentieren, d. h. `<!-- ` und ` -->`
   am Zeilenanfang und -ende entfernen:
   ```xml
   <topicref href="shared/contents/to.concept/c.sh.001.titlepage.dita" outputclass="titlepage" toc="no"/>
   <topicref href="shared/contents/to.concept/c.sh.002.imprint.dita" outputclass="imprint"/>
   ```
3. In `contents/maps/reference_collection.ditamap` alle fünf Zeilen mit
   `../shared/contents/maps/` ebenso einkommentieren (`sh.names`,
   `sh.images`, `sh.links.external`, `sh.fragments`, `sh.regulations`).
4. In Oxygen die Hauptmap als Root-Map wählen und „Validate and Check
   for Completeness“ ausführen: keine Fehler, keine Meldungen
   `dmv.key.undef` oder `dmv.dup.topic.id`.
5. Änderungen committen, Pull Request gegen `develop`.

**Was aus B kommt und wie es eingebunden wird:**

| Was | Einbindung in A | Beispiel |
|---|---|---|
| Titelseite, Impressum | `topicref` mit `href` in der Hauptmap | siehe Schritt 2 |
| Warnhinweis aus einer Sammlung | `conkeyref` | siehe unten |
| Warnsymbol | `keyref="sh.im.warn"` | `<hazardsymbol keyref="sh.im.warn">` |
| Kundenweiter Name | `<ph keyref="..."/>` | `<ph keyref="companyname"/>` |

Warnhinweis aus B einbinden: Das einbindende Element braucht laut DTD
ein `messagepanel`; der Inhalt wird beim Build durch den Baustein aus B
ersetzt.

```xml
<hazardstatement conkeyref="sh.warn.electrical/beispiel">
  <messagepanel><typeofhazard/><howtoavoid/></messagepanel>
</hazardstatement>
```

Nie einbinden: die Hauptmap von B (`shared_content.ditamap`) und die
Vorlage `project.names.ditamap` aus B – sonst erscheinen Titelseite und
Impressum doppelt bzw. kommen Platzhalterwerte in den Build.

**A ohne B:** Ohne eingebundenes B bleiben die Zeilen auskommentiert.
Aktive Verweise auf fehlende Dateien ergeben `[DOTX008E]` und blockieren
die Prüfung. Das PDF hat dann nur die Standard-Titelseite mit dem
Map-Titel und kein Impressum.

**Wird eine Datei in B umbenannt oder verschoben**, bricht der Build in A
mit `[DOTX008E]` ab. Das ist gewollt: Prüfen Sie die Änderung in B und
passen Sie den Pfad in A an.

## Einrichtung

```cmd
modul_a.bat [Kontoname] ["Handle1 Handle2 ..."] [Kennzeichen]
```

Legt den Repo-Ordner neben der `.bat`-Datei an (nicht im aktuellen
Arbeitsverzeichnis der Eingabeaufforderung) und bricht ab, wenn er bereits
existiert. Die Dateien `merge_names.py`, `readme_a.md`, `validate_a.yml`
und `branch_guard_a.yml` müssen im selben Ordner wie `modul_a.bat`
liegen.

Das Skript nimmt **drei Werte**, als Parameter oder per Abfrage beim
Start:

1. **Konto der Module** (Parameter 1): das GitHub-Konto, in dem die Module
   C bis Q liegen. Der Name wird automatisch in die sechs `uses:`-Zeilen
   (fünf in `validate.yml`, eine in `branch_guard.yml`) eingesetzt.
2. **Code Owner** (Parameter 2): ein oder mehrere GitHub-Handles, die
   Pull Requests freigeben dürfen, durch Leerzeichen getrennt und in
   Anführungszeichen. Leer bzw. Enter = Konto aus Parameter 1. Alle
   Handles werden in `CODEOWNERS` für `*` und `/.github/` eingetragen.
3. **Produktkennzeichen** (Parameter 3, optional): belegt den Ordnernamen
   `[kennzeichen]_content` und die Termbase `termbase.[kennzeichen].tbx`
   vor. Leer bzw. Enter = `project_content` und `termbase.tbx`. Erlaubt
   sind Kleinbuchstaben, Ziffern, Unterstrich und Bindestrich, höchstens
   50 Zeichen. Empfehlung: der Wert von `@product`.

Beispiel: `modul_a.bat mein-konto "" product_a` erzeugt
`product_a_content` mit `termbase.product_a.tbx` (bei leerem zweiten Wert
fragt die Datei nach den Code Ownern; Enter übernimmt das Konto).

Konto und Handles dürfen nur Buchstaben, Ziffern und Bindestrich enthalten
(ohne `@`), höchstens 39 Zeichen, kein Bindestrich am Anfang oder Ende.
Bei ungültiger Eingabe bricht die `.bat` ab, bevor etwas angelegt wird.
**Code Owner brauchen Schreibrecht im Repo.** Teams
(`@organisation/team`) müssen von Hand in `CODEOWNERS` eingetragen werden.
Für das Einsetzen wird PowerShell benötigt (unter Windows vorhanden).

**Nach dem Anlegen zu erledigen:**

- Platzhaltertexte in `project.names.ditamap` und in der Termbase
  ersetzen; Titel der Hauptmap anpassen (erscheint ohne B als Titel der
  Standard-Titelseite).
- In allen Topics sind die `audience`-Attribute und `lifecycle-stage` im
  Prolog absichtlich leer – redaktionell befüllen.
- `metadata/valuelists.xml`: Werte für `@product` festlegen
  (Namenskonvention als Kommentar in der Datei).
- Optionale Prüfmodule einschalten (siehe „Optionale Module einschalten“).
- Ggf. B einbinden (siehe oben); Branch-Schutz einrichten (siehe unten).

## Namen nachträglich ändern

Repo-Name und Termbase-Name sind nur vorbelegt. Sie lassen sich jederzeit
und unabhängig voneinander ändern (z. B. Termbase für eine Produktfamilie,
Repo für ein Produkt). Kein Werkzeug leitet den einen Namen aus dem
anderen ab; **Workflows müssen nicht angepasst werden.**

- **Lokaler Repo-Ordner:** einfach umbenennen (Oxygen-Projekt bzw.
  Editoren vorher schließen).
- **GitHub-Repo:** Settings > General > Repository name. GitHub leitet die
  alte Adresse weiter; den lokalen Verweis trotzdem aktualisieren:
  `git remote set-url origin https://github.com/[konto]/[neuer-name].git`.
- **Termbase:** mit `git mv` umbenennen, z. B.
  `git mv termbase.tbx termbase.produktfamilie_x.tbx`. Der Name ist frei,
  er muss nur auf `.tbx` enden; im Repo-Root darf genau eine Datei
  `*.tbx` liegen. `validate.yml` sucht die Datei über die Endung selbst
  und bricht bei keiner oder mehreren Dateien mit einer Meldung ab.
- **Hauptmap:** darf mit `git mv` umbenannt werden, solange sie direkt
  unter `contents/` bleibt und nur Buchstaben, Ziffern, `.`, `_` und `-`
  enthält. `validate.yml` findet jede `.ditamap` direkt unter
  `contents/` selbst. Den Produktnamen tragen Sie im Map-Titel ein.

## Schutz vor dem Überschreiben (`.ditaotrc`)

DITA-OT 4.4 kann bei den Ausgaben `dita` und `html5` Quelldateien
überschreiben, wenn die Eingabedatei per `conref`/`conkeyref` oder
Schlüssel auf Dateien außerhalb ihres Ordners verweist (Konfigurations-
protokoll, Abschnitt 4). `.ditaotrc` setzt
`clean-preprocess.use-result-filename=false` und verhindert das, **wenn
der Befehl `dita` aus dem Repo-Ordner gestartet wird.** Datei nicht
löschen. Für andere Wege (Start aus einem anderen Ordner, Oxygen) siehe
die Anleitung zum Schutz vor dem Überschreiben. Lokal beschädigte Dateien
(fehlende DOCTYPE-Zeile) mit `git restore` bzw. `git submodule update
--force` zurückholen.

## Bereits angelegtes Repo (alte Struktur mit `docs/`)

`modul_a.bat` nicht im bestehenden Repo ausführen. Die neue Struktur lässt
sich nicht automatisch übertragen, weil echte Inhalte umgezogen und
Querverweise angepasst werden müssen. Vorgehen:

1. In einem leeren Ordner neu erzeugen (gleiche Werte für Konto und Code
   Owner, ggf. Kennzeichen). Das Ergebnis dient als Vorlage.
2. Im lokalen Klon des bestehenden Repos einen eigenen Branch anlegen.
3. Unverändert übernehmen: `.github/workflows/validate.yml` (neue Pfade),
   `.github/workflows/branch_guard.yml`, `.github/CODEOWNERS`,
   `README.md`, `merge_names.py`, `.ditaotrc` sowie aus `contents/` die
   Vorlagen und Maps.
4. Echte Inhalte umziehen – mit `git mv`, damit die Historie erhalten
   bleibt:

   | Bisher | Neu |
   |---|---|
   | `docs/concepts/c_[nnnn]_[thema].dita` (ebenso `tasks/` → `t`, `machinery_tasks/` → `mt`, `references/` → `r`, `troubleshooting/` → `ts`) | `contents/to.concept/c.[nnn].[thema].dita`, `id="c.[nnn]"` (ebenso `to.task/`, `to.machinery_task/`, `to.reference/`, `to.troubleshooting/`) |
   | `docs/project_content.ditamap` | `contents/project_content.ditamap` (Topic-Einträge übernehmen, Pfade anpassen; `topicref` auf `titlepage.dita`/`imprint.dita` durch die Zeilen für B ersetzen) |
   | `docs/reuse/project_names.ditamap` | Werte in `contents/maps/project.names.ditamap` übertragen; kundenweite Namen nur bei Abweichung |
   | `docs/reuse/reusable_image_refs.ditamap` | Keydefs in `contents/maps/images.ditamap` übertragen (`href` relativ zu `contents/maps/`) |
   | `docs/images/*` | `contents/images/im.[nnn].[thema].[endung]` |
   | `docs/links/external_links.ditamap`, `internal_links.ditamap`, `relationship_table.ditamap` | `contents/maps/links.external.ditamap`, `links.internal.ditamap`, `relationship_table.ditamap` |
   | `docs/filters/standard.ditaval` | `contents/filters/project.ditaval` |
   | `docs/reuse/c_/t_/r_/ts_reuse.dita` (nur bei echten Inhalten) | Fragmentsammlung in einem eigenen `contents/fr.[thema]/` |
   | `docs/titlepage.dita`, `docs/imprint.dita` | entfallen – kommen aus B; abweichende Werte in `project.names.ditamap` |
   | `project_termbase.tbx` | `termbase.tbx` bzw. `termbase.[kennzeichen].tbx` |
   | `OPEN_ISSUES.md` | offene Punkte als Tickets erfassen, Datei löschen |

   **Bereits teilweise umgebaute Repos** (z. B. Ordner schon im Singular,
   Termbase schon `termbase.tbx`, `publishing/design-values.xml`
   vorhanden): nur die noch abweichenden Zeilen der Tabelle bearbeiten;
   `metadata/` und `publishing/` bleiben unverändert.

5. **Beim Umbenennen von Topics und IDs** ändern sich Dateiname **und**
   `id`. Danach alle Verweise anpassen: `href` in Maps, `xref`/`link`,
   `conref` (enthalten Dateiname und `id`, z. B.
   `t.004.filter_wechseln.dita#t.004/schritt1`) und Schlüssel-Ziele in
   `links.internal.ditamap`. Suchen Sie im ganzen Repo nach dem alten
   Dateinamen und der alten `id` (in Oxygen: „Find/Replace in Files“).
   Element-IDs innerhalb eines Topics bleiben unverändert.
6. Verweise auf B umstellen: `shared/reuse/…` → Pfade und Schlüssel wie
   unter „B einbinden“ beschrieben (z. B. `warnings/beispiel` →
   `sh.[thema]/beispiel`, `img_warnsymbol_allgemein` → `sh.im.warn`).
   Ein bestehendes Submodul unter `shared/` verschieben:
   `git mv shared contents/shared`.
7. Alte Ordner `docs/` löschen.
8. Prüfen: Hauptmap in Oxygen validieren (Root-Map, „Validate and Check
   for Completeness“); Änderungen per `git diff` kontrollieren; Pull
   Request gegen `develop`.

## `merge_names.py`

Ist B eingebunden, führt `validate.yml` vor der Prüfung durch C
```
python merge_names.py --a contents/maps/project.names.ditamap --b contents/shared/contents/maps/sh.names.ditamap
```
aus. Das Skript schreibt die Namen aus A und B in A's Names-Map (A
gewinnt) – nur im Checkout des Pipeline-Laufs, nie zurück ins Repo. Ein
Lauf genügt, weil die Map über die Sammel-Map in der Hauptmap hängt.
Bekannte Grenze: Bei einem `keydef` mit mehreren Schlüsseln, die sich nur
teilweise mit B überschneiden, wird nicht aufgeteilt (siehe Docstring).
Lokal nicht ausführen – sonst ist A's Names-Map überschrieben (mit
`git restore` zurückholen).

## CI/CD-Pipeline (`validate.yml`)

Trigger: `pull_request` auf `develop` und `main` (Prüfung vor dem Merge)
und `push` auf `develop` (vollständiger Scan nach dem Merge).

Die Pipeline besteht aus vier Jobs. Jeder Job erscheint in GitHub als
eigener Check mit seinem Namen:

| Job (Check) | Module | Läuft |
|---|---|---|
| `validate` | C und D | immer |
| `metadata` | E | nur, wenn `USE_MODULE_E` = `true` |
| `terminology` | F | nur, wenn `USE_MODULE_F` = `true` |
| `naming` | Q | nur, wenn `USE_MODULE_Q` = `true` |

Die optionalen Jobs laufen parallel zu `validate`. Ein abgeschaltetes
Modul wird gar nicht erst geladen; sein Job erscheint als „übersprungen“
(grauer Kreis) und gilt für GitHub als bestanden.

**Job `validate`:**

| Schritt | Was |
|---|---|
| B eingebunden? | prüft `contents/shared/contents/maps/sh.names.ditamap` |
| `merge_names.py` | nur bei eingebundenem B |
| Hauptmaps ermitteln (`Determine main maps`) | jede `.ditamap` direkt unter `contents/`, außer `contents/test.*.ditamap`; keine Hauptmap oder unzulässige Zeichen im Namen: Abbruch mit Meldung |
| Modul C | `root`: alle Hauptmaps, jede einzeln im Mapkontext geprüft; immer voller Lauf; Einzeldatei-Prüfung ohne `contents/shared` |
| Dateien für Modul D | Pull Request: geänderte `.dita`/`.ditamap` (ohne gelöschte); Push: alle |
| Modul D | Pull Request ohne geänderte `.dita`/`.ditamap`: übersprungen (grauer Kreis am Schritt); sonst nur die geänderten Dateien; Push: alle Dateien |

**Job `metadata`:** Modul E, `pfad-b: contents/shared` bei eingebundenem B.

**Job `terminology`:** sucht die Termbase von A (genau eine Datei `*.tbx`
im Repo-Root, Name frei; keine oder mehrere: Abbruch mit Meldung) und ruft
Modul F mit dieser Termbase und ggf. `contents/shared/termbase.sh.tbx` auf.

**Job `naming`:** Modul Q mit `repo: project`; `contents/shared` wird
ausgeschlossen (B prüft sich selbst).

Den Kontonamen in den fünf `uses:`-Zeilen setzt `modul_a.bat` ein. G/H
(Publish) sind ausdrücklich **nicht** Teil dieser Datei. Versionen: C
`v3.0.0`, D, E, F und Q `v1.0.0`.

### Optionale Module einschalten

E, F und Q werden je Repo über eine Repository-Variable eingeschaltet:

1. Im Repo auf GitHub: **Settings > Secrets and variables > Actions**,
   Registerkarte **Variables**.
2. **New repository variable**: Name `USE_MODULE_E` (bzw. `USE_MODULE_F`,
   `USE_MODULE_Q`), Wert `true` (klein geschrieben). Speichern.
3. Abschalten: Variable löschen oder auf einen anderen Wert setzen.

Die Änderung wirkt ab dem nächsten Lauf. Ein Modul muss als Repo nur
existieren, wenn es eingeschaltet ist.

## Branch-Schutz und externe Partner

Externe Partner arbeiten mit der Rolle **Write** direkt in diesem Repo.
Geschützt wird über zwei Mechanismen: Rulesets mit Code-Owner-Freigabe
(GitHub-Einstellungen, keine Dateien) und den Wächter aus Modul J
(`partner_collaboration`), der Pull Requests nach `main` nur von
`develop` oder `hotfix/*` und nur aus diesem Repo zulässt (keine Forks).

**Zugehörige Dateien:**

- `.github/CODEOWNERS` – Code Owner für alle Dateien (`*`) und eigens für
  `/.github/`. Von `modul_a.bat` mit den angegebenen Code-Owner-Handles
  erzeugt; alle Code Owner brauchen Schreibrecht im Repo. Bei
  Organisationen ggf. von Hand auf ein Team (`@organisation/team`)
  umstellen. GitHub liest immer die Fassung auf dem **Zielbranch** des
  Pull Requests – die Datei muss daher auf `develop` **und** `main`
  liegen.
- `.github/workflows/branch_guard.yml` – dünne Aufruferdatei, Trigger
  `pull_request_target` gegen `main`, Job `branch-guard` (Name des
  erforderlichen Checks). Kein Checkout von Pull-Request-Code. Erlaubte
  Quellbranches: Standardwert aus Modul J (`develop,hotfix/*`).

**Erforderliche Checks:**

| Ruleset | Erforderliche Checks |
|---|---|
| `develop-protect` | `validate`, `metadata`, `terminology`, `naming` |
| `main-protect` | `validate`, `metadata`, `terminology`, `naming`, `branch-guard` |

Die Checks der optionalen Module werden immer eingetragen, auch wenn das
Modul abgeschaltet ist: Ein übersprungener Job gilt als bestanden. So
blockiert ein eingeschaltetes Modul bei einem Fehler den Merge, ohne dass
die Rulesets beim Ein- oder Ausschalten geändert werden müssen.

**Einrichtung durch den Administrator – Reihenfolge einhalten:**

1. **Standardbranch** auf `develop` stellen (Settings > General >
   Default branch).
2. `CODEOWNERS`, `validate.yml` und `branch_guard.yml` per Pull Request
   gegen `develop` einbringen.
3. Einmal Pull Request `develop` → `main`, damit die Dateien auch auf
   `main` liegen. Der Wächter läuft bei diesem ersten Pull Request noch
   nicht – `pull_request_target` liest die Workflow-Datei vom Zielbranch,
   und dort liegt sie erst nach diesem Merge.
4. Erst danach in `develop-protect` und `main-protect` die Checks laut
   Tabelle oben als erforderlich eintragen – sie stehen erst nach einem
   ersten Lauf zur Auswahl.
5. `develop-protect` und `main-protect`: Code-Owner-Freigabe verlangen,
   1 Freigabe. Bypass nur für die Rolle „Repository admin“, Modus „nur
   für Pull Requests“ (nötig, weil GitHub Autoren ihre eigenen Pull
   Requests nicht freigeben lässt). Bei einem Repo im persönlichen Konto
   prüfen, ob diese Rolle wählbar ist.
6. Eigenes Ruleset für `hotfix/*` mit „Restrict creations“ – Bypass wie
   oben, damit nur der Administrator Hotfix-Branches anlegt.
7. Settings > Actions > General: Workflows aus Fork-Pull-Requests nur
   nach Freigabe ausführen, Einstellung sinngemäß „Require approval for
   all outside collaborators“ (Bezeichnung kann je nach GitHub-Stand
   abweichen, z. B. „external contributors“).
8. Erst danach Partner einladen (Settings > Collaborators, Rolle
   **Write**). In einem öffentlichen Repo **keinen** `SUBMODULE_PAT`
   hinterlegen – `validate.yml` nutzt dann automatisch den
   `github.token`.

**Hotfix-Ablauf:** Der Administrator legt `hotfix/…` von `main` aus an,
Pull Request `hotfix/…` → `main`, danach von Hand Pull Request `main` →
`develop`, damit die Korrektur auch in `develop` ankommt. Eine
Automatik für die Rückführung ist bewusst zurückgestellt.

**Voraussetzung für private Repos:** Bei GitHub Free wirken Rulesets nur
in öffentlichen Repos. Private Nutzung mit externen Partnern setzt
GitHub Team voraus.

## Wichtige praktische Hinweise

**A muss ohne B funktionieren.** Deshalb führt A eigene, vollständige
Default-Werte in `metadata/valuelists.xml` (`status`/`translation-status`)
und `publishing/design-values.xml` (`heading-color` = `#1A3E5C`).

**Platzhalter-Notation:** Content-Platzhalter verwenden den Satz
„Platzhaltertext - durch echten Baustein ersetzen oder loeschen.“
Der Titel `[Thema]` in den Vorlagen ist durch den echten Titel zu
ersetzen.

**Prolog-Basisvorlage:** Alle Topics führen `audience` (leer),
`othermeta[status]` (Default `draft`) und `othermeta[lifecycle-stage]`
(leer) in `<metadata>`, in der Reihenfolge `audience` → `prodinfo` →
`othermeta`.

**Bekannte Meldungen der Einzeldatei-Prüfung von C (bis Modul C
angepasst ist, Ticket DITA-011):** Die Einzeldatei-Prüfung von C erfasst
das ganze Repo einschließlich `contents/shared/`. Sobald ein Topic einen
Warnhinweis per `conkeyref` einbindet, meldet sie dafür `[DOTJ046E]`
(Schlüssel bei Einzelprüfung unbekannt) – das ist ein Fehler und
blockiert den Pull Request, obwohl das Topic korrekt ist. Maps mit
Verweisen in andere Ordner (z. B. `reference_collection.ditamap` mit
eingebundenem B) erzeugen `[DOTJ036W]` (nur Warnung). Die Prüfung über
die Hauptmap ist davon nicht betroffen.

content test
