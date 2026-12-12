<!-- vmv 2026-12-12 #vmv · öffentlich (im git) · Backup: git-remote -->
# 0001 — Agentische Entwicklung als selektiv adoptierbare Bausteine

- **Status:** akzeptiert (2026-12-12)
- **Datum:** 2026-12-12

## Kontext
vmv soll stärker Entwicklungswerkzeug werden: Agentisch entwickelte Projekte brauchen eine reproduzierbare Umgebung, Nachweisbarkeit (Notar) und Validierung. Gleichzeitig darf das Meta-Konzept einfache Themen-/Journal-Projekte nicht mit Entwicklungs-Overhead belasten, und bestehende Projekte sollen nicht neu aufgebaut, sondern schrittweise verbessert werden.

## Entscheidung
Wir entscheiden uns für eine eigene Variante `varianten/agentische-entwicklung.md` mit sieben einzeln adoptierbaren Bausteinen (Entwicklungsumgebung, Session-Profile, Notar-Struktur, Phasenmodell, Validierungsladder, Kostenmodell, optionaler AI-Benchmark). Der Init-Wizard fragt „Ist das ein Entwicklungsprojekt?"; bestehende Projekte übernehmen Bausteine über den Verbesserungs-Modus (README §6), Entscheidungen je Baustein vom Menschen.

## Konsequenzen
Einfacher: Skalierbarkeit (einfache Projekte bleiben schlank), schrittweise Verbesserung statt Neuaufbau, Kosten-/Notar-Entscheidungen werden explizit. Erschwerter: Eine weitere Datei + Verlinkungspflege; Baustein-Adoption braucht Disziplin (Decision Log). Verworfen: Alles in `entwicklungsprojekte.md` (würde die Basis für einfache Codeprojekte aufblähen) und ein verpflichtender Prozess (widerspricht dem selektiven Transitions-Gedanken von vmv).