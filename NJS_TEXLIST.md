## Definition
```c
typedef struct
{
    NJS_TEXNAME*    textures;
    Uint32          nbTexture;
}
NJS_TEXLIST;
```
## Members
#### [NJS_TEXNAME](https://github.com/shaddatic/sa2b-render-fix/wiki/NJS_TEXNAME)* `textures`
&emsp;Texture list
#### Uint32 `nbTexture`
&emsp;Texture count
## Description
A Ninja texture list structure.
## Usage
- [NJS_SPRITE](https://github.com/shaddatic/sa2b-render-fix/wiki/NJS_SPRITE) Ninja sprite structure
- [rjSetTexture](https://github.com/shaddatic/sa2b-render-fix/wiki/rjSetTexture)() Set the current texture list
- [rjGetCurrentTexlist](https://github.com/shaddatic/sa2b-render-fix/wiki/rjGetCurrentTexlist)() Get the current texture list