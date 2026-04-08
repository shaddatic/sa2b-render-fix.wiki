## Definition
```c
typedef struct
{
    Float   x, y, z;
    Float   vx1, vy1;
    Float   vx2, vy2;
    Uint32  dmy;
    Float   u, v;
    Float   vu1, vv1;
    Float   vu2, vv2; 
    Uint32  dmy2[2];
}
NJS_QUAD_TEXTURE_EX;
```
## Members
#### Float `x`, `y`
&emsp;Top left vertex position
#### Float `z`
&emsp;Quad texture depth
#### Float `vx1`, `vy1`
&emsp;Top right vertex position, as a vector from the top **left** vertex
#### Float `vx2`, `vy2`
&emsp;Bottom right vertex position, as a vector from the top **right** vertex
#### Uint32 `dmy`
&emsp;Padding
#### Float `u`, `v`
&emsp;Top left texture coordinate
#### Float `vu1`, `vv1`
&emsp;Top right texture coordinate, as a vector from the top **left** coordinate
#### Float `vu2`, `vv2`
&emsp;Bottom right texture coordinate, as a vector from the top **right** coordinate
#### Uint32 `dmy2`[2]
&emsp;Padding
## Description
A parallelogram quad texture structure.
## Usage
- [rjDrawQuadTextureEx](https://github.com/shaddatic/sa2b-render-fix/wiki/rjDrawQuadTextureEx)() Draw a parallelogram quad texture