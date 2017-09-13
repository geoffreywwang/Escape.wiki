*Superclass for all potential units*

*For the most part, this class just stores data, logic is done on a higher level*

## Instance Fields
  * name
    * Pulled from a list of names
    * Just for fun :P
  * currentPosition
    * Self explanatory (updated by methods)
  * value
    * Used for scoring
  * displacement
    * Unit Vec2d obj that represents direction (instead of storing an angle)

## Methods
  * move()
    * Update position using the displacement vector
  * turn(turnRight)
    * Replaces displacement vector with one facing the correct direction

## Subclasses (different types of units)
  * Boss
    * Direct to end to beat the world
  * Grunt
    * General unit for scouting
  * Self aware (needs name)
    * Unit that reveals information every step of the way