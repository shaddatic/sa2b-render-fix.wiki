## Definition
```c
typedef struct
{
    Sint8 attr[64];
}
NJS_SYS_ATTR;
```
### Ninja
```c
typedef Sint8 NJS_SYS_ATTR[64];
```
## Members
#### Sint8 `attr`[64]
&emsp;Opaque Ninja context buffer
## Description
Opaque Ninja context structure.
## Usage
- [rjGetSystemAttr](https://github.com/shaddatic/sa2b-render-fix/wiki/rjGetSystemAttr)() Get the current Ninja context struct
- [rjSetSystemAttr](https://github.com/shaddatic/sa2b-render-fix/wiki/rjSetSystemAttr)() Set the current Ninja context struct