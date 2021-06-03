# Welcome to the MetaEdits wiki!

Can't find what you're looking for? Join the discord at https://discord.gg/cYW8CNqYCa
***

## Versions:

Spigot 1.16.5 -- Requires FastAsyncWorldEdit-1.16.5 version 637 or greater. 

All versions are accessible through my [Patreon](https://www.patreon.com/JayemCeekay)!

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


***

### MetaSmooth:<br>

**Command Syntax**: `//metasmooth [Intensity Threshold Multiplier] [Recursion Count]`<br>

**Example**: `//metasmooth 1.0 2`<br>

**Permission**: `metaedits.metasmooth`<br>

**Description**:<br>
<p>//metasmooth will smooth the contents of your selection. The intensity of the smoothing can be controlled with the [Intensity Threshold Multiplier] argument, with lower values, such as those below 1.0, will provide a more intense smoothing, while those above 1.0 will lower the intensity. The [Recursion Count] argument determines how many times to apply the smoothing.

It is recommended to keep values for [Intensity Threshold Multiplier] between 0.0 and 1.5.
</p>

***

### MetaBlend:<br>

**Command Syntax**: `//metablend [Intensity Threshold Multiplier] [Blending Radius]`<br>

**Example**: `//metablend 1.0 1`<br>

**Permission**: `metaedits.metablend`<br>

**Description**:<br>
<p>//metablend will blend the contents of your selection. 

A recommended technique is to use a very noisy patterning such as #simplex of several materials, and then using //metablend to make them into randomized blobs. I find this works great for making forest floors.

It is recommended to keep values for [Intensity Threshold Multiplier] between 0.0 and 1.5.

The values for [Blending Radius] are either 1 or 2.
</p>