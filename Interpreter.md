*Used to parse user script to determine unit action*

## Methods
* parseLine(line)
  * Parses one line of script
  * Returns an action or error (format error)
* parseScript(script)
  * Split script into individual lines
  * Use parseAction to parse each line
  * Returns a mission
