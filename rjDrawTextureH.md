## Prototype
```c
void rjDrawTextureH( const NJS_TEXTUREH_VTX* polygon, Int count, Int tex, Int flag )
```
### API
```c
void (*DrawTextureH)( const NJS_TEXTUREH_VTX* polygon, Int count, Int tex, Int flag )
```
### Ninja
```c
void njDrawTextureH( NJS_TEXTUREH_VTX* polygon, Int count, Int tex, Int flag )
```
## Parameters
#### const [NJS_TEXTUREH_VTX](https://github.com/shaddatic/sa2b-render-fix/wiki/NJS_TEXTUREH_VTX)\* `polygon`
&emsp;polygon vertex list, of length `count`
#### Int `count`
&emsp;Length of vertex list
#### Int `tex`
&emsp;Texture GBIX value
#### Int `trans`
&emsp;Use translucency (`TRUE`/`FALSE`)
## Returns
No return value.
## Description
Draw a textured polygon with '**n**' vertexes in [hardware units](https://github.com/shaddatic/sa2b-render-fix/wiki/Hardware-Units) with a highlight color.

The vertex list is in triangle strip format.
## Example
This example will draw a 64x64, opaque, multi-colored polygon in the center of the screen at half depth. It will use a texture with a GBIX value of `1000` and a white highlight color on it's right edge.
```c
#define NUM_VTX 4
#define GBIX 1000

// set vertex list
NJS_TEXTUREH_VTX poly[NUM_VTX] = 
{
  //      x,     y,     z,    u,   v,   col (ARGB), off (XRGB)
  [0] = { 288.f, 208.f, 0.5f, 0.f, 0,f, 0xFFFFFFFF, 0xFF000000 }, // top left, white
  [1] = { 288.f, 272.f, 0.5f, 0.f, 1,f, 0xFFFF0000, 0xFF000000 }, // bottom left, red
  [2] = { 352.f, 208.f, 0.5f, 1.f, 0,f, 0xFF00FF00, 0xFFFFFFFF }, // top right, green
  [3] = { 352.f, 272.f, 0.5f, 1.f, 1,f, 0xFF0000FF, 0xFFFFFFFF }, // bottom right, blue
};

// draw polygon
rjDrawTextureH( poly, NUM_VTX, GBIX, FALSE ); // <<<<<<<<
```
## Related Functions
- [rjSetTexture](https://github.com/shaddatic/sa2b-render-fix/wiki/rjSetTexture)() Set the current texlist
- [rjSetTextureNum](https://github.com/shaddatic/sa2b-render-fix/wiki/rjSetTextureNum)() Set the current texture number in the current texlist
- [rjDrawTextureHEx](https://github.com/shaddatic/sa2b-render-fix/wiki/rjDrawTextureHEx)() Draw a textured polygon with highlight color
- [rjDrawTexture3DHEx](https://github.com/shaddatic/sa2b-render-fix/wiki/rjDrawTexture3DHEx)() Draw a 3D textured polygon with highlight color
## History
- [1.5.0.0](https://github.com/shaddatic/sa2b-render-fix/releases/tag/v1.5): Introduced