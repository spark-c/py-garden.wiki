
# Py-Garden Overview

The project is organized into three main parts:
1. The parent directory [`py-garden/`](#py-garden), which contains the files required for basic config and starting the app;
2. The [`data/`](#data) directory, which contains the bulk of the code for the project;
3. The [`resources/`](#resources) directory, which contains the sprites, sounds, etc. for the project.

## <a name='py-garden'>py-garden/</a>
### config.py
>>> *This module is likely to be replaced with a better solution*

Defines a Config object with basic parameters such as screen resolution and FPS. The game is written with the expectation of a locked framerate, and altering this value will slightly alter its behavior.

This object will be passed to a [Client](#Client.py) object, which will handle initializing pygame objects and resources.

### run.py
This script imports [`main.py`](#Main.py), which creates our config and client objects, as well as defining the [`main() (TODO)`]() game loop. It then runs `main()`.

### Misc
Personally, I have created a couple of little batch files to help with the venv. Normally, to start the venv, you'd use `venv\Scripts\activate.bat` from the command line (and `...\deactivate.bat` to exit). For ease, you may like to create:

act.bat
```
# Contents of act.bat
venv\Scripts\activate.bat
```
and deact.bat
```
# Contents of deact.bat
venv\Scripts\deactivate.bat
```
so that you can manage the venv from the CLI with just a few keystrokes.

## <a name='data'>data/</a>
### Client.py
This is a way to abstract some of pygame's required setup out of `main.py`, and to help prevent confusing imports. All tidy in one object!

For example, the main pygame display is accessed via `client.screen`, and the game clock handling fps is accessed via `client.clock`. Much of the data from config.py is passed into here.

### StateManager.py
The State Manager first initializes a handful of pygame.sprite.Group()s upon being imported, which are used to keep track of which sprites/objects are in which state. Then, there are some functions that help deal with moving the sprites in and out of these groups.

### main.py
Here, upon being imported by [run.py TODO](), main.py retrieves our config object and instantiates the game Client object. Sprite objects (Animals, etc) are imported. And then the main() function is defined.

>### objects
Each subdir of objects/ contains code for the different types of Animals, Flora, Items, UI, and Environment (e.g. Ground() for walking on). This usually consists of a Class file and perhaps a config file in JSON format.

## <a name='resources'>resources/</a>
As mentioned above, this directory tree contains sprites and sounds for the various game objects.

