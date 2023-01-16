This is the project structure of the Super Mario Java source code
```
Project Root
 ├─ assets/assets                    - All of the textures, sounds, and other misc. game files are stored in here
 │   ├─ images                       - You can find all of the images and textures used in the game
 │   │   ├─ cutscene                 - This folder contains all the assets used for the cutscenes
 │   │   ├─ entities                 - All of the textures used for entities
 │   │   ├─ fluid                    - This folder contains the textures for the fluid, it contains the mask and the overlay
 │   │   ├─ hud                      - The icons for the in-game HUD are contained here
 │   │   ├─ icons                    - Contained here are all of the icons in the cutscene dialogs
 │   │   ├─ particles                - Particle textures are stored here
 │   │   ├─ fluid                    - This folder contains the textures for the fluid, it contains the mask and the overlay
 │   │   ├─ fluid                    - This folder contains the textures for the fluid, it contains the mask and the overlay
 │   │   ├─ themes                   - Tilesets, backgrounds and level decorations are stored in here
 │   │   │   └─ THEME_ID             - The folder name is the numeric ID of the theme
 │   │   │       ├─ background.png   - Background for the theme
 │   │   │       ├─ decor_short.png  - 1x1 decoration
 │   │   │       ├─ decor_wide.png   - 3x1 decoration
 │   │   │       ├─ decor_tall.png   - 1x3 decoration
 │   │   │       ├─ decor_normal.png - 1x2 decoration
 │   │   │       └─ tileset.png      - Tileset for the theme
 │   │   └─ logo.png                 - Logo for the game, displayed on the title screen
 │   ├─ levelbuilder                 - The level builder HTML is contained in the file. It depends on the ground tileset.
 │   ├─ levels                       - All the level data is contained here
 │   ├─ sounds                       - This folder contains all the sound data and music
 │   │   └─ music                    - This is where the music is contained, the sounds are in the parent directory
 │   ├─ credits.txt                  - This file is the text that gets shown during the credits cutscene
 │   ├─ cutscenedialog.json          - You can find all of the dialogs used for the cutscenes here
 │   ├─ font.fnt                     - All the character data is stored in here
 │   └─ texts.json                   - This is where the entirety of strings and texts are contained
 ├─ desktop                          - This is where the entire source code is contained
 │   ├─ build/libs                   - The built JAR should appear in here
 │   └─ src                          - The source code itself
 │       └─ com.smj                  - The main package
 └─ Other files                      - These are the files like Gradle build script, Gradle wrapper and files used by IntelliJ IDEA in general.
```