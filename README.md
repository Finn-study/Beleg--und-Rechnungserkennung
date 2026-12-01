# Beleg- und Rechnungserkennung mit Informationsextraktion

Pipeline, die Bilder von Kassenbons und Rechnungen einliest, mit **EasyOCR** und einem feinabgestimmten **LayoutLMv3**-Modell die wichtigsten Informationen extrahiert und als CSV-Datei ausgibt. Die Verarbeitung läuft jede Nacht automatisch über **GitHub Actions**. Die API selbst läuft in **Google Cloud Run**.

Extrahierte Felder: **Datum, Rechnungsnummer, Kundennummer, Steuer, Gesamtsumme**

## Links

EasyOCR-Modell auf Hugging Face https://huggingface.co/Finn-study/layoutlmv3-rechnungserkennung |

## Architektur

```
eingang/  ──►  GitHub Actions (jede Nacht, batch.py)
                    │  schickt jedes Bild per HTTP
                    ▼
               Cloud Run: api.py  (Endpunkt POST /extract)
                 1. Vorverarbeitung: Upscaling, Graustufen, Entrauschen,
                    Ausrichtung in 90°-Schritten, Schräglagenkorrektur
                 2. Texterkennung: EasyOCR (Wörter + Positionen)
                 3. Feldzuordnung: LayoutLMv3 (Token-Klassifikation)
                 4. Post-Processing: Formatierung und Querprüfung der Felder
                    │  JSON-Antwort
                    ▼
ergebnisse/ergebnisse.csv  +  Bild nach verarbeitet/ bzw. fehler/
```

## Ordnerstruktur

| Pfad | Inhalt |
|---|---|
| `api.py` | REST-API (FastAPI) mit Vorverarbeitung, OCR, Modell und Post-Processing |
| `batch.py` | Verarbeitet alle Bilder aus `eingang/` über die API und schreibt die Ergebnis-CSV |
| `Dockerfile` | Container für Cloud Run |
| `requirements.txt` | Pakete für API und Batch-Verarbeitung |
| `.github/workflows/verarbeitung.yml` | Nächtliche Automatisierung |
| `eingang/` | Neue Belege |
| `verarbeitet/`, `fehler/` | Erfolgreich bzw. fehlerhaft verarbeitete Belege |
| `ergebnisse/ergebnisse.csv` | Extrahierte Werte und Fehlermeldungen |
| `training/` | Skripte zum Erzeugen der Daten und Trainieren des Modells (eigene `requirements_training.txt`) |

## Automatisierung

Der Workflow `verarbeitung.yml` läuft jede Nacht um 02:00 Uhr UTC (03:00 Uhr deutsche Winterzeit) und kann unter *Actions* auch manuell gestartet werden:

1. `batch.py` schickt alle Bilder aus `eingang/` an die Cloud-API (Adresse als GitHub-Secret `API_URL`).
2. Ergebnisse werden an `ergebnisse/ergebnisse.csv` angehängt, Bilder nach `verarbeitet/` bzw. `fehler/` verschoben.
3. Die Änderungen werden automatisch ins Repository committet.
4. Schlägt ein Bild fehl, wird der Lauf als fehlgeschlagen markiert und GitHub verschickt eine E-Mail.

## Training

Das Modell wurde auf **800 synthetischen Belegen** (6 Beleg-Typen und 40 Rechnungs-typen) trainiert.

| Skript | Aufgabe |
|---|---|
| `1_beleg_generator.py` | Belege mit Faker erzeugen |
| `2.1_augmentation.py`, `2.2_augmentation_leicht.py` | Reale Aufnahmebedingungen nachahmen (Perspektive, Hintergrund, Unschärfe, Beleuchtung, Ausbleichen, Flecken) |
| `3_vorverarbeitung.py` | Upscaling, Graustufen, Entrauschen, Schräglagenkorrektur |
| `4_easyocr.py` | Wörter und Positionen mit EasyOCR erkennen |
| `5_labels_zuordnen.py` | OCR-Wörtern die Labels zuordnen (anschließend manuell nachbearbeitet) |
| `6_layoutlmv3_training.py` | Feintuning von `microsoft/layoutlmv3-base` |
| `7_layoutlmv3_test.py` | Auswertung auf den Testdaten (Precision, Recall, F1 pro Feld) |

## Lizenzen

- Modell: CC BY-NC-SA 4.0, übernommen vom Basismodell [microsoft/layoutlmv3-base](https://huggingface.co/microsoft/layoutlmv3-base)
- Funktion `rotate()` in `api.py`: übernommen aus [deskew](https://github.com/sbrunner/deskew) (MIT License)
