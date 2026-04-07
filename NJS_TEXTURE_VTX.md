## Definition
```c
typedef struct
{
    Float x, y, z;
    Float u, v;
    Uint32 col;
}
NJS_TEXTURE_VTX;
```
## Members
#### Float `x`, `y`, `z`
&emsp;Vertex position
#### Float `u`, `v`
&emsp;Texture coordinates
#### Uint32 `col`
&emsp;Vertex color, as `0xAA'RR'GG'BB`
## Description
A textured polygon vertex.
## Usage
- [rjDrawTexture](https://github.com/shaddatic/sa2b-render-fix/wiki/rjDrawPolygon)() Draw a textured polygon
- [rjDrawTextureEx](https://github.com/shaddatic/sa2b-render-fix/wiki/rjDrawPolygon3DEx)() Draw a textured polygon
- [rjDrawTexture3DEx](https://github.com/shaddatic/sa2b-render-fix/wiki/rjDrawPolygon3DEx)() Draw a textured 3D polygon