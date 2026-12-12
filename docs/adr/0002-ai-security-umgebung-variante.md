<!-- vmv 2026-12-12 #vmv · öffentlich (im git) · Backup: git-remote -->
# 0002 — AI-Security & abgesicherte Umgebung als eigene Variante

- **Status:** akzeptiert (2026-12-12)
- **Datum:** 2026-12-12

## Kontext
Agentische Projekte haben eine doppelte Angriffsfläche: den Code und die agentische Steuerung (KI kann getäuscht werden — Prompt-Injection). Sicherheitsentscheidungen sollen deterministisch und vom Menschen bleiben, während die KI innerhalb klarer Grenzen arbeitet. Die äußeren Grenzen (Zonen, V-LANs, Namensraum) liefert das begleitende Netzwerk-Konzept; die inneren Regeln fehlten als vmv-Baustein. Gleichzeitig sollen erste Ansätze Richtung öffentliches Publizieren (eigene Stimme als digitaler Zwilling, Benchmark-Veröffentlichung) konzeptseitig aufgefangen werden.

## Entscheidung
Wir entscheiden uns für eine eigene Variante `varianten/ai-security-umgebung.md` mit sieben einzeln adoptierbaren Bausteinen (S1 Netz-Segmentierung, S2 verschlüsselte Host-Verbindungen, S3 Firewall nach Demand, S4 deterministische Aktions-Tools mit Human in the Loop, S5 Monitoring/Logging/wöchentliche Analyse, S6 ganzheitliche sichere Entwicklungsumgebung, S7 optionale Potential-Prüfung) sowie einem öffentlichen Unterabschnitt „Publizieren mit eigener Identität\" (P1 digitaler Zwilling, P2 Benchmark-Veröffentlichung). Der Init-Wizard stellt eine zweite Frage („Soll das Projekt agentisch mit KI-Agents arbeiten und/oder über ein eigenes Netz verfügen?"). Die Potential-Prüfung (S7) führt die Benchmark-Idee (B7) vollständig zusammen: einmaliger Aufwand, je Projekt individuell gestaltbar, mit dem Ziel digitaler Souveränität und Kostenreduktion.

## Konsequenzen
Einfacher: agentische Projekte erhalten eine checkbare Sicherheitshülle; die Prompt-Injection-Abwehr wird zum expliziten Baustein statt impliziter Hoffnung; die Benchmark-/Souveränitäts-Idee hat einen festen Platz im Konzept. Erschwerter: eine weitere Variantendatei + Verlinkungspflege; Adoption braucht Disziplin (je Baustein eine Entscheidung im Decision Log). Verworfen: Alles in `agentische-entwicklung.md` untergebracht (würde Sicherheits- und Netzwerkthemen beim Entwicklungs-Baustein-Set beimischen) und die Sicherheitsregeln als neue Konventions-Regeln 11+ (würde das Meta-README mit projektspezifischer Tiefe zumüllen — Regel: Varianten gehören in `varianten/`).
