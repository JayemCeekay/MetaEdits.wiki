# Welcome to the MetaEdits wiki!
***

## Versions:

Spigot 1.16.5 -- Requires FastAsyncWorldEdit-1.16.5 version 637 or greater. 

***

# Currently Available Tools:

### Airosion:<br>

**Command Syntax**: `//airosion [Fill] [Particle Count] [Radius] [Lifetime] [Intensity Threshold Multiplier] [Recursion Count]`<br>

**Example**: `//airosion air 20 2 100 1.0 5`<br>

**Permission**: `metaedits.airosion`<br>

**Aliases**: `//wind`<br>

**Description**:<br>
<p>
Performs a simulation of wind erosion within your selection based on the direction you are facing. Wind streams will spawn randomly in the air throughout your selection and travel in the direction you are facing when the command is entered, and erode the terrain it makes contact with.

This tool pairs well with `//metasmooth` or `//metablend`.
</p>


***

### Hydrosion:<br>

**Command Syntax**: `//Hydrosion [Fill] [Particle Count] [Radius] [Lifetime] [Intensity Threshold Multiplier] [Recursion Count]`<br>

**Example**: `//Hydrosion blue_wool 20 2 100 1.0 40`<br>

**Permission**: `metaedits.hydrosion`<br>

**Aliases**: `//hydro`<br>

**Description**:<br>
<p>
Performs a simulation of hydraulic (rainfall/water) erosion within your selection. Rainfall streams will spawn randomly in the air throughout your selection and travel downward along the terrain, while growing in size to match your specified radius.

A recommended technique for using this tool is to use it to place a material such as blue wool, and then replace the wool with air afterwards.

This tool pairs well with `//metasmooth` or `//metablend`.
</p>

