<!-- vmv 0.0.11 #vmv · öffentlich (im git) · Backup: git-remote -->
# vibe_my_vibe

> Meta-Konzept: ein festes, übertragbares Schema, mit dem Coding-Agents Projekte für Menschen aufsetzen — die selbst nicht in der IT sind. Sichere, effiziente, nachvollziehbare Projektarbeit, zertifizierbar. Kurzform: **vmv** (#vmv)
>
> **vmv ist ein Transitions-Konzept:** Menschen, die bisher nichts mit Entwicklung zu tun hatten, können mit KI entwickeln. Die entstandenen Projekte sollen sicher sein — und so gebaut, dass sie sowohl für Menschen als auch für KIs selbst gut und einfach verständlich bleiben.

**Status:** Konzeptversion **0.0.11** · Dieses README ist die einzige verbindliche Konzeptquelle. Unterausprägungen liegen in [`varianten/`](varianten/).

---

## 1. Das Projekt-Gerüst (Standard für jedes Projekt)

### Root — maximal 5 Dateien

| Datei | Pflicht? | Git | Inhalt |
|---|---|---|---|
| `INDEX.md` | **MUSS** | ✅ | Kurzer Hub/Inhaltsverzeichnis, je Einzeiler. Große Projekte: nur auf Ordner/Teilbereiche verweisen, dort Unter-Indizes aufbauen |
| `AI_CONTEXT.md` | Standard | ✅ | Projektinfos für AI-Agents: Invarianten, Fallstricke, **Decision Log** der projktmaßgebenden Entscheidungen (Einzeiler je Entscheidung, verlinkt auf ADRs in `docs/adr/` — siehe Regel 10) |
| `KNOWLEDGE.md` | **MUSS** | ❌ gitignoret | Rein lokales Umgebungs-Wissen: Deployment-Host(s), Netzwerk-Standorte der Dienste, **Pfade** zu Zugangsdaten (nie die Werte selbst) |
| `AGENTS_SUBSESSIONS.md` | Standard | ❌ gitignoret | Spezielle Anweisungen nur für agentische Spezialaufgaben (z. B. Sortier-Runs, Update-Runs) |
| `VERSIONEN.json` | **MUSS** | ✅ | Versionsvertrag des Projekts (siehe §4) |
| `README.md` | optional | ✅ | Nur für Entwicklungsprojekte mit öffentlichem Repo, Menschen-Fokus |
| `PROJECT.md` | optional | ✅/❌ | Kurze Projektinfo; weglassen oder als projektspezifischer Prompt gitignoret |

### `docs/` — Arbeit und Specs

```
docs/
├── adr/                        ← Architektur-/Entscheidungs-Records (siehe Regel 10)
│   └── NNNN-titel.md
└── tickets/
    ├── TODOS-BACKLOG.md        ← EINE Datei: kurzfristige Overall-Tasks
    ├── feature-request_*.md    ← größere Aufgaben: detaillierte Aufgabenlisten,
    │                             von Agenten über längere Zeit abarbeitbar
    └── inbox/                  ← optional, gitignoret (rohe/private Eingaben)
```

Kein `projects/`-Unterordner unter `docs/`. Alles andere gehört in Unterordner — der Root bleibt übersichtlich.

### `archive/`
- Abarbeitete, zeitgebundene Dinge. Jeder Eintrag mit Begründung („Warum archiviert: …").
- Laufend gültige Verträge bleiben in `docs/`. Das Archiv ist **nie** aktuelle Anweisung.

### Optionale Projekt Phasen inkl. ihrer Ordner
- `PLAN/` — Anforderung, Konzept
- `DO/` — Entwicklung, Betriebsübergabe
- `ACT/` — Betrieb, Regel-Tasks (Security-Inspection, Tech-Debt-Tracking)

### `sub/` — Startzone für Subprojekte
- Optionales, **leeres** Unterverzeichnis als Brutstätte für neue vmv-Projekte (siehe §8). Wird erst angelegt, wenn Subprojekte erwartet werden; enthält nie Projektinhalte.

---

## 2. Konventions-Regeln

1. **Ownership-Prinzip:** Jedes Thema hat genau ein besitzendes Dokument. Änderungen passieren dort; alle anderen verlinken statt zu spiegeln.
2. **Rollen-Deklaration:** Jedes Dokument sagt am Anfang, was es ist und wer die Vertragsquelle ist („Navigationshilfe, keine Vertragsquelle").
3. **Statuszeilen mit Datum** in Feature Requests: `Status: Umgesetzt (JJJJ-MM-TT)` / `Zurückgestellt (Entscheidung …)`.
4. **Keine Secrets in Markdown** — `KNOWLEDGE.md` nennt Standorte, nie Werte.
5. **Nur verschieben, nie löschen.**
6. **MD-Header:** Jedes Markdown-Dokument trägt ganz oben einen kleinen Kommentar-Header mit Sichtbarkeit — `<!-- vmv … · öffentlich (im git) -->` oder `<!-- vmv … · privat (gitignoret) -->`. So erkennt man beim Anschauen sofort, ob die Datei öffentlich ist bzw. ob man sich um ihr Backup kümmern muss.
7. **Git-Identität & Datenschutz:** Keine persönlichen Daten (echte E-Mail, Hostname, Nachname) in Commits oder Repos — auch nicht in der Historie. Deshalb:
   - **Global-Identität setzen:** Jede Maschine MUSS eine datenschutzfreundliche `user.name`/`user.email` global konfigurieren (GitHub-noreply-Formel `<id+user@users.noreply.github.com>`). Ohne explizite Konfiguration fällt Git auf den System-User zurück (`benutzer@rechner.hostdomain`) und leakst Hostname/Netzwerkname ins Öffentliche.
   - **Privacy-Hook als Safety-Net:** Globaler Pre-Commit-Hook (z. B. via `core.hooksPath`), der Commit-Identität und gestagedte Inhalte auf private Muster prüft und Commits verweigert.
   - **Server-Seite absichern:** GitHub „Keep my email addresses private" + „Block command line pushes that expose my email" aktivieren — deckt auch umgehende Hooks ab.
   - **History-Rewrite** (z. B. `git filter-branch`) + Force-Push, falls trotzdem persönliche Daten published wurden; Reflog/`refs/original`/`gc --prune=now` vergessen nicht. Beim Rewrite immer auch die **Commit-Nachrichten und Dateiinhalte** auf private Muster prüfen (`git log -p | grep`).
8. **Push-Gate (menschliche Sichtprüfung vor Öffentlichkeit):** Keine Änderung erreicht einen öffentlichen Remote ohne menschliche Durchsicht. Der Push läuft deterministisch über das Script **`vmv-push`** (global installiert), das immer gleich abläuft: Sauberkeits-Check → Vorschau aller Commits + Datei-Änderungen → Bestätigung → `--force-with-lease`-Push → Verifikation des Remote-Stands.
   - Im Terminal: `vmv-push` fragt nach „ja" — erst dann geht etwas raus.
   - Nicht-interaktiv (Agenten): nur mit `vmv-push --confirmed` nach expliziter Chat-Freigabe des Menschen; das Flag darf **niemals** auf eigene Setzung hin gesetzt werden.
   - Zusätzlich greift ein globaler Pre-Push-Hook als zweite Linie (zeigt Änderungen, verweigert ohne Bestätigung; Force-Pushes werden hervorgehoben).
   - Blindes `git push --force` ist tabu; `--force-with-lease` ist der einzige erlaubte Überschreib-Pfad.
   - **Hinweis:** `vmv-push` ist das eigene Push-Script des vmv-Autors. Es ist Standardbegleiter und Beispiel — jedes Projekt darf es individuell ableiten und an seine Umgebung anpassen. Verbindlich ist der deterministische, menschlich freigegebene Push-Weg, nicht dieses eine Script.
9. **SHA-256-Objektformat (Security-Empfehlung):** Repos — lokal wie Remote — sollen das SHA-256-Hashformat nutzen (GitHub: bei Repo-Erstellung wählbar). Stärkerer Kollisions-/Manipulationsschutz als SHA-1. Wichtig: lokales und Remote-Format **müssen übereinstimmen**, sonst verweigert Git den Push („mismatched algorithms"). Prüfung: `git rev-parse --show-object-format` (lokal) und beim ersten Push die Server-Ankündigung `object-format=…`. Weicht das Format ab, Repo vor dem ersten Push konvertieren (frische `git init --object-format=sha256` + Historie via fast-export/import).
10. **Entscheidungs-Records (ADR):** Gewichtete Entscheidungen werden als eigene Datei in `docs/adr/NNNN-titel.md` festgehalten — nicht nur für Entwicklung, sondern für **alle** Projektarten (Struktur-, Rechts-, Privacy-, Workflow-Entscheidungen). Abgrenzung zum Decision Log in `AI_CONTEXT.md`: dort steht der **Einzeiler + Link**, die ADR trägt Kontext und Begründung (Ownership-Prinzip: die ADR ist besitzendes Dokument der Entscheidung). **Wann eine ADR:** die Entscheidung ist schwer umkehrbar, betrifft mehrere Bereiche/Dateien oder wird von künftigen Menschen/Agenten vermutlich hinterfragt. **Lebenszyklus:** eine akzeptierte ADR wird nie editiert oder gelöscht — Änderungen erfolgen durch eine neue ADR, die die alte als `superseded` vermerkt (vgl. Regel 5). Die Numbersierung ist lückenlos fortlaufend; der nächste freie Index steht als Einzeiler in `docs/adr/INDEX.md` (wird bei der ersten ADR angelegt).

    **ADR-Template** (neue Datei `docs/adr/NNNN-titel.md`):
    ```markdown
    <!-- vmv JJJJ-MM-TT #vmv · öffentlich (im git) · Backup: git-remote -->
    # NNNN — Titel der Entscheidung

    - **Status:** vorgeschlagen | akzeptiert (JJJJ-MM-TT) | superseded durch NNNN
    - **Datum:** JJJJ-MM-TT

    ## Kontext
    Ausgangslage, Problem, Randbedingungen — warum musste entschieden werden?

    ## Entscheidung
    Was wurde entschieden (1–3 Sätze, in aktiver Sprache: „Wir entscheiden uns für …").

    ## Konsequenzen
    Was wird dadurch einfacher, was erschwerter? Welche Alternativen wurden verworfen (warum)?
    ```

---

## 3. Arbeitsweise

- Gespräche/Themen werden **eingekreist**: der Agent gibt erste Impulse, menschliche Gedanken fließen vom User zurück, der erste Impuls soll erhalten bleiben (kein kompletter Reset pro Runde) jedoch immer mit den Antworten des Users angepasst werden.
- Umgang mit Erledigtem/Abgeschlossenen Themen (dazu gehören auch abgeschlossene Chat-Sessions, erledigte Recherchen, abgearbeitete Todos): diese können dann ins `archive/` — immer mit Bestätigung vom User!

---

## 4. Legacy-Kompatibilität: Adopt-Level

Bestehende (Legacy-)Projekte müssen nicht sofort vollständig werden. Das Konzept definiert Stufen — ein Projekt kann jederzeit eine Stufe höher gehen, **rückwärts nie**:

| Level | Inhalt | Typisch für |
|---|---|---|
| **0** | nichts | reine Ablage |
| **1 — mini** | `INDEX.md` + `KNOWLEDGE.md` | Notizen-Ordner, schnell orientierbar |
| **2 — standard** | + `AI_CONTEXT.md`, `docs/tickets/` (TODOS-BACKLOG, FRs), `archive/` | Themen-/Journal-Projekte, kleine Codeprojekte |
| **3 — full** | + `AGENTS_SUBSESSIONS.md`, `VERSIONEN.json`, optional `PLAN/`/`DO/`/`ACT/` | Langlaufende Entwicklungsprojekte, Team-/Agent-Betrieb |

**Adoptions-Regeln (Wizard-Verhalten):**
- Der Init-Wizard fragt: **„Ist das ein Entwicklungsprojekt?"** — Entwicklungsprojekte bekommen zusätzlich die Entwicklungsversionen angeboten, dazu die agentischen Bausteine aus [varianten/agentische-entwicklung.md](varianten/agentische-entwicklung.md) (§7).
- Der Init-Wizard fragt zusätzlich: **„Soll das Projekt agentisch mit KI-Agents arbeiten und/oder über ein eigenes Netz verfügen?"** — dann werden die Sicherheits-Bausteine aus [varianten/ai-security-umgebung.md](varianten/ai-security-umgebung.md) (S1–S7, inkl. optionalem Unterabschnitt „Publizieren mit eigener Identität") angeboten.
- Vorhandene Dateien werden **niemals überschrieben oder umbenannt** — nur fehlende werden angelegt, Vorhandenes wird per Vorschlag übernommen.
- Jede Stufe-Aufstockung schreibt eine Entscheidung ins Decision Log (`AI_CONTEXT.md`) und einen Eintrag in `VERSIONEN.json`.

---

## 5. `VERSIONEN.json` — der Versionsvertrag

```json
{
  "projekt": "mein-projekt",
  "projekt_version": "0.1.0",
  "vibe_my_vibe_konzept": "0.0.1",
  "adopt_level": "standard",
  "stand": "JJJJ-MM-TT",
  "historie": [
    { "datum": "…", "was": "…", "von": "…", "zu": "…", "aenderung": "…" }
  ]
}
```

Zwei Versionsebenen: das **Projekt selbst** und das angewandte **vibe_my_vibe-Konzept**. So kann jedes Projekt tracken, auf welchem Konzeptstand es läuft — Grundlage für den Update-Fluss.

---

## 6. Update-Fluss (der „Wizard")

Wenn ein Projekt ein Konzept-Update einsaugen soll, sagt der Mensch nur:

> „Ziehe ein Update vom vibe_my_vibe-Konzept rein. Prüfe welche Änderungen wir hier einarbeiten können."

Dann läuft der Agent:
1. **Diff:** `vibe_my_vibe_konzept` aus `VERSIONEN.json` des Projekts gegen den Repo-Stand.
2. **Relevanz-Check:** Welche Änderungen betreffen dieses Projekt (Adopt-Level, Projekttyp, vorhandene Dateien)?
3. **Vorschlag statt Aktion:** Nur fehlende Dateien anlegen; Änderungen an vorhandener Struktur als Vorschlag presented.
4. **Protokollieren:** Decision-Log-Eintrag + `VERSIONEN.json`-Update (neue Konzeptversion, Historie).
5. **Mensch-Freigabe** bei allem, was bestehende Dateien anrührt.

Dasselbe Schema trägt auch neuere Anforderungen ein (z. B. gesetzliche Vorgaben): sie kommen als Konzept-Änderung ins Repo und fließen über denselben Wizard in bestehende Projekte.

**Verbesserungs-Modus (bestehende Projekte):** Statt eines kompletten Update-Zugs kann ein bestehendes Projekt einzelne Verbesserungs-Bausteine aus diesem Repo übernehmen — jede als eigener Vorschlag (Kurzbeschreibung, Aufwand/Nutzen), der Projektleiter entscheidet **pro Baustein**. Kein Neuaufbau, kein Überschreiben (Adopt-Regeln). Beispiel: die agentischen Bausteine B1–B7 in [varianten/agentische-entwicklung.md](varianten/agentische-entwicklung.md).

---

## 7. Unterausprägungen (Varianten)

Das Meta-Konzept bleibt generisch; Projekttypen erhalten eigene Ausprägungen:

- [`varianten/entwicklungsprojekte.md`](varianten/entwicklungsprojekte.md) — Codeprojekte mit Repo/Build/Test
- [`varianten/themen-projekte.md`](varianten/themen-projekte.md) — Journal-, Recherche-, Konzeptordner ohne Code
- [varianten/agentische-entwicklung.md](varianten/agentische-entwicklung.md) — Entwicklungsprojekte mit agentischer KI-Entwicklung: Umgebung, Session-Profile, Notar-Struktur, Phasen, Validierung, Kosten (Bausteine B1–B7, selektiv)
- [varianten/ai-security-umgebung.md](varianten/ai-security-umgebung.md) — AI-Security & abgesicherte Umgebung: Netz-Segmentierung, verschlüsselte Host-Verbindungen, Firewall nach Demand, deterministische Aktions-Tools, Monitoring, Potential-Prüfung (Bausteine S1–S7) + Öffentlicher Unterabschnitt „Publizieren mit eigener Identität" (selektiv)

Neue Variantendatei anlegen, wenn ein Projekttyp wiederkehrend entsteht — nie das Meta-README mit Projektdetails zumüllen.

---

## 8. Subprojekte — der rekursive Blueprint

**Kernidee:** vmv ist rekursiv. Jedes vmv-Projekt kann Subprojekte (Teilprojekte) gebären — und diese können wieder neue gebären. So arbeiten große Kontexte kleinteilig, mit eigenen Projektleitern, Rollen und Berechtigungen je Teilprojekt.

### Die Startzone `sub/`
- Jedes Projekt kann ein Unterverzeichnis `sub/` als **Startzone** reservieren. Solange noch kein Subprojekt initialisiert ist, bleibt sie **leer** — sie ist ein Samenkorn-Verzeichnis, kein Inhaltsordner.
- Wird in `sub/` ein neues Projekt initiiert, ist es ein **vollwertiges, eigenständiges vmv-Projekt**: eigenes Gerüst, eigene `VERSIONEN.json`, eigener Adopt-Level, eigener Backup-Pfad (eigenes Remote). Es startet frisch beim Blueprint (Konzept-Version aus dem vmv-Repo) — nicht als Abkömmling mit gemergter Historie.
- **Das Elternprojekt trackt nie die Dateien des Kindes.** Im Eltern-Repo bleibt `sub/` leer (Inhalte werden ignoriert); das Subprojekt hat sein eigenes Repo/Backup.
- Vom Eltern aus bleibt pro Subprojekt genau ein **Pointer** im `INDEX.md`: Einzeiler + Pfad + wer leitet.

### Berechtigungen je Subprojekt
- Jedes Subprojekt definiert **selbst** seine Berechtigungen: Adopt-Level, welche Agents was dürfen, wer Änderungen freigibt (`AI_CONTEXT.md` / `AGENTS_SUBSESSIONS.md` des Kindes).
- Das Elternprojekt setzt keine Regeln ins Kind hinein (Ownership-Prinzip §2.1); es entscheidet nur, **dass** und **wo** gebootet wird.

### Namen statt Zahlen in großen Strukturen
- Die klassische SemVer-Idee (`1.2.1`) bleibt je Projekt **intern** — gepflegt vom jeweiligen Projektleiter in dessen `VERSIONEN.json`.
- In großen Projektstrukturen wird über Subprojekte **nicht numerisch, sondern by Name** referenziert: Projektnamen/Teil-Projektnamen sind die sichtbare Einheit (Rolle, Zuständigkeit, Freigabe). Nummern sind Implementationsdetail, Namen sind Orientierung.

### Regeln zum Nachziehen (Update-Wizard)
1. `sub/` nie mit Inhalten füllen, nie ins Eltern-Repo committen.
2. Initialisierung eines Subprojekts immer als eigene Blueprint-Init (Wizard, §6) — nie per Kopieren eines Eltern-Unterordners.
3. Eltern-`INDEX.md` hält pro Subprojekt genau einen Pointeintrag; mehr nicht.

---

## 9. Mini-Glossar (für Nicht-IT-Leser)

| Begriff | Bedeutung |
|---|---|
| **vmv** | Kurztitel für vibe_my_vibe — dieses Meta-Konzept |
| **Gerüst / Blueprint** | Die Standard-Datei- und Ordnerstruktur, die jedes vmv-Projekt bekommt |
| **Adopt-Level** | Stufe (0–3), wie vollständig ein Projekt dem vmv-Gerüst folgt |
| **ADR** | Architektur-/Entscheidungs-Record: kurze Datei mit einer wichtigen Entscheidung inkl. Begründung |
| **Decision Log** | Tabelle in `AI_CONTEXT.md` — eine Zeile je Entscheidung, verlinkt auf die ADR |
| **Wizard** | Geführter Prozess (Init oder Update), der ein Projekt Schritt für Schritt auf vmv bringt |
| **Agent / KI-Agent** | Software, die Aufgaben selbstständig mit KI ausführt |
| **Harness** | Die Ebene, auf der ein KI-Agent läuft (Tools, Rechte, Sessions) — z. B. Pi |
| **Frontier-Modell** | Aktuell stärktes verfügbares KI-Modell; teurer, für Reviews („Notar") eingesetzt |
| **Notar** | Belegender Nachweis statt Behauptung — signierte Commits, Prüfprotokolle, Archive |
| **Baustein** | Einzeln übernehmbarer Teil des Konzepts (B1–B7 agentische Entwicklung, S1–S7 Sicherheit) |
| **Release Candidate / Teilabschluss** | Abgeschlossener Entwicklungsschritt, signalisiert als Version `x.100.x` / `x.200.x`; öffentlich freigegeben nach allen internen QS- und externen Security-Prüfungen |
| **vmv-push** | Eigenes Script des vmv-Autors für sicheren Git-Push mit menschlicher Freigabe (individuell ableitbar) |
