This page explains how to use all the commands that are provided by the Dottifier module.

All the commands in this module also have extra information provided by the `Get-Help` command.

## `Get-Dottified`

The `Get-Dottified` command takes a input text value and transforms this into a dottified text output. A list with text lines to be more specific.

### Text parameter

The text parameter provides the text that will be transformed. This parameter is of the type `string` and can be passed into the command using the pipeline or as a parameter. 

**Type**: `string`
**Pipeline:** `<text> | Get-Dottified`
<br/>**Parameter:** `Get-Dottified -Text <text>`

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
Parameter:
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

### Help
`Get-Help Get-Dottified -Detailed`
