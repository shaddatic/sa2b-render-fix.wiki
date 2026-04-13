## Prototype
```c
void rjDrawLineStrip( const NJS_POINT2* vtx, Float ooz, Sint32 Count, Float r, Uint32 Color )
```
### API
```c
void (*DrawLineStrip)( const NJS_POINT2* vtx, Float ooz, Sint32 Count, Float r, Uint32 Color )
```
### Ninja
&emsp;N/A
## Parameters
#### const [NJS_POINT2](https://github.com/shaddatic/sa2b-render-fix/wiki/NJS_POINT2)\* `vtx`
&emsp;Line vertex list
#### Float `ooz`
&emsp;One over Z depth, ie [hardware depth](https://github.com/shaddatic/sa2b-render-fix/wiki/Hardware-Units)
#### Int `Count`
&emsp;Line count
#### Float `r`
&emsp;Line width in [hardware units](https://github.com/shaddatic/sa2b-render-fix/wiki/Hardware-Units)
#### Int `Color`
&emsp;Line color. Translucent drawing is used if Alpha component is `!= 0xFF`
## Returns
No return value.
## Description
Draw '**n**' line strip vertexes in [hardware units](https://github.com/shaddatic/sa2b-render-fix/wiki/Hardware-Units).
## Example
This example will draw a 64x64, opaque, box out of 4 red lines in the center of the screen at half depth. The lines will have a width of 2 pixels.
```c
#define NUM_LINE 4
#define NUM_VTX  NUM_LINE + 1

// set vertex list
NJS_POINT2 vtx[NUM_VTX] = 
{
    //  x,     y
    { 288.f, 208.f }, // line 1: top left
    { 288.f, 272.f }, // line 1: bottom left
    { 352.f, 272.f }, // line 2: bottom right
    { 352.f, 208.f }, // line 3: top right
    { 288.f, 208.f }, // line 4: top left, again
};

// draw polygon
rjDrawLineStrip( vtx, 0.5f, NUM_VTX, 2.f, 0xFFFF0000 ); // <<<<<<<<
```
## Related Functions
- [rjDrawLineList](https://github.com/shaddatic/sa2b-render-fix/wiki/rjDrawLineList)() Draw a line list
## History
- [1.3.2.0](https://github.com/shaddatic/sa2b-render-fix/releases/tag/v1.3.2):
  - Introduced
- [1.5.0.0](https://github.com/shaddatic/sa2b-render-fix/releases/tag/v1.5):
  - Made obsolete in the 'Draw' API module
  - Introduced into the new 'Ninja Draw' API module
- [1.5.3.1](https://github.com/shaddatic/sa2b-render-fix/releases/tag/v1.5.3.1):
  - Renamed to `rjDrawLineStrip` from `rjDrawLineStrip2D`