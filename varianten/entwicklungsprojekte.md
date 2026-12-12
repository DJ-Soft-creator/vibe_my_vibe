<!-- vmv 0.0.11 #vmv · öffentlich (im git) · Backup: git-remote -->
# Variante: Entwicklungsprojekte

> Ausprägung des Meta-Konzepts für Codeprojekte (Repo, Build, Tests, Deployment). Meta-Regeln: [../README.md](../README.md).

## Zusätzlich zum Standard-Gerüst
- `README.md` ist **erwartet** (Menschen-Fokus: Setup, Start, Beitrag-Richtlinien).
- `docs/tickets/` ist der einzige Aufgabenort; Details zu größeren Feature Requests stehen in der jeweiligen FR-Datei.
- `ACT/` -> Ist der Betriebs-modus empfohlen für Regel-Tasks: Security-Inspection, Tech-Debt-Tracking, Dependency-Updates. Keine Entwicklung im klassischen Sinne.
    - Doku-Drift-Check (optional): ein Test, der die Struktur-Doku gegen den Code prüft und scheitert, wenn ein Modul weder in der Doku noch in einem Test vorkommt.
    - **Standard-Inspection-Checkliste (vmv-verankert):** Dependencies aktuell? Keine Secrets im Repo? Logs/Last unauffällig (S5)? Tests grün, Doku synchron? Offene Tickets geprüft? — Ergebnis als Run-Protokoll archiviert.

## Qualität

- **Build-/Test-Arbeitsregeln:** vor jedem Build/Update müssen alle Tests durchlaufen. Tests laufen deterministisch; nur das Ergebnis wird durch ein LLM analysiert. Während neue Features gebaut werden, dienen Tests gezielt zur Kontrolle — am Ende eines jeden Features wird geprüft, ob jeder erstellte Test weiterhin notwendig ist.
- **Test-Verteilung:** Der Großteil der Tests (Unit/Integration) wird von KI-Agents erstellt und gepflegt. End-to-End-Tests macht der Mensch und gibt sein Feedback zurück.
- **Rot-Regel:** Wird ein Test rot, ist das immer eine Rückfrage an den Menschen (mit Push-/Stand-Info). Der Mensch entscheidet, wie weitergegangen wird.
- **Review-Rückführung:** Befunde aus Reviews (z. B. B5 Stufe 2) werden nicht automatisch zu Tickets — ob und was daraus ein Task wird, entscheidet der Mensch.
- **Exit-Kriterien:** Der Agent macht Vorschlag, der Mensch entscheidet — gleiches Muster wie das Push-Gate.
- **Definition of Done / Teilabschlüsse:** „Erledigt" heißt: vollständiger Release Candidate, der in einen E2E-Test gehen kann. Abgeschlossene Entwicklungsschritte werden als Versionen `x.100.x` oder `x.200.x` signalisiert. Ein solcher Abschluss ist erst **öffentlich freigegeben**, wenn er alle Entwicklungs-Prüfungen durchlaufen hat — die internen QS-Schritte (Tests, Notar, Review) und die externen Security-Prüfungen (Validierungsladder B5, Stufe 3 bei Bedarf).
- **Branching:** Solange ein Projekt von einer Person allein geführt wird, läuft alles direkt auf `main` (kein Branch-/PR-Overhead).
- **Doku-Sync:** Die Doku läuft mit den aktuellen Features synchron. Zusätzlich wird jede Feature-Entwicklung als eigene Dokumentation festgehalten, damit historisch nachvollziehbar bleibt, welche Änderungen in welcher Version umgesetzt wurden.

## Git-Privacy & Sicherheit (Meta-Regeln 7–9)
- Globale Git-Identität = GitHub-noreply-Formel, nie System-User/Hostname.
- Privacy-Hook (Pre-Commit) global via `core.hooksPath` aktivieren.
- GitHub: „Keep my email addresses private" + „Block command line pushes that expose my email".
- **Push nur deterministisch über `vmv-push`** (Push-Gate-Regel 8): Vorschau → Bestätigung → `--force-with-lease` → Verifikation.
- **SHA-256-Empfehlung (Regel 9):** Repo-Format lokal und Remote prüfen (`git rev-parse --show-object-format`); bei Abweichung vor dem ersten Push konvertieren.

## Deployment-Wissen
- Wohin und wie deployt wird (Host, Container, Registry) steht in `KNOWLEDGE.md` (gitignoret) — nie im README.
- `AGENTS_SUBSESSIONS.md` enthält die Run-Anweisungen für jegliche agentische Aktionen (z.b.: Deploy-Runs, Inspection-Runs).

## Versionierung
- `projekt_version` in `VERSIONEN.json` folgt dem Release-Cycle des Projekts; jede Release-Eintragung mit Datum und Kurzbeschreibung in `historie`.

## Agentische Entwicklung

Für Entwicklungsprojekte, die **agentisch mit KI-Agents** entwickelt werden, gibt es die Baustein-Ausprägung [agentische-entwicklung.md](agentische-entwicklung.md) (B1–B7: Entwicklungsumgebung, Session-Profile, Notar-Struktur, Phasenmodell, Validierungsladder, Kostenmodell, optionaler AI-Benchmark). Der Init-Wizard fragt „Ist das ein Entwicklungsprojekt?" und bietet dann beide Varianten an. Übernahme in bestehende Projekte über den Verbesserungs-Modus (Meta-README §6) — selektiv je Baustein.
