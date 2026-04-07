## Prototype
```c
void rjDrawPolygon( const NJS_POLYGON_VTX* polygon, Int count, Int trans )
```
### API
```c
void (*DrawPolygon)( const NJS_POLYGON_VTX* polygon, Int count, Int trans )
```
## Parameters
#### const [NJS_POLYGON_VTX](https://github.com/shaddatic/sa2b-render-fix/wiki/NJS_POLYGON_VTX)\* `polygon`
&emsp;polygon vertex list, of length `count`
#### Int `count`
&emsp;Length of vertex list
#### Int `trans`
&emsp;Use translucency (`TRUE`/`FALSE`)
## Returns
No return value.
## Description
Draw a non-textured polygon with '**n**' vertexes in [hardware units](https://github.com/shaddatic/sa2b-render-fix/wiki/Hardware-Units).

The vertex list is in triangle strip format.
## Example
This example will draw a 64x64, opaque, multi-colored polygon in the center of the screen at half depth.
```c
#define NUM_VTX 4

// set vertex list
NJS_POLYGON_VTX poly[NUM_VTX] = 
{
  //      x,     y,     z,    col (ARGB)
  [0] = { 288.f, 208.f, 0.5f, 0xFFFFFFFF }, // top left, white
  [1] = { 352.f, 272.f, 0.5f, 0xFFFF0000 }, // bottom left, red
  [2] = { 288.f, 208.f, 0.5f, 0xFF00FF00 }, // top right, green
  [3] = { 352.f, 272.f, 0.5f, 0xFF0000FF }, // bottom right, blue
};

// draw polygon
rjDrawPolygon( poly, NUM_VTX, FALSE );
```
### Related Functions
- [rjDrawPolygon3DEx](https://github.com/shaddatic/sa2b-render-fix/wiki/rjDrawPolyon3DEx)() Draw 3D non-tex polygon
- [rjDrawTexture](https://github.com/shaddatic/sa2b-render-fix/wiki/rjDrawTexture)() Draw textured polygon
- [rjDrawTextureH](https://github.com/shaddatic/sa2b-render-fix/wiki/rjDrawTextureH)() Draw textured polygon with highlight color
- [rjDrawTextureEx](https://github.com/shaddatic/sa2b-render-fix/wiki/rjDrawTextureEx)() Draw textured polygon
- [rjDrawTextureHEx](https://github.com/shaddatic/sa2b-render-fix/wiki/rjDrawTextureHEx)() Draw textured polygon with highlight color