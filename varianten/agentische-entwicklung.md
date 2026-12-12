<!-- vmv 0.0.9 #vmv · öffentlich (im git) · Backup: git-remote -->
# Variante: Agentische Entwicklung

> Ausprägung des Meta-Konzepts für Entwicklungsprojekte, die **agentisch mit KI-Agents** entwickelt werden. Basis für jedes Entwicklungsprojekt: [entwicklungsprojekte.md](entwicklungsprojekte.md). Meta-Regeln: [../README.md](../README.md).

Diese Datei ist die Vertragsquelle für die agentischen Entwicklungsbausteine. Adoption ist **selektiv**: Der Projektleiter entscheidet pro Baustein, was übernommen wird. Kein Baustein ist ohne diese Entscheidung verpflichtend.

## Wann ist diese Variante relevant?

- Der Init-Wizard fragt: **„Ist das ein Entwicklungsprojekt?"** — nur dann werden diese Bausteine angeboten.
- Themen-/Journal-Projekte: nicht relevant (siehe [themen-projekte.md](themen-projekte.md)).

## Die Bausteine (B1–B7)

Jeder Baustein ist einzeln adoptierbar. Der Verbesserungs-Modus (README §6) bietet sie bestehenden Projekten einzeln an.

### B1 — Entwicklungsumgebung

Reproduzierbare, gepinnte Umgebung, damit jeder Stand (auch rückwirkend) beurteilbar bleibt.

- Toolchain gepinnt (z. B. `rust-toolchain.toml`, `.nvmrc`, Lockfiles ins Repo).
- Alle Checks in **einem** Runner gebündelt: Typecheck, Lint, Format, Tests, Build — ein Befehl, deterministisch.
- Optional: Dev-Container/Devbox als harte Umgebungsgrenze.
- Einmal eingerichtet gilt: „Grün" heißt grün auf dieser Umgebung — andere Umgebungen werden im Prüfprotokoll (B3) ausgewiesen.

### B2 — Session-Profile / Harness-Policy

Jede Agent-Session deklariert vorab ihr Recht: **welche Tools sind aktiv, darf sie schreiben oder nur lesen?**

- Lesende Profile für Analyse/Review/Bewertung (z. B. in Pi: `pi --tools read,grep,find,ls` bzw. `--exclude-tools`), schreibende Profile nur für Implementierung.
- Optional: Permission-Gates (z. B. Schreibverbote auf sensible Pfade) als zweite Linie — fehlende Tools sind eine Regel, Gates sind ein Erzwingungsmechanismus.
- Profiles als benannte Presets im Projekt dokumentieren, welche Rolle welche Session startet.

### B3 — Notar-Struktur

Lückenloser Nachweis, dass nach Standard gearbeitet wurde — nicht behauptet, sondern belegt.

- Signierte Commits (SSH/GPG), damit Zuschreibung und Unverändertheit nachweisbar sind.
- **Prüfprotokoll je Stand/Release** als Artefakt: was wurde auf welcher Umgebung geprüft, was ist offen (plattformabhängige Tests!), wer hat geprüft (Mensch/Modell).
- Test-, Review- und Inspektions-Reports als Dateien mit Hash archiviert (Artefakt-Ordner je Release).
- Gewichtete Entscheidungen als ADR (README Regel 10) — die Notar-Kette beginnt bei der Entscheidung, nicht erst beim Code.

### B4 — Phasenmodell der agentischen Entwicklung

Wann welcher Schritt — mit Prompt-Impuls und Session-Profil:

| Phase | Wann | Kernschritt | Prompt-Impuls (Beispiel) | Toolset/Profil | Exit-Kriterium |
|---|---|---|---|---|---|
| P0 Spezifikation | Projektstart / neues Feature | Idee → Anforderung, Marktlage, Randbedingungen | „Circle diesen Wunsch ein: Ziel, Nicht-Ziele, Offenes sammeln." | lesend | Spec/FR abgestimmt |
| P1 Umgebung & Notar | vor erster Codezeile | B1 + B3-Basis aufsetzen | „Setze Checks-Runner, Pinne Toolchain, lege Prüfprotokoll-Anlage an." | schreibend | Alle Checks grün, Notar aktiv |
| P2 Implementierung | je Feature | Test-nah bauen, in kleinen Schritten | „Baue Feature X mit Tests; weiche vom Plan ab und dokumentiere jede Abweichung." | schreibend | Feature-Tests grün |
| P3 Validierung | je Feature/Release | Deterministische Checks + Notar-Review (B5) | „Reviewe diesen Stand gegen die Spec; behaupte nichts Ungeprüftes." | lesend + Frontier (B5) | Prüfprotokoll vollständig |
| P4 Merge/Release | nach P3 | Menschliche Freigabe, Artefakte archivieren | — | Mensch (`vmv-push`) | Release markiert, Artefakte gehasht |
| P5 Betrieb | laufend | Security-Inspection, Tech Debt, Dependency-Updates (ACT) | „Inspection-Run nach AGENTS_SUBSESSIONS.md." | definierte Runs | Run-Protokoll archiviert |

### B5 — Validierungsladder (Notar-Funktion)

Drei Stufen, Kosten bewusst gestaffelt — die Projektleitung wählt pro Projekt/Release, wie weit sie geht:

1. **Stufe 1 — deterministisch (lokal, ~0 €):** Lint/Typecheck/Tests/Build, Codemap, Struktur-Checks. Muss immer laufen.
2. **Stufe 2 — Frontier-Modell als Notar:** externes/stärkeres Modell reviewed den Stand gegen Spec/Plan (Robustheit, verlorene Daten, Race Conditions). Ausgabe wird als Prüfprotokoll-Artefakt abgelegt. Kostenrelevant → siehe B6.
3. **Stufe 3 — IT-Sec-/Architektur-Checkup:** Sicherheits-Checkup, Architekturabnahme inkl. **Risikoeinschätzung** und **SBOM** (Software Bill of Materials) je Release. Bei Bedarf extern/beauftragt — Geld einplanen.

Regel: Ein Review-Protokoll behauptet nichts, was nicht tatsächlich geprüft wurde (Umgebungs-Lücken ausdrücklich ausweisen).

### B6 — Kostenmodell (Token-Kosten pro Feature)

Welcher Weg ist für *dieses* Projekt günstiger — das ist eine darstellbare Entscheidung, keine Glaubensfrage.

- **Messung:** Token-/Kosten pro Feature aus den Session-Daten der Agent-Harnesses (z. B. Pi: Tokens/Kosten je Session).
- **Vergleich:** Fix-Abo (z. B. Claude ~20 €/Monat) vs. Token-Abrechnung (z. B. OpenRouter, Modellwahl frei) vs. lokal — je nach Projekt und Nutzungsdauer unterschiedlich günstig.
- **Entscheidungsregel:** pro Projekt (und bei stark schwankendem Volumen: pro Phase) festhalten, welches Modell/Anbieter für Implementierung und für den Frontier-Notar (B5 Stufe 2) genutzt wird — mit Begründung in der ADR oder im Kosten-Notizdokument.

### B7 — AI-Benchmark (optional, reine Erwartungskalibrierung)

Benchmark der **eigenen lokalen Entwicklungsumgebung**: Was ist mit einem bestimmten Modell + Harness + Prompting realistisch zu erwarten?

- Quelle: externe Reviews fremder Implementierungen (z. B. Claude-Code-Beurteilung einer Qwen-Implementierung), Journal-Erkenntnisse, eigene Prüfprotokolle (B3).
- Ergebnis ist eine **Level-Erwartung** je Modell-/Harness-Kombination — Dokumentationsanspruch, kein Pflichtprozess.
- Dient der Einordnung von B5: Wo steht die eigene Umgebung, wo ein externes frontier-Modell als Notar lohnt.
- Vollständiger Kontext (Ablauf, A/B-Vergleich mit unabhängiger IT-Sec-Prüfung, Souveränitäts-Ziele): Siehe Potential-Prüfung **S7** in [ai-security-umgebung.md](ai-security-umgebung.md).

## Adopt-Regeln für diese Variante

- Wie §4 im Meta-README: Vorhandenes wird **nie überschrieben oder umbenannt** — nur fehlende Bausteine werden angeboten.
- Jede Adoption (Neu oder Verbesserungs-Modus) = Decision-Log-Eintrag (`AI_CONTEXT.md`) + Eintrag in `VERSIONEN.json`.
- Bausteine sind unabhängig voneinander: B1 ohne B3 ist gültig, B7 ist immer optional.