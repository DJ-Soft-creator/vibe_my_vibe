<!-- vmv 0.0.10 #vmv · öffentlich (im git) · Backup: git-remote -->
# AI_CONTEXT — vibe_my_vibe

Projektinfos für AI-Agents. Navigations- und Kontextdatei, keine Vertragsquelle (das ist das README).

## Invarianten
- `README.md` ist die einzige verbindliche Konzeptquelle; Varianten liegen in `varianten/`.
- Adopt-Regeln: Vorhandenes nie überschreiben/umbenennen; Mensch gibt frei bei allem Bestehenden.
- Kein Push ohne `vmv-push` + menschliche Freigabe (Regel 8).

## Decision Log

| # | Datum | Entscheidung | ADR |
|---|---|---|---|
| D-001 | 2026-12-12 | Agentische Entwicklung als eigene Variante mit selektiv adoptierbaren Bausteinen B1–B7; Init-Wizard-Frage „Ist das ein Entwicklungsprojekt?"; Verbesserungs-Modus für bestehende Projekte | [ADR 0001](docs/adr/0001-agentische-entwicklung-als-bausteine.md) |
| D-002 | 2026-12-12 | AI-Security & abgesicherte Umgebung als eigene Variante mit Bausteinen S1–S7 (Netz-Segmentierung, verschlüsselte Host-Verbindungen, Firewall nach Demand, deterministische Aktions-Tools, Monitoring, Potential-Prüfung) + Öffentlicher Unterabschnitt „Publizieren mit eigener Identität"; zweite Init-Wizard-Frage | [ADR 0002](docs/adr/0002-ai-security-umgebung-variante.md) |