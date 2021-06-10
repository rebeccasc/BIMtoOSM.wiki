All the information about development.

## IFC to OSM translation

To transfrom IFC to OSM data we'll need to filter a lot of information by reducing object dimensions from 3D to 2D. The following basic IFC entities will be translated:

### Geometry information

Area - [`indoor=area`](https://wiki.openstreetmap.org/wiki/Tag:indoor%3Darea)
* `IfcSlab`/ `IfcSlabStandardCase`/ `IfcSlabElementedCase`
* `IfcColumn`

Wall - [`indoor=wall`](https://wiki.openstreetmap.org/wiki/Tag:indoor%3Dwall)
* `IfcWall`/ `IfcWallStandardCase`/ `IfcWallElementedCase`

Door - [`door=yes`](https://wiki.openstreetmap.org/wiki/Key:door)
* `IfcDoor`/ `IfcDoorStandardCase`

Stair - [`highway=steps`](https://wiki.openstreetmap.org/wiki/Tag:highway%3Dsteps)
 * `IfcStair`

### Material information

_Not supported right now - follows_

### More information

A more detailed translation schema can be found at [OSM wiki - Building Information Modeling](https://wiki.openstreetmap.org/wiki/Building_Information_Modeling). For translation the OSM [Simple Indoor Tagging (SIT)](https://wiki.openstreetmap.org/wiki/Simple_Indoor_Tagging) schema is used.

## Workflow - parsing data

<p align="center">
  <img width="76.5%" src="https://github.com/rebeccasc/BIMtoOSM/blob/master/docs/parser_workflow.svg">
</p>

The following steps are performed during the transformation:

### Pre-processing
1. **Optimize IFC file**: Block comments and blank lines will be removed from `.ifc` file. This step is optional and can be set by configuration

### Loading
2. **Extract IFC environment variables**: Environment variables like length, area, volume or angle units and level tags will be extracted

3. **Filter and pack data**: Filter the IFC data following the translation schema as described above (use basic IFC entities only)

### Parsing
4. **Transform to BIM objects**: Transform deserialized entities to internal BIM objects with resolved geometry information. For this step the configuration can be set to two different **solution engines**: `BODY` or `BOUNDING_BOX`. The `BODY` engine will resolve entity geometry more detailed. The `BOUNDING_BOX` engine resolves a less detailed geometry representation. The `BOUNDING_BOX` solution is default option and will be used if no other is available
5. **Transform to WCS**: Transform coordinates of geometry information to World Coordinate System if possible
6. **Transform BIM to OSM objects**: Transform internal BIM objects into OSM objects

### Post-processing
7. **Optimize OSM data**: Optimize the data complexity. Merge close nodes or overlapping areas. This step is optional and can be set by configuration




