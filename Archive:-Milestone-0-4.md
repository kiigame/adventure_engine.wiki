Note: This document is out of date; 0.4 milestone has been released. It is kept for archival purposes.

Documentation for 0.4 milestone

This version aims to support development of new, browser-based editor for KiiGame adventures.  Major aim is refactoring the code (probably into a class-based architecture) which would allow  certain parts of code to be changeable, so that the editor can use the engine as a dependency.

Some likely user stories that need to be supported:
- in particular, we want to be able to load adventure data in a different way in the editor: currently it looks for certain files from directory, but the plan is to be able to import data as a file from user
- we want to be able to load a room on its own to the editor, to start "the game" in the editor from any room, from its initial state

**High priorities include:**
- [?] providing architecture which allows the editor to introduce importing game data from the user [#115](/evktalo/kiigame/issues/115) - **needs proof of concept!**
- [x] refactoring of room data away form images.json (into a new rooms.json) [#112](/evktalo/kiigame/issues/112)

**Low priorities include (these can be pushed to a later milestone):**
- [x] refactoring sequence data away from images.json into sequences.json [#113](/evktalo/kiigame/issues/113)
- [ ] refactoring all the Lätkäzombit-specific code away from engine itself (including rewards and secrets) [#83](/evktalo/kiigame/issues/83)
- [ ] Take advantage of CI possiblities in Github [#111](/evktalo/kiigame/issues/111)
  - builds (with dependencies)
  - running unit tests
- [ ] Publish game engine as an npm package (so that the editor can declare it as a dependency with npm) [#114](/evktalo/kiigame/issues/114)
- [x] Refactor inventory items out of images.json [#119](/evktalo/kiigame/issues/119)
- [x] Refactor character animation frame definition away from images.json [#120](/evktalo/kiigame/issues/120)