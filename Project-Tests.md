## Changelog

| Version | Date        | Author          | Comment                                                                           |
|---------|-------------|-----------------|-----------------------------------------------------------------------------------| 
| 0.1     | 08.03.2024  | Zhouyi Xu       | Create first draft                                                                |
| 0.2     | 08.03.2024  | Mustafa Sahin   | Add test cases with results                                                       |


# Dokumentation der Testfälle

## Einleitung
Diese Dokumentation beschreibt die durchgeführten Testfälle für das Projekt, welches die Implementierung eines Viewers für EDZ-Dateien und deren Konvertierung in AASX-Dateien umfasst. Es wurden vier Testfälle entworfen und erfolgreich durchgeführt.

## Testfälle

### Testfall 1: Hochladen von EDZ-Dateien

**Ziel**: Testen des Hochladens von acht korrekten EDZ-Dateien über das Frontend.

**Prozedur**:
1. Manuelles Hochladen von acht verschiedenen EDZ-Dateien über das Frontend.
2. Überprüfung der Rückmeldung vom Backend.

**Erwartetes Ergebnis**:
- Für jede hochgeladene Datei sendet das Backend eine Bestätigung `completed`.
- Alle Dateien werden erfolgreich ohne Fehler hochgeladen.

**Ergebnis**:
- Bestätigt, dass alle acht EDZ-Dateien erfolgreich hochgeladen und vom Backend als `completed` markiert wurden.

### Testfall 2: Anzeige im Viewer

**Ziel**: Überprüfung der korrekten Darstellung der EDZ-Dateien im Viewer.

**Prozedur**:
1. Öffnen des Viewers im Frontend.
2. Manuelle Überprüfung der Attribute der EDZ-Dateien, basierend auf den XML-Teilen der Dateien.

**Erwartetes Ergebnis**:
- Der Viewer zeigt alle Dateien korrekt an.
- Die Attribute stimmen mit denen in den EDZ XML-Parts überein.

**Ergebnis**:
- Bestätigt, dass der Viewer alle acht Dateien richtig anzeigt und die Attribute korrekt dargestellt werden.

### Testfall 3: Konvertierung in AASX und Anzeige in AASX-Explorer

**Ziel**: Testen der Konvertierung von EDZ-Dateien in AASX-Dateien und deren korrekte Anzeige im AASX-Explorer.

**Prozedur**:
1. Konvertierung der acht EDZ-Dateien in AASX-Dateien.
2. Öffnen und Überprüfen der AASX-Dateien im AASX-Explorer.

**Erwartetes Ergebnis**:
- Die Konvertierung wird erfolgreich abgeschlossen, und jede Datei wird als `completed` markiert.
- Die AASX-Dateien werden im AASX-Explorer korrekt angezeigt, ohne Fehlermeldungen und mit den richtigen Properties und Submodulen.

**Ergebnis**:
- Bestätigt, dass alle acht konvertierten AASX-Dateien im AASX-Explorer richtig angezeigt werden.

### Testfall 4: Erkennung fehlerhafter EDZ-Dateien

**Ziel**: Überprüfen der Fehlererkennung durch das Backend bei der Übermittlung einer fehlerhaften EDZ-Datei.

**Prozedur**:
1. Hochladen einer fehlerhaften EDZ-Datei über das Frontend.
2. Überprüfung der Rückmeldung vom Backend.

**Erwartetes Ergebnis**:
- Das Backend erkennt die fehlerhafte Datei und gibt eine Fehlermeldung `failed` zurück.

**Ergebnis**:
- Bestätigt, dass das Backend die fehlerhafte EDZ-Datei korrekt erkannt und als `failed` markiert hat.
