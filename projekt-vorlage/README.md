# YOLO-Projektvorlage

Mit dieser Vorlage trainierst du im Kurs **[YOLO Training – Bilder-KI verstehen und trainieren](https://rdf-sul.github.io/YOLO_Training/)**
dein eigenes Bild-KI-Modell: Fotos aufnehmen, labeln, trainieren und auswerten.

> **Du liest das auf GitHub?** Hier arbeitest du nicht. Lade die Vorlage herunter (Schritt 2) und arbeite auf deinem Laptop.
> **Du hast den Ordner schon entpackt?** Dann weiter bei Schritt 3.

## So läuft das Projekt ab

| Schritt | Notebook | Wo läuft es? | Was du tust | Ergebnis |
|---|---|---|---|---|
| 1 | `P1_daten_sammeln.ipynb` | Laptop (JupyterLab) | Steckbrief ausfüllen, fotografieren, importieren, sichten, aussortieren | geprüfte Bilder in `2_bilder/` |
| 2 | `P2_labeln_und_pruefen.ipynb` | Laptop (JupyterLab + Label Studio) | Boxen zeichnen, als JSON exportieren, zusammenführen, prüfen, Datensatz bauen | `4_datensatz/datensatz_v1.zip` |
| 3 | – | Google Drive | das ZIP nach `Meine Ablage/YOLO_Projekt/datensaetze/` hochladen | Datensatz in der Cloud |
| 4 | `P3_training_colab.ipynb` | **Google Colab** (Browser) | trainieren, auswerten, Fehler analysieren, nachtrainieren | trainiertes Modell |

Zu jedem Notebook gibt es eine Begleitseite auf der Lernseite im Reiter **5 · Projekt**.
Die Abschnittsnummern sind dort dieselben wie im Notebook.

## Einmalig einrichten (ca. 20 min, am besten zu Hause)

### 1 · uv installieren

uv ist das Werkzeug, das Python und alle Pakete für dich installiert. Admin-Rechte brauchst du nicht.
Drücke die Windows-Taste, tippe `powershell`, öffne **Windows PowerShell** und führe aus:

```powershell
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

**Schließe die PowerShell danach und öffne sie neu.** Prüfe mit `uv --version`: Es erscheint eine Versionsnummer.

### 2 · Vorlage herunterladen und entpacken

1. Herunterladen: **[yolo-projekt-vorlage.zip](https://rdf-sul.github.io/YOLO_Training/downloads/yolo-projekt-vorlage.zip)**
   (auch auf der Lernseite im Reiter **5 · Projekt**).
2. Den Ordner `C:\YOLO\` anlegen und die ZIP-Datei dorthin entpacken (Rechtsklick → **Alle extrahieren…**).
   Es entsteht `C:\YOLO\yolo-projekt\`.

**Nicht** in OneDrive, Teams oder auf den Desktop entpacken. Die Synchronisierung stört bei vielen Bilddateien.

### 3 · Terminal im Projektordner öffnen

Öffne im Explorer den Ordner `C:\YOLO\yolo-projekt`, klicke in die **Adresszeile**, tippe `powershell` und drücke Enter.
In der PowerShell steht dann `PS C:\YOLO\yolo-projekt>`. Diesen Handgriff brauchst du **jedes Mal**.

### 4 · Alles installieren

```powershell
uv sync
```

Das lädt Python, Ultralytics, PyTorch und JupyterLab in den Unterordner `.venv`. Beim ersten Mal dauert es einige Minuten.

### 5 · Label Studio vorab laden

Label Studio (das Programm zum Labeln) läuft in einer eigenen Umgebung. Dieser Befehl lädt es einmal herunter:

```powershell
uvx --python 3.12 --from label-studio==1.23.2 python -c "import label_studio; print('Label Studio', label_studio.__version__, 'ist bereit')"
```

✅ **Fertig**, wenn am Ende `Label Studio 1.23.2 ist bereit` erscheint.

## Jedes Mal: P1 und P2 starten

1. Terminal im Projektordner öffnen (Schritt 3).
2. JupyterLab starten:

   ```powershell
   uv run jupyter lab
   ```

3. Der Browser öffnet JupyterLab. Links das Notebook doppelt anklicken, z. B. `P1_daten_sammeln.ipynb`.
4. Die Zellen **von oben nach unten** ausführen: Zelle anklicken, dann **Shift + Enter**.

Das PowerShell-Fenster muss offen bleiben, solange du arbeitest.
**Beenden:** in JupyterLab **File → Shut Down** (in P2 vorher die Zelle „Label Studio stoppen“ ausführen).

**Handyfotos:** in einen eigenen Unterordner kopieren, z. B. `1_rohbilder\anna_handy\`. P1 importiert sie von dort.

## P3: Training in Google Colab

P3 startest du **nicht** in JupyterLab, sondern in Colab, denn dort gibt es eine kostenlose Grafikkarte:

1. **[P3 in Colab öffnen](https://colab.research.google.com/github/rdf-sul/YOLO_Training/blob/main/projekt-vorlage/P3_training_colab.ipynb)**
   und mit deinem Google-Konto anmelden.
2. **Datei → Kopie in Drive speichern** und nur noch in dieser Kopie arbeiten.
   Später findest du sie in Google Drive im Ordner **Colab Notebooks**.
3. **Laufzeit → Laufzeittyp ändern → T4 GPU → Speichern.**
4. Alle Zellen der Reihe nach ausführen und den Zugriff auf Google Drive erlauben.

Bricht Colab ab, öffnest du deine Kopie wieder und führst alle Zellen erneut aus. Das Training setzt automatisch fort.

## Hilfe

| Problem | Lösung |
|---|---|
| `uv` wird nicht gefunden | PowerShell schließen und neu öffnen |
| „No `pyproject.toml` found“ | falscher Ordner: Terminal in `yolo-projekt` öffnen (Schritt 3) |
| `uv sync` bricht ab | einfach noch einmal ausführen |
| Webcam zeigt nichts | Teams/Zoom schließen, in P1 `KAMERA = 1` probieren |
| Label Studio: Firewall-Abfrage | **Zulassen**, nur private Netzwerke |
| Colab: „Backend konnte nicht zugewiesen werden“ | keine kostenlose GPU frei: später erneut oder mit einem anderen Konto der Gruppe |

Ausführlich mit allen Schritten: Lernseite → **Start › [Software einrichten](https://rdf-sul.github.io/YOLO_Training/software-einrichten/)**.

## Was ist im Ordner?

```text
P1_daten_sammeln.ipynb        Daten sammeln (Laptop)
P2_labeln_und_pruefen.ipynb   Labeln und prüfen (Laptop)
P3_training_colab.ipynb       Training (Google Colab)
werkzeuge.py                  Hilfsfunktionen für P1 und P2
pyproject.toml, uv.lock       Paketliste für uv
```

Diese Ordner legt P1 beim ersten Start selbst an:

```text
1_rohbilder/            deine Originalfotos, ein Unterordner pro Person und Kamera
2_bilder/               vorbereitete Bilder, ggf. in Paketen pro Person
3_labelstudio_export/   JSON-Exporte aus Label Studio
4_datensatz/            YOLO-Labels, Datensätze v1, v2 … und die ZIPs für Colab
```

---

Lizenz: Diese Vorlage steht unter der [GNU AGPL-3.0](https://github.com/rdf-sul/YOLO_Training/blob/main/LICENSE), wie Ultralytics YOLO selbst.
