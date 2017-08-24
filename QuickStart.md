# Quick Start
Start making a levity game.

## Get Tools

Download and install:

- LÖVE 2D game framework, version 0.10.2 https://love2d.org/
- Tiled editor, latest version https://thorbjorn.itch.io/tiled
- Text editor for Lua code, such as https://studio.zerobrane.com/
- git version control, latest version https://git-scm.com/

## Create Project

Open the Terminal or Command Prompt.

Initialize the project as a git repository.
```bash
git init mygame
cd mygame
```
Add the levity engine to the project.
```bash
git submodule add https://bitbucket.org/IoriBranford/levity.git levity
```
Add the Tiled map engine to the project.
```bash
git submodule add https://github.com/IoriBranford/Simple-Tiled-Implementation.git sti
```
Add levity's submodules.
```bash
git submodule update --init --recursive
```

## Create Map
Open Tiled. Create new map. Leave settings at default; they can be changed later. Save as `mymap.tmx` in the project directory.

In Map properties, add a new custom property. Name it "gravity" and give it "float" type. Set the value to 300.

|Name|Type|Value|
|-|-|-|
|gravity|float|300.0|

In Layers, create a new Object Layer for the static environment: ground, walls, etc.

Select the Object Layer to unlock the Object tools and view the layer properties. Give this layer two custom properties for collision.

|Name|Type|Value|
|-|-|-|
|collidable|bool|☑ (true)|
|static|bool|☑ (true)|

Add shapes into this layer to create an environment. 

In Layers, create another Object Layer for moving objects. Select this layer and add one or more shapes.

Select all the shapes and give them the collidable custom property.

|Name|Type|Value|
|-|-|-|
|collidable|bool|☑ (true)|

Save the map. Then export it into the project directory as "mymap.lua"; make sure to set the file type to "Lua files (*.lua)".

## Run Project
Open your text editor. Create a new text file and enter the following Lua code. Save as "main.lua" in the project directory.
```lua
local levity = require "levity"
levity:setNextMap("mymap.lua")
levity.drawbodies = true
```
Finally go back to the Terminal or Command Prompt and run LÖVE on the project directory.
```bash
love .
```
The game should run and you should see the objects tumbling and rolling about the environment.

## Commit Changes
Add the files you worked on (added or changed) to git's commit stage.
```bash
git add .
```
Commit the files. For the commit message, write a summary of the work being committed.
```bash
git commit -m "Created mygame project with first map."
```
(If git asks for your identity, follow its instructions. Then try to commit again.)
