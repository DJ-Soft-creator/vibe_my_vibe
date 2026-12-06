<!-- vmv 0.0.4 #vmv · öffentlich (im git) · Backup: git-remote -->
# vibe_my_vibe

> Meta-Konzept: ein festes, übertragbares Schema, mit dem Coding-Agents Projekte für Menschen aufsetzen — die selbst nicht in der IT sind. Sichere, effiziente, nachvollziehbare Projektarbeit, zertifizierbar. Kurzform: **vmv** (#vmv)

**Status:** Konzeptversion **0.0.4** · Dieses README ist die einzige verbindliche Konzeptquelle. Unterausprägungen liegen in [`varianten/`](varianten/).

---

## 1. Das Projekt-Gerüst (Standard für jedes Projekt)

### Root — maximal 5 Dateien

| Datei | Pflicht? | Git | Inhalt |
|---|---|---|---|
| `INDEX.md` | **MUSS** | ✅ | Kurzer Hub/Inhaltsverzeichnis, je Einzeiler. Große Projekte: nur auf Ordner/Teilbereiche verweisen, dort Unter-Indizes aufbauen |
| `AI_CONTEXT.md` | Standard | ✅ | Projektinfos für AI-Agents: Invarianten, Fallstricke, **Decision Log** der projktmaßgebenden Entscheidungen |
| `KNOWLEDGE.md` | **MUSS** | ❌ gitignoret | Rein lokales Umgebungs-Wissen: Deployment-Host(s), Netzwerk-Standorte der Dienste, **Pfade** zu Zugangsdaten (nie die Werte selbst) |
| `AGENTS_SUBSESSIONS.md` | Standard | ❌ gitignoret | Spezielle Anweisungen nur für agentische Spezialaufgaben (z. B. Sortier-Runs, Update-Runs) |
| `VERSIONEN.json` | **MUSS** | ✅ | Versionsvertrag des Projekts (siehe §4) |
| `README.md` | optional | ✅ | Nur für Entwicklungsprojekte mit öffentlichem Repo, Menschen-Fokus |
| `PROJECT.md` | optional | ✅/❌ | Kurze Projektinfo; weglassen oder als projektspezifischer Prompt gitignoret |

### `docs/` — Arbeit und Specs

```
docs/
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

### Optionale Phasen-Ordner (nur wenn projetojectif)
- `PLAN/` — Anforderung, Konzept
- `DO/` — Entwicklung, Betriebsübergabe
- `ACT/` — Betrieb, Regel-Tasks (Security-Inspection, Tech-Debt-Tracking)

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
   - **History-Rewrite** (z. B. `git filter-branch`) + Force-Push, falls trotzdem persönliche Daten published wurden; Reflog/`refs/original`/`gc --prune=now` vergessen nicht.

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

---

## 7. Unterausprägungen (Varianten)

Das Meta-Konzept bleibt generisch; Projekttypen erhalten eigene Ausprägungen:

- [`varianten/entwicklungsprojekte.md`](varianten/entwicklungsprojekte.md) — Codeprojekte mit Repo/Build/Test
- [`varianten/themen-projekte.md`](varianten/themen-projekte.md) — Journal-, Recherche-, Konzeptordner ohne Code

Neue Variantendatei anlegen, wenn ein Projekttyp wiederkehrend entsteht — nie das Meta-README mit Projektdetails zumüllen.
