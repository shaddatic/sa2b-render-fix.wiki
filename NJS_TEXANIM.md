## Definition
```c
typedef struct
{
    Sint16 sx, sy;
    Sint16 cx, cy;
    Sint16 u1, v1;
    Sint16 u2, v2;
    Sint16 texid;
    Sint16 attr;
}
NJS_TEXANIM;
```
## Members
#### Sint16 `sx`, `sy`
&emsp;Sprite size
#### Sint16 `cx`, `cy`
&emsp;Sprite center
#### Sint16 `u1`, `v1`
&emsp;Top left texture coordinate
#### Sint16 `u2`, `v2`
&emsp;Bottom right texture coordinate
#### Sint16 `texid`
&emsp;Sprite texture index
#### Sint16 `attr`
&emsp;Reserved, not used
## Description
A Ninja sprite animation frame.
## Usage
- [NJS_SPRITE](https://github.com/shaddatic/sa2b-render-fix/wiki/NJS_SPRITE) Ninja sprite structure