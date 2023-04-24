# KeyMapper
Welcome to KeyMapper!  This is a [Deno](https://deno.land) [TS](https://www.typescriptlang.org) library meant for making beat saber modcharting easier!
Keymapper offers 2 different syntaxes for all of its classes:
#### **The Builders**
```ts
new noteBuilder(0)
.animateDissolve([
   [0, 0], [1, 0.3]
])
.scale([3, 3, 3])
.animateColor([
   [0, 0, 0, 0], [1, 0, 1, 1]
])
.push()
```
#### **The Base Classes**
```ts
new Note({
   time: 0,
   animateDissolve: [
      [0, 0], [1, 0.3]
   ],
   scale: [3, 3, 3],
   animateColor: [
      [0, 0, 0, 0], [1, 0, 1, 1]
   ]
}).push()
```
You can choose either you want, both will do the same thing in the end! With that, lets get into the docs
________
# Documentation
## Installation
To begin, you will need to have [Deno](https://deno.land) installed, this can be installed with a simple terminal command

**Windows:**
```powershell
irm https://deno.land/install.ps1 | iex
```
**MacOS and Linux**
```powershell
curl -fsSL https://deno.land/x/install/install.sh | sh
```
_____
### Extension
With that done, we are on to the last step.  Open up VSC and navigate to the extensions tab.  Search for `Deno`

Click `install` on the one with a little blue check on it.  After this is installed press `Ctrl + Shift + p` and search for `Deno: Initialize Workspace Configuration`, click on it and accept everything. 

With that done, we can now start scripting
_____
## Start Scripting
We can begin scripting by creating an empty `script.ts` file.  In it we will write the code for our map, you will first need to import KeyMapper from deno.  There are 2 ways of doing this
```ts
//import everything (not recommended as you will have to prefix everything with 'km.' )
import * as km from 'https://deno.land/x/keymapper/src/main.ts'

//import each class or function you need specifically
import {  } from 'https://deno.land/x/keymapper/src/main.ts'
```
for this guide, we will use the 2nd import option

You can add to the imports list like this
```ts
import { Map, noteBuilder, modelBuilder, adjustFog } from 'https://deno.land/x/keymapper/src/main.ts'
```
___
## Map Class
In order to begin mapping, we will need the `Map` class imported, you can initialize a map like this
```ts
const map = new Map("ExpertPlusLawless", "ExpertPlusStandard") //use without '.dat' file extension
```
note that the 1st string will be your input file (where you should do mapping) and the 2nd will be your output (where all of the effects will show up)

Now, create a few empty lines, and at the bottom of your script add
```ts
map.save()
```
this will make sure that all of the changes are written to in your difficulty
### Map Config
In order to apply changes to your map's info (such as song name, difficulty settings, color overrides, etc.) you can use the `config()` method
```ts
map.config()
```
In order to add to your map's config you can open this up with a set of curly braces (`{ }`) and add parameters
```ts
map.config({
   colorLeft: [0, 1, 1], //sets the left envColor
   colorRight: [1, 0, 1], //sets the right envColor
   formatJsonFile: true, //formats the output json file to make more readable
   requirements: [
      "Noodle Extensions", "Chroma"
   ]
}) 
```
#### Map Config Parameters
| Parameter         | type          | Description                                                                                                       |
|-------------------|---------------|-------------------------------------------------------------------------------------------------------------------|
| `formatJsonFile`  | `boolean`     | format the output Json file to make it much more readable, note - turn this off to reduce file size **immensely** |
| `requirements`    | `string[]`    | set the map's mod requirements                                                                                    |
| `suggestions`     | `string[]`    | set the map's mod suggestions                                                                                     |
| `mirrorQuality`   | `1 \| 2 \| 3` | set the map's mirror quality (low: 1, medium: 2, high: 3)                                                         |
| `colorLeft`       | `Vec3`        | set the map's left color override                                                                                 |
| `colorRight`      | `Vec3`        | set the map's right color override                                                                                |
| `reduceDebris`    | `boolean`     | force the player option to reduce debris                                                                          |
| `noHud`           | `boolean`     | force the player option for no hud                                                                                |
| `hideSpawnEffect` | `boolean`     | force the player option to hide notes' spawn effects                                                              |
| `mapName`         | `string`      | set the map's name                                                                                                |
| `mapSubName`      | `string`      | set the map's sub-name                                                                                            |

With our map initialized, we can now start creating!  The rest of the docs are here as a reference for you to find classes and learn about them as well as how to use them!
___
# Builders
The 'builder' classes are all of the classes which use multiple methods to construct their object
## Note Builder
```ts
new noteBuilder(0) //1st arg is time
.position([0, 10]) //sets modded [x, y] position
.color([10, 0, 10, 0.1]) //sets chroma color
.animateDefinitePosition([ //sets animated definite postion
   [0, 10, 0, 0], [0, -0.1, 0, 0.3, "easeOutBounce"], [0, 5, 0, 1]
])
.animateScale([ //sets scale animation
   [1, 1, 1, 0], [1, 1, 1, 0.3], [5, 5, 5, 1]
])
.push(); //push the note to the difficulty
```

## Wall Builder
```ts
new wallBuilder(0, 10) //time, duration
.color([0, 1, 1, 3]) //set the chroma color
.track("WallTrack") //set the track value
.animateDissolve([ //animate the wall's dissolve animation
   [0, 0], [0.5, 0.2], [1, 0.6, "easeStep"]
])
.animateScale([ //animate the wall's scale
   [0.01, 10, 100, 0], [1, 1, 1, 1, "easeOutBounce"]
])
.push();
```
## Bomb Builer
```ts
new bombBuilder(16) //time
.scale([10, 0.01, 10])
.rotation([ //set the static rotation
   [r(0, 180), r(0, 90), r(0, 180)] //'r()' is Keymappers random function
])
.animateDefinitePosition([
   [r(-50, 50), r(-50, 100), r(-10, 100), 0], [r(-50, 50), r(-50, 100), r(-10, 100), 1, "easeOutBack"]
])
.push();
```
___
## Utility Functions
| Alias             | Functionality                                                                  | Example                                                   |
|-------------------|--------------------------------------------------------------------------------|-----------------------------------------------------------|
| `r()`             | Generates a random number between 2 points                                     | `r(-10, 10)`                                              |
| `exportZip()`     | Export a zip of your map with selected difficulties to include in the zip      | `exportZip(["ExpertPlusStandard", "ExpertPlusLawless"])`  |
| `rgb()`           | Returns a beat saber compatible color based on 0-255 rgb color values          | `rgb(255, 0, 110)`                                        |
| `adjustFog()`     | Animate fog between 2 time points (time, duration)                             | `adjustFog(0, 10, x => { x.animateAttenuation([0]) })`    |
| `notesBetween()`  | Apply data to notes between 2 time points (time, timeEnd)                      | `notesBetween(0, 20, n => { n.track('track') })`          |
| `bombsBetween()`  | Apply data to bombs between 2 time points (time, timeEnd)                      | `bombsBetween(10, 15, b => { b.color([0, 10, 10, 1]) })`  |
| `chainsBetween()` | Apply data to chains between 2 time points (time, timeEnd)                     | `chainsBetween(100, 120, c => { c.track('chainTrack') })` |
| `arcsBetween()`   | Apply data to arcs between 2 time points (time, timeEnd)                       | `arcsBetween(0, 13, a => { a.color([1, 1, 0, 2]) })`      |
| `wallsBetween()`  | Apply data to walls between 2 time points (time, timeEnd)                      | `wallsBetween(12, 18, w => { w.track('IDKTRACK') })`      |
| `allBetween()`    | Apply data to **Notes, Chains and Arcs** between 2 time points (time, timeEnd) | `allBetween(0, 18, x => { x.njs(15) })                    |
___
## MapKey
KeyMapper has [MapKey]() built in, meaning you have access to many utility classes, in both syntaxes!
### Builders
#### Despawner
```ts
new Despawner('Contains', [
   "Waterfall",
   "Sun"
]).push()
```
`Despawner` will take an optional lookup method (defaults to "Contains") as well as an optional array of IDs (defaults to ["Environment"]) and move them to `position: [-9999, -9999, -9999]`, meaning that the objects you despawn will still be usable in your map if you duplicate them.
##### Methods
| Alias                | Params                    | Functionality                                                     | Example                                               |
|----------------------|---------------------------|-------------------------------------------------------------------|-------------------------------------------------------|
| `.hardDespawn()`     | `ids: string[]`           | Set all selected environment IDs to `active: false`               | `.hardDespawn(["Sun"])`                               |
| `.resore()`          | `ids: string[]`           | Restore all selected from being despawned (`position: [0, 0, 0]`) | `.restore(["Waterfall"])`                             |
| `.advancedDespawn()` | `ids: [string, lookup][]` | Despawn all selected using an individual id and lookup method     | ```.advancedDespawn([    ["Waterfall$", "Regex"] ])``` |
| `.push()`            | `void`                    | Push all despawned environment peices to the difficulty file      | `.push()`                                             |