<!-- vmv 0.0.3 #vmv · öffentlich (im git) · Backup: git-remote -->
# Variante: Entwicklungsprojekte

> Ausprägung des Meta-Konzepts für Codeprojekte (Repo, Build, Tests, Deployment). Meta-Regeln: [../README.md](../README.md).

## Zusätzlich zum Standard-Gerüst
- `README.md` ist **erwartet** (Menschen-Fokus: Setup, Start, Beitrag-Richtlinien).
- `docs/tickets/` ist der einzige Aufgabenort; Build-/Test-Arbeitsregeln stehen in der jeweiligen FR-Datei.
- `ACT/` empfohlen für Regel-Tasks: Security-Inspection, Tech-Debt-Tracking, Dependency-Updates.
- Optional Doku-Drift-Check: Test, der Struktur-Doku gegen den Code prüft (z. B. „jede Module in Doku oder Test scheitert").

## Deployment-Wissen
- Wohin deployt wird (Host, Container, Registry) steht in `KNOWLEDGE.md` (gitignoret) — nie im README.
- `AGENTS_SUBSESSIONS.md` enthält die Run-Anweisungen für Betriebs-Aufgaben (Deploy-Runs, Inspection-Runs).

## Versionierung
- `projekt_version` in `VERSIONEN.json` folgt dem Release-Cycle des Projekts; jede Release-Eintragung mit Datum und Kurzbeschreibung in `historie`.
