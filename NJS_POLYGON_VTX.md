## Definition
```c
typedef struct
{
    Float x, y, z;
    Uint32 col;
}
NJS_POLYGON_VTX;
```
## Members
#### Float `x`, `y`, `z`
&emsp;Vertex position
#### Uint32 `col`
&emsp;Vertex color, as `0xAA'RR'GG'BB`
## Description
A non-textured polygon vertex.
## Usage
- [rjDrawPolygon](https://github.com/shaddatic/sa2b-render-fix/wiki/rjDrawPolygon)() Draw a non-tex polygon
- [rjDrawPolygon3DEx]()(https://github.com/shaddatic/sa2b-render-fix/wiki/rjDrawPolygon3DEx)() Draw a non-tex 3D polygon