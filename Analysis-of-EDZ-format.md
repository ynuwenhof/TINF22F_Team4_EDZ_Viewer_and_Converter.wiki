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

- [] EDS.Part.EPLANAuxiliaryPart.propertydefinition.xml      
- [] EDS.Part.ItemDoesNotNeedDrill.propertydefinition.xml
- [] EDS.Part.ItemDoesNotNeed3DMacro.propertydefinition.xml  
- [] MURR.7000-88601-0000000.part.xml
- [] EDS.Part.ItemDoesNotNeedCPP.propertydefinition.xml      
- [] MURR.manufacturer.xml

### Example Folder With EMA Files

