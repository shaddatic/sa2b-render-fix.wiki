## Definition
```c
typedef struct
{
    NJS_POINT3   p;
    Float        sx, sy;
    Angle        ang;
    NJS_TEXLIST* tlist;
    NJS_TEXANIM* tanim;
}
NJS_SPRITE;
```
## Members
#### [NJS_POINT3](https://github.com/shaddatic/sa2b-render-fix/wiki/NJS_POINT3) `p`
&emsp;Sprite position
#### Float `sx`, `sy`
&emsp;Sprite scale multiplier
#### [Angle](https://github.com/shaddatic/sa2b-render-fix/wiki/Ninja-Angle) `ang`
&emsp;Sprite angle
#### [NJS_TEXLIST](https://github.com/shaddatic/sa2b-render-fix/wiki/NJS_TEXLIST)* `tlist`
&emsp;Texture list
#### [NJS_TEXANIM](https://github.com/shaddatic/sa2b-render-fix/wiki/NJS_TEXANIM)* `tanim`
&emsp;Sprite animation frame list
## Description
A Ninja sprite structure.
## Usage
- [rjDrawSprite2D](https://github.com/shaddatic/sa2b-render-fix/wiki/rjDrawSprite2D)() Draw a 2D sprite/quad
- [rjDrawSprite3D](https://github.com/shaddatic/sa2b-render-fix/wiki/rjDrawSprite3D)() Draw a 3D sprite/quad