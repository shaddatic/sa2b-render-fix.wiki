## Prototype
```c
void rjGetSystemAttr( NJS_SYS_ATTR* attr )
```
### API
```c
void (*GetSystemAttr)( NJS_SYS_ATTR* attr )
```
### Ninja
```c
void njGetSystemAttr( NJS_SYS_ATTR* attr )
```
## Parameters
#### [NJS_SYS_ATTR](https://github.com/shaddatic/sa2b-render-fix/wiki/NJS_SYS_ATTR)* `attr`
&emsp;Opaque Ninja context structure
## Returns
No return value.
## Description
Get the current Ninja context structure, as an opaque buffer. This can be used to quickly restore the context state, or store the current state for use later.
## Example
This example will first store the Ninja context, allowing changes to be made to the Ninja context temporally, before restoring it.
```c
NJS_SYS_ATTR attr;

// get context
rjGetSystemAttr( &attr ); // <<<<<<<<

// change context parameters

// set context, undoing all changes
rjSetSystemAttr( &attr );
```
## Related Functions
- [rjSetCurrentContext](https://github.com/shaddatic/sa2b-render-fix/wiki/rjSetCurrentContext)() Set Ninja context slot
- [rjSetSystemAttr](https://github.com/shaddatic/sa2b-render-fix/wiki/rjGetSystemAttr)() Set Ninja context struct
## History
- [1.5.0.0](https://github.com/shaddatic/sa2b-render-fix/releases/tag/v1.5):
  - Introduced to the 'Ninja' API module