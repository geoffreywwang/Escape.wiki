*Represents the layout of a "level"*

* *Stores*
  * Array of "cells" (squares) represented by ints (Ex. 0 = nothing, 1 = wall, 2 = spawn, 3 = finish)
  * Spawn position represented by Vec2d
  * Finish position represented by Vec2d
* *Methods*
  * TBD

MapID
* As walls can be represented as 0 and 1, a grid's walls can be reduced into a string of 71 bits

**NOTE: If board size is R * C**
* Array size should be (2R+1) * (2C+1)
* MapID string should be C(R+1) + R(C+1) in length
* Ex. Board = 5*6, array = 11*13, MapID should be 71 bits long