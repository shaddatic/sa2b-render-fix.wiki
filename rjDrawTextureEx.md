## Prototype
```c
void rjDrawTextureEx( const NJS_TEXTURE_VTX* polygon, Int count, Int flag )
```
### API
```c
void (*DrawTextureEx)( const NJS_TEXTURE_VTX* polygon, Int count, Int flag )
```
### Ninja
```c
void njDrawTextureEx( NJS_TEXTURE_VTX* polygon, Int count, Int flag )
```
## Parameters
#### const [NJS_TEXTURE_VTX](https://github.com/shaddatic/sa2b-render-fix/wiki/NJS_TEXTURE_VTX)\* `polygon`
&emsp;polygon vertex list, of length `count`
#### Int `count`
&emsp;Length of vertex list
#### Int `trans`
&emsp;Use translucency (`TRUE`/`FALSE`)
## Returns
No return value.
## Description
Draw a textured polygon with '**n**' vertexes in [hardware units](https://github.com/shaddatic/sa2b-render-fix/wiki/Hardware-Units).

The vertex list is in triangle strip format.
## Example
This example will draw a 64x64, opaque, multi-colored polygon in the center of the screen at half depth. It will use a texture index of `0` in a defined texlist.
```c
#define NUM_VTX 4
#define NUM_TEX 0

// set vertex list
NJS_TEXTURE_VTX poly[NUM_VTX] = 
{
    // x,    y,     z,    u,   v,   col (ARGB)
    { 288.f, 208.f, 0.5f, 0.f, 0,f, 0xFFFFFFFF }, // top left, white
    { 288.f, 272.f, 0.5f, 0.f, 1,f, 0xFFFF0000 }, // bottom left, red
    { 352.f, 208.f, 0.5f, 1.f, 0,f, 0xFF00FF00 }, // top right, green
    { 352.f, 272.f, 0.5f, 1.f, 1,f, 0xFF0000FF }, // bottom right, blue
};

// set the texture
rjSetTexture( &texlist );
rjSetTextureNum( NUM_TEX );

// draw polygon
rjDrawTextureEx( poly, NUM_VTX, FALSE ); // <<<<<<<<
```
## Related Functions
- [rjSetTexture](https://github.com/shaddatic/sa2b-render-fix/wiki/rjSetTexture)() Set the current texlist
- [rjSetTextureNum](https://github.com/shaddatic/sa2b-render-fix/wiki/rjSetTextureNum)() Set the current texture number in the current texlist
- [rjDrawTexture](https://github.com/shaddatic/sa2b-render-fix/wiki/rjDrawTexture)() Draw a textured polygon
- [rjDrawTexture3DEx](https://github.com/shaddatic/sa2b-render-fix/wiki/rjDrawTexture3DEx)() Draw a 3D textured polygon
## History
- [1.3.1.0](https://github.com/shaddatic/sa2b-render-fix/releases/tag/v1.3.1):
  - Introduced to the 'Draw' API module
- [1.5.0.0](https://github.com/shaddatic/sa2b-render-fix/releases/tag/v1.5):
  - Made obsolete in the 'Draw' API module
  - Introduced to the 'Ninja Draw' API module