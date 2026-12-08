# Projektauftrag: KI-Prüfstation für Bauteilsätze

!!! abstract "Das Wichtigste in Kürze"
    - **Gruppe:** 2–4 Personen · **Zeit:** ca. 8 Stunden pro Person
    - **Ziel:** Ein YOLO-Modell erkennt die Bauteile eures Bauteilsatzes und prüft, ob ein Satz vollständig ist.
    - **Ihr macht alles selbst:** fotografieren mit mehreren Kameras, mehrere hundert Bilder labeln, trainieren,
      mit Kennzahlen gezielt verbessern.
    - **Eure Lösung:** die Prüfstation, ein eigenes Python-Programm (`pruefstation.py`), das die Stückliste kontrolliert.
      KI-Hilfe beim Programmieren ist erlaubt.
    - **Abgabe:** **zwei Tage vor dem Marktplatz** ladet ihr **drei Dateien** in den **Teams-Kanal** hoch:
      Portfolio (PDF), Modell und Programm. Details: [Abgabe](#abgabe).
    - **Marktplatz:** Alle Gruppen stellen gleichzeitig in einem großen Raum aus. Die Lehrkraft kommt an eure Station:
      **8 Minuten** für Vorstellung am **A3-Plakat**, Live-Prüfung und **zwei Fachfragen**.

[:material-file-word: Auftrag als Word-Datei (zum Anpassen und Drucken)](../assets/dateien/projektauftrag-ki-pruefstation.docx){ .md-button }

## Ausgangslage

In der Ausbildungswerkstatt werden **Bauteilsätze** ausgegeben: kleine Kisten mit einer festen Stückliste.
Bei der Rückgabe zählt bisher jemand von Hand nach, ob alles da ist. Das kostet Zeit, und Fehler passieren.

**Euer Auftrag:** Entwickelt eine **KI-Prüfstation**. Der Inhalt eines Satzes wird auf den Tisch gelegt, eine Kamera
macht ein Foto, und das Modell erkennt und zählt die Bauteile. So sieht man sofort, ob der Satz vollständig ist.

Die Prüfstation steht später **nicht** in eurem Klassenzimmer. Schon auf dem Marktplatz arbeitet sie in einem anderen
Raum, bei anderem Licht und auf einem anderen Tisch. Euer Modell muss deshalb auch dort funktionieren.

## Euer Bauteilsatz

Jede Gruppe bekommt von der Lehrkraft **einen** Bauteilsatz in einer Kiste. Die Klassen sind **vorgegeben**.
Übernehmt die Klassennamen **genau so** in den Steckbrief in P1 (Abschnitt 2) und ins Portfolio (Teil 1).

Auf der Kiste steht außerdem die **Stückliste**: So viele Teile jeder Klasse gehören zu einem **vollständigen Satz**,
z. B. 2 × `widerstand`, 2 × `led`, 1 × `kondensator`, 1 × `taster`. Genau diese Stückliste prüft eure Prüfstation.
Die übrigen Teile in der Kiste sind für eure Fotos.

| Satz | Klassen | Knackpunkt | Stufe |
|---|---|---|---|
| A · Bauteile | `widerstand`, `led`, `kondensator`, `taster` | Kondensator und LED haben ähnliche Beinchen | ⭐ |
| B · Verbinder | `wago_221`, `luesterklemme`, `aderendhuelse`, `kabelbinder` | Aderendhülsen sind klein | ⭐⭐ |
| C · Werkzeug | `seitenschneider`, `abisolierzange`, `schraubendreher`, `spannungspruefer` | Schraubendreher und Spannungsprüfer sehen ähnlich aus | ⭐ |
| D · WAGO-Familie | `wago_221_2`, `wago_221_3`, `wago_221_5` | Die Klassen unterscheiden sich nur in der Zahl der Hebel | ⭐⭐⭐ |
| E · Halbleiter | `diode`, `transistor`, `ic`, `spannungsregler` | sehr kleine Objekte, Transistor und Spannungsregler ähnlich | ⭐⭐⭐ |

**Gegenstände, die nicht zum Satz gehören** (Kabelreste, Schrauben, Stifte), dürfen auf den Fotos liegen, werden aber
**nicht** gelabelt. Euer Modell soll lernen, sie zu ignorieren.

## Anforderungen

Diese Punkte sind **Pflicht**. Die Mengen gelten für eine Dreiergruppe. Bei 2 oder 4 Personen gilt: mindestens
100 gelabelte Bilder pro Person (also 200 bzw. 400). Alle anderen Mindestwerte bleiben gleich.

| Nr. | Anforderung | Mindestens |
|---|---|---|
| 1 | **Gelabelte Bilder** im Datensatz | **300** (100 pro Person) |
| 2 | **Objekte pro Klasse** | 150 |
| 3 | **Kameras** | 2 verschiedene, z. B. Handy und Laptop-Webcam. Mindestens ein Drittel der Fotos mit einer **Webcam**, denn die Prüfstation arbeitet mit einer Webcam |
| 4 | **Vielfalt** | 3 Untergründe, 3 Lichtsituationen (z. B. Deckenlicht, Tageslicht, Schreibtischlampe), Teile auch überlappend, gedreht, am Bildrand |
| 5 | **Leerbilder** | 5–10 % Fotos nur mit Störobjekten oder leerem Untergrund |
| 6 | **Drehbuch zur Bilderstellung** | schriftlich, 1–2 Seiten → [Das Drehbuch zur Bilderstellung](#das-drehbuch-zur-bilderstellung) |
| 7 | **Training und Verbesserung** | Modell v1 und **mindestens ein** gezieltes Nachtraining (v2) mit Hypothese |
| 8 | **Kennzahlen** | Precision, Recall, F1, mAP50 und mAP50-95 für jede Version, schwächste Klasse, begründete Confidence-Schwelle |
| 9 | **Prüfstation** | eigenes Python-Programm `pruefstation.py` mit Stücklisten-Prüfung → [Eure Lösung: die Prüfstation](#eure-losung-die-prufstation) |
| 10 | **Praxistest** | 10 Prüfungen mit eurer Prüfstation in einem anderen Raum → [Der Praxistest](#der-praxistest) |
| 11 | **Portfolio** | nach der Word-Vorlage, als PDF → [Das Portfolio](#das-portfolio) |
| 12 | **Plakat** | A3 quer, farbig gedruckt → [Das Plakat](#das-plakat) |

Drehbuch, Kennzahlen, Schwelle und Praxistest schreibt ihr **ins Portfolio**. Was ihr wann und wo abgebt, steht unter
[Abgabe](#abgabe).

**Werkzeuge:** die Projektvorlage mit P1, P2 und P3, **Label Studio** zum Labeln und **Google Colab** zum Training.
Andere Labelwerkzeuge (z. B. Online-Dienste) sind nicht erlaubt, denn eure Fotos bleiben auf euren Laptops.
Für das Programm der Prüfstation dürft ihr einen **KI-Assistenten** nutzen.

## Das Drehbuch zur Bilderstellung

Das Drehbuch ist eine **schriftliche Anleitung**, mit der eine fremde Gruppe euren Datensatz in gleicher Qualität
**nachbauen** könnte. Ihr schreibt es zu Beginn als Entwurf, verbessert es während der Arbeit und übernehmt es als
Teil 2 ins [Portfolio](#das-portfolio). Umfang: 1–2 Seiten.

Es enthält:

1. **Aufnahmeplan:** Welche Kameras, Untergründe und Lichtsituationen? Wie viele Fotos pro Kombination?
   Wie viele Teile liegen auf einem Foto, wie werden sie angeordnet? Wie viele Leerbilder und Fotos mit Störobjekten?
   (Vorlage: P1, Abschnitt 3.5)
2. **Kamera-Einstellungen:** Abstand und Winkel zum Tisch, Auflösung, Handy oder Webcam, Hoch- oder Querformat.
3. **Ordner und Dateinamen:** Wer legt welche Fotos wohin? (z. B. `1_rohbilder/anna_handy/`)
4. **Label-Regeln für jede Klasse:** Was gehört in die Box, was nicht? Was tun bei halb verdeckten Teilen oder Teilen
   am Bildrand? Mit **je einem Beispielbild** für einen Grenzfall.
5. **Ablauf in Label Studio:** Projekt anlegen, Bilderordner verbinden, labeln, exportieren, Export an wen?
6. **Qualitätskontrolle:** Wer prüft die Labels in P2 wie, und was passiert mit gefundenen Fehlern?
7. **Erfahrungen:** Was habt ihr nach dem ersten Training am Drehbuch geändert, und warum?

!!! tip "Gute Grundlage"
    Die Seite [Gute Trainingsbilder](bilder-aufnehmen.md) und die Abschnitte 2–3 in P1 beantworten viele dieser Fragen.
    Die Label-Regeln aus P2, Abschnitt 4, könnt ihr als Startpunkt übernehmen.

## Kennzahlen und Optimierung

Ihr verbessert euer Modell **nicht nach Gefühl**, sondern mit Kennzahlen. Grundlagen dazu: Reiter **4 · Training** ›
[Ergebnisse verstehen](../training/ergebnisse.md).

**So geht ihr vor:**

1. **Erfolgskriterium festlegen** (im Steckbrief, vor dem ersten Foto), z. B.:
   *„Jede Klasse erreicht auf val mAP50 ≥ 0,85, und im Praxistest werden 9 von 10 Sätzen richtig geprüft.“*
2. **v1 trainieren und auswerten** (P3): Lernkurven, Tabelle pro Klasse, Confusion Matrix, Fehleranalyse.
3. **Schwächste Stelle finden:** Welche Klasse ist am schlechtesten? Gibt es Verwechslungen (Confusion Matrix),
   Fehlalarme (Precision niedrig) oder übersehene Teile (Recall niedrig)?
4. **Hypothese formulieren:** *„Taster werden bei Lampenlicht übersehen, weil wir dazu nur 10 Fotos haben.“*
5. **Genau eine Sache ändern** (z. B. 60 Fotos ergänzen, Labels korrigieren, größeres Modell) und **v2** trainieren.
6. **Fair vergleichen** (P3, Abschnitt 9): v1 und v2 auf denselben val-Bildern. Hat sich die Hypothese bestätigt?
7. **Confidence-Schwelle wählen:** aus der F1-Kurve. Begründet, ob für eure Prüfstation Precision oder Recall
   wichtiger ist. (Was ist schlimmer: ein Teil wird übersehen, oder ein Teil wird gezählt, das nicht da ist?)
8. **Abschlusstest:** Mit dem endgültigen Modell wertet ihr euren test-Teil **einmal** aus (P3, Abschnitt 10).

Jede Version tragt ihr ins **Versions-Logbuch** ein: was geändert wurde, die Hypothese und die Kennzahlen
Precision, Recall, F1, mAP50, mAP50-95 und die schwächste Klasse. Die Tabellen dafür stehen in der
[Portfolio-Vorlage](#das-portfolio) (Teil 4). Hintergrund: [Nachtraining](nachtraining.md#dokumentation-das-versions-logbuch).

F1 berechnet ihr aus Precision und Recall: **F1 = 2 · P · R / (P + R)**.

## Der Praxistest

Kennzahlen auf val sagen nur, wie gut euer Modell **eure eigenen** Fotos kennt. Ob die Prüfstation im Einsatz
funktioniert, zeigt erst der Praxistest. Ihr macht ihn **selbst**, wenn eure Prüfstation läuft:

1. Geht in einen **anderen Raum** oder an einen Platz mit anderem Licht und anderem Tisch.
2. Macht **10 Prüfungen** mit eurer Prüfstation: mindestens **4 unvollständige** Sätze, auch mit Störobjekten.
3. Speichert jede Prüfung mit der Taste (Anforderung S4). So entsteht euer Protokoll.
4. Zählt: Wie viele der 10 Prüfungen waren **richtig**? Was ging bei den falschen schief?

Das Ergebnis kommt in Teil 6 des Portfolios und auf das Plakat.

!!! warning "Darauf kommt es an"
    Ein Modell, das nur euer Klassenzimmer kennt, versagt im großen Raum des Marktplatzes. **Vielfalt bei Licht,
    Untergrund und Kamera** ist deshalb wichtiger als die letzte Kommastelle auf val.

## Eure Lösung: die Prüfstation

Die Prüfstation ist ein **eigenes Python-Programm**. Es ist **Pflicht** für alle Gruppen.
Ihr dürft es mit einem **KI-Assistenten** (z. B. ChatGPT, Copilot, Claude) schreiben. Dann gilt aber:
Ihr müsst **jede Zeile erklären können**, und ihr legt im Portfolio offen, wie ihr die KI genutzt habt.

!!! warning "Nur die fertigen Befehle reichen nicht"
    `yolo predict … show=True` oder `yolo solutions count …` zeigen nur Boxen an. Sie prüfen keine Stückliste.
    Wer nur diese Befehle vorführt, bekommt für die Anforderungen S1–S5 **0 Punkte**. Zum Ausprobieren eures Modells
    sind sie aber gut.

**Das muss euer Programm können:**

| Nr. | Anforderung |
|---|---|
| S1 | läuft **live** mit der Webcam und zeigt das Kamerabild mit den erkannten Boxen |
| S2 | vergleicht die erkannten Teile mit eurer **Stückliste** und zeigt **im Bild** an: vollständig oder nicht, und **welche Teile fehlen oder zu viel sind** |
| S3 | arbeitet mit **eurer Confidence-Schwelle** aus der F1-Kurve |
| S4 | speichert auf **Tastendruck** eine Prüfung: Foto mit Boxen und eine Zeile mit Uhrzeit und Ergebnis in einer **Protokoll-Datei** (CSV) |
| S5 | lässt sich mit einer Taste **beenden** und meldet verständlich, wenn die Kamera nicht startet |

Speichert das Programm als `pruefstation.py` im Projektordner und startet es dort mit `uv run python pruefstation.py`.
Alle nötigen Pakete (Ultralytics, OpenCV) sind durch die Vorlage schon installiert.

**Startpunkt:** Dieses kurze Programm macht **ein** Foto und prüft es gegen die Stückliste. Es erfüllt die Anforderungen
noch **nicht**. Baut es aus, allein oder mit KI-Hilfe:

```python
from collections import Counter
import cv2
from ultralytics import YOLO

MODELL = "gruppe_mueller.pt"       # ← euer Modell (gruppe_<name>.pt)
CONF = 0.45                        # ← eure Schwelle (F1-Kurve)
STUECKLISTE = {"widerstand": 2, "led": 2, "kondensator": 1, "taster": 1}  # ← Stückliste von der Kiste

modell = YOLO(MODELL)
kamera = cv2.VideoCapture(0)       # 0 = erste Kamera, sonst 1
ok, bild = kamera.read()
kamera.release()

ergebnis = modell.predict(bild, conf=CONF, verbose=False)[0]
gezaehlt = Counter(modell.names[int(k)] for k in ergebnis.boxes.cls)

vollstaendig = True
for teil, soll in STUECKLISTE.items():
    ist = gezaehlt.get(teil, 0)
    print(f"{'✅' if ist == soll else '❌'} {teil}: {ist} von {soll}")
    vollstaendig = vollstaendig and ist == soll
print("Bauteilsatz vollständig!" if vollstaendig else "Bauteilsatz NICHT vollständig.")
cv2.imwrite("satz_check.jpg", ergebnis.plot())  # Foto mit Boxen
```

!!! tip "Tipps für die Arbeit mit einem KI-Assistenten"
    - Gebt der KI den Startpunkt und die Tabelle mit den Anforderungen und lasst **eine Anforderung nach der anderen** einbauen.
    - Testet nach jedem Schritt. Fehlermeldungen kopiert ihr zurück an die KI.
    - Bittet die KI, euch **unklare Zeilen zu erklären**. Auf dem Marktplatz fragt die Lehrkraft danach.
    - `cv2.putText` kann keine Umlaute. Schreibt im Bild `ae`, `oe`, `ue`.

Zum Programm gehört ein kurzes **Einsatzkonzept** (½ Seite im Portfolio): Wo steht die Kamera, in welcher Höhe?
Welche Beleuchtung? Welche Schwelle, und warum? Wo sind die Grenzen eurer Prüfstation (z. B. überlappende Teile)?

## Ablauf und Meilensteine

Die Zeiten gelten **pro Person**. Fotografieren und Labeln könnt ihr zum Teil als Hausaufgabe erledigen.
Ob ein Meilenstein erreicht ist, prüft ihr **selbst** in der Gruppe.

| Phase | Zeit | Was ihr tut | Notebook | Meilenstein: fertig, wenn … |
|---|---|---|---|---|
| 1 · Planen | 0,75 h | Bauteilsatz ansehen, Rollen verteilen, Steckbrief mit Erfolgskriterium, Drehbuch-Entwurf (Aufnahmeplan, Label-Regeln) | P1, 1–3 | Steckbrief und Drehbuch-Entwurf stehen |
| 2 · Fotografieren | 1,25 h | Fotos nach Aufnahmeplan mit 2 Kameras, importieren, sichten, aussortieren | P1, 4–8 | Bilanz passt: Fotos pro Kamera, Untergrund, Licht |
| 3 · Labeln | 1,75 h | Pakete verteilen, labeln in Label Studio, exportieren, prüfen, Datensatz v1 bauen | P2 | Mindestwerte 1–5 erreicht, Ausschnitte geprüft |
| 4 · Training v1 | 0,75 h | trainieren, auswerten, schwächste Stelle finden, Hypothese | P3 | Logbuch v1 und Hypothese stehen |
| 5 · Verbessern | 1,25 h | gezielt Fotos oder Labels ergänzen, Datensatz v2, Nachtraining, fairer Vergleich, Schwelle wählen, Abschlusstest | P1 → P2 → P3 | Logbuch v2 steht, endgültiges Modell gewählt |
| 6 · Prüfstation | 1 h | Programm schreiben und testen (parallel zu Phase 5 möglich), Praxistest | – | S1–S5 erfüllt, Praxistest gemacht |
| 7 · Abschluss | 1,25 h | Portfolio fertigstellen, Plakat gestalten und drucken, Vorstellung üben | – | **Abgabe** hochgeladen, Plakat gedruckt |

!!! tip "Arbeit aufteilen"
    Während die Rolle **Training** in Colab trainiert, kann jemand anderes schon das Programm schreiben.
    Zum Testen reicht dafür das Modell v1.

Wie ihr die Arbeit auf mehrere Laptops verteilt: [Eigenes Projekt › Wer macht was?](index.md#wer-macht-was-auf-welchem-laptop).
Rollen: [Eigenes Projekt › Rollen](index.md#rollen).

## Abgabe

**Spätestens zwei Tage vor dem Marktplatz** ladet ihr **drei Dateien** in den **Teams-Kanal** hoch. Eine Person
lädt für die ganze Gruppe hoch. Legt dafür im Kanal unter **Dateien** einen Ordner `gruppe_<name>` an und ladet die
drei Dateien dort hinein.

| Datei | Inhalt |
|---|---|
| **Portfolio:** `portfolio_gruppe_<name>.pdf` | **eine** PDF-Datei nach der [Vorlage](#das-portfolio) |
| **Modell:** `gruppe_<name>.pt` | euer endgültiges Modell aus P3 (in Drive unter `YOLO_Projekt/modelle/<LAUF>_best.pt`, z. B. `v2_feintuning_best.pt`), umbenannt |
| **Programm:** `pruefstation.py` | eure Prüfstation, die genau dieses Modell lädt (`MODELL = "gruppe_<name>.pt"`) |

| Termin | Datum |
|---|---|
| Abgabe im Teams-Kanal | ……………… bis ……… Uhr |
| Marktplatz | ……………… |

Die genauen Termine nennt euch die Lehrkraft.

Für `<name>` setzt ihr euren **Gruppennamen** ein: klein geschrieben, ohne Umlaute und Leerzeichen, in allen Dateien
gleich. Beispiel: `portfolio_gruppe_mueller.pdf` und `gruppe_mueller.pt`.

Nach der Abgabe ändert ihr **nichts** mehr an Modell und Programm. Auf dem Marktplatz führt ihr genau diese Fassung vor.
Das **Plakat** gebt ihr nicht ab: Ihr bringt es gedruckt zum Marktplatz mit.

## Das Plakat

Das Plakat ist **A3 im Querformat, farbig gedruckt**. Es zeigt auf einen Blick, **wie gut euer Modell ist** und woran
man das erkennt. Gestaltet es am Laptop (z. B. PowerPoint mit Foliengröße A3), druckt es aus und bringt es zum
Marktplatz mit.

| Bereich | Inhalt |
|---|---|
| **Kopf** | Projekttitel, Gruppe, Namen, Bauteilsatz |
| **Aufgabe** | 1–2 Sätze: Was prüft eure Station? Stückliste |
| **Datensatz** | Zahlen (Bilder, Objekte pro Klasse, Kameras, Untergründe, Licht) und 3–4 kleine Beispielfotos |
| **So gut ist unser Modell** | Tabelle v1 · v2 · test mit Precision, Recall, F1, mAP50, mAP50-95, dazu das Ergebnis des Praxistests (z. B. 8 von 10 richtig). Dazu **ein** Diagramm aus P3: Confusion Matrix **oder** F1-Kurve |
| **Erkennung im Bild** | 2 Fotos mit Boxen aus eurem Protokoll: eine gelungene Prüfung und ein **typischer Fehler**, jeweils mit Erklärung |
| **Erkenntnis** | Was hat am meisten gebracht? Warum ist das Ergebnis im Praxistest so, wie es ist? |

!!! tip "Gut lesbar"
    Schrift mindestens 14 pt, Überschriften größer. Lieber wenige große Bilder als viele kleine. Jede Zahl und jedes
    Diagramm braucht eine kurze Unterschrift: Was soll man daran sehen?

## Das Portfolio

Das Portfolio dokumentiert euer Projekt **kurz und vollständig**. Die Lehrkraft legt es zu den Prüfungsunterlagen.
Nehmt die **Word-Vorlage**, füllt sie aus und speichert sie als **eine PDF-Datei** `portfolio_gruppe_<name>.pdf`.

[:material-file-word: Portfolio-Vorlage (Word)](../assets/dateien/portfolio-vorlage-ki-pruefstation.docx){ .md-button .md-button--primary }

| Teil | Inhalt | Umfang |
|---|---|---|
| Deckblatt | Gruppe, Namen, Rollen, Bauteilsatz. Das **Notenfeld** bleibt frei, es füllt die Lehrkraft aus | 1 Seite |
| 1 · Steckbrief | Ziel, Klassen mit Definition, Erfolgskriterium | ½ Seite |
| 2 · Drehbuch zur Bilderstellung | die 7 Punkte aus dem Abschnitt [Das Drehbuch zur Bilderstellung](#das-drehbuch-zur-bilderstellung) | 1–2 Seiten |
| 3 · Datensatz | Zahlen und Aufteilung train/val/test aus P2 | ¼ Seite |
| 4 · Versions-Logbuch | Änderung und Hypothese jeder Version, Kennzahlen, schwächste Klasse, gewählte Confidence-Schwelle mit Begründung | ½ Seite |
| 5 · Prüfstation | Einsatzkonzept, Beschreibung des Programms, **Nutzung von KI** (welches Werkzeug, wofür) | 1 Seite |
| 6 · Test und Reflexion | Abschlusstest (test) im Vergleich mit val, Ergebnis des Praxistests, Erfolgskriterium erreicht? Was würdet ihr verbessern? | ½ Seite |
| 7 · Wer hat was gemacht? | Beitrag jeder Person | ¼ Seite |

Den Programmcode fügt ihr **nicht** ins Portfolio ein. Ihr ladet ihn als eigene Datei hoch.

## Der Marktplatz

Alle Gruppen stellen **gleichzeitig** in einem großen Raum aus. Jede Gruppe baut eine **Station** auf: das Plakat an
der Wand, auf dem Tisch ein Laptop mit Webcam, auf dem `pruefstation.py` mit eurem Modell **schon läuft**, dazu euer
Bauteilsatz. Die Lehrkraft geht von Station zu Station. Pro Gruppe hat sie **höchstens 8 Minuten**:

1. **Vorstellung (ca. 3 min):** Ihr erklärt am Plakat Aufgabe, Datensatz und Ergebnisse. **Alle** aus der Gruppe sprechen.
2. **Live-Prüfung (ca. 2 min):** Die Lehrkraft legt Teile hin: einen vollständigen und einen unvollständigen Satz,
   auch mit Störobjekten. Euer Programm prüft, ihr speichert die Prüfung mit der Taste (S4).
3. **Zwei Fachfragen (ca. 3 min):** an **zwei verschiedene** Personen, die die Lehrkraft auswählt. Nur die gefragte
   Person antwortet. Jede Person muss also auf jedes Thema vorbereitet sein.

Die Lehrkraft kommt in beliebiger Reihenfolge. Haltet eure Station die ganze Zeit bereit: Programm läuft, Laptop am
Strom. Die Zeit ist knapp: Übt die Vorstellung vorher mit Stoppuhr.

## So wird bewertet

Die Note setzt sich aus vier Teilen zusammen. Sie gilt für die **ganze Gruppe**:

| Teil | Wann? | Gewicht | Darauf kommt es an |
|---|---|---|---|
| **Portfolio** | nach der Abgabe | 30 % | Steckbrief mit messbarem Erfolgskriterium, nachbaubares Drehbuch, Mindestwerte 1–5 aus den Anforderungen erfüllt, Versions-Logbuch mit begründeter Hypothese und Schwelle, Praxistest, KI-Nutzung offengelegt, ehrliche Reflexion |
| **Plakat & Vorstellung** | Marktplatz | 20 % | alle Bereiche vollständig, Kennzahlen stimmen mit dem Portfolio überein, Fehlerbeispiel erklärt, gut lesbar; fachlich richtig und verständlich vorgestellt |
| **Prüfstation** | Marktplatz | 20 % | S1–S5 erfüllt, Live-Prüfung mit vollständigem und unvollständigem Satz, falsche Erkennungen erklären können |
| **Fachfragen** | Marktplatz | 30 % | richtige Antworten, begründet und mit **eurem eigenen Projekt** verknüpft |

- Die **Höhe** eurer Kennzahlen wird **nicht** direkt benotet, denn die Bauteilsätze sind unterschiedlich schwer.
  Es zählt, wie ihr mit den Kennzahlen **arbeitet** und euer Ergebnis **erklärt**.
- Zeigt ihr statt eines eigenen Programms nur `yolo predict` oder `yolo solutions`, gibt es für
  **S1–S5 keine Punkte**. Abzug gibt es auch, wenn niemand den Code erklären kann.
- Kommt die Abgabe zu spät oder unvollständig, gibt es Abzug beim Portfolio.
- Hat eine Person deutlich weniger beigetragen (Portfolio Teil 7, Vorstellung), kann ihre Note niedriger ausfallen.

## Darauf solltet ihr antworten können

Jede Person kann zu **jedem Teil** des Projekts gefragt werden, nicht nur zu ihrer Rolle.
Bereitet euch auf diese Themen vor:

- Was bedeuten **Precision**, **Recall** und **F1** bei eurer Prüfstation? Gebt jeweils ein Beispiel mit euren Bauteilen.
- Was ist der Unterschied zwischen **mAP50** und **mAP50-95**? Was hat das mit **IoU** zu tun?
- Wie habt ihr eure **Confidence-Schwelle** gewählt? Was passiert, wenn ihr sie erhöht oder senkt?
- Was zeigt eure **Confusion Matrix**? Welche Klassen werden verwechselt, und warum?
- Was ist der Unterschied zwischen **train**, **val** und **test**? Warum darf der Test nur **einmal** benutzt werden?
- Woran erkennt man **Overfitting** in den Lernkurven?
- Warum ist euer Modell im **Praxistest** schlechter oder besser als auf val? Was hättet ihr beim Fotografieren anders
  machen können?
- Welche **Hypothese** hattet ihr beim Nachtraining, und hat sie sich bestätigt?
- Wie funktioniert das **Training**? (Epoche, `best.pt` und `last.pt`, Augmentation, vortrainiertes Startmodell)
- Wozu dienen **Leerbilder** und einheitliche **Label-Regeln**? Wie speichern Label Studio und YOLO eine Box?
- Wie funktioniert euer **Programm**? Was passiert in einer bestimmten Zeile? Wie habt ihr die **KI** dabei genutzt?
