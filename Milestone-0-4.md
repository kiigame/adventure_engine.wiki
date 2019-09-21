Documentation for 0.4 milestone

This version aims to support development of new, browser-based editor for KiiGame adventures.  Major aim is refactoring the code (probably into a class-based architecture) which would allow  certain parts of code to be changeable, so that the editor can use the engine as a dependency.

Some likely user stories that need to be supported:
- in particular, we want to be able to load adventure data in a different way in the editor: currently it looks for certain files from directory, but the plan is to be able to import data as a file from user
- we want to be able to load a room on its own to the editor, to start "the game" in the editor from any room, from its initial state

High priorities include:
- providing architecture which allows the editor to introduce importing game data from the user
- refactoring of room data away form images.json (into a new rooms.json)

Low priorities include:
- refactoring sequence data away from images.json into sequences.json
- refactoring all the Lätkäzombit-specific code away from engine itself (including rewards and secrets)
- Take advantage of CI possiblities in Github:
  - builds (with dependencies)
  - running unit tests
- Publish game engine as an npm package (so that the editor can declare it as a dependency with npm)