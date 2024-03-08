## Changelog

| Version | Date        | Author          | Comment                                                                           |
|---------|-------------|-----------------|-----------------------------------------------------------------------------------| 
| 0.1     | 08.03.2024  | Mustafa Sahin   | Create first draft                                                                |


---

## MOD.01 SQLite

Diese Datenbankstruktur soll IDs mit den Dateipfaden verknüpfen. Die Tabelle file in der Datenbank sieht wie folgt aus:

| ID      | Path             | Expires             |
|---------|------------------|---------------------|
| 0       | "/path/to/file0" | 09.03.2024 23:03:59 |
| 1       | "/path/to/file1" | 09.03.2024 23:59:59 |

| Name    | Type     |
|---------|----------|
| ID      | INTEGER  |
| Path    | TEXT     |
| expires | DATETIME |

Die "ID" ist für die Authentifizierung im Backend essenziell und dadurch kann man die zugeordnete Datei finden und anzeigen.  
Der "Path" gibt den Pfad zur Datei an.  
"Expires" gibt den Zeitpunkt an wann die Dateien spätestens gelöscht werden sollen.  


## MOD.02 Node.JS


## MOD.03 Angular
