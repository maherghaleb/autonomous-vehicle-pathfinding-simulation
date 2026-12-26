# The Grid & Map System (`grid_map.py`)

This is the foundational module of the simulation. Every pathfinding
algorithm (`pathfinding.py`, `Astar.py`, `Bfs.py`, `Dijkstra.py`,
`greedy.py`) and every on-screen entity (cars, traffic signals,
pedestrians, speed bumps) imports coordinate data or conversion functions
from this file.

## What it defines

**App/window settings**
- `APP_WIDTH`, `APP_HEIGHT` — window size (1100×750px)
- `APP_BACKGROUND_COLOR` — background fill color

**Grid settings**
- `GRID_SIZE = 20` — a 20×20 logical grid overlaid on the map
- `CELL_SIZE = 35` — each grid cell is 35×35 pixels
- `MAP_WIDTH, MAP_HEIGHT = 700, 700` — the map's pixel dimensions
- `MAP_X, MAP_Y = 200, 25` — where the map is anchored on screen

**Road network**
- `road_coordinates` — a hand-authored list of `(x, y)` grid cells that make
  up the drivable road network (a city block layout with a main loop and
  several branch roads). Every pathfinding algorithm treats this list as
  its search space — a cell not in this list is not drivable.

## Coordinate conversion

The core problem this module solves: pathfinding algorithms think in grid
coordinates (`(3, 2)`), but Pygame draws in pixel coordinates. Two functions
bridge that gap:

```python
def Road_x(grid_x):
    return grid_x * CELL_SIZE + MAP_X

def Road_y(grid_y):
    return grid_y * CELL_SIZE + MAP_Y
```

Every module that needs to place something on screen — a car's target
position, a traffic light, a pedestrian crossing — calls `Road_x`/`Road_y`
to convert a grid cell into a pixel position relative to the map's anchor
point (`MAP_X`, `MAP_Y`).

## Grid rendering

`draw_grid(screen, font, map_x, map_y)` draws the visible 20×20 grid overlay
with row/column index labels along the top and left edge (black background,
white text), which is what let the team visually debug coordinates —
e.g. confirming "the traffic light at column 9, row 4 lines up with the
actual road" — while building the road network and placing the other
dynamic objects (signals, bumps, pedestrian paths) in `main.py`.

## Why this mattered for the rest of the project

Because `road_coordinates` is the single source of truth for what's
drivable, and `Road_x`/`Road_y` is the single conversion layer between grid
and pixel space:

- All five pathfinding algorithms search over the *same* road network with
  no duplication or inconsistency between them.
- Traffic signals, speed bumps, and pedestrian paths in `main.py` are all
  placed using grid coordinates and converted with the same two functions,
  so everything stays aligned to the same visual grid.
- Adding or changing the road layout only requires editing one list
  (`road_coordinates`) rather than touching every algorithm file.

## Possible improvements

- Load `road_coordinates` from a data file (JSON/CSV) instead of a hardcoded
  Python list, so the map could be edited without touching code.
- Support multiple map layouts by parameterizing grid size and road layout
  per-level.
- Add a lightweight map editor (click cells to toggle road/non-road) instead
  of hand-authoring coordinates.
