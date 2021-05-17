Want to know more about how to use the parser?

## Supported IFC Schema
The parser currently supports the **IFC4** and **IFC2x3 TC1** schema

## API

```kotlin
/**
 * Configure the parser
 */
fun configure(config: Configuration)

/**
 * Parse BIM file placed at [filepath] to OSM data
 */
fun parse(filepath: String): OSMDataSet

/**
 * Gives information about current ParserStatus
 */
fun status(): String
```

## Usage
```kotlin

// Setup configuration:
// solution: Set solution engine to GeometrySolution.BOUNDING_BOX or GeometrySolution.BODY 
// optimizeInput_RBC: Remove block comments from ifc input file
// optimizeInput_RBL: Remove blank lines from ifc input file
// optimizeOutput_DS: Reduce data size of OSM output by merging overlap
// optimizeOutput_DSMD: Set merge distance for OSM output data size reduce; Used only if [optimizeOutput_DS] set true
val config = Configuration(
    solution = GeometrySolution.BOUNDING_BOX,
    optimizeInput_RBC = true,
    optimizeInput_RBL = true,
    optimizeOutput_DS = true,
    optimizeOutput_DSMD = 0.05
)
// or use default configuration
val defaultConfig = Configuration()

// Init parser
val parser = BIMtoOSMParser(config)

// Parse BIM file
OSMDataSet osmData = parser.parse("path\\to\\file.ifc")
```

