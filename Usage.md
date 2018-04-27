This page explains how to use all the commands that are provided by the Dottifier module.

All the commands in this module also have extra information that can provided by using the `Get-Help` command.

## `Get-Dottified`

The `Get-Dottified` command takes a input text value and transforms this into a dottified text output. A list with text lines to be more specific.

### Syntax
`Get-Dottified [-text] <String> [[-size] <Int32>] [[-format] <String>] [[-font] <String>] [<CommonParameters>]`

### Text parameter

The text parameter provides the text that will be transformed. This parameter is of the type `string` and can be passed into the command using the pipeline or as a parameter. 

**Type**: `string`
<br/>**Syntax:** `Get-Dottified -Text <text>`
<br/>**Pipeline syntax:** `<text> | Get-Dottified`

#### Examples:

_**Example 1:**_
<br/>`"Test" | Get-Dottified`
<br/>OR
<br/>`Get-Dottified -Text "Test"`

Output:
```
ooooo  ooooo   ooo   ooooo
  o    o      o   o    o
  o    o      o        o
  o    ooo     ooo     o
  o    o          o    o
  o    o      o   o    o
  o    ooooo   ooo     o
```

_**Example 2:**_
<br/>`Get-Dottified -Text "Again"`

Output:
```
  o     ooo     o      o    o   o
 o o   o   o   o o     o    o   o
o   o  o      o   o    o    oo  o
o   o  o oo   o   o    o    o o o
ooooo  o   o  ooooo    o    o  oo
o   o  o   o  o   o    o    o   o
o   o   ooo   o   o    o    o   o
```

### Size parameter
The size parameter provides the amount of character/dots that will be used to draw each character. It increases the thickness of each character.

Concept of thickness:
```
(from size 1 to 2)
o → oo
    oo
```

Type: `int`
Syntax:
<br/>`Get-Dottified -Size <size>`

#### Examples:

_**Example 1:**_
<br/>`Get-Dottified -Text "Test" -Size 2`

Output:
```
oooooooooo    oooooooooo      oooooo      oooooooooo
oooooooooo    oooooooooo      oooooo      oooooooooo
    oo        oo            oo      oo        oo
    oo        oo            oo      oo        oo
    oo        oo            oo                oo
    oo        oo            oo                oo
    oo        oooooo          oooooo          oo
    oo        oooooo          oooooo          oo
    oo        oo                    oo        oo
    oo        oo                    oo        oo
    oo        oo            oo      oo        oo
    oo        oo            oo      oo        oo
    oo        oooooooooo      oooooo          oo
    oo        oooooooooo      oooooo          oo
```

_**Example 2:**_
<br/>`"Again" | Get-Dottified -Size 3`

Output:
```
      ooo               ooooooooo               ooo                  ooo            ooo         ooo
      ooo               ooooooooo               ooo                  ooo            ooo         ooo
      ooo               ooooooooo               ooo                  ooo            ooo         ooo
   ooo   ooo         ooo         ooo         ooo   ooo               ooo            ooo         ooo
   ooo   ooo         ooo         ooo         ooo   ooo               ooo            ooo         ooo
   ooo   ooo         ooo         ooo         ooo   ooo               ooo            ooo         ooo
ooo         ooo      ooo                  ooo         ooo            ooo            oooooo      ooo
ooo         ooo      ooo                  ooo         ooo            ooo            oooooo      ooo
ooo         ooo      ooo                  ooo         ooo            ooo            oooooo      ooo
ooo         ooo      ooo   oooooo         ooo         ooo            ooo            ooo   ooo   ooo
ooo         ooo      ooo   oooooo         ooo         ooo            ooo            ooo   ooo   ooo
ooo         ooo      ooo   oooooo         ooo         ooo            ooo            ooo   ooo   ooo
ooooooooooooooo      ooo         ooo      ooooooooooooooo            ooo            ooo      oooooo
ooooooooooooooo      ooo         ooo      ooooooooooooooo            ooo            ooo      oooooo
ooooooooooooooo      ooo         ooo      ooooooooooooooo            ooo            ooo      oooooo
ooo         ooo      ooo         ooo      ooo         ooo            ooo            ooo         ooo
ooo         ooo      ooo         ooo      ooo         ooo            ooo            ooo         ooo
ooo         ooo      ooo         ooo      ooo         ooo            ooo            ooo         ooo
ooo         ooo         ooooooooo         ooo         ooo            ooo            ooo         ooo
ooo         ooo         ooooooooo         ooo         ooo            ooo            ooo         ooo
ooo         ooo         ooooooooo         ooo         ooo            ooo            ooo         ooo
```

### Format parameter
The format is basically the character that will be used in the output. There are also special cases, e.g. the `:small-dots` format which uses braille character dots instead of a single character.

Type: <string>
<br/>**Syntax:** `Get-Dottified -Format <format>`

**Note:** The `:small-dots` (braille) format will not properly render in the Powershell console, you should write it to a file or something similar instead. Also make sure that the encoding supports this character, e.g. `UTF-8`.

#### Examples:

_**Example 1:**_
<br/>`Get-Dottified -Text "Test" -Format "X"`

Output:
```
XXXXX  XXXXX   XXX   XXXXX
  X    X      X   X    X
  X    X      X        X
  X    XXX     XXX     X
  X    X          X    X
  X    X      X   X    X
  X    XXXXX   XXX     X
```

_**Example 2:**_
<br/>`"Test" | Get-Dottified -Format ":solid-dots"`

Output:
```
•••••  •••••   •••   •••••
  •    •      •   •    •
  •    •      •        •
  •    •••     •••     •
  •    •          •    •
  •    •      •   •    •
  •    •••••   •••     •
```

_**Example 3:**_
<br/>`$path = "output.txt"; "Test" | Get-Dottified -Format ":small-dots" |
Set-Content -Encoding UTF8 -Path $path; Notepad $path`

This example writes the output to a file and opens it with notepad.

Output:
```
⠉⡏⠁⢸⣉⠉⢀⢎⣉⠂⠈⢹⠉⢀
⢀⠇⢀⠸⠤⠤⢀⠢⠤⠃⢀⠸⢀⢀
```

### Combined examples:

_**Example 1:**_
<br/>`$path = "output.txt"; "Test" | Get-Dottified -Format ":small-dots" -Size 4 |
Set-Content -Encoding UTF8 -Path $path; Notepad $path`

This example writes the output to a file and opens it with notepad.

Output:
```
⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⢀⢀⢀⢀⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⢀⢀⢀⢀⢀⢀⣿⣿⣿⣿⣿⣿⢀⢀⢀⢀⢀⢀⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⢀⢀⢀⢀
⢀⢀⢀⢀⣿⣿⢀⢀⢀⢀⢀⢀⢀⢀⣿⣿⢀⢀⢀⢀⢀⢀⢀⢀⢀⢀⢀⢀⣿⣿⢀⢀⢀⢀⢀⢀⣿⣿⢀⢀⢀⢀⢀⢀⢀⢀⣿⣿⢀⢀⢀⢀⢀⢀⢀⢀
⢀⢀⢀⢀⣿⣿⢀⢀⢀⢀⢀⢀⢀⢀⣿⣿⢀⢀⢀⢀⢀⢀⢀⢀⢀⢀⢀⢀⣿⣿⢀⢀⢀⢀⢀⢀⢀⢀⢀⢀⢀⢀⢀⢀⢀⢀⣿⣿⢀⢀⢀⢀⢀⢀⢀⢀
⢀⢀⢀⢀⣿⣿⢀⢀⢀⢀⢀⢀⢀⢀⣿⣿⣿⣿⣿⣿⢀⢀⢀⢀⢀⢀⢀⢀⢀⢀⣿⣿⣿⣿⣿⣿⢀⢀⢀⢀⢀⢀⢀⢀⢀⢀⣿⣿⢀⢀⢀⢀⢀⢀⢀⢀
⢀⢀⢀⢀⣿⣿⢀⢀⢀⢀⢀⢀⢀⢀⣿⣿⢀⢀⢀⢀⢀⢀⢀⢀⢀⢀⢀⢀⢀⢀⢀⢀⢀⢀⢀⢀⣿⣿⢀⢀⢀⢀⢀⢀⢀⢀⣿⣿⢀⢀⢀⢀⢀⢀⢀⢀
⢀⢀⢀⢀⣿⣿⢀⢀⢀⢀⢀⢀⢀⢀⣿⣿⢀⢀⢀⢀⢀⢀⢀⢀⢀⢀⢀⢀⣿⣿⢀⢀⢀⢀⢀⢀⣿⣿⢀⢀⢀⢀⢀⢀⢀⢀⣿⣿⢀⢀⢀⢀⢀⢀⢀⢀
⢀⢀⢀⢀⣿⣿⢀⢀⢀⢀⢀⢀⢀⢀⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⢀⢀⢀⢀⢀⢀⣿⣿⣿⣿⣿⣿⢀⢀⢀⢀⢀⢀⢀⢀⢀⢀⣿⣿⢀⢀⢀⢀⢀⢀⢀⢀
```

_**Example 2:**_
<br/>`Get-Dottified -Text "Another" -Format "X" -Size 2`

Output:
```
    XX        XX      XX      XXXXXX      XXXXXXXXXX    XX      XX    XXXXXXXXXX    XXXXXXXX
    XX        XX      XX      XXXXXX      XXXXXXXXXX    XX      XX    XXXXXXXXXX    XXXXXXXX
  XX  XX      XX      XX    XX      XX        XX        XX      XX    XX            XX      XX
  XX  XX      XX      XX    XX      XX        XX        XX      XX    XX            XX      XX
XX      XX    XXXX    XX    XX      XX        XX        XX      XX    XX            XX      XX
XX      XX    XXXX    XX    XX      XX        XX        XX      XX    XX            XX      XX
XX      XX    XX  XX  XX    XX      XX        XX        XXXXXXXXXX    XXXXXX        XXXXXXXX
XX      XX    XX  XX  XX    XX      XX        XX        XXXXXXXXXX    XXXXXX        XXXXXXXX
XXXXXXXXXX    XX    XXXX    XX      XX        XX        XX      XX    XX            XX  XX
XXXXXXXXXX    XX    XXXX    XX      XX        XX        XX      XX    XX            XX  XX
XX      XX    XX      XX    XX      XX        XX        XX      XX    XX            XX    XX
XX      XX    XX      XX    XX      XX        XX        XX      XX    XX            XX    XX
XX      XX    XX      XX      XXXXXX          XX        XX      XX    XXXXXXXXXX    XX      XX
XX      XX    XX      XX      XXXXXX          XX        XX      XX    XXXXXXXXXX    XX      XX
```

### Help
`Get-Help Get-Dottified -Detailed`
