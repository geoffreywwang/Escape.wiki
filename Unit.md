*Superclass for all potential units*

* *Instance Fields*
  * Current position
  * Value (scoring system)
  * Displacement (stores a unit Vec2d obj that represents direction instead of an angle)

* *Methods*
  * Move(steps), Move()
    * Move using the displacement vector
    * If distance is provided, move distance, else move forward until unable
  * Turn(turningRight)
    * Replaces displacement vector with one facing the correct direction
* *Subclasses (different types of units)*
  * Boss
    * Direct to finish to beat the level
  * Grunt
    * General unit for scouting
  * Self aware (needs name)
    * Unit that reveals information every step of the way