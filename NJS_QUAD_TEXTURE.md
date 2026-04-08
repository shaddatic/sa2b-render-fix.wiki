## Definition
```c
typedef struct
{
    Float    x1, y1, x2, y2;
    Float    u1, v1, u2, v2;
}
NJS_QUAD_TEXTURE;
```
## Members
#### Float `x1`, `y1`
&emsp;Top left vertex position
#### Float `x2`, `y2`
&emsp;Bottom right vertex position
#### Float `u1`, `v1`
&emsp;Top left texture coordinate
#### Float `u2`, `v2`
&emsp;Bottom right texture coordinate
## Description
A basic, rectangular quad texture structure.
## Usage
- [rjDrawQuadTexture](https://github.com/shaddatic/sa2b-render-fix/wiki/rjDrawQuadTexture)() Draw a basic, rectangular quad texture