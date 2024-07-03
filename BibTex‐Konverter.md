## Kontext des Projekts und Kurzbeschreibung
Im Rahmen des Fachpraktikums Sprachtechnologie (Masterstudiengang Data Science) an der Fernuni Hagen wurde der sog. BibTex-Konverter entwickelt.

---

## Hintergrund und Idee
Bei der Verwendung von Biblatex zur Verwaltung von Literaturangaben und der automatischen Generierung eines Literaturverzeichnisses muss BibTex-Code zu den verwendeten Referenzen im Vorfeld gesammelt werden. Diese Aufgabe erfordert ggf. einen hohen manuellen Aufwand. Unter anderem muss

- fertiger BibTex-Code recherchiert werden oder
- geeigneter BibTex-Code manuell geschrieben werden, falls ein qualitativ passender BibTeX-Eintrag nicht in angemessener Zeit gefunden werden kann.

Der BibTex-Konverter dient zur Übersetzung von Literaturverzeichnis-Einträgen unterschiedlicher Stile (wie sie als Strings in Literaturverzeichnissen aufgelistet sind) in BibTex-Einträge, die in Folge für die Erstellung von Literaturverzeichnissen in eigenen Dokumenten verwendet werden können (z. B. mithilfe des zum Konverter inversen Prozesses via Biblatex). Dem BibTex-Konverter können die zu konvertierenden Einträge über das Clipboard sowohl in Textform, als auch in Bildform (z.B. Ausschnitt aus einem Screenshot) als Eingabe zur Verfügung gestellt werden. 

---

## Lösungsbeschreibung
(Details zur Umsetzung: Lösungsskizze, interessante Designentscheidungen)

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

Für die Typen book und phdthesis wurden synthetische Beispiele erzeugt.

**(@ Constantin: Wie genau hast du das gemacht?**
**+ Verweis auf den entsprechenden Code)**

Nach der Sammlung bzw. Erzeugung von je 1000 Beispielen pro Eintragstyp wurde jeder BibTeX-Eintrag in LEs gemäß der folgenden Stile konvertiert:
- Plain
- APA
- MLA
- Harvard
- IEEE
- ACM

Dafür wurde die Pythonbibliothek Pybtex in der Version 0.24.0 verwendet. Mit dieser Bibliothek konnten zunächst nur LEs im Plain-Stil erzeugt werden. Für die Konvertierung in den APA-Stil wurde dieser frei verfügbare Code verwendet (mit kleineren Anpassungen und Vereinfachungen): https://github.com/naeka/pybtex-apa-style/blob/master/formatting/apa.py

Zur Erzeugung von LEs in den übrigen Stilen wurden die Methoden aus der eben genannten Pythonbibliothek gemäß der Vorgaben des jeweiligen Stils überschrieben. Anzumerken ist an dieser Stelle, dass die unterschiedlichen Literaturstile meist eher als Richtlinien denn als festes Regelwerk vorgegeben sind. Im Folgenden sind pro Stil diejenigen Webseiten aufgeführt, die maßgeblich zur Definition der Regeln für einen bestimmten Stil im Rahmen dieses Projekts beigetragen haben:
- Plain (Orientierung an der Umsetzung mit Biblatex)
- APA: 



Der Konverter muss dabei die Informationen aus Literaturverzeichniseinträgen in einzelne Bestandteile zerlegen und den Attributen der BibTex-Struktur zuordnen können. Dazu sollte er möglichst viele der verwendeten Formate und Formatvarianten erkennen können. Im Fall von als Bildaten angegebenen Literaturverzeichnis-Komponenten ist die Erkennung des Textes in Images (OCR) zur Vorverarbeitung, um sie dann entsprechend weiter verarbeiten zu können. Der grobe Ablauf der Logik ist damit:

1. Texterkennung (OCR) - falls Bilddaten verwendet werden
2. Erkennung der Art des Eintrages (Buch, Artikel, Webseite, ...)
3. Extraktion der BibTex-Attribute aus dem Text des Literaturverzeichnis-Eintrags
4. Nachbereitung und Überführung des Ergebnisses in das BibTex-Format

Die Schritte (insbesondere Schritt 2-4) können dabei je nach gewählter Lösung zusammengefasst werden. Es ist auch denkbar, dass sich im Laufe des Projektes zeigt, dass es besser ist, die Schritte 2 und 3 zu vertauschen.

### Texterkennung (OCR)
Für die Texterkennung kann ggf. auf bestehende OCR-Frameworks, wie Tesseract zurückgegriffen werden.

### Erkennung der Art des Eintrages
Es handelt sich dabei um eine Klassifikationsaufgabe. Die Erkennung der Art des Eintrages ist erforderlich, da sie für die Erstellung des BibTex-Eintrages erforderlich ist. 

### Extraktion der BibTex-Attribute
Für die Extraktion der BibTex-Attribute sind mehrere Lösungsansätze denkbar, die abgewogen werden sollten.
* Extraktion mittels Prompt-Engineering über ChatGPT
* Extraktion mittels eines vortrainierten LLMs mit ggf. weiterer Verfeinerung durch Nachtraining
* Lösung, die Textpassagen klassifiziert (z.B. auf Token-Ebene), wobei die Klassen den Attributen des BibTex-Formates entsprechen

### Nachbereitung und Überführung des Ergebnisses in das BibTex-Format
Ggf. müssen die extrahierten Daten noch normiert bzw. nachbereitet werden und in das BibTex-Fromat überführt werden, wenn das verwendete Modell die erforderlichen Schritte nicht selbst abdeckt. Zu möglichen Normierungen bzw. Nachbereitungen zählen Beispielsweise die Vervollständigung von Konverenznamen und ggf. die Schreibweise bei mehreren Autoren (teilweise wird und, and oder & verwendet, um mehrere Autoren anzugeben). 
