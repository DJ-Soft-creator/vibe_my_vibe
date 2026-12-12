<!-- vmv 0.0.4 #vmv · öffentlich (im git) · Backup: git-remote -->
# Variante: Entwicklungsprojekte

> Ausprägung des Meta-Konzepts für Codeprojekte (Repo, Build, Tests, Deployment). Meta-Regeln: [../README.md](../README.md).

## Zusätzlich zum Standard-Gerüst
- `README.md` ist **erwartet** (Menschen-Fokus: Setup, Start, Beitrag-Richtlinien).
- `docs/tickets/` ist der einzige Aufgabenort; Details zu größeren Feature Requests stehen in der jeweiligen FR-Datei.
- `ACT/` -> Ist der Betriebs-modus empfohlen für Regel-Tasks: Security-Inspection, Tech-Debt-Tracking, Dependency-Updates. Keine Entwicklung im klassischen Sinne.
    - Doku-Drift-Check: Test, der Struktur-Doku gegen den Code prüft (z. B. „jede Module in Doku oder Test scheitert") optional.

## Qualität 

- Build-/Test-Arbeitsregeln: vor jedem Build Update müssen alle Tests durchlaufen. Tests sollten deterministisch laufen und nur das Ergbenis durch ein LLM Analysiert werden. Während neue Features gebaut werden, sollen Tests geziehlt zur Kontrolle genutzt werden - am Ende eines jeden Features soll aber auch überlegt werden, ob jeder in der Entwlicklung erstellte Test weiterhin notwendig ist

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
