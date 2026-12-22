# Image Segmentation with Prim

Ein Java-Desktop-Werkzeug zur Bildsegmentierung auf Basis des Prim-Algorithmus (minimaler Spannbaum) — ein Studienprojekt aus dem Kurs Datenstrukturen.

<p>
  <img src="https://img.shields.io/badge/License-MITNC--1.0-blue.svg" alt="License: MITNC-1.0">
  <img src="https://img.shields.io/badge/Java-8%2B-orange.svg" alt="Java 8+">
</p>

## Sprachen / Languages

- [简体中文](../../README.md)
- [正體中文](zh-TW.md)
- [English](en.md)
- [Français](fr.md)
- [Deutsch](de.md) (aktuell)
- [日本語](ja.md)
- [Español](es.md)
- [한국어](ko.md)

## Einführung

Dieses Projekt ist eine Studienarbeit aus dem Kurs Datenstrukturen und implementiert in Java eine Bildsegmentierung mit dem **Prim-Algorithmus** (minimaler Spannbaum). Das Programm betrachtet jedes Pixel eines Bildes als Knoten in einem Graphen, berechnet die Kantengewichte zwischen benachbarten Pixeln anhand ihrer Grauwertähnlichkeit und führt dann den Prim-Algorithmus aus, um Regionen anhand eines Schwellenwerts zusammenzuführen und eine Segmentierungsgrenzkarte zu erzeugen. Das Verfahren eignet sich besonders für Bilder mit klarem Kontrast.

Das Projekt bringt eine grafische Swing-Oberfläche mit: Bild laden, Segmentierungsschwellenwert einstellen und Grauwertbild sowie Segmentierungsergebnis in Echtzeit ansehen. Das segmentierte Bild wird auf dem Desktop des aktuellen Benutzers gespeichert.

## Beispielausgabe

Die folgenden Beispielausgaben sind im Repository unter `ImageSegmentation/OutputImages/` enthalten:

| Grauwertbild | Segmentierungsergebnis |
| --- | --- |
| ![Grauwertbild](../../ImageSegmentation/OutputImages/output_gray.jpg) | ![Segmentierungsergebnis](../../ImageSegmentation/OutputImages/output_segmented.jpg) |

## Kernfunktionen

- **Segmentierung mit dem Prim-Algorithmus**: modelliert das Bild als Pixelgraph, berechnet Kantengewichte aus der Grauwertähnlichkeit und führt ähnliche Regionen über einen mit dem Prim-Algorithmus erzeugten minimalen Spannbaum zusammen.
- **Automatischer Schwellenwert**: berechnet einen Segmentierungsschwellenwert automatisch aus der Grauwertvarianz des gesamten Bildes und der durchschnittlichen Grauwertdifferenz benachbarter Pixel; auch ein manueller Schwellenwert zwischen 0 und 1 kann angegeben werden.
- **Grafische Oberfläche**: Eine Swing-Oberfläche lädt jpg-/png-Bilder und zeigt Original, Grauwertbild und Segmentierungsergebnis in Echtzeit an.
- **Ergebnisstatistik**: Nach der Segmentierung werden Dauer, Bildauflösung, Anzahl der Regionen und durchschnittliche Regionsgröße angezeigt.
- **Nur Standardbibliothek**: Verwendet ausschließlich die JDK-Standardbibliothek (AWT / Swing / ImageIO), ohne Drittanbieter-Abhängigkeiten.

## Funktionsweise

Verarbeitungskette: `Farbbild → Grauwertumwandlung → Pixelgraph-Erstellung → Regionszusammenführung mit dem Prim-Algorithmus nach Schwellenwert → Zusammenführung kleiner Regionen → Schwarz-Weiß-Grenzkarte`

- `Graph`: eine als Adjazenzliste dargestellte Graphstruktur. Sie führt den Prim-Algorithmus aus und verwaltet das Finden und Zusammenführen von Regionen auf union-find-ähnliche Weise (`findRegion` / `mergeRegions`).
- `PriorityQueue`: eine handgeschriebene Binärheap-Prioritätswarteschlange, die die im Prim-Algorithmus noch zu verarbeitenden Kanten nach Gewicht organisiert.
- `ImageSegmentation`: zuständig für Grauwertumwandlung, Varianz- und automatische Schwellenwertberechnung, Kantengewichtsberechnung, Bild-zu-Graph-Umwandlung, Regionsvisualisierung und das Zusammenführen kleiner Regionen.
- `ImageSegmentationGUI`: die Swing-Oberfläche und der Programmeinstieg (die `main`-Methode).

Die Kantengewichtsformel lautet `exp(-(g1 - g2)^2 / σ²)`, wobei `g1` und `g2` die Grauwerte zweier benachbarter Pixel und `σ²` die Grauwertvarianz des gesamten Bildes sind; je näher die Grauwerte beieinander liegen, desto näher liegt das Gewicht bei 1. Der Prim-Algorithmus führt nur Kanten zusammen, deren Gewicht größer als der Schwellenwert ist. **Je niedriger der Schwellenwert, desto mehr wird zusammengeführt und desto gröber sind die Regionen; je höher der Schwellenwert, desto feiner die Regionen.** Das Segmentierungsergebnis wird als Schwarz-Weiß-Bild dargestellt: Pixel an Regionsgrenzen sind schwarz, Pixel innerhalb von Regionen sind weiß.

## Installation und Ausführung

Voraussetzungen: JDK 8 oder höher (der Code verwendet Lambda-Ausdrücke; Kompilierung und die zentrale Segmentierungskette wurden unter JDK 21 verifiziert). Es müssen keine Drittanbieter-Bibliotheken installiert werden.

```bash
# In das Quellverzeichnis wechseln
cd ImageSegmentation

# Kompilieren
javac -encoding UTF-8 -d out src/ImageSegementation/*.java

# Grafische Oberfläche starten
java -cp out ImageSegementation.ImageSegmentationGUI
```

Alternativ kann das Modul `ImageSegmentation/ImageSegmentation.iml` in IntelliJ IDEA geöffnet und die `main`-Methode von `ImageSegmentationGUI` ausgeführt werden.

Hinweis: Der Paketname im Quellcode wird `ImageSegementation` geschrieben (entsprechend dem Verzeichnisnamen); der Paketname in den obigen Befehlen muss exakt damit übereinstimmen.

## Verwendung

1. Klicken Sie nach dem Start des Programms oben auf den mit 「点击选择图片」 (Bild auswählen) beschrifteten Bereich und wählen Sie im Dateidialog ein jpg- oder png-Bild aus.
2. Geben Sie im Feld 「阈值:」 (Schwellenwert) eine Zahl zwischen 0 und 1 ein; lassen Sie das Feld leer oder geben Sie 「自动」 (Automatisch) ein, um den automatisch berechneten Schwellenwert zu verwenden, der anschließend in das Feld eingetragen wird.
3. Klicken Sie auf die Schaltfläche 「开始分割」 (Segmentierung starten). Grauwertbild und Segmentierungsergebnis werden in der Oberfläche angezeigt.
4. Nach Abschluss der Segmentierung zeigt ein Dialog Dauer, Bildauflösung, Anzahl der Regionen und durchschnittliche Regionsgröße an; das Ergebnis wird außerdem als `output_segmented.jpg` auf dem Desktop des aktuellen Benutzers gespeichert.

Der Oberflächentext ist auf Chinesisch, und die Schaltflächenbeschriftungen bleiben in allen Sprachversionen unverändert.

## Projektstruktur

```
Image-Segmentation-With-Prim/
├── ImageSegmentation/
│   ├── src/
│   │   ├── ImageSegementation/
│   │   │   ├── Graph.java                 # Graphstruktur und Prim-Algorithmus
│   │   │   ├── ImageSegmentation.java     # Grauwertumwandlung, Grapherstellung, Visualisierung usw.
│   │   │   ├── ImageSegmentationGUI.java  # Swing-Oberfläche und Programmeinstieg
│   │   │   ├── PriorityQueue.java         # Prioritätswarteschlange (Binärheap)
│   │   │   └── Graph ADT                  # Entwurfsnotizen zum Graph-ADT
│   │   └── PriorityQueue ADT              # Entwurfsnotizen zum Prioritätswarteschlangen-ADT
│   ├── OutputImages/                      # Beispiel-Ausgabedateien
│   │   ├── output_gray.jpg
│   │   └── output_segmented.jpg
│   └── ImageSegmentation.iml              # IntelliJ-Modulkonfiguration
├── docs/
│   └── i18n/
│       ├── zh-TW.md                     # 正體中文
│       ├── en.md                        # English
│       ├── fr.md                        # Français
│       ├── de.md                        # Deutsch
│       ├── ja.md                        # 日本語
│       ├── es.md                        # Español
│       └── ko.md                        # 한국어
├── LICENSE
└── README.md
```

## Beitragen

Issues und Pull Requests sind willkommen. Dieses Projekt ist eine Studienarbeit; der Code soll vor allem klar und lesbar sein.

## Lizenz

Dieses Projekt steht unter der Lizenz **MITNC-1.0 (MIT + No Claude)**, Copyright (c) 2024 Usamaruko.

MITNC-1.0 fügt der MIT-Lizenz eine Einschränkung hinzu: Anthropic und seinen verbundenen Unternehmen wird keinerlei Lizenz oder Recht eingeräumt, und sie dürfen das Werk in keiner Weise nutzen. Alle durch die MIT-Lizenz gewährten Rechte, einschließlich der kommerziellen Nutzung, bleiben allen anderen Nutzern erhalten. Beachten Sie, dass MITNC-1.0 **keine** „nicht-kommerzielle“ Lizenz ist und **keine** von der OSI anerkannte Open-Source-Lizenz. Die vollständigen Bedingungen finden Sie in [LICENSE](../../LICENSE).
