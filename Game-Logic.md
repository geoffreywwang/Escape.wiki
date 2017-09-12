This package will contain all required classes to make the "backend" work by representing all a elements of the game.

**Grid (object)**
- *Instance Fields*
   - Array of cells (Represented using a byte code)
      - First two bits tell you where walls are
      - (Hazards)
- *Methods*

**Unit (object)**
- *Instance Fields*
   - Current position
   - Spawn Position
   - Point Value
- *Methods*
   - Move
- *Subclasses*
   - Boss
      - Direct to finish to win the level
   - Grunt
      - General unit for scouting
   - Self Aware (needs name)
      - Reveals information every step of the way