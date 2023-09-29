#[[TINF22F_Team4_EDZ_Viewer_and_Converter](https://github.com/FabianSig/TINF22F_Team4_EDZ_Viewer_and_Converter)](https://github.com/JoTec2002/TINF21C_AAS_Management/wiki#welcome-to-the-tinf21c_aas_management-wiki)
„EDZ“ bzw. „EDA“ sind proprietäre Dateiformate der Fa. EPLAN für ECAD-Komponentenmodelle. Viele Komponentenanbieter der Automatisierungstechnik veröffentlichen zu Ihren Produkten sogenannte EPLAN-Makros im EDZ- bzw. EDA-Format [1][2]. Im Rahmen des Projekts soll ein Angular-Frontend entwickelt werden, mit dem EDZ-Dateien geöffnet und deren Inhalte optisch ansprechend aufbereitet dargestellt werden, ähnlich wie im EPLAN-Dataportal [1]:

![](https://github.com/FabianSig/TINF22F_Team4_EDZ_Viewer_and_Converter/blob/main/wiki/Wiki.png)  


Da dieser funktional limitierte Standard im Kontext der Industrie 4.0-Initiativen zunehmend durch das AAS-Format abgelöst wird, soll im Rahmen des Projekts auch ein webbasierter Microservice entwickelt werden, der EDZ-Dateien in das AASX-Format konvertieren kann. Ein besonderes Augenmerk soll auf die Modellierung der elektrischen Schnittstellen und der internen Verdrahtung (z.B. bei Leitungen) gelegt werden. Hierzu soll insbesondere ein ECAD-Submodell nach AutomationML erzeugt und in die AASX eingebettet werden.

Folgende Teilaufgaben müssen im Wesentlichen bearbeitet werden:

	Analyse der EDZ-Package-Inhalte (insb. manufacturer.xml, part.xml, EMA-Datei)
	Entwurf eines Usability-Konzepts für die GUI
	Definition einer REST-API
	Implementierung und Test der Funktionalität
	Definieren von Übersetzungsregeln in das AAS und AML-Format
	Implementierung der Abspeicherung als AMLX-Package
	Eine ansprechende Online-Benutzerdokumentation mit mkDocs ist zu erstellen.
	Hosting der Funktionalität im Github-Projekt


[1] [EPLAN Data Portal - MURR.4000-73000-0180000](https://dataportal.eplan.com/part-details/Murrelektronik/MURR.4000-73000-0180000/id-1179345?manufacturer=MURR&page=1&data-types=logic_macro&search=MURR.7000&eplan-data-standard=v1.0) 
[2] [MSDD pass-through USB 3.0 form A, 2.0 m cable, design silver ](https://shop.murrelektronik.de/4000-73000-0180000/)
[3] [Dateiendung .EMA - File Extension .EMA (file-extension.info)](https://www.file-extension.info/de/format/ema) 
[4] [EPLAN - XML-Export / -Import: Übersicht der Funktionsdefinitionen](https://www.eplan.help/de-DE/Infoportal/Content/Plattform/2.8/EPLAN_Help.htm#htm/xmlexport_o_funcdef.htm) 
[5] [EPLAN_Data_Standard_Documentation_20211029_EN.pdf](https://ww3.cad.de/foren/ubb/upl/E/EPLAN+kurz+erklart/EPLAN_Data_Standard_Documentation_20211029_EN.pdf)