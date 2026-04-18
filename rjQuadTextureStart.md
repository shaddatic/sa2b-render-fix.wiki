## Prototype
```c
void rjQuadTextureStart( Sint32 trans )
```
### API
```c
void (*QuadTextureStart)( Sint32 trans )
```
### Ninja
```c
void njQuadTextureStart( Sint32 trans )
```
## Parameters
#### Int `trans`
&emsp;Use translucency drawing (`TRUE`/`FALSE`)
## Returns
No return value.
## Description
Start a quad texture draw sequence.
## Example
This example will draw a 64x64, opaque, rectangle quad texture in the center of the screen at half depth. It will use texture index of `0` in a defined texlist.
```c
#define NUM_TEX 0
#define QUAD_COLOR 0xFFFFFFFF

// set vertex list
NJS_QUAD_TEXTURE q = 
{
    // top left vertex
    .x1 = 288.f,
    .y1 = 208.f,
   
    // bottom right vertex
    .x2 = 352.f,
    .y2 = 272.f,

    // top left texture
    .u1 = 0.f,
    .v1 = 0.f,

    // bottom right texture
    .u2 = 1.f,
    .v2 = 1.f,
};

// set the texture list
rjSetTexture( &texlist );

// start draw, not translucent
rjQuadTextureStart( FALSE ); // <<<<<<<<

// set color + texture
rjSetQuadTexture( NUM_TEX, QUAD_COLOR );

// draw quad
rjDrawQuadTexture( &q, 0.5f );

// end draw
rjQuadTextureEnd();
```
## Related Functions
- [rjSetTexture](https://github.com/shaddatic/sa2b-render-fix/wiki/rjSetTexture)() Set the current texlist
- [rjQuadTextureStart](https://github.com/shaddatic/sa2b-render-fix/wiki/rjQuadTextureStart)() Start a quad texture draw list
- [rjQuadTextureEnd](https://github.com/shaddatic/sa2b-render-fix/wiki/rjQuadTextureEnd)() End, submit, and draw quad texture list
- [rjSetQuadTexture](https://github.com/shaddatic/sa2b-render-fix/wiki/rjSetQuadTexture)() Set the quad texture and quad color
- [rjSetQuadTextureG](https://github.com/shaddatic/sa2b-render-fix/wiki/rjSetQuadTextureG)() Set the quad texture via GBIX and quad color
- [rjSetQuadTextureH](https://github.com/shaddatic/sa2b-render-fix/wiki/rjSetQuadTextureH)() Set the quad texture, quad color, and quad highlight color
- [rjSetQuadTextureColor](https://github.com/shaddatic/sa2b-render-fix/wiki/rjSetQuadTextureColor)() Set the only the quad color
- [rjSetQuadTextureHColor](https://github.com/shaddatic/sa2b-render-fix/wiki/rjSetQuadTextureHColor)() Set the only the quad color and quad highlight color
- [rjDrawQuadTexture](https://github.com/shaddatic/sa2b-render-fix/wiki/rjDrawQuadTexture)() Draw a basic, rectangle quad texture
- [rjDrawQuadTextureEx](https://github.com/shaddatic/sa2b-render-fix/wiki/rjDrawQuadTextureEx)() Draw a parallelogram quad texture
## History
- [1.5.3.0](https://github.com/shaddatic/sa2b-render-fix/releases/tag/v1.5.3):
  - Introduced