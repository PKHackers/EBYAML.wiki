# Document 1
Document 1 contains metadata about the game the file describes.
The root node should be a simple map. The following keys are currently recognized:
- CPU: A mapping with the following keys
  - Local Vars: for architectures with multiple ways of handling The Stack, this describes how to access a routine's local variables
  - (65816 only) Default Data Bank: The default value for the DBR register
- Platform: What platform does this game run on? (SNES, GBA, etc)
- Title: A human-readable title for the game
- Country: Where this game was released
- Series: The series this game belongs to, if any
- Default Script: The script used if no Charset key is defined
- Script Tables: Describes bytestream-to-script mappings.
  - Should be a mapping. Each key represents the name of the character set, while the value will be a mapping containing a Lengths map and a Replacements(optional) map.
    - These mappings are recursive. For each byte read, simply follow the key in the current level of the mapping until it terminates to determine the length. If the byte is not defined as a key, then the "default" key will be used.