## Definition
```c
typedef struct
{
    Float x, y, z;
    Float u, v;
    Uint32 col;
    Uint32 off;
}
NJS_TEXTUREH_VTX;
```
## Members
#### Float `x`, `y`, `z`
&emsp;Vertex position
#### Float `u`, `v`
&emsp;Texture coordinates
#### Uint32 `col`
&emsp;Vertex color, as `0xAA'RR'GG'BB`
#### Uint32 `off`
&emsp;Vertex highlight/offset color, as `0xXX'RR'GG'BB`
## Description
A textured polygon vertex with highlight color.
## Usage
- [rjSetBackTexture](https://github.com/shaddatic/sa2b-render-fix/wiki/rjSetBackTexture)() Set the back texture
- [rjDrawTextureH](https://github.com/shaddatic/sa2b-render-fix/wiki/rjDrawPolygon)() Draw a textured polygon with highlight color
- [rjDrawTextureHEx](https://github.com/shaddatic/sa2b-render-fix/wiki/rjDrawPolygon3DEx)() Draw a textured polygon with highlight color