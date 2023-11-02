## Changelog

| Version | Date        | Author          | Comment                                                                           |
|---------|-------------|-----------------|-----------------------------------------------------------------------------------| 
| 0.1     | 01.11.2023  | Zhouyi Xu       | Create first draft                                                                |

## Analysis

The EDZ Format, which can be opened like an ordanary .zip file, contains three parts:
 - Folder with pictures
 - Folder with XML files
 - Folder with EMA files

### Folder With Pictures

This folder contains one or more pictures of the component.

### Folder With XML Files

This folder contains several XML files that describe the properties of the given component.

### Folder With EMA Files

This folder contains several EMA files that are used by the EPLAN Viewer to show the internal parts of the component.

## Example EDZ File
The following example can be found and downloaded [here](https://shop.murrelektronik.com/7000-88601-0000000/) or in this [GitHub repository](https://github.com/FabianSig/TINF22F_Team4_EDZ_Viewer_and_Converter/tree/main/example_edz_file/MURR.7000-88601-0000000/items).


### Example Folder With Pictures
In this example the folder only contains one picture.

![Picture of Component](https://github.com/FabianSig/TINF22F_Team4_EDZ_Viewer_and_Converter/blob/main/example_edz_file/MURR.7000-88601-0000000/items/picture/MURR/Connection-Technology/T-coupler/Signal/7000_88601_0000000.png)

### Example Folder With XML Files

In this example the folder contains the following six XML files:

- EDS.Part.EPLANAuxiliaryPart.propertydefinition.xml      
- EDS.Part.ItemDoesNotNeedDrill.propertydefinition.xml
- EDS.Part.ItemDoesNotNeed3DMacro.propertydefinition.xml  
- MURR.7000-88601-0000000.part.xml
- EDS.Part.ItemDoesNotNeedCPP.propertydefinition.xml      
- MURR.manufacturer.xml

The EDS.Part.EPLANAuxiliaryPart.propertydefinition.xml contains e. g. the following data:

```
<?xml version="1.0" encoding="utf-8" ?>
<partsmanagement count="1" length-unit="mm" weight-unit="kg" type="EPLAN.PartsManagement" build="137.1" database="S:\EPLAN_P8\Artikel\MURR\2023030802.mdb">
 <propertydefinition identname="EDS.Part.EPLANAuxiliaryPart" category="14" datatype="1" P_DMUSERPROPDEFTABLEENTRY_DESCRIPTION="en_US@Specifies that the part does not exist in the manufacturer catalog. Therefore, it has a dummy part number in the EPLAN parts database, which is created for the sake of the 3D mounting layout functionality in EPLAN Pro Panel.;de_DE@Gibt an, dass der Artikel nicht im Herstellerkatalog gelistet ist. Aus diesem Grund besitzt er in der EPLAN-Artikeldatenbank eine Dummy-Artikelnummer, die für die Funktionalität des 3D-Montageaufbaus in EPLAN Pro Panel erstellt wird.;" P_DMUSERPROPDEFTABLEENTRY_DISPLAYNAME="en_US@EPLAN auxiliary part with a dummy part number;de_DE@EPLAN-Hilfsartikel mit einer Dummy-Artikelnummer;" lastchange="VSC / 14.03.2023 15:19:40" proptype="1003" propuser="117" translateflag="0" unused="0"/>
</partsmanagement>

```



### Example Folder With EMA Files

