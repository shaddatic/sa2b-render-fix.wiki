The term 'Hardware Units' refers to the Dreamcast's hardware coordinate system.

The X and Y position components start at the top left of the screen (`0.f`, `0.f`) and end at the bottom right (`640.f`, `480.f`), and the Z depth component ranges from the front of the screen (`1.f`) to the back of the screen (`0.f`).

In other words:
- X = (0~640, left -> right)
- Y = (0~480, top -> bottom)
- Z = (1~0, front -> back)

The Z component in the hardware space is unlike the other coordinate systems, and their relationship is non-linear. To convert between the coordinate systems you should use:
```c
Z = 1.f / -z;
```
With little `z` and big `Z` being interchangeable, as the logic works both ways.

When drawing with aspect ratios wider than 4:3, the hardware coordinates are fixed to the center of the screen. This means the actual horizontal outer edges will differ from the hardware coordinate edges. The outer areas can be reached by using a `< 0` or `> 640` X position component. The true outer edges can be calculated by doing:
```c
const Float add_x = ((res_x/res_y) - 1.f) * (640.f / 2.f);

const Float edge_l = 0.f   - add_x; // x coordinate of true left edge
const Float edge_r = 640.f + add_x; // x coordinate of true right edge 
```
When drawing with aspect ratios thinner than 4:3, the coordinate outer edges are clipped and no additional logic is required.