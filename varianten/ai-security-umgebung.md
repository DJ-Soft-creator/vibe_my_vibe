<!-- vmv 0.0.10 #vmv · öffentlich (im git) · Backup: git-remote -->
# Variante: AI-Security & abgesicherte Umgebung

> Ausprägung für Projekte, die **agentisch mit KI-Agents** entwickelt und betrieben werden und dabei eine ganzheitlich abgesicherte Umgebung brauchen: Netzwerksicht, deterministische Aktionen, Monitoring und eine optionale Potential-Prüfung der eigenen Entwicklungsumgebung. Meta-Regeln: [../README.md](../README.md). Bausteine der agentischen Entwicklung: [agentische-entwicklung.md](agentische-entwicklung.md).

Diese Datei ist die Vertragsquelle für die Sicherheits-Bausteine (S1–S7). Adoption ist **selektiv**: Der Projektleiter entscheidet pro Baustein, was übernommen wird. Kein Baustein ist ohne diese Entscheidung verpflichtend.

## Leitgedanke

Agentische Projekte haben eine doppelte Angriffsfläche: den **Code** (klassische Software-Sicherheit) und die **agentische Steuerung** (KI kann getäuscht werden — Stichwort Prompt-Injection). Die Antwort ist keine einzelne Maßnahme, sondern eine Umgebung, in der Sicherheitsentscheidungen **deterministisch und vom Menschen gesteuert** bleiben, während die KI innerhalb klarer Grenzen arbeitet.

Das Konzept liefert die **inneren Regeln**; die **äußeren Grenzen** (Zonen, V-LANs, Namensraum) kommen aus dem begleitenden Netzwerk-Konzept des Themes-Projekts — dort gilt: jede App/Instanz bekommt genau einen Security-Kontext, und genau dieser Kontext ist hier der Bezugspunkt.

## Wann ist diese Variante relevant?

- Der Init-Wizard fragt: **„Soll das Projekt agentisch mit KI-Agents arbeiten und/oder über ein eigenes Netz verfügen?"** — nur dann werden diese Bausteine angeboten.
- Reine Themen-/Journal-Projekte ohne agentische Runs und ohne eigenes Netz: nicht relevant.

## Die Bausteine (S1–S7)

Jeder Baustein ist einzeln adoptierbar. Der Verbesserungs-Modus (README §6) bietet sie bestehenden Projekten einzeln an.

### S1 — Netz-Segmentierung nach Security-Kontext

Jede Anwendung/Instanz hat genau einen Security-Kontext → genau eine Zone. Zonen trennen Privacy-/Security-Klassen (nicht Geografie). Innerhalb der Zonen gilt ein Namensmuster (thematische Ebene > Instanz-Ebene), damit Grenzen für Menschen und KI vorhersehbar bleiben. Legacy-Umgebungen werden schrittweise aufgeräumt, nicht ersetzt.

### S2 — Verschlüsselte Host-Verbindungen (immer)

Zwischen den eigenen Hosts und für Clients läuft der Netzwerk-Traffic **durchgehend verschlüsselt** (z. B. WireGuard im eigenen Haus). Kein unverschlüsselter Innenverkehr als Normalfall; offene Ports nur, wo es wirklich nötig ist — und dann bewusst decision-logged.

### S3 — Firewall nach Demand

Internet-Zugang ist Ausnahmezustand, nicht Default. Regeln greifen **nach Demand**: Ein Host bekommt Internet nur, wenn und wann er es braucht — der Agent kann den Zugang für einige Hosts selbstständig steuern (z. B. „nur für Updates"). Damit liegt die größte Gefahr (ungeplanter Außenverkehr) nicht bei der KI, sondern in determinierten Regeln.

### S4 — Deterministische Aktions-Tools (Human in the Loop)

Kritische Aktionen (Push, Deploy, Außenkommunikation, Löschungen) laufen **nie** über die KI, sondern über deterministische Tools mit menschlicher Freigabe — z. B. ein eigenes Push-Script mit Vorschau → Bestätigung → Push → Verifikation (vgl. README Regel 8). Die KI darf den Ablauf **nicht** beeinflussen: kein Pfad, auf dem ein PROMPT oder ein kompromittiertes Tool-Ergebnis eine Aktion auslöst (Prompt-Injection-Abwehr). Optionen: **Human Informed** (Mensch wird informiert, Aktion ist bereits erlaubt) und **Human in the Loop** (Mensch bestätigt vor der Aktion) — je nach Risiko des Bausteins festlegen.

### S5 — Monitoring, Logging & wöchentliche Analyse

Verdächtige Aktivitäten auf den Hosts werden systematisch erkannt: Auslastung (CPU, RAM, Netzwerk-Traffic) als steter Blick auf ungewöhnliche Last; **wöchentliche Log-Analyse** nach verdächtigen Ereignissen. Bei größeren Projekten / im Firmen-Umfeld zusätzlich zentrales Logging und Monitoring — im privaten Rahmen bewusst schlanker gehalten.

### S6 — Ganzheitliche sichere Entwicklungsumgebung

Führt die Bausteine der agentischen Entwicklung mit der Netzebene zusammen: reproduzierbare, gepinnte Umgebung (B1), Session-Profile mit Rechten (B2), Notar-Struktur (B3), Betrieb/Inspection-Runs (P5) — plus S1–S5 als äußere Hülle. Ergebnis: „Grün" heißt geprüft auf **dieser** Umgebung, und die Umgebung selbst ist abgesichert.

### S7 — Potential-Prüfung der eigenen Umgebung (optional, je Projekt individuell)

Kalibrierung der eigenen lokalen Entwicklungsumgebung: **Einmaliger Aufwand**, danach belastbares Wissen, was mit einem kleineren lokalen Modell + angepasstem Harness realistisch zu erwarten ist.

- **Ablauf (Vorschlag, je Projekt anpassbar):** Entwicklung mit dem lokalen Modell und angepasstem Harness → Prüfung durch ein Frontier-Modell als **unabhängigen Notar** (B5 Stufe 2) → A/B-Vergleich beider Wege → ergänzt um spezielle IT-Security-Prüfungen, wenn das Projekt sie braucht.
- **Ergebnis ist eine Level-Erwartung** je Modell-/Harness-Kombination — Dokumentationsanspruch, kein Pflichtprozess.
- **Nutzen:** Einordnung, was die lokalen Token wert sind; mit welchem Äquivalent man ohne Cloud-Token-Limit arbeitet; und wo es sich immer lohnt, noch einmal ein Cloud-Modell drüberschauen zu lassen.
- **Zielpunkte:** Reduzierung der Kosten und **digitale Souveränität** — inklusive potentieller Unabhängigkeit von Cloud-Anbietern, sollten diese Preise/AGB ändern.
- **Verbindung:** B7 (AI-Benchmark) bleibt die kurze Referenz auf diese Potential-Prüfung; diese Datei trägt den Kontext.

---

## Öffentlicher Unterabschnitt: Publizieren mit eigener Identität

Erste Ansätze, wie ein Projekt seine **eigene, wiedererkennbare Note** nach außen trägt — ohne die eigene Persönlichkeit kopierbar zu machen.

### P1 — Digitaler Zwilling (Sprache)

Die eigene Stimme wird per KI nachgebaut (z. B. Qwen-3-TTS) und als **digitaler Zwilling** veröffentlicht: authentisch — die KI spricht, weil sie stundenlange Sprach-zu-Text-Daten analysiert hat — aber **pseudonymisiert**, damit niemand die eigene Persönlichkeit einfach kopieren kann. Die KI spricht wie der Mensch, weil sie seine Sprache gelernt hat; der Mensch steuert. Veröffentlichbar aus dieser Sicht: das Prinzip und die Concept-Erklärung, warum man sich in öffentlichen Systemen so wenig wie möglich zu erkennen gibt.

### P2 — Benchmark-Veröffentlichung

Die Ergebnisse der Potential-Prüfung (S7) können veröffentlicht werden: Harness, Ablauf und Level-Erwartung als Referenz für andere — inkl. der Begründung, warum genau diese Modell-/Harness-Kombination gewählt wurde. Die eigentliche Projekt-Identität bleibt dabei pseudonymisiert (P1).

## Adopt-Regeln für diese Variante

- Wie §4 im Meta-README: Vorhandenes wird **nie überschrieben oder umbenannt** — nur fehlende Bausteine werden angeboten.
- Jede Adoption (Neu oder Verbesserungs-Modus) = Decision-Log-Eintrag (`AI_CONTEXT.md`) + Eintrag in `VERSIONEN.json`.
- Bausteine sind unabhängig voneinander: S1–S5 gehen auch ohne agentische Entwicklung (B1–B7); S6 setzt B1–B3/P5 voraus; S7 erweitert B7.

## Verknüpfung

- **Netzwerk-Konzept (Schwesterdatei im Themenprojekt):** äußere Grenzen — Zonen, V-LANs, Namensraum. S1–S5 bauen darauf auf.
- **Agentische Entwicklung (B1–B7):** innere Arbeitsweise. S6 verknüpft, S7 erweitert B7.
- **README Regel 8 (Push-Gate) & Regel 10 (ADR):** S4 ist die generalisierte Form des Push-Gates; jede Zonen-/Baustein-Entscheidung dieser Variante wird als ADR festgehalten.
