## Prototype
```c
void rjDrawQuadTextureEx( const NJS_QUAD_TEXTURE_EX* q )
```
### API
```c
void (*DrawQuadTextureEx)( const NJS_QUAD_TEXTURE_EX* q )
```
### Ninja
```c
void njDrawQuadTextureEx( NJS_QUAD_TEXTURE_EX* q )
```
## Parameters
#### const [NJS_QUAD_TEXTURE_EX](https://github.com/shaddatic/sa2b-render-fix/wiki/NJS_QUAD_TEXTURE_EX)\* `q`
&emsp;Parallelogram quad texture structure
## Returns
No return value.
## Description
Draw a parallelogram quad texture in [hardware units](https://github.com/shaddatic/sa2b-render-fix/wiki/Hardware-Units).
## Example
This example will draw a 64x64, opaque, parallelogram quad texture in the center of the screen at half depth. It will use texture index of `0` in a defined texlist and will have a slight horizontal skew. Eg:
```
 0  1
X  2
```

```c
#define NUM_TEX 0
#define QUAD_COLOR 0xFFFFFFFF

// set vertex list
NJS_QUAD_TEXTURE_EX q = 
{
    // top left vertex
    .x = 288.f + 1.f, // +1 to keep skew centered
    .y = 208.f,

    // depth
    .z = 0.5f,
   
    // top right vertex
    .vx1 = 64.f,
    .vy1 = 0.f,

    // bottom right vertex
    .vx2 = -2.f,       // applies skew to quad
    .vy2 = 64.f,

    // top left texture
    .u = 0.f,
    .v = 0.f,

    // top right texture
    .vu1 = 1.f,
    .vv1 = 0.f,

    // bottom right texture
    .vu1 = 0.f,
    .vv1 = 1.f,
};

// set the texture list
rjSetTexture( &texlist );

// start draw, not translucent
rjQuadTextureStart( FALSE );

// set color + texture
rjSetQuadTexture( NUM_TEX, QUAD_COLOR );

// draw quad
rjDrawQuadTextureEx( &q ); // <<<<<<<<

// ... optionally draw more quads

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
## History
- [1.5.3.0](https://github.com/shaddatic/sa2b-render-fix/releases/tag/v1.5.3):
  - Introduced