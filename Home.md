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
With that done, we are on to the last step.  Open up VSC and navigate to the extensions tab.  Search for `Deno`

Click `install` on the one with a little blue check on it.  After this is installed press `Ctrl + Shift + p` and search for `Deno: Initialize Workspace Configuration`, click on it and accept everything. 

With that done, we can now start scripting
