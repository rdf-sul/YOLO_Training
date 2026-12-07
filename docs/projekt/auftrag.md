# Projektauftrag: KI-Prüfstation für Bauteilsätze

!!! abstract "Das Wichtigste in Kürze"
    - **Gruppe:** 2–4 Personen · **Zeit:** ca. 8 Stunden pro Person
    - **Ziel:** Ein YOLO-Modell erkennt die Bauteile eures Bauteilsatzes und prüft, ob ein Satz vollständig ist.
    - **Ihr macht alles selbst:** fotografieren mit mehreren Kameras, mehrere hundert Bilder labeln, trainieren,
      mit Kennzahlen gezielt verbessern.
    - **Die Prüfung:** Euer Modell wird in einem **anderen Raum mit anderem Licht** getestet, mit Fotos, die ihr nie gesehen habt.
    - **Am Ende:** Ihr stellt euer Projekt auf dem **Marktplatz** vor und beantwortet Fachfragen.

[:material-file-word: Auftrag als Word-Datei (zum Anpassen und Drucken)](../assets/dateien/projektauftrag-ki-pruefstation.docx){ .md-button }

## Ausgangslage

In der Ausbildungswerkstatt werden **Bauteilsätze** ausgegeben: kleine Kisten mit einer festen Stückliste.
Bei der Rückgabe zählt bisher jemand von Hand nach, ob alles da ist. Das kostet Zeit, und Fehler passieren.

**Euer Auftrag:** Entwickelt eine **KI-Prüfstation**. Der Inhalt eines Satzes wird auf den Tisch gelegt, eine Kamera
macht ein Foto, und das Modell erkennt und zählt die Bauteile. So sieht man sofort, ob der Satz vollständig ist.

Die Prüfstation steht später **nicht** in eurem Klassenzimmer. Euer Modell muss deshalb auch in einem anderen Raum,
bei anderem Licht und auf einem anderen Untergrund funktionieren.

## Euer Bauteilsatz

Jede Gruppe bekommt von der Lehrkraft **einen** Bauteilsatz in einer Kiste. Die Klassen und ihre Reihenfolge sind
**vorgegeben**: Übernehmt sie im Steckbrief (P1, Abschnitt 2) **genau so**, mit derselben Schreibweise und
Reihenfolge. Sonst kann euer Modell im Testraum nicht ausgewertet werden.

| Satz | Klassen (genau so übernehmen) | Knackpunkt | Stufe |
|---|---|---|---|
| A · Bauteile | `widerstand`, `led`, `kondensator`, `taster` | Kondensator und LED haben ähnliche Beinchen | ⭐ |
| B · Verbinder | `wago_221`, `luesterklemme`, `aderendhuelse`, `kabelbinder` | Aderendhülsen sind klein | ⭐⭐ |
| C · Werkzeug | `seitenschneider`, `abisolierzange`, `schraubendreher`, `spannungspruefer` | Schraubendreher und Spannungsprüfer sehen ähnlich aus | ⭐ |
| D · WAGO-Familie | `wago_221_2`, `wago_221_3`, `wago_221_5` | Die Klassen unterscheiden sich nur in der Zahl der Hebel | ⭐⭐⭐ |
| E · Halbleiter | `diode`, `transistor`, `ic`, `spannungsregler` | sehr kleine Objekte, Transistor und Spannungsregler ähnlich | ⭐⭐⭐ |

**Gegenstände, die nicht zum Satz gehören** (Kabelreste, Schrauben, Stifte), dürfen auf den Fotos liegen, werden aber
**nicht** gelabelt. Euer Modell soll lernen, sie zu ignorieren.

## Anforderungen

Diese Punkte sind **Pflicht**. Die Mengen gelten für eine Dreiergruppe. Für 2 oder 4 Personen rechnet ihr entsprechend
um (pro Person ≈ 100 gelabelte Bilder).

| Nr. | Anforderung | Mindestens |
|---|---|---|
| 1 | **Gelabelte Bilder** im Datensatz | **300** (100 pro Person) |
| 2 | **Objekte pro Klasse** | 150 |
| 3 | **Kameras** | 2 verschiedene, z. B. Handy und Laptop-Webcam. Mindestens ein Drittel der Fotos mit einer **Webcam**, denn die Prüfstation arbeitet mit einer Webcam |
| 4 | **Vielfalt** | 3 Untergründe, 3 Lichtsituationen (z. B. Deckenlicht, Tageslicht, Schreibtischlampe), Teile auch überlappend, gedreht, am Bildrand |
| 5 | **Leerbilder** | 5–10 % Fotos nur mit Störobjekten oder leerem Untergrund |
| 6 | **Drehbuch zur Bilderstellung** | schriftlich, siehe [unten](#das-drehbuch-zur-bilderstellung) |
| 7 | **Training und Verbesserung** | Modell v1 und **mindestens ein** gezieltes Nachtraining (v2) mit Hypothese |
| 8 | **Kennzahlen** | Precision, Recall, F1, mAP50 und mAP50-95 pro Version und pro Klasse, mit begründeter Confidence-Schwelle |
| 9 | **Lösung** | Live-Vorführung der Prüfstation mit Webcam, siehe [unten](#eure-losung-die-prufstation) |
| 10 | **Marktplatz** | Station mit Vorführung, Plakat und Unterlagen |

**Werkzeuge:** die Projektvorlage mit P1, P2 und P3, **Label Studio** zum Labeln und **Google Colab** zum Training.
Andere Labelwerkzeuge (z. B. Online-Dienste) sind nicht erlaubt, denn eure Fotos bleiben auf euren Laptops.

## Das Drehbuch zur Bilderstellung

Das Drehbuch ist eine **schriftliche Anleitung**, mit der eine fremde Gruppe euren Datensatz in gleicher Qualität
**nachbauen** könnte. Ihr schreibt es zu Beginn als Entwurf, verbessert es während der Arbeit und zeigt es auf dem
Marktplatz vor. Umfang: 1–2 Seiten.

Es enthält:

1. **Aufnahmeplan:** Welche Kameras, Untergründe und Lichtsituationen? Wie viele Fotos pro Kombination?
   Wie viele Teile liegen auf einem Foto, wie werden sie angeordnet? (Vorlage: P1, Abschnitt 3.5)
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
   *„Jede Klasse erreicht auf val mAP50 ≥ 0,85, und im Live-Test werden 9 von 10 vollständigen Sätzen richtig erkannt.“*
2. **v1 trainieren und auswerten** (P3): Lernkurven, Tabelle pro Klasse, Confusion Matrix, Fehleranalyse.
3. **Schwächste Stelle finden:** Welche Klasse ist am schlechtesten? Gibt es Verwechslungen (Confusion Matrix),
   Fehlalarme (Precision niedrig) oder übersehene Teile (Recall niedrig)?
4. **Hypothese formulieren:** *„Taster werden bei Lampenlicht übersehen, weil wir dazu nur 10 Fotos haben.“*
5. **Genau eine Sache ändern** (z. B. 60 Fotos ergänzen, Labels korrigieren, größeres Modell) und **v2** trainieren.
6. **Fair vergleichen** (P3, Abschnitt 9): v1 und v2 auf denselben val-Bildern. Hat sich die Hypothese bestätigt?
7. **Confidence-Schwelle wählen:** aus der F1-Kurve. Begründet, ob für eure Prüfstation Precision oder Recall
   wichtiger ist. (Was ist schlimmer: ein Teil wird übersehen, oder ein Teil wird gezählt, das nicht da ist?)

**Versions-Logbuch** (Vorlage: [Nachtraining](nachtraining.md#dokumentation-das-versions-logbuch)), mindestens so:

| Version | Was wurde geändert? | Hypothese | Precision | Recall | F1 | mAP50 | mAP50-95 | schwächste Klasse |
|---|---|---|---|---|---|---|---|---|
| v1 | erster Datensatz, 300 Bilder | – | | | | | | |
| v2 | | | | | | | | |

F1 berechnet ihr aus Precision und Recall: **F1 = 2 · P · R / (P + R)**.

## Der Testraum

Euer Modell wird am Ende in einem **anderen Raum** geprüft: anderes Licht, anderer Tisch, Kamera wie an der Prüfstation.
Die Lehrkraft hat dort Fotos eurer Bauteilsätze aufgenommen und gelabelt. **Diese Fotos bekommt ihr nicht zu sehen.**
Sie werden genau **einmal** benutzt: mit dem Modell, das ihr abgebt.

- Ihr gebt **ein** Modell ab: die Datei `best.pt` eurer besten Version, umbenannt in `gruppe_<name>.pt`, dazu eure
  gewählte Confidence-Schwelle. Nach der Abgabe wird nicht mehr trainiert.
- Ihr bekommt die Ergebnisse aus dem Testraum (Precision, Recall, F1, mAP50, mAP50-95, mAP50 pro Klasse) vor dem Marktplatz.
- Auf dem Marktplatz erklärt ihr, **warum** die Werte im Testraum anders sind als auf euren val-Bildern.

!!! warning "Darauf kommt es an"
    Ihr kennt den Testraum nicht genau. Ein Modell, das nur euer Klassenzimmer kennt, wird dort schlechter.
    **Vielfalt bei Licht, Untergrund und Kamera** ist deshalb wichtiger als die letzte Kommastelle auf val.

## Eure Lösung: die Prüfstation

Zeigt auf dem Marktplatz **live**, wie eure Prüfstation arbeitet: Teile auf den Tisch, Webcam an, Ergebnis ablesen.

**Grundstufe (Pflicht):** Erkennen und Zählen mit den fertigen Befehlen aus P3. Im Projektordner:

```powershell
uv run yolo predict model=gruppe_name.pt source=0 show=True conf=0.45
```
```powershell
uv run yolo solutions count model=gruppe_name.pt source=0 show=True
```

Dazu gehört ein kurzes **Einsatzkonzept** (½ Seite): Wo steht die Kamera, in welcher Höhe? Welche Beleuchtung?
Welche Schwelle, und warum? Wo sind die Grenzen eures Modells (z. B. überlappende Teile)?

**Aufbaustufe (freiwillig):** Ein Programm vergleicht das Ergebnis mit der **Stückliste**. Speichert es als
`pruefstation.py` im Projektordner, passt die drei Zeilen oben an und startet es mit `uv run python pruefstation.py`:

```python
from collections import Counter
import cv2
from ultralytics import YOLO

MODELL = "gruppe_name.pt"          # ← euer Modell
CONF = 0.45                        # ← eure Schwelle (F1-Kurve)
STUECKLISTE = {"widerstand": 3, "led": 2, "taster": 1}  # ← Stückliste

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
print("Bausatz vollständig!" if vollstaendig else "Bausatz NICHT vollständig.")
cv2.imwrite("bausatz_check.jpg", ergebnis.plot())  # Foto mit Boxen
```

Ideen für mehr: Prüfung per Tastendruck wiederholen, fehlende Teile im Bild anzeigen, Ergebnis mit Uhrzeit in eine
Datei schreiben.

## Ablauf und Meilensteine

Die Zeiten gelten **pro Person**. Fotografieren und Labeln könnt ihr zum Teil als Hausaufgabe erledigen.
An jedem **Kontrollpunkt** zeigt ihr der Lehrkraft kurz euren Stand.

| Phase | Zeit | Was ihr tut | Notebook | Kontrollpunkt |
|---|---|---|---|---|
| 1 · Planen | 0,75 h | Bauteilsatz ansehen, Rollen verteilen, Steckbrief mit Erfolgskriterium, Drehbuch-Entwurf (Aufnahmeplan, Label-Regeln) | P1, 1–3 | **K1:** Steckbrief und Drehbuch-Entwurf freigegeben |
| 2 · Fotografieren | 1,5 h | Fotos nach Aufnahmeplan mit 2 Kameras, importieren, sichten, aussortieren | P1, 4–8 | **K2:** Bilanz: Fotos pro Kamera, Untergrund, Licht |
| 3 · Labeln | 2 h | Pakete verteilen, labeln in Label Studio, exportieren, prüfen, Datensatz v1 bauen | P2 | **K3:** Statistik: Objekte pro Klasse, Ausschnitte geprüft |
| 4 · Training v1 | 1 h | trainieren, auswerten, schwächste Stelle finden, Hypothese | P3 | **K4:** Logbuch v1 und Hypothese |
| 5 · Verbessern | 1,5 h | gezielt Fotos oder Labels ergänzen, Datensatz v2, Nachtraining, fairer Vergleich, Schwelle wählen | P1 → P2 → P3 | **K5:** Logbuch v2, Modell abgegeben |
| 6 · Abschluss | 1,25 h | Prüfstation aufbauen und testen, Drehbuch fertigstellen, Plakat, Marktplatz vorbereiten | – | **K6:** Station steht |

**Termine** (trägt die Lehrkraft ein):

| | Datum |
|---|---|
| Abgabe des Modells (`gruppe_<name>.pt` und Schwelle) | ………………… |
| Marktplatz | ………………… |

Wie ihr die Arbeit auf mehrere Laptops verteilt: [Eigenes Projekt › Wer macht was?](index.md#wer-macht-was-auf-welchem-laptop).
Rollen: [Eigenes Projekt › Rollen](index.md#rollen).

## Der Marktplatz

Jede Gruppe baut eine **Station** auf. Die Hälfte der Gruppe präsentiert, die andere Hälfte besucht andere Stationen,
dann wird gewechselt. Eine Vorstellung dauert **ca. 8 Minuten**, danach stellen Besucher und Lehrkraft Fragen.

An eurer Station gibt es:

- [ ] die **Prüfstation live**: Besucher legen Teile hin, euer Modell prüft
- [ ] ein **Plakat** (A3 oder Bildschirm) mit Ziel, Datensatz (Zahlen, Beispielfotos), Versions-Logbuch, Ergebnis im
      Testraum im Vergleich zu val, wichtigster Erkenntnis
- [ ] das **Drehbuch zur Bilderstellung** zum Durchblättern
- [ ] Bilder aus P3: **Confusion Matrix**, **F1-Kurve**, ein typischer **Fehler** aus der Fehleranalyse

## Abgabe

- [ ] **Modell** `gruppe_<name>.pt` mit Confidence-Schwelle (Termin oben)
- [ ] **Steckbrief** (`projekt.yaml`) mit Erfolgskriterium
- [ ] **Drehbuch zur Bilderstellung**
- [ ] **Versions-Logbuch** v1, v2 (… ) mit Kennzahlen und Hypothesen
- [ ] **Einsatzkonzept** der Prüfstation
- [ ] **Reflexion** (½ Seite): Erfolgskriterium erreicht? Warum ist das Modell im Testraum besser oder schlechter?
      Was würdet ihr mit mehr Zeit verbessern?

## Darauf solltet ihr antworten können

Auf dem Marktplatz bekommt **jedes Gruppenmitglied** Fachfragen zu eurem Projekt. Bereitet euch auf diese Themen vor:

- Was bedeuten **Precision**, **Recall** und **F1** bei eurer Prüfstation? Gebt jeweils ein Beispiel mit euren Bauteilen.
- Was ist der Unterschied zwischen **mAP50** und **mAP50-95**? Was hat das mit **IoU** zu tun?
- Wie habt ihr eure **Confidence-Schwelle** gewählt? Was passiert, wenn ihr sie erhöht oder senkt?
- Was zeigt eure **Confusion Matrix**? Welche Klassen werden verwechselt, und warum?
- Was ist der Unterschied zwischen **train**, **val** und **test**? Warum darf der Test nur **einmal** benutzt werden?
- Woran erkennt man **Overfitting** in den Lernkurven?
- Warum ist euer Modell im **Testraum** anders als auf val? Was hättet ihr beim Fotografieren anders machen können?
- Welche **Hypothese** hattet ihr beim Nachtraining, und hat sie sich bestätigt?
