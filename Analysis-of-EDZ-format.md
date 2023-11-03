## Changelog

| Version | Date        | Author          | Comment                                                                           |
|---------|-------------|-----------------|-----------------------------------------------------------------------------------| 
| 0.1     | 01.11.2023  | Zhouyi Xu       | Create first draft                                                                |
| 1.0     | 02.11.2023  | Fabian Sigmund  | Add Analysis                                                                      |
| 1.1     | 02.11.2023  | Fabian Sigmund  | Example EDZ                                                                       |

---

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

```xml
<?xml version="1.0" encoding="utf-8" ?>
<partsmanagement count="1" length-unit="mm" weight-unit="kg" type="EPLAN.PartsManagement" build="137.1" database="S:\EPLAN_P8\Artikel\MURR\2023030802.mdb">
 <propertydefinition identname="EDS.Part.EPLANAuxiliaryPart" category="14" datatype="1" P_DMUSERPROPDEFTABLEENTRY_DESCRIPTION="en_US@Specifies that the part does not exist in the manufacturer catalog. Therefore, it has a dummy part number in the EPLAN parts database, which is created for the sake of the 3D mounting layout functionality in EPLAN Pro Panel.;de_DE@Gibt an, dass der Artikel nicht im Herstellerkatalog gelistet ist. Aus diesem Grund besitzt er in der EPLAN-Artikeldatenbank eine Dummy-Artikelnummer, die für die Funktionalität des 3D-Montageaufbaus in EPLAN Pro Panel erstellt wird.;" P_DMUSERPROPDEFTABLEENTRY_DISPLAYNAME="en_US@EPLAN auxiliary part with a dummy part number;de_DE@EPLAN-Hilfsartikel mit einer Dummy-Artikelnummer;" lastchange="VSC / 14.03.2023 15:19:40" proptype="1003" propuser="117" translateflag="0" unused="0"/>
</partsmanagement>
```



### Example Folder With EMA Files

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

