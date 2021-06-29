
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