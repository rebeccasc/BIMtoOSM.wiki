Want to know more about how to use the parser?

## Supported IFC Schema
The parser currently supports the **IFC4** and **IFC2x3 TC1** schema

## API

```kotlin
/**
 * Configure the parser
 * @param config Parser configuration
 */
fun configure(config: Configuration)

/**
 * Parse BIM file placed at [filepath] to OSM data
 * @param filepath BIM file
 */
fun parse(filepath: String): OSMDataSet

/**
 * Gives information about current ParserStatus
 */
fun status(): String

/**
 * Export data to .osm file located at [filepath]
 * @param filepath to export location
 * @param data [OSMDataSet] to export
 */
fun export(filepath: String, data: OSMDataSet)
```

## Usage

### Setup

```kotlin
// Setup configuration (description see below):
// customized
val config = Configuration(
    solution = GeometrySolution.BOUNDING_BOX,
    optimizeInput_RBC = true,
    optimizeInput_RBL = true,
    optimizeOutput_DS = true,
    optimizeOutput_DSMD = 0.05
)
// or default
val defaultConfig = Configuration()

// Init parser
val parser = BIMtoOSMParser(config)

// Parse BIM file
val osmData: OSMDataSet = parser.parse("path\\to\\file.ifc")

// Export OSM data
Exporter.exportOSM("path\\to\output.osm", osmData, true)
```

#### Configuration
* **`solution`**: <br>Set to `GeometrySolution.BODY` for more detailed or to `GeometrySolution.BOUNDING_BOX` for less detailed transformation to OSM. If a solution type cannot be applied `GeometrySolution.BOUNDING_BOX` will always be the default

* **`optimizeInput_RBC`**: <br> Optimize the input by removing all block comments (RBC) from input file. Block comments might cause errors while deserializing. Set `true` or `false`. It's highly recommended to use this optimization

* **`optimizeInput_RBL`**: <br> Optimize the input by removing all blank lines(RBL) from input file. Blank lines might cause errors while deserializing. Set `true` or `false`. It's highly recommended to use this optimization

* **`optimizeOutput_DS`**: <br> Reduce the complexity of OSM output data by merging close nodes and overlapping areas. This will reduce the OSM data set size (DS). Set `true` or `false`

* **`optimizeOutput_DSMD`**: <br> Set merge distance (MD) for [optimizeOutput_DS] optimization - used only if [optimizeOutput_DS] set true. Set to distance value in meter, greater than 0.0 


Default Configuration

* `solution`: `GeometrySolution.BOUNDING_BOX`

* `optimizeInput_RBC`: `false`

* `optimizeInput_RBL`: `false`

* `optimizeOutput_DS`: `false`

* `optimizeOutput_DSMD`: -

### How to access the data

```kotlin
// Parse
val defaultConfig = Configuration()
val parser = BIMtoOSMParser(defaultConfig )
val osmData: OSMDataSet = parser.parse("path\\to\\file.ifc")

// Access data

// Example: get all nodes of data set
val nodes: ArrayList<OSMNode> = osmData.nodes

// Example: get information about OSMNode
val firstNode: OSMNode = nodes[0]
val nodeId: Long = firstNode.id
val nodeX: Double = firstNode.x  \\ longitude
val nodeY: Double = firstNode.y  \\ latitude
val nodeTags: ArrayList<OSMTag> = firstNode.tags

// Example: get information about OSMTag
val firstTag: OSMTag = nodeTags[0]
val key: String = firstTag.k
val value: String = firstTag.v

// Example: get all ways of data set
val ways: ArrayList<OSMWay> = osmData.ways

// Example: get information about OSMWay
val firstWay: OSMWay = ways[0]
val id: Long = firstWay.id
val wayPoints: ArrayList<OSMNode> = firstWay.points
val wayTags: ArrayList<OSMTag> = firstWay.tags
```

