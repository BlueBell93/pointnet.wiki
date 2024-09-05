# Vorverarbeitung für semantische Segmentierung
Hier wird der Frage nachgegangen, wie die Daten vorverarbeitet und vorliegen müssen, um zu trainieren und abzuleiten (Inferenz).

## Datenformat
Die Daten müssen im `h5`- Dateiformat vorliegen. 
Dabei ist das Format Nx7 mit N Datenpunkten (pro Zeile 1 Punkt) und 7 Spalten für die xyz, rgb und label-Wert.

## S3DIS
Folgende Dateien sind wichtig und können angepasst werden, um auf andere Datensätze zu funktionieren
- sem_seg/gen_indoor3d_h5.py
- sem_seg/indoor3d_util.py
- data_prep_util.py

Mittels angepasst `sem_seg/gen_indoor3d_h5.py` Datei können eigene Datensätze vorverarbeitet werden. 

### sem_seg/gen_indoor3d_h5.py
Hier erfolgt die Vorverarbeitung der Daten und das speichern dieser in `h5`-Dateien. 

Es gibt eine Liste von Punktwolkendaten in npy-Format, die eingelesen werden und mit Utility Functions in Blöcke eingeteilt, normalisiert und als h5-Dateien gespeichert werden. Eine h5-Datei kann mehrere batches enthalten. Ein Batch enthält 1000 Blöcke, die jeweils 4096 Punkte mit 9 Merkmalen enthält. Ich vermute, dass die 9 Merkmale die xyz-Koordinaten, die rgb-Werte und die normalisierten xyz-Koordinaten sind. Die Label werden extra abgespeichert als uint8-Werte. Für jeden der 1000 Blöcke gibt es 4096 Labels für die 4096 Punkte pro Block.  

Hier noch einmal die Dimensionen dargestellt:
- `batch_data_dim = [1000, 4096, 9]`
- `batch_label_dim = [1000, 4096]`

Relevante Funktionen sind `insert_batch`, die die Batches in h5-Dateien speichert und `room2blocks_wrapper_normalized`, siehe nächster Abschnitt.

Falls man mehr Merkmale hat, müsste bei der Variable `data_dim` der zweite Wert angepasst werden, ist aber in meinem Fall nicht notwendig, da mein Datensatz xyz, rgb-Daten hat. Weitere Anpassungsmöglichkeiten sind `NUM_POINT` und `H5_BATCH_SIZE`. 

Die Namen der Datensätze liegen als txt-Datei vor und werden genutzt, um die Datensätze zu laden.   

### sem_seg/indoor3d_util.py
In der Datei `sem_seg/gen_indoor3d_h5.py` wird die Funktion `room2blocks_wrapper_normalized` aufgerufen. Sie selber lädt den Datensatz in ein numpy array. Interessant ist hierbei das Datenformat, in dem die Punktwolken vorliegen müssen: txt oder npy. Da meine Daten als ply-file vorliegen, muss ich diese zuerst konvertieren. Nach dem Laden wird die Funktion `room2blocks_plus_normalized` aufgerufen. Sie ist für das Aufteilen des Datensatzes in Blöcke zuständig und für das Normalisieren der xyz-Daten innerhalb der Blöcke und das Skalieren der rgb-Blöcke (letzteres global). Die XYZ-Kanäle sind im Channel 012, die skalierten RGB-Werte im Channel 345 und die normalisierten XYZ-Werte im Channel 678. Zurückgegeben werden diese Batch Daten und die Batch-Label.

Nach der `room2blocks`-Methode müssen die Daten vorher aligned sein (aligned mit der XYZ Achse).

### data_prep_util
Zum Laden/Speichern der Daten.

### Notwendige Anpassungen im Datensatz
- alignen mit den xyz-Achsen (siehe indoor3d_util.room2blocks() Methode in sem_seg) ???
- Shiften von jedem Punkt, damit der negativste Punkt im Urpsrung quasi liegt (Beispiel, wie sie das machen gibt es hier: indoor3d_util.collect_point_label)
- Speichern als npy-file der Form N x 7 (N: Anzahl der Punkte), 7 Spalten für die xyz,rgb,l-Daten (wobei l für das label steht)

## S3DIS
- Datensatz, Innenraumszene, Punktwolke, large scaled
- 6 Areas aus 3 Gebäuden
- Büro- und Bildungsgebäude wie Auditorium, Toiletten, Lobbies, Büros, Konferenzräume, Treppengehäuse, Hallen, offene Räume
- 12 semantische label (ceiling, floor, wall, beam, column, window and door, table, chair, sofa, bookcase and board), clutter class für andere Elemente
- Gebäude 1: Area 1, 3, 6
- Gebäude 2: Area 2, 4
- Gebäude 3: Area 5
- X, Y, Z, R, G, B
- es gibt eine globally aligned pointcloud