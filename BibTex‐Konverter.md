## Kontext des Projekts und Kurzbeschreibung
Im Rahmen des Fachpraktikums Sprachtechnologie (Masterstudiengang Data Science) an der Fernuni Hagen wurde der sog. BibTex-Konverter entwickelt.

---

## Hintergrund und Idee
Bei der Verwendung von Biblatex zur Verwaltung von Literaturangaben und der automatischen Generierung eines Literaturverzeichnisses muss BibTex-Code zu den verwendeten Referenzen im Vorfeld gesammelt werden. Diese Aufgabe erfordert ggf. einen hohen manuellen Aufwand. Unter anderem muss

- fertiger BibTex-Code recherchiert werden oder
- geeigneter BibTex-Code manuell geschrieben werden, falls ein qualitativ passender BibTeX-Eintrag nicht in angemessener Zeit gefunden werden kann.

Der BibTex-Konverter dient zur Übersetzung von Literaturverzeichnis-Einträgen unterschiedlicher Stile (wie sie als Strings in Literaturverzeichnissen aufgelistet sind) in BibTex-Einträge, die in Folge für die Erstellung von Literaturverzeichnissen in eigenen Dokumenten verwendet werden können (z. B. mithilfe des zum Konverter inversen Prozesses via Biblatex). Dem BibTex-Konverter können die zu konvertierenden Einträge über das Clipboard sowohl in Textform, als auch in Bildform (z.B. Ausschnitt aus einem Screenshot) als Eingabe zur Verfügung gestellt werden. 

---
## Hinweise zur Installation

Eine detaillierte Anleitung zur Installation des BibTex-Konverters befindet sich in der [README.md](https://github.com/LaGit93/bibTexConverter_FaPra63065/blob/main/README.md) Datei dieses Repositories. 

## Lösungsbeschreibung

### Datenquellen, Trainings- und Testdaten
Für das Training eines Machine-Learning-Modells und dessen Evaluierung wurde zunächst Datensätze aus Trainings- und Testdaten erzeugt. Für die Erzeugung einer großen Menge and Paaren von BibTeX-Code (im Folgenden abgekürzt als BC) und zugehörigem Literaturverzeichniseintrag (LE) gibt es prinzipiell unterschiedliche Herangehensweisen. Auf Homepages von z. B. Verlagen, Journals oder Literatursuchmaschinen (z. B. Google Scholar) kann für viele Publikationen fertig formatierter BC (unterschiedlicher Qualität) gefunden werden. Ein passender LE zu einer bestimmten Publikation findet sich u. a. im Literaturverzeichnis aller Dokumente, die diese Publikation referenzieren. Daher war eine erste Idee, BC per Webscrapping oder API von Webseiten zu laden und die zugehörigen LEs durch Verfolgung der Links zu denjenigen Dokumenten, die auf eine Publikation referenzieren, zu erhalten. Dabei müssten PDF-Dateien automatisch geladen und durchsucht werden. Aufgrund von Bedenken bzgl. der Umsetzbarkeit wurde dieser Ansatz jedoch verworfen. Stattdessen wurde online BC gesammelt und dieser wurde mithilfe der Pythonbibliothek Pybtex in analoger Arbeitsweise von Biblatex zu LEs in unterschiedlichen Stilen konvertiert. 
Im Rahmen des Projekts wurden folgende Eintragstypen aus BibTeX ausgewählt:
- article
- book
- incollection
- inproceedings
- proceedings
- phdthesis

Eine Beschreibung der einzelnen Eintragstypen findet man hier: https://bibtex.eu/de/types/

Verpflichtende und optionale Attribute pro Eintragstyp kann man auch dieser Übersicht entnehmen:
![](https://github.com/LaGit93/bibTexConverter_FaPra63065/blob/main/Trainingsdaten/OptionaleVerpflichtendeAttribute.jpg)

Als Quelle für BC für die Typen article, inproceedings, proceedings und incollection dienten diese Bibliotheken:
- http://iesl.cs.umass.edu/downloads/bibtex/
- https://aclanthology.org/

Weitere Sammlungen verschiedener Referenztypen wurden folgenden Quellen entnommen:
* https://github.com/umontreal-simul/bibtex-database/blob/master/math.bib
* https://github.com/mdolab/bib-file/blob/master/mdolab.bib
* https://github.com/kjhealy/socbibs/blob/master/socbib.bib
* http://iesl.cs.umass.edu/downloads/bibtex/

Als weitere Quelle für die genannten Typen käme z. B. auch noch die Webseite https://www.semanticscholar.org/ in Frage, die sogar eine API anbietet, über die BC geladen werden kann. Allerdings wurde diese Möglichkeit nach einiger Recherche verworfen, da der dort angebotene BC nicht von ausreichender Qualität war (beispielsweise fehlte bei den inproceedings-Einträgen dort stets das Pflichtattribut "booktitle").

Für die Typen book und phdthesis wurden synthetische Beispiele erzeugt, da keine umfangreichen Sammlungen an BC für diese Referenztypen ermittelt werden konnten. Hierfür wurde folgendes Vorgehen genutzt:
1. Es wurden datasets für [Dissertationen](https://github.com/tugraz-isds/datasets/blob/master/dblp_publications/theses.csv) und [Bücher](https://www.kaggle.com/datasets/saurabhbagchi/books-dataset) ermittelt, die jedoch nicht alle Pflichtattribute und optionalen Attribute der Referenztypen phdthesis und book aufweisen.
2. Fehlende Attribute wurden durch einen [Testdatengenerator](https://www.mockaroo.com/) bzw. durch die Zufallsfunktionen von Excel erzeugt. 
3. Die Konvertierung der csv-Dateien in BC konnte durch die Nutzung der Literaturverwaltungssoftware [Citavi](https://www.citavi.com/de) realisiert werden, die eine Import- und Konvertierungsfunktion von csv-Dateien in BC erlaubt. Citavi kann mit einer Studentenlizenz über die Fernuni Hagen bezogen werden.  


Nach der Sammlung bzw. Erzeugung von je 1000 Beispielen pro Eintragstyp wurde jeder BibTeX-Eintrag in LEs gemäß der folgenden Stile konvertiert:
- Plain
- APA
- MLA
- Harvard
- IEEE
- ACM

Beispiel:
![](https://github.com/LaGit93/bibTexConverter_FaPra63065/blob/main/Trainingsdaten/pybtex.PNG)

Dafür wurde die Pythonbibliothek Pybtex in der Version 0.24.0 verwendet. Mit dieser Bibliothek konnten zunächst nur LEs im Plain-Stil erzeugt werden. Für die Konvertierung in den APA-Stil wurde dieser frei verfügbare Code verwendet (mit kleineren Anpassungen und Vereinfachungen): https://github.com/naeka/pybtex-apa-style/blob/master/formatting/apa.py

Zur Erzeugung von LEs in den übrigen Stilen wurden die Methoden aus der eben genannten Pythonbibliothek gemäß der Vorgaben des jeweiligen Stils überschrieben. Anzumerken ist an dieser Stelle, dass die unterschiedlichen Literaturstile meist eher als Richtlinien denn als festes Regelwerk vorgegeben sind. Im Folgenden sind pro Stil diejenigen Webseiten aufgeführt, die maßgeblich zur Definition der Regeln für einen bestimmten Stil im Rahmen dieses Projekts beigetragen haben:
- Plain (Orientierung an der Umsetzung mit Biblatex)
- APA: https://apastyle.apa.org/style-grammar-guidelines/references/examples, https://guides.himmelfarb.gwu.edu/APA/database
- MLA: https://wiki.ubc.ca/images/f/f9/Mlastyle.pdf, https://libguides.uwf.edu/c.php?g=1167515&p=8525507, https://irsc.libguides.com/c.php?g=146579&p=963293, https://guides.zsr.wfu.edu/c.php?g=530709&p=3630105
- Harvard: https://ufh.za.libguides.com/c.php?g=91522&p=590675
- IEEE: https://journals.ieeeauthorcenter.ieee.org/wp-content/uploads/sites/7/IEEE_Reference_Guide.pdf, https://www.bath.ac.uk/publications/library-guides-to-citing-referencing/attachments/ieee-style-guide.pdf
- ACM: https://www.acm.org/publications/authors/reference-formatting, https://www.utica.edu/academic/library/acmstyle.pdf 

Zu jedem Literaturstil wurden je 700 Trainings- und 300 Testdatensätze erzeugt. Diese sind jeweils in den Ordnern "Trainingsdaten" bzw. "Testdaten" zu finden. Hierbei ist für jeden Stil eine eigene csv-Datei angelegt mit den Spalten: Referenzstring|Style|Literaturtyp|BibTeX.

Die umgeschriebenen Pybtex-Bibliotheken sowie die Trainings- und Testdaten erzeugenden Skripte sind unter _Sourcen > Pybtex_ zu finden.


### Modell

Das Modell besteht im Wesentlichen aus einer fünfstufigen Pipeline:

<p align="center">
<img src="https://github.com/LaGit93/bibTexConverter_FaPra63065/blob/main/Dokumente/Modell.png" width="400"/>
</p>

1. Ein Klassifizierer ermittelt den Typ des Literaturverzeichniseintrags. Dabei wurde ein Fine-Tuning des Modells [distilbert-base-uncased](https://huggingface.co/distilbert/distilbert-base-uncased) vorgenommen, das mithilfe der Klasse [AutoTokenizer](https://huggingface.co/docs/transformers/model_doc/auto) aus der Bibliothek [transformers](https://huggingface.co/docs/transformers/index) geladen wurde.
2. Eine Named Entity Recognition (NER) wird mit der Funktion [Pipeline](https://huggingface.co/docs/transformers/main_classes/pipelines) aus der Bibliothek [transformers](https://huggingface.co/docs/transformers/index) durchgeführt, um die Autoren und Editoren zu ermitteln.
3. Mithilfe von RegEx werden die Felder year, volume, number, edition, pages, url und doi ermittelt.
4. Aus einer Kombination von NER und RegEx werden die Felder title, booktitle, series, journal, publisher, school, month und address ermittelt.
5. Im letzten Schritt wird eine standardisierte Ausgabe erzeugt, indem unter anderem ein Key generiert wird und stets alle möglichen Felder zum klassifizierten Literaturtyp ausgegeben werden. Eine beispielhafte standardisierte Ausgabe ist im Folgenden zu sehen:

<p align="center">
<img src="https://github.com/LaGit93/bibTexConverter_FaPra63065/blob/main/Dokumente/Ausgabe.jpg" width="400"/>
</p>

### Benutzeroberfläche
Die Benutzeroberfläche basiert auf dem Web-Framework [Flask](https://flask.palletsprojects.com/en/3.0.x/), welches speziell für Python entwickelt wurde. Es eignet sich insbesondere für kleinere Anwendungen und Prototypen. Die Weboberfläche ermöglicht eine optische Texterkennung (OCR - optical character recognition), mit der Inhalte der Zwischenablage von einem Bildformat in Textformat umgewandelt werden können. Hierfür wurde das Paket [pytesseract](https://pypi.org/project/pytesseract/) verwendet.

Für die Nutzung des BibTex-Konverters werden 4 Dateien/Ordner benötigt:
1. **main.py**: Schnittstelle zwischen Python und HTML; wird für die Nutzung einmalig gestartet
2. **templates**: in diesem Unterordner befindet sich die Datei **result.html**, die durch Interaktion mit verschiedenen Buttons neu gerendert wird und damit die Ein- und Ausgaben des Bibtex-Konverters realisiert
3. **ocr_clipboard.py**: beinhaltet Funktionen, die für die Texterkennung innerhalb eines Screenshots benötigt werden
4. **BibTexMagic.py**: beinhaltet Funktionen, die für die Umwandlung in BC benötigt werden

Nachdem das **main.py** ausgeführt wurde, muss in einem neuen Browserfenster die URL http://127.0.0.1:5000 aufgerufen werden. Dies ist die Startseite des Flask-Servers:

<p align="center">
<img src="https://github.com/LaGit93/bibTexConverter_FaPra63065/blob/main/Dokumente/WebApp.jpeg" width="400"/>
</p>

Die Benutzeroberfläche des BibTex-Konverters ist in drei Bereiche geteilt:

1. Im oberen Fenster werden Referenzen in Textform über die Zwischenablage eingefügt. Darüberhinaus ist es möglich, Referenzen über einen Screenshot aus der Zwischenablage einzufügen. Dies ist insbesondere dann nützlich, wenn die Referenz nur als Bild oder in einem pdf ohne Textauswahl vorliegt. Um verschiedenste Formate für die Eingabe zu berücksichtigen, wurde auf einen Datei-Upload innerhalb des Tools verzichtet. Die Dateien werden über die Standardapplikationen des Betriebssystems geöffnet, anschließend kann über eine Tastenkombination ein Screenshot der Referenz in die Zwischenablage kopiert werden. Um Sonderzeichen besser erkennen zu können, kann über das Dropdown-Menü eine Sprache ausgewählt, in der die zu erkennenden Sonderzeichen vorkommen (default ist Englisch). Durch den Button `OCR Read` wird der Inhalt der Zwischenablage als Text im oberen Fenster dargestellt. Die Texterkennung ist weitestgehend zuverlässig, offensichtliche Fehler können nach dem Import noch händisch korrigiert werden. Werden mehrere Referenzen eingefügt, ist darauf zu achten, dass immer eine Leerzeile als Trennung zweier Referenzen vorhanden sein muss. Eventuelle Aufzählungszeichen, die nicht automatisch entfernt worden sind, müssen händisch gelöscht werden. 
2. Der Button `Convert` konvertiert den Inhalt des oberen Fensters in BC. Dabei werden automatisch der passendste Referenztyp gewählt und die einzelnen Attribute ausgelesen. Aus dem Nachnamen des ersten Autors und dem Jahr der Veröffentlichung wird der BibTex-Key erzeugt. Das Ergebnis der Konvertierung wird im unteren Fenster dargestellt. Sollten einige Felder nicht korrekt erkannt worden sein, ist es hier möglich, händische Änderungen durchzuführen. 
3. Über den Button `Download txt-file` wird der Inhalt des zweiten Textfeldes in eine txt-Datei geschrieben und in den Standard-Download-Ordner des Webbrowser heruntergeladen. Der default Dateiname ist *BibTexConvert.txt* und kann über das Eingabefeld geändert werden (ohne Dateiendung). 

Die Textdatei kann anschließend in ein Literaturverwaltungsprogramm ([Citavi](https://www.citavi.com/de), [Zotero](https://www.zotero.org/), [Jabref](https://www.jabref.org/), [Endnote](https://endnote.com/de/), etc.) eingebunden werden. Alternativ kann der Inhalt der txt-Datei direkt in die bib-Datei eines Latex-Dokuments übertragen werden.



### Evaluation
Für die Evaluation des Modells wurde dieses auf eine Auswahl der erzeugten Testdaten angewendet. Da die Testdaten den ursprünglichen BC enthalten konnte dieser attributweise mit dem BC vergleichen, der vom Modell ausgegeben wurde. Das folgende Schema stellt den Prozess dar:
<p align="center">
<img src="https://github.com/LaGit93/bibTexConverter_FaPra63065/blob/main/Testdaten/evaluation.PNG" width="600"/>
</p>

Für jede Kombination der 6 ausgewählten Eintragstypen und der 6 ausgewählten Zitierstile wurde das Modell 100 mal erprobt. Die insgesamt 3600 Beispiele wurden mithilfe des Notebooks **Evaluation_Parser.ipynb** geparst (Systemvoraussetzungen des Computers: Intel(R) Core(TM) i7-8705G CPU @ 3.10GHz (4 Cores), 16 GB RAM, Win 10 (64 bit)).

In der ersten Version wurden mehrere binäre Klassifikatoren (pro Eintragstyp einer) verwendet, die als Ensemble eine Gesamtentscheidung trafen. Dies führte bei den vorliegenden Systemvoraussetzungen zu den Laufzeiten in der linken der im Folgenden abgebildeten Heatmaps. Durch die Verwendung eines einzigen multinomialen Klassifikators wurden die Laufzeiten in der rechten Heatmap erreicht.
Die folgenden Heatmaps führen die Laufzeiten pro Beispiel in Abhängigkeit vom Eintragstyp und Zitierstil auf:
<p align="center">
<img src="https://github.com/LaGit93/bibTexConverter_FaPra63065/blob/main/Testdaten/heatmap_laufzeiten.png" width="400"/>
<img src="https://github.com/LaGit93/bibTexConverter_FaPra63065/blob/main/Testdaten/heatmap_laufzeiten_V2.png" width="400"/>
</p>

Unter Verwendung mehrerer binärer Klassifikatoren benötigt das Modell bei den vorliegenden Systemvoraussetzungen also etwa 7 Sekunden pro Beispiel. Auffallend ist, dass die Lauftzeit beim Eintragstyp "inproceedings" signifikant länger ist. Die Verwendung eines multinomialen Klassifikators reduziert die jeweiligen Laufzeiten um etwa 20%.

Alle folgenden Analyseergebnisse wurden mithilfe des Notebooks [Evaluation.ipynb](https://github.com/LaGit93/bibTexConverter_FaPra63065/blob/main/sourcen/Evaluation.ipynb) bzw. [Evaluation_V2.ipynb](https://github.com/LaGit93/bibTexConverter_FaPra63065/blob/main/sourcen/Evaluation_V2.ipynb) gewonnen. Die nächsten beiden Heatmaps vergleichen die Genauigkeiten der oben genannten Klassifikatorvarianten. Der Wert im Zentrum der Zelle gibt den Prozentsatz der korrekt klassifzierten Beispiele an, wohingegen der geklammerte Wert unterhalb des Prozentsatzes die Summe der Anzahl der im Vergleich zum Eingabe-BC fehlenden Attribute und der Anzahl der im Ausgabe-BC zusätzlich gesetzten Attribute wiedergibt. Die Werte in der linken Heatmap beziehen sich wiederum auf das Ensemble der binären Klassifikatoren, die in der rechten Heatmap auf den multinomialen Klassifikator.

<p align="center">
<img src="https://github.com/LaGit93/bibTexConverter_FaPra63065/blob/main/Testdaten/heatmap_klassifikator.png" width="400"/>
<img src="https://github.com/LaGit93/bibTexConverter_FaPra63065/blob/main/Testdaten/heatmap_klassifikator_V2.png" width="400"/>
</p>

Die anschließenden Auswertungen beziehen sich allesamt auf den Parser, der den multinomialen Klassifikator verwendet.

Als häufige Fehlklassifikationen wurden festgestellt:
- "book" bzw. "inproceedings" statt "proceedings" (in diesem Fall fehlen dann meist das Attribut "editor")
- "inpcollection" statt "inproceedings" 
- "incollection" statt "phdthesis" ("school" ist dann in "publisher")

Die folgende Grafik zeigt, wie oft (absolut) die jeweiligen Attribute bei allen Kombinationen von Style und Eintragstyp nicht erkannt wurden.
<p align="center">
<img src="https://github.com/LaGit93/bibTexConverter_FaPra63065/blob/main/Testdaten/tabelle_attribute_V2.png" width="800"/>
</p>

Häufige fehlende, d. h. nicht gefundene Attribute sind "month", "year", "editor", "publisher", "school". Viele dieser Fälle sind auf eine falsche Klassifikation zurückzuführen, d. h. würde der Klassifikator optimiert, so würden sich wahrscheinlich auch die Anzahlen der fehlenden Attribute reduzieren.

Positiv hervorzuheben ist, dass gelegentlich Attribute besetzt werden, die im Eingabe-BC nicht berücksichtigt waren. Beispielsweise hat das folgende Beispiel eine Notiz am Ende des Strings, die eine URL enthält:

Hurtic, M. 2012 (December). "A distributed execution engine supporting data-dependent control flow". Ph.D. thesis, University of Cambridge. Available at ht<span>tp://</span>techcrunch.com/massa/id/nisl/venenatis/lacinia.aspx.

Im Eingabe-BC war das Feld "url" nicht besetzt. Der Parser schneidet die URL erfreulicherweise aus der Notiz korrekt aus und platziert diese im Feld "url":

url={ht<span>tp://</span>techcrunch.com/massa/id/nisl/venenatis/lacinia.aspx}

Schließlich wurden die Inhalte der Felder, die sowohl im Eingabe- als auch Ausgabe-BC besetzt sind, detalliert hinsichtlich des Inhalts verglichen. Dabei wurde jeweils nach der längsten gemeinsamen Teilfolge pro Feld gesucht und der jeweilige Anteil an der Gesamtlänge bestimmt, d. h. fehlende bzw. überschüssige Zeichen im Ausgabe-BC wurden "bestraft". Jedes der gruppierten Balkendiagramme zeigt pro Eintragstyp gruppiert nach Zitierstil einen detaillierten Feldervergleich.

<p align="center">
<img src="https://github.com/LaGit93/bibTexConverter_FaPra63065/blob/main/Testdaten/inproceedings_V2.png" width="800"/>
</p>

<p align="center">
<img src="https://github.com/LaGit93/bibTexConverter_FaPra63065/blob/main/Testdaten/proceedings_V2.png" width="800"/>
</p>

<p align="center">
<img src="https://github.com/LaGit93/bibTexConverter_FaPra63065/blob/main/Testdaten/article_V2.png" width="800"/>
</p>

<p align="center">
<img src="https://github.com/LaGit93/bibTexConverter_FaPra63065/blob/main/Testdaten/phdthesis_V2.png" width="800"/>
</p>

<p align="center">
<img src="https://github.com/LaGit93/bibTexConverter_FaPra63065/blob/main/Testdaten/incollection_V2.png" width="800"/>
</p>

<p align="center">
<img src="https://github.com/LaGit93/bibTexConverter_FaPra63065/blob/main/Testdaten/book_V2.png" width="800"/>
</p>

Zu den einzelnen Eintragstypen kann folgendes bemerkt werden:

inproceedings: 

- bei apa/harvard enthält „title“ häufig „year“ und „month“
- „volume“ enthält gelegentlich "year"
- „total“ gering wegen relativ vieler fehlender/fehlgeleiteter Felder

proceedings:

- Editoren häufig als Autoren identifiziert wegen Falschklassifikation "phdthesis" statt "proceedings"
- „title“ enthält häufig nur die Editoren-Endung „title={Eds}“
- „total“ gering wegen relativ vieler fehlender Felder

article:

- Im Großen und Ganzen gut, da „editor“ und „publisher“ eher weniger relevant sind für article!

phdthesis:

- „title“ nur bei einigen Stilen weniger genau, da manchmal andere Attribute wie „type“ oder „school“ mit hineingemischt sind

incollection:

- „series“ erwartungsgemäß schwierig zu finden, da verwechselbar mit „title“ und „booktitle“

book: 

- „series“ erwartungsgemäß schwierig zu finden
- „edition“ i. d. Regel okay, aber nur 1/3 Trefferquote wegen fehlenden Suffixen, z. B. edition={5} im Ausgabe-BC statt edition={5th} im Eingabe-BC





