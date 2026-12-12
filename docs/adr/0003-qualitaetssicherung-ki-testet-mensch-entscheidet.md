<!-- vmv 2026-12-12 #vmv · öffentlich (im git) · Backup: git-remote -->
# 0003 — Qualitätsmanagement: KI testet, Mensch entscheidet

- **Status:** akzeptiert (2026-12-12)
- **Datum:** 2026-12-12

## Kontext
vmv wird stärker Entwicklungswerkzeug: Agentisch entwickelte Projekte brauchen klare Qualitätsregeln — wer Tests schreibt, wer bei Problemen entscheidet und wie Abschlüsse signalisiert werden. Bisher waren Qualitätsthemen nur implizit in der Variante Entwicklungsprojekte gestreut.

## Entscheidung
Wir entscheiden uns für folgende QM-Verankerung (ausgearbeitet in `varianten/entwicklungsprojekte.md`): KI-Agents erstellen und pflegen den Großteil der Tests (Unit/Integration), der Mensch macht End-to-End-Tests und gibt das Feedback zurück. Rote Tests und Review-Befunde sind stets menschliche Entscheidungen (mit Stand-/Push-Info); der Agent macht bei Exit-Kriterien den Vorschlag. „Erledigt" ist ein vollständiger Release Candidate; abgeschlossene Entwicklungsschritte werden als Versionen `x.100.x`/`x.200.x` signalisiert und gelten erst nach allen internen QS-Prüfungen und externen Security-Prüfungen (Validierungsladder B5) als öffentlich freigegeben. Solo-geführte Projekte laufen direkt auf `main`. Die Doku läuft synchron zu den Features, jede Feature-Entwicklung wird zusätzlich als eigene Version-Dokumentation festgehalten. Für Betriebs-Runs wird eine Standard-Inspection-Checkliste im vmv-Konzept verankert.

## Konsequenzen
Einfacher: klare Zuständigkeitsgrenzen (KI arbeitet, Mensch entscheidet), nachvollziehbare Teilabschlüsse, weniger Overhead für Solo-Projekte. Erschwerter: Der Mensch ist Rückungskopf bei roten Tests und Review-Befunden — Disziplin nötig. Verworfen: automatische Ticket-Erzeugung aus Reviews und verpflichtender PR-/Branch-Workflow (würden Solo-Projekte überproportional belasten).