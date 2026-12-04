# shared_content

Modul B aus dem modularisierten DITA-Dokumentenmanagement
(Konfigurationsprotokoll, Abschnitt 7 B). Enthält die kundenweit
wiederverwendbaren Inhalte für [Kundenname]: Fragmentsammlungen (Hinweise,
Warnhinweise), Standard-Topics (u. a. Titelseite und Impressum), Bilder,
kundenweite Namen und Terminologie. Wird in Produktrepos (Modul A)
optional als Git-Submodul eingebunden und muss eigenständig prüfbar sein –
auch ohne eingebundenes Produktrepo.

## Wofür dieses Repo zuständig ist – und wofür nicht

- **Zuständig:** Kundenweite Fragmentsammlungen (`contents/fr.*/`),
  Standard-Topics (`contents/to.*/`), Bilder (`contents/images/`),
  kundenweite Schlüssel (`contents/maps/sh.*.ditamap`), die Vorlage für
  die Names-Map der Produktrepos (`contents/maps/project.names.ditamap`),
  kundenweite Override-Werte für Metadaten (`metadata/valuelists.xml`) und
  Gestaltung (`publishing/design-values.xml`), kundenweit verbotene
  Benennungen (`termbase.sh.tbx`).
- **Nicht zuständig:** DTD-/Referenzprüfung (Modul C), Linkprüfung (D),
  Metadaten-Regelprüfung (E), Terminologieprüfung (F), PDF-/HTML-
  Publikation (G/H) – B ruft diese Module auf, implementiert ihre Logik
  aber nicht selbst.

## Struktur

```
shared_content/
├── .github/
│   ├── workflows/validate.yml      Pipeline "B allein" (Module C–F)
│   ├── workflows/branch_guard.yml  Aufruf des Wächters aus Modul J
│   └── CODEOWNERS
├── contents/
│   ├── fr.note/                    Hinweissammlungen (nicht sicherheitsrelevant)
│   │   └── c.sh.000.note.dita      Vorlage
│   ├── fr.warn/                    Warnhinweissammlungen
│   │   └── c.sh.000.warn.dita      Vorlage
│   ├── images/
│   │   ├── iso_7010/               Warnzeichen nach ISO 7010 (leer)
│   │   └── im.sh.000.warn.png      Platzhalter für das Warnsymbol
│   ├── maps/
│   │   ├── sh.names.ditamap        kundenweite Namen (Firmenname, Anschrift …)
│   │   ├── sh.images.ditamap       Bild-Schlüssel
│   │   ├── sh.fragments.ditamap    Schlüssel der Fragmentsammlungen
│   │   ├── sh.links.external.ditamap  externe Links
│   │   ├── sh.regulations.ditamap  Normen und Richtlinien
│   │   └── project.names.ditamap   Vorlage für die Names-Map von A
│   ├── to.concept/
│   │   ├── c.sh.000.vorlage.dita   Vorlage
│   │   ├── c.sh.001.titlepage.dita Titelseite
│   │   └── c.sh.002.imprint.dita   Impressum
│   ├── to.machinery_task/          mt.sh.000.vorlage.dita
│   ├── to.reference/               r.sh.000.vorlage.dita
│   ├── to.task/                    t.sh.000.vorlage.dita
│   ├── to.troubleshooting/         ts.sh.000.vorlage.dita
│   └── shared_content.ditamap      Hauptmap von B
├── metadata/valuelists.xml         Override-Wertelisten für Modul E
├── publishing/design-values.xml    Override-Gestaltungswerte für G und H
├── .gitignore
├── README.md
└── termbase.sh.tbx                 kundenweite Terminologie für Modul F
```

Weitere Fragmentordner (`fr.[thema]/`) legen Sie bei Bedarf selbst an.
Offene Punkte werden nicht im Repo geführt, sondern als Tickets im
Projekt.

## Benennung

Punktnotation: Kategorien werden durch Punkt getrennt. Leer- und
Sonderzeichen (außer Bindestrich) innerhalb einer Ebene werden durch
Unterstrich ersetzt. Nur ASCII (keine Umlaute, kein ß), durchgehend
Kleinschreibung – Linux-Runner unterscheiden Groß-/Kleinschreibung,
Windows nicht.

| Was | Muster | Beispiel |
|---|---|---|
| Topic oder Fragmentsammlung | `[typ].sh.[nnn].[thema].dita`, `id` = `[typ].sh.[nnn]` | `t.sh.004.filter_wechseln.dita`, `id="t.sh.004"` |
| Bild | `im.sh.[nnn].[thema].[endung]` | `im.sh.008.warn.general.png` |
| Map | `sh.[thema].ditamap` | `sh.regulations.ditamap` |

- **Typ-Kürzel:** `c` Concept, `t` Task, `mt` Machinery Task,
  `r` Reference, `ts` Troubleshooting. In `to.*`-Ordnern muss das Kürzel
  zum Ordner passen, in `fr.*`-Ordnern ist jeder Typ erlaubt.
  Hinweis- und Warnhinweissammlungen sind Concept-Topics.
- **Nummer:** dreistellig (`001`–`999`), getrennt je Typ, eindeutig je Typ
  in ganz B (nicht je Ordner), nie wiederverwendet. `000` ist den Vorlagen
  vorbehalten.
- **`[thema]`** ist frei wählbar und darf später umbenannt werden.
  Eindeutig ist eine Datei allein über Typ und Nummer.
- **Ausnahme:** `contents/maps/project.names.ditamap` trägt bewusst kein
  `sh` – der Name entspricht dem Zielnamen in A (siehe unten).

## Neue Datei anlegen

1. Passende Vorlage kopieren (`…000.vorlage.dita` bzw. `…000.note.dita`
   oder `…000.warn.dita`).
2. Nächste freie Nummer für diesen Typ in ganz B wählen und in Dateiname
   **und** `id` eintragen.
3. Titel und Inhalt ausfüllen; Platzhaltertexte ersetzen.
4. Standard-Topic: in `contents/shared_content.ditamap` per `topicref`
   eintragen (für die Prüfung und Vorschau „B allein“).
   Fragmentsammlung: Schlüssel in `contents/maps/sh.fragments.ditamap`
   anlegen (siehe „Schlüssel“).

Die Vorlagen selbst (Nummer `000`) sind reine Kopiervorlagen. Die
Fragmentvorlagen haben keinen Schlüssel und hängen nicht in der Hauptmap,
weil mehrere Vorlagen dieselbe `id` tragen (`c.sh.000`) – Oxygen meldet
sonst `dmv.dup.topic.id`. Tragen Sie eine Vorlage daher nie selbst in
eine Map ein; erst die Kopie mit eigener Nummer.

## Schlüssel

Schlüssel sind für Redakteure sprechend und tragen `sh.` vorn. So
kollidieren sie im Build A+B nie mit Schlüsseln aus A.

| Was | Map | Muster | Beispiel | Verwendung in A |
|---|---|---|---|---|
| Fragmentsammlung | `sh.fragments.ditamap` | `sh.[thema]` | `sh.warn.electrical` → `fr.warn/c.sh.004.warn.electrical.dita` | `conkeyref="sh.warn.electrical/beispiel"` |
| Bild | `sh.images.ditamap` | `sh.im.[thema]` | `sh.im.warn` → `images/im.sh.000.warn.png` | `keyref="sh.im.warn"` |
| Kundenweiter Name | `sh.names.ditamap` | ohne `sh.` | `companyname` | `<ph keyref="companyname"/>` |

Der Schlüssel wird beim Anlegen aus dem Thementeil des Dateinamens
gebildet. Benennen Sie eine Datei später um, bleibt der Schlüssel
unverändert – sonst müssten alle einbindenden Topics in A geändert
werden; nur der `href` in der Map wird angepasst.

Standard-Topics (`to.*`) haben **keine** Schlüssel. A bindet sie per
`href` ein. Wird eine Datei in B umbenannt oder verschoben, bricht der
Build in A deshalb bewusst ab (`[DOTX008E]`) – Anlass, die Änderung zu
prüfen.

## Namen: `sh.names.ditamap` und die Vorlage `project.names.ditamap`

- **`sh.names.ditamap`** ist die einzige Pflegestelle der kundenweiten
  Namen: `companyname`, `legalname`, `street`, `housenumber`,
  `postalcode`, `addressaddition`, `city`, `website`, `email`. Eine
  Änderung erreicht alle Produktrepos, sobald diese den Submodul-Verweis
  auf B aktualisieren.
- **`project.names.ditamap`** ist eine Vorlage für die Names-Map eines
  Produktrepos (A). Sie enthält nur die produktbezogenen Namen
  (`productname`, `productversion`, `businessunit`, `docdate`). Die
  kundenweiten Namen stehen darin nur als auskommentiertes Muster.
- **Beim Anlegen eines Produktrepos** kopieren Sie die Vorlage von Hand
  nach A (`contents/maps/project.names.ditamap`) und tragen die Werte des
  Produkts ein. Kundenweite Namen kommentieren Sie dort nur ein, wenn das
  Produkt abweicht (z. B. Tochterfirma) – bei Überschneidung gewinnt A,
  den Abgleich übernimmt `merge_names.py` in A's Pipeline – oder wenn A
  ohne B einen dieser Namen im Fließtext verwendet.
- Nur die Hauptmap von B bindet die Vorlage ein (damit Titelseite und
  Impressum bei „B allein“ vollständig sind). A bindet die Hauptmap von B
  nie ein, sondern nur einzelne `sh.*.ditamap`; die Vorlage gelangt daher
  nicht in den Build A+B.

## Hauptmap `contents/shared_content.ditamap`

Einstieg für die Prüfung (Modul C) und die Vorschau (Module G/H) „B
allein“. Sie bindet alle Maps aus `contents/maps/` ein, Titelseite und
Impressum (`outputclass="titlepage"` mit `toc="no"` bzw.
`outputclass="imprint"` am `topicref`) und die Vorlagen der `to.*`-Ordner
als normale Topics. Mindestens ein normales Topic ist nötig: Eine Map nur
mit Titelseite und Impressum bricht den PDF-Build mit `[PDFX013F]` ab.
`doc-id` und `doc-type` in `<topicmeta>` liest Modul G für Titelseite und
Impressum.

## Einbindung in A

A bindet B als Submodul ein und verweist auf einzelne Dateien aus B –
nie auf `contents/shared_content.ditamap`:

- Maps per `mapref` (z. B. `sh.names`, `sh.images`, `sh.fragments`).
- Titelseite und Impressum per `topicref` mit `href`, `outputclass` und
  ggf. `toc="no"` am `topicref` in A.
- Fragmente per `conkeyref` (Schlüssel aus `sh.fragments.ditamap`).

Ort des Submoduls und Pfade in A: siehe README von A.

## Einrichtung

```cmd
modul_b.bat [Kontoname] ["Handle1 Handle2 ..."]
```

Legt den Ordner `shared_content` neben der `.bat`-Datei an und bricht ab,
wenn er bereits existiert. Die Dateien `validate_b.yml`,
`branch_guard_b.yml` und `readme_b.md` müssen im selben Ordner wie
`modul_b.bat` liegen.

Das Skript braucht **zwei Werte**, die oft, aber nicht immer gleich sind.
Beide werden als Parameter übergeben oder beim Start abgefragt:

1. **Konto der Module** (Parameter 1): das GitHub-Konto, in dem die Module
   C bis J liegen. Der Name wird automatisch in die fünf `uses:`-Zeilen
   (`validate.yml`, `branch_guard.yml`) eingesetzt; die Vorlagen enthalten
   nur einen Platzhalter.
2. **Code Owner** (Parameter 2): ein oder mehrere GitHub-Handles, die
   Pull Requests freigeben dürfen. Mehrere durch Leerzeichen trennen und
   in Anführungszeichen setzen, z. B. `modul_b.bat mein-konto "mein-konto
   max-muster"`. Ohne Angabe (bzw. mit Enter bei der Abfrage) gilt das
   Konto aus Parameter 1. Alle Handles werden in `CODEOWNERS` für `*` und
   `/.github/` eingetragen.

Jeder Name bzw. Handle darf nur Buchstaben, Ziffern und Bindestrich
enthalten (ohne `@`), höchstens 39 Zeichen, kein Bindestrich am Anfang
oder Ende; bei ungültiger Eingabe bricht die `.bat` ab, bevor etwas
angelegt wird. **Code Owner brauchen Schreibrecht im Repo** – Handles ohne
Schreibrecht ignoriert GitHub. Teams (`@organisation/team`) nimmt die
`.bat` nicht entgegen und müssen von Hand in `CODEOWNERS` eingetragen
werden. Für das Einsetzen wird PowerShell benötigt (unter Windows
vorhanden).

**Nach dem Anlegen zu erledigen:**

- `contents/images/im.sh.000.warn.png` ist nur ein 1×1-Platzhalter, kein
  echtes Warnsymbol – vor dem Produktiveinsatz ersetzen.
- Platzhaltertexte in Vorlagen, Names-Maps und `termbase.sh.tbx` durch
  echte kundenweite Inhalte ersetzen.
- In allen Topics sind die `audience`-Attribute und `lifecycle-stage` im
  Prolog absichtlich leer – redaktionell befüllen.
- `metadata/valuelists.xml`: Werte für `@product` erst bei einem konkreten
  Kundenprojekt festlegen (Namenskonvention als Kommentar in der Datei).
- Branch-Schutz einrichten (siehe „Branch-Schutz und externe Partner“).

## Bereits angelegtes Repo (alte Struktur mit `reuse/` und `links/`)

`modul_b.bat` nicht im bestehenden Repo ausführen. Die neue Struktur
lässt sich nicht automatisch übertragen, weil echte Inhalte umgezogen und
die Verweise in den Produktrepos angepasst werden müssen. Vorgehen:

1. In einem leeren Ordner neu erzeugen (gleiche Werte für Konto und Code
   Owner). Das Ergebnis dient als Vorlage.
2. Im lokalen Klon des bestehenden Repos einen eigenen Branch anlegen.
3. Unverändert übernehmen: `.github/workflows/validate.yml` (neue Pfade),
   `.github/workflows/branch_guard.yml`, `.github/CODEOWNERS`,
   `README.md`, den Ordner `contents/` mit Vorlagen und Maps.
4. Echte Inhalte umziehen (mit `git mv`, damit die Historie erhalten
   bleibt), je Datei eine neue Nummer vergeben und `id` anpassen:

   | Bisher | Neu |
   |---|---|
   | `reuse/warnings/warnings.dita` | `contents/fr.warn/c.sh.[nnn].[thema].dita` als Concept (DOCTYPE und Wurzelelement von `topic` auf `concept`, `body` auf `conbody` ändern) |
   | `reuse/notes/notes.dita` | `contents/fr.note/c.sh.[nnn].[thema].dita` als Concept (wie oben) |
   | `reuse/c_/t_/mt_/r_/ts_reuse.dita` (nur bei echten Inhalten) | Fragmentsammlung in einem eigenen `contents/fr.[thema]/` |
   | `reuse/images/*` | `contents/images/im.sh.[nnn].[thema].[endung]` |
   | `reuse/shared_names.ditamap` | Werte in `contents/maps/sh.names.ditamap` übertragen |
   | `links/external_links.ditamap` | Keydefs in `contents/maps/sh.links.external.ditamap` übertragen |
   | `shared_termbase.tbx` | `termbase.sh.tbx` (`git mv`) |
   | `OPEN_ISSUES.md` | offene Punkte als Tickets erfassen, Datei löschen |

5. Für jede umgezogene Sammlung und jedes Bild einen Schlüssel nach dem
   Schema `sh.[thema]` bzw. `sh.im.[thema]` anlegen. Ein Warnhinweis
   verweist danach per `keyref` auf den neuen Bild-Schlüssel statt auf
   `img_warnsymbol_allgemein`.
6. Alte Ordner `reuse/` und `links/` löschen.
7. Prüfen: Hauptmap `contents/shared_content.ditamap` in Oxygen
   validieren; Änderungen per `git diff` kontrollieren; Pull Request gegen
   `develop`.
8. **Produktrepos danach anpassen:** Jedes A, das B einbindet, verweist
   bisher auf `reuse/…` und auf alte Schlüssel (`warnings/beispiel`,
   `c_reuse/…`, `img_warnsymbol_allgemein`). Diese Verweise in A auf die
   neuen Pfade und Schlüssel umstellen, bevor A den Submodul-Verweis auf
   den neuen Stand von B aktualisiert – sonst schlägt die Prüfung in A
   fehl.

## CI/CD-Pipeline (`validate.yml`)

Trigger: `pull_request` auf `develop` und `main` (inkrementelle Prüfung
vor dem Merge) und `push` auf `develop` (vollständiger Scan nach dem
Merge). Bei Pull Requests gegen `main` ist der Job `validierung`
erforderlicher Check. Ruft Modul C (`root: contents/shared_content.ditamap`,
immer voller Lauf), Modul D (`--files`/`--input` je nach Event) sowie
optional Module E/F auf (`vars.USE_MODULE_E` / `vars.USE_MODULE_F`;
F mit `geteilte-termbase: termbase.sh.tbx`). Den Kontonamen in den vier
`uses:`-Zeilen setzt `modul_b.bat` ein (siehe „Einrichtung“). Die Version
von Modul C ist `v1.0.1`, die von D, E, F `v1.0.0`.

**Bekannte Warnung:** Sobald `contents/maps/sh.fragments.ditamap` einen
Schlüssel enthält, meldet die Einzeldatei-Prüfung von C dafür
`[DOTJ036W]` (Datei außerhalb des Ordners der geprüften Map), weil die
Map in `maps/` liegt und auf `../fr.*/` verweist. Im frisch angelegten
Repo (noch ohne Schlüssel) tritt sie nicht auf. Das ist nur eine Warnung und blockiert nicht; die
transitive Prüfung über die Hauptmap meldet sie nicht.

**Achtung bei lokaler Prüfung:** In diesem Fall schreibt DITA-OT 4.4
(`-f dita`) die normalisierte Fassung der Fragmentsammlungen **über die
Quelldateien** in `contents/fr.*/`. In der Pipeline betrifft das nur den
temporären Checkout. `validate_dita.py` von Modul C daher nicht direkt
im eigenen Arbeitsordner ausführen, sondern nur auf einer Kopie – bis
Modul C selbst auf einer Kopie prüft (Folgeticket für Modul C).

## Branch-Schutz und externe Partner

Externe Partner arbeiten mit der Rolle **Write** direkt in diesem Repo.
Geschützt wird über zwei Mechanismen: Rulesets mit Code-Owner-Freigabe
(GitHub-Einstellungen, keine Dateien) und den Wächter aus Modul J
(`partner_collaboration`), der Pull Requests nach `main` nur von
`develop` oder `hotfix/*` und nur aus diesem Repo zulässt (keine Forks).

**Zugehörige Dateien:**

- `.github/CODEOWNERS` – Code Owner für alle Dateien (`*`) und eigens für
  `/.github/`. Von `modul_b.bat` mit den angegebenen Code-Owner-Handles
  erzeugt (nicht mit dem Konto der Module, sofern abweichend); alle
  Code Owner brauchen Schreibrecht im Repo. Bei Organisationen ggf. von
  Hand auf ein Team (`@organisation/team`) umstellen. GitHub liest immer
  die Fassung auf dem **Zielbranch** des Pull Requests – die Datei muss
  daher auf `develop` **und** `main` liegen.
- `.github/workflows/branch_guard.yml` – dünne Aufruferdatei, Trigger
  `pull_request_target` gegen `main`, Job `branch-guard` (Name des
  erforderlichen Checks). Kontoname in der `uses:`-Zeile von
  `modul_b.bat` eingesetzt. Kein Checkout von Pull-Request-Code
  (Sicherheit bei `pull_request_target`). Erlaubte Quellbranches:
  Standardwert aus Modul J (`develop,hotfix/*`).

**Einrichtung durch den Administrator – Reihenfolge einhalten:**

- **a)** **Standardbranch** auf `develop` stellen (Settings > General >
  Default branch).
- **b)** `CODEOWNERS`, `validate.yml` und `branch_guard.yml` per Pull
  Request gegen `develop` einbringen.
- **c)** Einmal Pull Request `develop` → `main`, damit die Dateien auch
  auf `main` liegen. Der Wächter läuft bei diesem ersten Pull Request noch
  nicht – `pull_request_target` liest die Workflow-Datei vom Zielbranch,
  und dort liegt sie erst nach diesem Merge.
- **d)** Erst danach in `main-protect` die Checks `validierung` und
  `branch-guard` als erforderlich eintragen – sie stehen erst nach einem
  ersten Lauf zur Auswahl (ob `branch-guard` auch vorher eintragbar ist,
  ist ungeprüft).
- **e)** `develop-protect` und `main-protect`: Code-Owner-Freigabe
  verlangen, 1 Freigabe. Bypass nur für die Rolle „Repository admin“,
  Modus „nur für Pull Requests“ (nötig, weil GitHub Autoren ihre eigenen
  Pull Requests nicht freigeben lässt). Bei einem Repo im persönlichen
  Konto prüfen, ob diese Rolle wählbar ist.
- **f)** Eigenes Ruleset für `hotfix/*` mit „Restrict creations“ – Bypass
  wie oben, damit nur der Administrator Hotfix-Branches anlegt.
- **g)** Settings > Actions > General: Workflows aus Fork-Pull-Requests
  nur nach Freigabe ausführen, Einstellung sinngemäß „Require approval for
  all outside collaborators“ (Bezeichnung kann je nach GitHub-Stand
  abweichen, z. B. „external contributors“).
- **h)** Erst danach Partner einladen (Settings > Collaborators, Rolle
  **Write**). In einem öffentlichen Repo **keinen** `SUBMODULE_PAT`
  hinterlegen.
- **i)** **Voraussetzung für private Repos:** Bei GitHub Free wirken
  Rulesets nur in öffentlichen Repos. Private Nutzung mit externen
  Partnern setzt GitHub Team voraus.

**Hotfix-Ablauf:** Der Administrator legt `hotfix/…` von `main` aus an,
Pull Request `hotfix/…` → `main`, danach von Hand Pull Request `main` →
`develop`, damit die Korrektur auch in `develop` ankommt. Eine
Automatik für die Rückführung ist bewusst zurückgestellt.

## Betrieb als Submodul in A

Ist B in A als Submodul eingebunden, gehören die Dateien unter
`.github/` von B nicht zum Dateibaum von A (A enthält nur einen Verweis
auf einen Commit von B). Daraus folgt:

- Die Workflows aus B (`validate.yml`, `branch_guard.yml`) laufen in A
  **nicht** – GitHub führt nur Workflows aus `.github/workflows/` im
  Wurzelverzeichnis des jeweiligen Repos aus.
- `CODEOWNERS` aus B wirkt nur im Repo B selbst. In A gilt A's eigene
  Datei; eine Änderung des Submodul-Verweises fällt dort unter `*`.
- Der Schutz von B (Rulesets, Code-Owner-Freigabe, Wächter) wird
  ausschließlich in B eingerichtet. Änderungen an B gehen zuerst durch B's
  Pull Requests; erst danach aktualisiert A den Verweis per eigenem Pull
  Request.
- Die Prüfmodule in A durchsuchen das Submodul nur nach `.dita`-,
  `.ditamap`- bzw. `.tbx`-Dateien; `.github/` wird dabei nicht erfasst.
