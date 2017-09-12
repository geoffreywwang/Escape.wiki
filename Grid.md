*Represents the layout of a "level"*

## Instance Fields
  * map
    * A 2d array that represents represents the layout of a "level"
    * Use enum to represent thing in location... maybe?
    * Ex. 0 = nothing, 1 = wall, 2 = spawn, 3 = finish
  * spawnPosition
    * Represented by Vec2d
  * endPosition
    * Represented by Vec2d

## Methods
  * getMapID()
    * As walls can be represented as 0 and 1, a grid's walls can be reduced into a string of 71 bits
    * Other information can be appended to the beginning or end of the string of bits
    * Bits can then be encoded into a shorter string (using ASCII, Base64, etc.)

## Misc.
### NOTE: If board size is R * C
* Array size should be (2R+1) * (2C+1)
* MapID string should be C(R+1) + R(C+1) in length
* Ex. Board = 5 * 6, array = 11 * 13, MapID should be 71 bits long