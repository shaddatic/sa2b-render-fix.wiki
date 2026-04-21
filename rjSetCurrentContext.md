## Prototype
```c
void rjSetCurrentContext( Int n )
```
### API
```c
void (*SetCurrentContext)( Int n )
```
### Ninja
&emsp;N/A - In binary, but not part of the API headers
## Parameters
#### Int `n`
&emsp;Ninja context slot
| Name | Value | Usage |
| ---- | ----- | ----- |
| `NJD_SYSTEM_CTX` | `0` | Ninja system context slot (default) |
| `NJD_DEBUG_CTX` | `1` | Context slot for debugging |
| `NJD_NINDOWS_CTX` | `2` | Context slot for 'Nindows' (Ninja Windows) |
| `NJD_USER0_CTX` | `3` | Context slot for user purpose |
| `NJD_USER1_CTX` | `3` | Context slot for user purpose |
| `NJD_USER2_CTX` | `4` | Context slot for user purpose |
## Returns
No return value.
## Description
Change the current Ninja Context slot
## Example
This example will change the context slot to `USER0`, allowing changes to be made to the Ninja context temporally, before restoring the context slot to `SYSTEM`.
```c
// change context
rjSetCurrentContext( NJD_USER0_CTX ); // <<<<<<<<

// change context parameters without applying changes to the main context

// restore default context, effectively undoing all changes
rjSetCurrentContext( NJD_SYSTEM_CTX ); // <<<<<<<<
```
## Related Functions
- [rjGetSystemAttr](https://github.com/shaddatic/sa2b-render-fix/wiki/rjGetSystemAttr)() Get Ninja context struct
- [rjSetSystemAttr](https://github.com/shaddatic/sa2b-render-fix/wiki/rjGetSystemAttr)() Set Ninja context struct
## History
- [1.5.0.0](https://github.com/shaddatic/sa2b-render-fix/releases/tag/v1.5):
  - Introduced to the 'Ninja' API module