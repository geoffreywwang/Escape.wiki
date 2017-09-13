*Represents the layout of a world*

## Instance Fields
  * map
    * A 2d array that represents represents the layout of a world
    * Use enum to represent objects in each cell... maybe?
    * Ex. 0 = nothing, 1 = roadBlock, 2 = spawn, 3 = finish
  * spawnPosition
    * Represented by Vec2d
  * endPosition
    * Represented by Vec2d

## Methods
  * getMapID()
    * As roadBlocks can be represented as 0 and 1 (exists/not), a map can be reduced into a string of bits
    * Other information can be appended to the beginning or end of the string of bits (board size, spawn, etc)
    * Bits can then be encoded into a shorter string (using ASCII, Base64, etc.) for identification/reuse

## Misc.
### NOTE: Map sizes should be odd * odd
* RoadBlocks will the located in a cell (not between cells)
* MapID string should be **???** in length