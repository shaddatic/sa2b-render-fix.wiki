## Prototype
```c
void rjDrawTextureHEx( const NJS_TEXTUREH_VTX* polygon, Int count, Int flag )
```
### API
```c
void (*DrawTextureHEx)( const NJS_TEXTUREH_VTX* polygon, Int count, Int flag )
```
### Ninja
```c
void njDrawTextureHEx( NJS_TEXTUREH_VTX* polygon, Int count, Int flag )
```
## Parameters
#### const [NJS_TEXTUREH_VTX](https://github.com/shaddatic/sa2b-render-fix/wiki/NJS_TEXTUREH_VTX)\* `polygon`
&emsp;polygon vertex list, of length `count`
#### Int `count`
&emsp;Length of vertex list
#### Int `trans`
&emsp;Use translucency (`TRUE`/`FALSE`)
## Returns
No return value.
## Description
Draw a textured polygon with '**n**' vertexes in [hardware units](https://github.com/shaddatic/sa2b-render-fix/wiki/Hardware-Units) with a highlight color.

The vertex list is in triangle strip format.
## Example
This example will draw a 64x64, opaque, multi-colored polygon in the center of the screen at half depth using texture `0` of a defined texlist and a white highlight color on it's right edge.
```c
#define NUM_VTX 4
#define NUM_TEX 0

// set vertex list
NJS_TEXTUREH_VTX poly[NUM_VTX] = 
{
  //      x,     y,     z,    u,   v,   col (ARGB), off (XRGB)
  [0] = { 288.f, 208.f, 0.5f, 0.f, 0,f, 0xFFFFFFFF, 0xFF000000 }, // top left, white
  [1] = { 352.f, 272.f, 0.5f, 0.f, 1,f, 0xFFFF0000, 0xFF000000 }, // bottom left, red
  [2] = { 288.f, 208.f, 0.5f, 1.f, 0,f, 0xFF00FF00, 0xFFFFFFFF }, // top right, green
  [3] = { 352.f, 272.f, 0.5f, 1.f, 1,f, 0xFF0000FF, 0xFFFFFFFF }, // bottom right, blue
};

// set the texture
rjSetTexture( &texlist );
rjSetTextureNum( NUM_TEX );

// draw polygon
rjDrawTextureHEx( poly, NUM_VTX, FALSE ); // <<<<<<<<
```
## Related Functions
- [rjSetTexture](https://github.com/shaddatic/sa2b-render-fix/wiki/rjSetTexture)() Set the current texlist
- [rjSetTextureNum](https://github.com/shaddatic/sa2b-render-fix/wiki/rjSetTextureNum)() Set the current texture number in the current texlist
- [rjDrawTextureH](https://github.com/shaddatic/sa2b-render-fix/wiki/rjDrawTextureH)() Draw a textured polygon with highlight color
- [rjDrawTexture3DHEx](https://github.com/shaddatic/sa2b-render-fix/wiki/rjDrawTexture3DHEx)() Draw a 3D textured polygon with highlight color