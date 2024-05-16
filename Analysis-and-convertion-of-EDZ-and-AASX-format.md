## Changelog

| Version | Date        | Author          | Comment                                                                           |
|---------|-------------|-----------------|-----------------------------------------------------------------------------------| 
| 0.1     | 01.11.2023  | Mustafa Sahin   | Create first draft                                                                |
| 1.0     | 02.11.2023  | Mustafa Sahin   | Add Analysis                                                                      |
| 1.1     | 02.11.2023  | Mustafa Sahin   | Add Example EDZ                                                                   |
| 1.2     | 08.03.2024  | Mustafa Sahin   | Update Example EMA                                                                |
| 1.3     | 16.05.2024  | Mustafa Sahin   | Add draft for AASX                                                                |
| 1.4     | 16.05.2024  | Mustafa Sahin   | Add Analysis for AASX                                                             |
| 1.5     | 16.05.2024  | Mustafa Sahin   | Add Conversion explanation                                                        |

---
## 1. Analysis

### 1.1 EDZ

The EDZ Format, which can be opened like an ordanary .zip file, contains three parts:
 - Folder with pictures
 - Folder with XML files
 - Folder with EMA files

#### Folder With Pictures

This folder contains one or more pictures of the component.

#### Folder With XML Files

This folder contains several XML files that describe the properties of the given component.

#### Folder With EMA Files

This folder contains several EMA files that are used by the EPLAN Viewer to show the internal parts of the component.

### 1.2 AASX

#### Example Folder With Pictures

The AASX data format consists of the following composition:

Example Folder With Pictures ![image](https://github.com/ynuwenhof/TINF22F_Team4_EDZ_Viewer_and_Converter/assets/110818882/2e60c20a-12c2-4509-8701-8960f014049e)

The file contains several images/documents, XML, and RELS files that visualize and describe the AASX file and its parts.

##### Images/Documents

The images visualize the individual parts of the AAS file component. The documents display technical data sheets. The images and documents are all located in the AASX folder, some of which are under aasx/Nameplate; these images are markings or certificates for the item.

##### RELS

The RELS files contain the individual paths to the files in the parent folders with their path, type, and an ID. These are located in each folder under the folder named rels with .rels extension.

##### XML

The XML file is located in the remaining folder of the AASX folder. It contains properties and submodules that detail the ordered properties of the parts. Understanding this is important for the function of the converter.


## 2. Example

### 2.1 EDZ

The following example can be found and downloaded [here](https://shop.murrelektronik.com/7000-88601-0000000/) or in this [GitHub repository](https://github.com/FabianSig/TINF22F_Team4_EDZ_Viewer_and_Converter/tree/main/example_edz_file/MURR.7000-88601-0000000/items).


#### Example Folder With Pictures
In this example the folder only contains one picture.

![Picture of Component](https://github.com/FabianSig/TINF22F_Team4_EDZ_Viewer_and_Converter/blob/main/example_edz_file/MURR.7000-88601-0000000/items/picture/MURR/Connection-Technology/T-coupler/Signal/7000_88601_0000000.png)

#### Example Folder With XML Files

In this example the folder contains the following six XML files:

- EDS.Part.EPLANAuxiliaryPart.propertydefinition.xml      
- EDS.Part.ItemDoesNotNeedDrill.propertydefinition.xml
- EDS.Part.ItemDoesNotNeed3DMacro.propertydefinition.xml  
- MURR.7000-88601-0000000.part.xml
- EDS.Part.ItemDoesNotNeedCPP.propertydefinition.xml      
- MURR.manufacturer.xml

The EDS.Part.EPLANAuxiliaryPart.propertydefinition.xml contains e. g. the following data:

```xml
<?xml version="1.0" encoding="utf-8" ?>
<partsmanagement count="1" length-unit="mm" weight-unit="kg" type="EPLAN.PartsManagement" build="137.1" database="S:\EPLAN_P8\Artikel\MURR\2023030802.mdb">
 <propertydefinition identname="EDS.Part.EPLANAuxiliaryPart" category="14" datatype="1" P_DMUSERPROPDEFTABLEENTRY_DESCRIPTION="en_US@Specifies that the part does not exist in the manufacturer catalog. Therefore, it has a dummy part number in the EPLAN parts database, which is created for the sake of the 3D mounting layout functionality in EPLAN Pro Panel.;de_DE@Gibt an, dass der Artikel nicht im Herstellerkatalog gelistet ist. Aus diesem Grund besitzt er in der EPLAN-Artikeldatenbank eine Dummy-Artikelnummer, die für die Funktionalität des 3D-Montageaufbaus in EPLAN Pro Panel erstellt wird.;" P_DMUSERPROPDEFTABLEENTRY_DISPLAYNAME="en_US@EPLAN auxiliary part with a dummy part number;de_DE@EPLAN-Hilfsartikel mit einer Dummy-Artikelnummer;" lastchange="VSC / 14.03.2023 15:19:40" proptype="1003" propuser="117" translateflag="0" unused="0"/>
</partsmanagement>
```



#### Example Folder With EMA Files

In this example the folder contains the following two EMA files:

- 1.898.134 7000-88601-0000000.ema
- 4.359.813 7000-88601-0000000_3D.ema

The 1.898.134 7000-88601-0000000.ema contains e. g. the following data:

```xml
<?xml version="1.0" encoding="utf-8" ?>
<EplanPxfRoot Name="7000-88601-0000000" Type="WindowMacro" Version="2.9.15069" PxfVersion="1.23" SchemaVersion="1.7.15069" Source="" SourceProject="S:\EPLAN_P8\Projekte\MURR\2023030802-Murr-Makros.elk" Description="" ConfigurationFlags="8193" NumMainObjects="3" NumProjectSteps="3" NumMDSteps="0" Custompagescaleused="true" StreamSchema="EBitmap, ,2,1,2;EPosition3D, ,0,3,2;ERay3D, ,0,4,2;EStreamableVector, ,0,5,2;BaseTextLine@W3D, ,2,22,2;Box3d@W3D, ,0,23,2;DMNCDataSet, ,1,25,2;DMNCDataSetVector, ,1,26,2;Linetype@W3D, ,0,28,2;Color@W3D, ,0,29,2;Material@W3D, ,3,30,2;Mesh3d@W3D, ,8,32,2;Mesh3dX@W3D, ,2,33,2;MeshBox@W3D, ,5,34,2;MeshEdge3d@W3D, ,0,35,2;MeshFace3d@W3D, ,2,36,2;MeshPoint3d@W3D, ,1,37,2;MeshPolygon3d@W3D, ,1,38,2;MeshSimpleTextureTriangle3d@W3D, ,2,39,2;MeshSimpleTriangle3d@W3D, ,1,40,2;MeshText3dX@W3D, ,0,41,2;MeshTriangle3d@W3D, ,2,42,2;MeshTriangleFace3d@W3D, ,0,43,2;MeshTriangleFaceEdge3D@W3D, ,0,44,2;CTexture@W3D,W3dBaseGeometry,0,80,2;MeshMate@W3D,W3dMeshModeller,7,81,2;MeshMateFace@W3D,W3dMeshModeller,1,82,2;MeshMateGrid@W3D,W3dMeshModeller,8,83,2;MeshMateGridLine@W3D,W3dMeshModeller,1,84,2;MeshMateLine@W3D,W3dMeshModeller,1,85,2">
 <EplPxfDir>
  <EplPxfDirEntry MacroFuncType="1" VariantId="0"/>
  <EplPxfDirEntry MacroFuncType="1" VariantId="1"/>
  <EplPxfDirEntry MacroFuncType="6" VariantId="0"/>
 </EplPxfDir>
 <MacroVariant MacroFuncType="1" VariantId="0" ReferencePoint="36/256/0" Version="2.9.15069" PxfVersion="1.23" SchemaVersion="1.7.15069" Source="" SourceProject="S:\EPLAN_P8\Projekte\MURR\2023030802-Murr-Makros.elk" Description="" ConfigurationFlags="0" DocumentType="1" SelectionArea="20/260/112/208" Customgost="0">
  <ESymLib Name="SPECIAL" ID="0"/>
  <ESymLib Name="IEC_symbol" ID="1"/>
  <ESymLib Name="IEC_single_symbol" ID="2"/>
  <ESymLib Name="GRAPHICS" ID="3"/>
  <ESymLib/>
  <O76 Build="15069" A1="76/126980" A3="0" A13="0" A14="0" A1422="1" A1423="1" A1424="Sichtbare Kanten(DIN)" A1425="??_??@DXF- / DWG-Import;" A1426="1000" A1427="0" A1428="-5" A1429="0.5" A1430="-0" A1433="0" A1434="0" A1435="0">
  <S54x1432 A961="2" A962="0" A963="0" A964="0" A965="0" A966="7" A967="0" A968="0" A969="0" A4000="100" A4001="0" A4013="0"/>
  </O76>
  <O76 Build="15069" A1="76/126981" A3="0" A13="0" A14="0" A1422="1" A1423="1" A1424="Sichtbare tangentiale Kanten(DIN)" A1425="??_??@DXF- / DWG-Import;" A1426="1001" A1427="0" A1428="-5" A1429="0.5" A1430="-0" A1433="0" A1434="0" A1435="0">
  <S54x1432 A961="2" A962="0" A963="0" A964="0" A965="0" A966="7" A967="0" A968="0" A969="0" A4000="100" A4001="0" A4013="0"/>
  </O76>

[...]
```
The EMA file mainly contains two types of elements at the top level: EplPxfDir and MacroVariant, with one EplPxfDir element and three MacroVariant elements. These elements indicate a structure typical of EPLAN PXF files, where various parts of a project or macros are organized. The MacroVariant elements could represent different variants or configurations of a macro, which is often used in EPLAN to define different versions or options of an electrical circuit diagram.

In the examined MacroVariant element of the EMA file, there are several interesting elements that could be relevant for representing a circuit diagram:
ESymLib elements (5 pieces): These elements could represent symbol libraries used in this macro. They contain attributes such as Name and ID, which could indicate specific symbols or component types.
O76, O14, O6, O4 elements: These elements appear to represent specific objects or components within the circuit diagram, with their quantity and attributes varying:
O76 (39 pieces): These elements contain a variety of attributes (e.g., A1, A3, A13 to A1435) that could describe specific properties or configurations of the components.
O14 (1 piece), O6 (5 pieces), O4 (1 piece): These elements also contain different attributes that could be relevant for the configuration or behavior of the respective component.
To graphically represent these elements in a circuit diagram, you would need to:
Identify the symbol libraries (ESymLib) and understand which symbols represent which components.
Analyze the objects (O76, O14, O6, O4) and translate their attributes into visual representations. The attributes could represent positions, connections, types, or other specific properties of electrical components.
Create a mapping between the attributes (e.g., positions, types) and the graphical representation of the components (e.g., symbols, connection lines).

The example of an O76 element shows a series of attributes and their values that contain specific information about a component within the circuit diagram. Here are some of the attributes and possible interpretations:
Build: The version number, specified here as '15069'.
A1: A unique identifier or reference for the object, in this case '76/126980'.
A3, A13, A14, A1433, A1434, A1435: These attributes appear to represent states or configuration parameters, all set to '0', possibly indicating default values or inactive states.
A1422, A1423: Values that are activated ('1') could indicate specific modes or functions that are enabled for this object.
A1424: Describes the representation, specified here as 'Visible edges (DIN)', indicating a specific representation or standard.
A1425: Contains a reference to 'DXF/DWG import', suggesting that this object may have been imported from a CAD file.
A1426 - A1430: These values could represent dimensions, scales, or positions, with values such as '1000', '0', '-5', '0.5', and '-0'.
This information provides insight into how each component is represented and what properties it has.

Through the deeper analysis and inspection of the EMA file, it was found that the information contained within is constructed in a way that makes it not easily interpretable, posing challenges in understanding its meaning. Despite research on the internet, no relevant information could be found. ChatGPT was also consulted as a tool for analysis, but it could not provide further insight to enable the graphical representation of the circuit diagrams.

As the conclusion we will concentrate on the information contained in the XML files of the EDZ folder.

## 3. Conversion EDZ to AASX

### Conversion Table

No specific conversion table was required, as all XML files from the EDZ were converted in the following manner:
Individual files were imported as `Submodels`. (XML File Name -> Submodel Name)
The XML files were processed recursively:
Each XML element was loaded as a `submodelCollection` (e.g., `<xyz ....>...</xyz>` -> `submodelCollection` named xyz).
Attributes of each element were loaded as `properties` into the `submodelCollection` (e.g., `<xyz attribute1="a1" ...>...</xyz>` -> property named attribute1 with value a1).

This process is recursively applied through all child elements until all individual XML files are processed.

Each `Submodel` must have an ID, which is referenced higher up in the XML file under `SubmodelRefs`. The ID is selectable and must match in both the references and `Submodels`.

This entire structure is then loaded into an empty template XML file that initially contains no submodels.

You can find the template XML file [here](https://github.com/ynuwenhof/TINF22F_Team4_EDZ_Viewer_and_Converter/blob/main/assets/template.aasx).