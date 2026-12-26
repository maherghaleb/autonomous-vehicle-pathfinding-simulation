# Autonomous Vehicle Pathfinding Simulation (Pygame)

A 2D grid-based simulation where five autonomous vehicles, each driven by a
different search algorithm (DFS, A*, Greedy Best-First, BFS, Dijkstra), race
across a city map with traffic lights, speed bumps, and pedestrians —
built for a university Introduction to AI course.

![Simulation running](docs/screenshots/simulation_overview.png)

*The 20×20 grid overlay from `grid_map.py`, drawn over the road network.
Red/green boxes are traffic signals showing their countdown timer in
seconds, the striped tiles are speed bumps and pedestrian crossings, and
one of the five cars (bottom-left, near the roundabout's opposite corner)
is ready to run its pathfinding algorithm via the buttons on the left.*

## Overview

This was a 6-person team project. **My contribution was the grid/map
system** (`src/grid_map.py`): the coordinate grid, the road network
definition, and the grid-to-pixel conversion functions every pathfinding
algorithm and every on-screen object (cars, signals, pedestrians, bumps)
is built on top of.

📄 Full technical breakdown of the grid system, coordinate math, and how it
connects to the rest of the codebase: [`docs/GRID_SYSTEM.md`](docs/GRID_SYSTEM.md)

## How it works

- The map is a 20×20 grid (`GRID_SIZE = 20`, `CELL_SIZE = 35px`) overlaid on
  a city image. `road_coordinates` in `grid_map.py` defines which cells are
  drivable.
- Each car uses a different pathfinding module to plan its route from a
  start cell to a destination cell: `pathfinding.py` (DFS), `Astar.py`,
  `greedy.py`, `Bfs.py`, `Dijkstra.py`.
- Traffic lights (`traffic.py`), speed bumps (`bump.py`), and pedestrians
  (`pedestrian.py`) act as dynamic obstacles the cars must react to in
  real time.
- Buttons (`button.py`) let you trigger each car/algorithm from the UI;
  `weather.py` adds a visual sunny/rainy/foggy effect layer.

## Installation

```bash
git clone https://github.com/khaled-t7s/autonomous-vehicle-pathfinding-simulation.git
cd autonomous-vehicle-pathfinding-simulation
python3 -m venv venv && source venv/bin/activate
pip install -r requirements.txt
```

## Usage

```bash
cd src
python main.py
```

- Click **DFS / AStar / Greedy / BFS / Dijkstra** to send that car toward
  the destination using its algorithm.
- Press **Space** to pause/resume the simulation.

## Technologies

Python 3 · Pygame

## Team Project

This project was developed by a team of 6 students as part of a
university Introduction to AI course (assignment brief in
[`docs/Assignment_Brief.pdf`](docs/Assignment_Brief.pdf)).

### My Contribution
- Designed and implemented the grid/map system (`grid_map.py`): the
  coordinate grid, road network layout, and grid-to-pixel conversion used
  by every other module.
- Defined the drivable road cells that the pathfinding algorithms search over.
- Participated in integration testing and documentation.

The five pathfinding algorithms (DFS, A*, Greedy, BFS, Dijkstra) and the
traffic/pedestrian/weather systems shown here were built by other team
members and are included for context on how the map system is used.

## Author

**Khaled Mahyoub** — [github.com/khaled-t7s](https://github.com/khaled-t7s)
