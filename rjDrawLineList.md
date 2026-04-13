## Prototype
```c
void rjDrawLineList( const NJS_POINT2* vtx, Float ooz, Sint32 Count, Float r, Uint32 Color )
```
### API
```c
void (*DrawLineList)( const NJS_POINT2* vtx, Float ooz, Sint32 Count, Float r, Uint32 Color )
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
Draw '**n**' line list vertexes in [hardware units](https://github.com/shaddatic/sa2b-render-fix/wiki/Hardware-Units).
## Example
This example will draw a 64x64, opaque, box out of 4 red lines in the center of the screen at half depth. The lines will have a width of 2 pixels.
```c
#define NUM_LINE 4
#define NUM_VTX  NUM_LINE * 2

// set vertex list
NJS_POINT2 vtx[NUM_VTX] = 
{
    //  x,     y
    { 288.f, 208.f }, // line 1: top left
    { 288.f, 272.f }, // line 1: bottom left

    { 288.f, 272.f }, // line 2: bottom left
    { 352.f, 272.f }, // line 2: bottom right

    { 352.f, 272.f }, // line 3: bottom right
    { 352.f, 208.f }, // line 3: top right

    { 352.f, 208.f }, // line 4: top right
    { 288.f, 208.f }, // line 4: top left, again
};

// draw lines
rjDrawLineList( vtx, 0.5f, NUM_VTX, 2.f, 0xFFFF0000 ); // <<<<<<<<
```
## Related Functions
- [rjDrawLineStrip](https://github.com/shaddatic/sa2b-render-fix/wiki/rjDrawLineStrip)() Draw a line strip
## History
- [1.3.2.0](https://github.com/shaddatic/sa2b-render-fix/releases/tag/v1.3.2):
  - Introduced
- [1.5.0.0](https://github.com/shaddatic/sa2b-render-fix/releases/tag/v1.5):
  - Made obsolete in the 'Draw' API module
  - Introduced into the new 'Ninja Draw' API module
- [1.5.3.1](https://github.com/shaddatic/sa2b-render-fix/releases/tag/v1.5.3.1):
  - Renamed to `rjDrawLineList` from `rjDrawLineList2D`