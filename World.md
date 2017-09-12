*Executes the game*

## Instance fields
* island
  * Map that indicates features in the island
  * NOTE: Reference this map before any units are moved
* missionArchive
  * List of previous missions
  * Generate score from this
  * Generate a final results screen with all missions overlapping

## Methods
* runMission(mission)
  * Runs the target mission using unit provided
  * Stores mission in missionArchive
  * Returns information of the identified features (arrayList)