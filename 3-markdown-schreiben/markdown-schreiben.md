# Markdown schreiben

[Zur Kursübersicht](../README.md)

Hier findest du die Beispiele aus den Abschnitten **«Markdown schreiben»** und **«Mehr mit Markdown»** der [Präsentation (PDF)](../0-markdown/20261204_Markdown_AI_Practice.pdf#page=25), in der Reihenfolge der **Folien 25–46**.

Kopiere den Quelltext in eine eigene `.md`-Datei und vergleiche ihn mit der Vorschau deines Editors. **CommonMark** bezeichnet den Basisstandard. **Erweiterungen** wie Tabellen, Aufgabenlisten, GitHub-Alerts oder Formeln werden je nach Editor und Plattform unterschiedlich unterstützt. Auch eingebettetes HTML kann gefiltert werden.

## Inhalt

1. [Neue Zeile oder neuer Absatz?](#neue-zeile-oder-neuer-absatz)
2. [Überschriften von H1 bis H6](#überschriften-von-h1-bis-h6)
3. [Kursiv und fett mit Markdown](#kursiv-und-fett-mit-markdown)
4. [Zitate mit Markdown](#zitate-mit-markdown)
5. [Hinweisboxen mit GitHub-Alerts](#hinweisboxen-mit-github-alerts)
6. [Code im Text und als Block](#code-im-text-und-als-block)
7. [Listen und Unterpunkte](#listen-und-unterpunkte)
8. [Aufgabenlisten in Markdown](#aufgabenlisten-in-markdown)
9. [Tabellen in Markdown](#tabellen-in-markdown)
10. [Horizontale Trennlinien](#horizontale-trennlinien)
11. [Links in Markdown](#links-in-markdown)
12. [Links innerhalb eines Dokuments](#links-innerhalb-eines-dokuments)
13. [Bilder einfügen und verlinken](#bilder-einfügen-und-verlinken)
14. [Klickbare Bilder in Markdown](#klickbare-bilder-in-markdown)
15. [Metadaten mit YAML-Frontmatter](#metadaten-mit-yaml-frontmatter)
16. [HTML in Markdown: im Satz oder als Block](#html-in-markdown-im-satz-oder-als-block)
17. [Definitionslisten mit HTML](#definitionslisten-mit-html)
18. [HTML-Elemente auf GitHub](#html-elemente-auf-github)
19. [Warum die Vorschau variieren kann](#warum-die-vorschau-variieren-kann)
20. [Formeln in Markdown](#formeln-in-markdown)
21. [Markdown: hilfreiche Links](#markdown-hilfreiche-links)

## Neue Zeile oder neuer Absatz?

**Folie 25 · CommonMark**

Eine Leerzeile trennt zwei Absätze. Ein Zeilenumbruch trennt zwei Zeilen innerhalb eines Absatzes.

### Einmal Enter

**Quelltext:**

```markdown
Zeile 1
Zeile 2
```

**Typische Vorschau:**

Zeile 1
Zeile 2

Die beiden Quelltextzeilen gehören zum selben Absatz. Viele Vorschauen zeigen sie als `Zeile 1 Zeile 2`; manche Editoren behalten den einfachen Zeilenwechsel bei.

### Zwei Leerzeichen und Enter

**Quelltext:** Hinter `Zeile 1` stehen hier zwei echte Leerzeichen.

```markdown
Zeile 1  
Zeile 2
```

**Vorschau:**

Zeile 1  
Zeile 2

In der Folie werden die unsichtbaren Leerzeichen mit `··` dargestellt. Diese Punkte gehören nicht zum Markdown-Quelltext.

### Backslash und Enter

**Quelltext:**

```markdown
Zeile 1\
Zeile 2
```

**Vorschau:**

Zeile 1\
Zeile 2

### HTML-Zeilenumbruch

**Quelltext:**

```markdown
Zeile 1<br>Zeile 2
```

**Vorschau, wenn HTML unterstützt wird:**

Zeile 1<br>Zeile 2

### Zweimal Enter: ein neuer Absatz

**Quelltext:**

```markdown
Zeile 1

Zeile 2
```

**Vorschau:**

Zeile 1

Zeile 2

## Überschriften von H1 bis H6

**Folie 26 · CommonMark**

Die Anzahl der Rauten bestimmt die Ebene. Nach den Rauten folgt ein Leerzeichen.

**Quelltext für alle sechs Ebenen:**

```markdown
# Überschrift
## Überschrift
### Überschrift
#### Überschrift
##### Überschrift
###### Überschrift
```

`#` steht für H1, `##` für H2 und so weiter bis H6. Die Vorschau stellt die Ebenen unterschiedlich dar. Probiere sie in einer eigenen Datei aus.

**Alternative Schreibweise für H1 und H2:**

```markdown
Überschrift
=====

Überschrift
-----
```

Die erste Überschrift ist H1, die zweite H2. Es gibt kein H7: Sieben Rauten vor dem Text ergeben keine Überschrift.

## Kursiv und fett mit Markdown

**Folie 27 · CommonMark**

| Hervorhebung | Quelltext | Vorschau |
| --- | --- | --- |
| Kursiv | `*Wort*` oder `_Wort_` | *Wort* |
| Fett | `**Wort**` oder `__Wort__` | **Wort** |
| Fett und kursiv | `***Wort***` oder `___Wort___` | ***Wort*** |

Für Hervorhebungen verwenden wir bevorzugt Sternchen.

### Sternchen und Unterstriche innerhalb eines Wortes

| Quelltext | Vorschau | Erklärung |
| --- | --- | --- |
| `un*fass*bar` | un*fass*bar | Sternchen können einen Wortteil hervorheben. |
| `un_fass_bar` | un_fass_bar | Unterstriche zwischen Buchstaben bleiben sichtbar. |
| `lena_meier` | lena_meier | Der Unterstrich bleibt Teil des Namens. |
| `_lena_` | _lena_ | Die Unterstriche erzeugen Kursivschrift. |
| `\_lena\_` | \_lena\_ | Der Backslash macht jedes `_` zum Textzeichen. |

## Zitate mit Markdown

**Folie 28 · CommonMark**

Ein `>` am Zeilenanfang kennzeichnet ein Blockzitat.

**Quelltext:** Hinter dem ersten Satz stehen zwei Leerzeichen für den Zeilenumbruch.

```markdown
> This is a blockquote.  
> On a new line.
>
> A new paragraph.
```

**Vorschau:**

> This is a blockquote.  
> On a new line.
>
> A new paragraph.

Eine Zeile mit nur `>` trennt zwei Absätze innerhalb desselben Zitats.

### Ein Zitat innerhalb eines Zitats

**Quelltext:**

```markdown
> Mia schrieb:
> > Der Termin steht.
```

**Vorschau:**

> Mia schrieb:
> > Der Termin steht.

Das zweite `>` rückt den zitierten Satz eine Ebene tiefer ein.

## Hinweisboxen mit GitHub-Alerts

**Folie 29 · Erweiterung: GitHub-Alerts**

Die erste Zeile eines Blockzitats bestimmt, welche Hinweisbox GitHub anzeigt.

**Quelltext:**

```markdown
> [!WARNING]
> Beim Löschen gehen alle
> Änderungen verloren.
```

**Vorschau:** Auf GitHub erscheint eine Warnbox. Ein Editor ohne diese Erweiterung zeigt möglicherweise ein gewöhnliches Blockzitat.

> [!WARNING]
> Beim Löschen gehen alle
> Änderungen verloren.

| Typ | Zweck |
| --- | --- |
| `[!NOTE]` | Zusatzinformation |
| `[!TIP]` | Hilfreicher Tipp |
| `[!IMPORTANT]` | Zentrale Information |
| `[!WARNING]` | Warnung vor einem Risiko |
| `[!CAUTION]` | Drohende schwere Folgen |

## Code im Text und als Block

**Folie 30 · CommonMark**

### Inline-Code

Ein Backtick vor und nach dem Code markiert Code innerhalb eines Satzes.

**Quelltext:**

```markdown
Nutze `print("Hello, World!")`.
```

**Vorschau:**

Nutze `print("Hello, World!")`.

### Codeblock mit drei Backticks

Ein «fenced Codeblock» ist durch drei Backticks begrenzt. Die optionale Sprachangabe, hier `python`, hilft dem Editor bei der farbigen Darstellung.

**Quelltext:**

````markdown
```python
# Begrüssung ausgeben
print("Hello, World!")
```
````

**Vorschau:**

```python
# Begrüssung ausgeben
print("Hello, World!")
```

### Codeblock mit vier Leerzeichen

Auch vier Leerzeichen am Anfang jeder Zeile erzeugen einen Codeblock. Vor dem eingerückten Block bleibt eine Leerzeile.

**Quelltext:** Die Einrückung besteht aus vier echten Leerzeichen.

```markdown
    var x = 10;
    var y = 20;
```

**Vorschau:**

    var x = 10;
    var y = 20;

## Listen und Unterpunkte

**Folie 31 · CommonMark**

### Ungeordnete Liste

**Quelltext:**

```markdown
- Punkt 1
- Punkt 2
  - Unterpunkt 2.1
- Punkt 3
```

**Vorschau:**

- Punkt 1
- Punkt 2
  - Unterpunkt 2.1
- Punkt 3

Als Listenzeichen funktionieren `-`, `*` und `+`, jeweils mit einem anschliessenden Leerzeichen. Bleibe innerhalb einer Liste bei einem Zeichen.

### Nummerierte Liste

**Quelltext:**

```markdown
1. Erster Punkt
2. Zweiter Punkt
   1. Unterpunkt 2.1
   2. Unterpunkt 2.2
3. Dritter Punkt
```

**Vorschau:**

1. Erster Punkt
2. Zweiter Punkt
   1. Unterpunkt 2.1
   2. Unterpunkt 2.2
3. Dritter Punkt

### Liste mit Folgezeile und Zitat

**Quelltext:** Die Folgezeilen sind eingerückt. Hinter `Erster Punkt`, `Zweiter Punkt` und `Erste Zeile` stehen jeweils zwei Leerzeichen.

```markdown
1. Erster Punkt  
   Hier geht es weiter.
2. Zweiter Punkt  
   Dazu ein Zitat:
   > Erste Zeile  
   > Zweite Zeile
3. Dritter Punkt
```

**Vorschau:**

1. Erster Punkt  
   Hier geht es weiter.
2. Zweiter Punkt  
   Dazu ein Zitat:
   > Erste Zeile  
   > Zweite Zeile
3. Dritter Punkt

## Aufgabenlisten in Markdown

**Folie 32 · Erweiterung: GitHub Flavored Markdown (GFM)**

Ein Kästchen vor jedem Listenpunkt zeigt, ob eine Aufgabe offen oder erledigt ist.

**Quelltext:**

```markdown
- [ ] Entwurf prüfen
- [x] Titel festlegen
- [ ] Text freigeben
```

**Vorschau bei Unterstützung von Aufgabenlisten:**

- [ ] Entwurf prüfen
- [x] Titel festlegen
- [ ] Text freigeben

Zum Abhaken ersetzt du das Leerzeichen zwischen den Klammern durch ein `x`.

## Tabellen in Markdown

**Folie 33 · Erweiterung: GitHub Flavored Markdown (GFM)**

Senkrechte Striche trennen die Spalten. Die zweite Zeile trennt den Tabellenkopf vom Inhalt und legt die Ausrichtung fest.

**Quelltext:**

```markdown
| Name   | Team  | Punkte |
| :----- | :---: | -----: |
| Ada    | A     |      8 |
| Leonie | B     |    125 |
| Noah   | A     |     32 |
```

**Vorschau bei Unterstützung von Tabellen:**

| Name   | Team  | Punkte |
| :----- | :---: | -----: |
| Ada    | A     |      8 |
| Leonie | B     |    125 |
| Noah   | A     |     32 |

Die Position des Doppelpunkts entscheidet:

- `:---` – linksbündig
- `:---:` – zentriert
- `---:` – rechtsbündig

Ohne Doppelpunkt ist die Ausrichtung nicht ausdrücklich festgelegt; Text wird üblicherweise linksbündig angezeigt.

## Horizontale Trennlinien

**Folie 34 · CommonMark**

Eine Trennlinie entsteht aus mindestens drei gleichen Zeichen auf einer eigenen Zeile.

| Zeichen | Ohne Leerzeichen | Mit Leerzeichen |
| --- | --- | --- |
| Bindestriche | `---` | `- - -` |
| Sternchen | `***` | `* * *` |
| Unterstriche | `___` | `_ _ _` |

**Quelltext:**

```markdown
Erster Absatz.

---

Zweiter Absatz.
```

**Vorschau:**

Erster Absatz.

---

Zweiter Absatz.

**Achtung:** Ohne Leerzeile vor `---` wird der Text direkt darüber zur Überschrift H2. Das ist die alternative Schreibweise aus Folie 26.

## Links in Markdown

**Folie 35 · CommonMark**

Der Linktext steht in eckigen Klammern. Für die Zieladresse gibt es zwei Schreibweisen.

### Direkter Link

**Quelltext:**

```markdown
- Suche: [Google](https://www.google.com)
- KI: [ChatGPT](https://chat.openai.com/)
```

**Vorschau:**

- Suche: [Google](https://www.google.com)
- KI: [ChatGPT](https://chat.openai.com/)

### Referenzlink

**Quelltext:**

```markdown
- Suche: [Google][1]
- KI: [ChatGPT][2]

[1]: https://www.google.com
[2]: https://chat.openai.com/
```

**Vorschau:**

- Suche: [Google][1]
- KI: [ChatGPT][2]

[1]: https://www.google.com
[2]: https://chat.openai.com/

Mit Referenzen kannst du eine Adresse einmal definieren und mehrfach verwenden. Die Referenzdefinitionen selbst erscheinen nicht in der Vorschau.

## Links innerhalb eines Dokuments

**Folie 36 · Erweiterung: automatische Überschriftenanker**

Ein Abschnittslink springt zu einer Überschrift in derselben Markdown-Datei.

**Quelltext für das Sprungziel:**

```markdown
## Links in Markdown
```

**Quelltext für den Link:**

```markdown
[Zurück zu den Links](#links-in-markdown)
```

**Anklickbare Vorschau:**

[Zurück zu den Links](#links-in-markdown)

Der Link springt hier zum vorherigen Abschnitt. GitHub erzeugt aus «Links in Markdown» den Anker `#links-in-markdown`. Bei «Header 1» lautet das Linkziel `#header-1`. Andere Programme können Überschriftenanker anders erzeugen.

## Bilder einfügen und verlinken

**Folie 37 · CommonMark**

Die Grundsyntax lautet `![Alternativtext](bild.png)`. Die Datei [bild.png](bild.png) liegt neben dieser Markdown-Datei und enthält dasselbe Beispielbild wie die Folie.

### Bild aus dem eigenen Ordner

**Quelltext:**

```markdown
![Sonne über zwei Bergen](bild.png)
```

**Vorschau:**

![Sonne über zwei Bergen](bild.png)

### Bild über eine Webadresse

**Quelltext:**

```markdown
![W3C-Logo](https://www.w3.org/Icons/w3c_home.png)
```

**Vorschau:**

![W3C-Logo](https://www.w3.org/Icons/w3c_home.png)

### Bilddatei als Link

Ohne das Ausrufezeichen entsteht ein Link auf die Bilddatei.

**Quelltext:**

```markdown
[Sonne über zwei Bergen](bild.png)
```

**Vorschau:**

[Sonne über zwei Bergen](bild.png)

Der Alternativtext beschreibt das Bild. Ein Screenreader kann ihn vorlesen, und er hilft, wenn das Bild nicht geladen wird. Wenn du das lokale Beispiel in einen anderen Ordner kopierst, kopiere auch `bild.png` oder passe den Bildpfad an. Das Webbild benötigt eine Internetverbindung.

## Klickbare Bilder in Markdown

**Folie 38 · CommonMark**

Die Bildadresse lädt die Grafik. Das Linkziel bestimmt, wohin der Klick führt.

### Direkte Schreibweise

**Quelltext:**

```markdown
[![W3C](https://www.w3.org/Icons/w3c_home.png)](https://www.w3.org/)
```

**Anklickbare Vorschau:**

[![W3C](https://www.w3.org/Icons/w3c_home.png)](https://www.w3.org/)

### Referenzstil mit getrennten Adressen

**Quelltext:**

```markdown
[![W3C][bildadresse]][linkziel]

[bildadresse]: https://www.w3.org/Icons/w3c_home.png
[linkziel]:    https://www.w3.org/
```

**Anklickbare Vorschau:**

[![W3C][bildadresse]][linkziel]

[bildadresse]: https://www.w3.org/Icons/w3c_home.png
[linkziel]:    https://www.w3.org/

Die Bildadresse zeigt auf die anzuzeigende Datei, das Linkziel auf die Website. Beide Vorschauen öffnen beim Klick die W3C-Website.

## Metadaten mit YAML-Frontmatter

**Folie 40 · Erweiterung: YAML-Frontmatter**

Folie 39 eröffnet den Abschnitt «Mehr mit Markdown». Das erste Beispiel darin zeigt Metadaten: Sie beschreiben eine Datei. Programme wie Obsidian können sie als Eigenschaften lesen und danach suchen.

**Quelltext:** Der YAML-Block steht ganz am Anfang einer eigenen `.md`-Datei.

```markdown
---
titel: Leseliste
datum: 2026-12-04
tags:
  - literatur
  - kurs
---

# Meine Leseliste

Diese Bücher möchte ich lesen.
```

**So liest ein unterstützendes Programm die Angaben:**

| Eigenschaft | Wert | Typ |
| --- | --- | --- |
| `titel` | Leseliste | Text |
| `datum` | 2026-12-04 | Datumswert |
| `tags` | literatur, kurs | Liste mit zwei Werten |

Die erste Zeile mit `---` öffnet den YAML-Block, die zweite schliesst ihn. Danach beginnt der Markdown-Inhalt mit seiner eigenen Überschrift. In dieser Beispielsammlung steht der Block im Codekasten; er wird hier nicht als Metadaten der Datei ausgewertet.

## HTML in Markdown: im Satz oder als Block

**Folie 41 · CommonMark: eingebettetes HTML**

Schreibe HTML-Tags direkt in die `.md`-Datei. Ein einleitendes `<html>`-Tag entfällt. Ob das HTML angezeigt wird, hängt vom Editor und der Plattform ab.

### Inline: im laufenden Absatz

**Quelltext:**

```markdown
Die Formel ist H<sub>2</sub>O.
```

**Vorschau bei erlaubtem HTML:**

Die Formel ist H<sub>2</sub>O.

### Block: als eigenständige Liste

**Quelltext:**

```html
<dl>
  <dt>Pixel</dt>
  <dd>Bildpunkt</dd>
</dl>
```

**Vorschau bei erlaubtem HTML:**

<dl>
  <dt>Pixel</dt>
  <dd>Bildpunkt</dd>
</dl>

Nach der Liste lässt du eine Leerzeile und schreibst in Markdown weiter. Mit Backticks kannst du HTML-Tags als Quelltext zeigen, zum Beispiel `<sub>`.

## Definitionslisten mit HTML

**Folie 42 · CommonMark: eingebettetes HTML**

CommonMark hat keine eigene Syntax für Definitionslisten. Mit einem HTML-Block ordnest du jedem Begriff seine Beschreibung zu.

**Quelltext:**

```html
<dl>
  <dt>Pixel</dt>
  <dd>Bildpunkt</dd>
  <dt>Auflösung</dt>
  <dd>Anzahl der Bildpunkte</dd>
</dl>
```

**Vorschau bei erlaubtem HTML:**

<dl>
  <dt>Pixel</dt>
  <dd>Bildpunkt</dd>
  <dt>Auflösung</dt>
  <dd>Anzahl der Bildpunkte</dd>
</dl>

| Tag | Rolle |
| --- | --- |
| `<dl>` | Gesamte Definitionsliste |
| `<dt>` | Begriff |
| `<dd>` | Beschreibung |

## HTML-Elemente auf GitHub

**Folie 43 · CommonMark: eingebettetes HTML; Darstellung auf GitHub**

Diese vier Elemente kannst du in einer README auf GitHub verwenden:

| Zweck | Quelltext | Vorschau |
| --- | --- | --- |
| Tiefstellen | `CO<sub>2</sub>` | CO<sub>2</sub> |
| Hochstellen | `10<sup>3</sup>` | 10<sup>3</sup> |
| Einfügung markieren | `<ins>neu</ins>` | <ins>neu</ins> |
| Zeile umbrechen | `Zeile 1<br>Zeile 2` | Zeile 1<br>Zeile 2 |

Bei `<br>` genügt ein einzelnes Tag. Es fügt an dieser Stelle einen Zeilenumbruch ein.

## Warum die Vorschau variieren kann

**Folie 44 · Plattformabhängige HTML-Verarbeitung**

Welche Tags sichtbar wirken, hängt vom Markdown-Renderer und der Plattform ab. Ein Programm kann HTML zulassen, entfernen oder als Text anzeigen.

### Das Tag ist erlaubt

**Quelltext:**

```html
H<sub>2</sub>O
```

**Vorschau auf GitHub:**

H<sub>2</sub>O

GitHub übernimmt `<sub>`. Der Browser stellt die `2` tief.

### Ein Attribut wird entfernt

**Quelltext:**

```html
<span style="color:red">Rot</span>
```

**Erwartete Vorschau auf GitHub:**

Rot

GitHub entfernt die Farbangabe. «Rot» erscheint deshalb in der üblichen Textfarbe. Auch JavaScript in einem `<script>`-Tag wird in einer GitHub-README nicht ausgeführt. Eine lokale Vorschau kann andere Regeln verwenden; prüfe deshalb das Ergebnis auch auf deinem Git-Hoster.

## Formeln in Markdown

**Folie 45 · Erweiterung: Mathematik**

Dollarzeichen markieren eine mathematische Formel. Für die Darstellung braucht dein Editor oder deine Plattform eine Mathematik-Erweiterung.

### Im laufenden Satz

**Quelltext:**

```markdown
Es gilt $A = \pi r^2$.
```

**Vorschau bei unterstützter Mathematik-Darstellung:**

Es gilt $A = \pi r^2$.

### Als eigener Formelblock

**Quelltext:**

```markdown
$$
A = \pi r^2
$$
```

**Vorschau bei unterstützter Mathematik-Darstellung:**

$$
A = \pi r^2
$$

In der Formel steht `\pi` für π. Mit `^2` wird die `2` hochgestellt. Ohne Mathematik-Erweiterung bleibt gegebenenfalls der Quelltext sichtbar. Inhaltlich lautet die Formel: **A = πr²**.

## Markdown: hilfreiche Links

**Folie 46 · Zum Ausprobieren, Lernen und Nachschlagen**

| Zweck | Link | Inhalt |
| --- | --- | --- |
| Online-Editor | [Dillinger](https://dillinger.io/) | Im Browser schreiben und die Vorschau sehen. |
| Erklärung | [Markdown Guide · Getting Started](https://www.markdownguide.org/getting-started/) | Grundlagen erklärt (EN). |
| Tutorial | [CommonMark · Interaktives Tutorial](https://commonmark.org/help/tutorial/) | Lernen mit Übungen (EN). |
| Cheat Sheet | [CommonMark · Kurzreferenz](https://commonmark.org/help/) | Die Basis-Syntax auf einen Blick (EN). |
| Nachschlagen | [Markdown Guide · Cheat Sheet](https://www.markdownguide.org/cheat-sheet/) | Weitere Schreibweisen (EN). |
| GitHub | [GitHub Docs · Markdown-Syntax](https://docs.github.com/de/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax) | Formatierung und GitHub-Erweiterungen (DE). |

[Zur Kursübersicht](../README.md)
