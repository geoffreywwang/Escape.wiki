This package will contain all required classes to make the "backend" work by representing all a elements of the game.

### Grid
Represents a the layout of a "level"
- *Instance Fields*
   - Array of cells (Represented using a byte code)
      - First two bits tell you where walls are
      - (Hazards)
- *Methods*

### Unit
Superclass for all potential units
- *Instance Fields*
   - Current position
   - Point Value
- *Methods*
   - Move(steps), Move()
   - Turn(turningRight)
- *Subclasses*
   - Boss
      - Direct to finish-line to win the level
   - Grunt
      - General unit for scouting
   - Self Aware (needs name)
      - Reveals information every step of the way

### Hazards (represented in a block
Potential addition to the game