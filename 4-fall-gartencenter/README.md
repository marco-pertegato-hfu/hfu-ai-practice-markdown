# Fallstudie: Bewässerung im Gartencenter – Abend 1

**4. Dezember 2026 · Markdown, ADR und Git**

In dieser Fallstudie begleitest du die Bewässerung im Aussenbereich `A1`: Zuerst beschreibst du das bestehende System, danach untersuchst du einen Vorfall und begründest eine Verbesserung. Mit jeder Aufgabe wächst deine Dokumentation.

Diese Übersicht gibt dir den roten Faden. Die Fallinformationen findest du in den verlinkten PDFs. Bearbeite die Aufgaben der Reihe nach und beginne die nächste Etappe nach Freigabe durch die Lehrperson. Erstelle deine Ergebnisse in deinem eigenen Arbeitsordner bzw. Git-Repository.

## Der Weg durch die Übungen

<a id="aufgabe-1-systembeschreibung"></a>

### Aufgabe 1 – Das Ausgangssystem verstehen

Lies die [Ausgangslage (PDF)](02_Ausgangslage_Systembeschreibung.pdf) und ordne die Informationen in einer **`systembeschreibung.md`**. Sie erklärt Aufbau, Betrieb und Grenzen des beschriebenen Systems.

<a id="aufgabe-2-readme"></a>

### Aufgabe 2 – Den Einstieg schaffen

Erstelle aus deiner Systembeschreibung eine kurze **`README.md`**. Sie erklärt Zweck, dokumentierten Stand und Leseweg und verlinkt die ausführliche Systembeschreibung.

<a id="aufgabe-3-vorfallbericht"></a>

### Aufgabe 3 – Den Regenvorfall untersuchen

Lies den [Regenvorfall (PDF)](03_Regenvorfall.pdf) und erstelle **`berichte/vorfall-01.md`**. Trenne Beobachtungen, Gerätebefehle, Schlussfolgerungen und offene Fragen. Mache den Bericht über deine Dokumentation auffindbar.

<a id="aufgabe-4-architekturentscheid"></a>

### Aufgabe 4 – Eine Wetterregel begründen

Nutze die [Vorgaben für die Wetterregel (PDF)](04_Vorgaben_fuer_die_Wetterregel.pdf), um eine eigene Wetterregel zu entwickeln und in **`entscheidungen/ADR-001.md`** zu begründen. Aktualisiere anschliessend Systembeschreibung und README auf den gewählten Stand.

## Zeitstrahl im Gartencenter

Die folgenden Daten gehören zur **Fallgeschichte im Oktober 2026**. Die Kursabende finden im Dezember statt.

| Wann? | Was passiert im Gartencenter? | Dokument |
| :--- | :--- | :--- |
| **12. Oktober 2026** | **Ausgangsstand:** `C1` steuert die Bewässerung täglich um 06:00 und 18:00 Uhr für je zehn Minuten. Wetterdaten werden noch nicht berücksichtigt. Diesen Stand dokumentierst du in Aufgaben 1 und 2. | [2 – Ausgangslage](02_Ausgangslage_Systembeschreibung.pdf) |
| **20. Oktober, etwa 17:25–17:45 Uhr** | Eine Mitarbeiterin beobachtet Regen im Aussenbereich. Die Regenmenge wird nicht gemessen. | [3 – Regenvorfall](03_Regenvorfall.pdf) |
| **20. Oktober, 17:55 Uhr** | Auf mehreren Topfoberflächen steht Wasser. | [3 – Regenvorfall](03_Regenvorfall.pdf) |
| **20. Oktober, 18:00 Uhr** | `C1` sendet den automatischen Öffnungsbefehl an `V1`. | [3 – Regenvorfall](03_Regenvorfall.pdf) |
| **20. Oktober, 18:03 Uhr** | Die Mitarbeiterin sieht Wasser an Düsen von `D1` in Wurzelnähe sprühen. | [3 – Regenvorfall](03_Regenvorfall.pdf) |
| **20. Oktober, 18:10 Uhr** | `C1` sendet den automatischen Schliessbefehl an `V1`. | [3 – Regenvorfall](03_Regenvorfall.pdf) |
| **21. Oktober, am folgenden Morgen** | Einige der geprüften Töpfe sind noch auffällig nass. Diese Nachbeobachtung gehört zum Regenvorfall aus Aufgabe 3. | [3 – Regenvorfall](03_Regenvorfall.pdf) |
| **Ab 21. Oktober 2026** | **Wetterentscheidung:** Gemäss den Vorgaben für die Wetterregel übernimmt die Leitung die in `ADR-001.md` festgelegte Wetterregel. Welche Regel das ist, entscheidest und begründest du in Aufgabe 4. | [4 – Vorgaben für die Wetterregel](04_Vorgaben_fuer_die_Wetterregel.pdf) |

Die Uhrzeit der Einführung der Wetterregel ist nicht angegeben. Ob sie Wasser spart oder Pflanzen schützt, wurde nicht gemessen.

## Ergebnis und Anschluss

Am Ende der vier Aufgaben gehören diese Dateien zu deiner Dokumentation:

```text
README.md
systembeschreibung.md
berichte/vorfall-01.md
entscheidungen/ADR-001.md
```

Damit arbeitest du am **zweiten Kursabend am 11. Dezember 2026** weiter und ergänzt die Dokumentation mit **Mermaid-Diagrammen**.

[Zur Kursübersicht](../README.md)
