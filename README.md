<div align="center">

# A* Routing on a Campus Waypoint Map

### From a GPS position to a drivable, directed route

**Phan Van Hoang Anh**<br><sub>Intelligent Systems Laboratory (ISLab), HCMUTE</sub>

<p>
<img src="https://img.shields.io/badge/Python-3-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python: 3">
<img src="https://img.shields.io/badge/Planner-A*-2C5364?style=flat-square" alt="Planner: A*">
<img src="https://img.shields.io/badge/Map-GPS%20waypoints-4C9A2A?style=flat-square" alt="Map: GPS waypoints">
</p>

</div>

---

<p align="center"><img src="Astar/UTE_MAP_main.jpg" width="66%" alt="HCMUTE campus map with driving lanes"></p>

## TL;DR

Given a live GPS position and a named destination, this module returns the shortest legal route through the campus road graph. It is the **global planner** upstream of the local planner in [RTK-GPS-BASED-AUTONOMOUS-DRIVING](https://github.com/hoanganhidi0822/RTK-GPS-BASED-AUTONOMOUS-DRIVING).

## Method

```mermaid
flowchart LR
  A[GPS position] --> B[Project onto<br/>nearby segments]
  D[Destination name] --> E[Goal node]
  M[(Waypoint map)] --> B
  B --> C[Insert start node<br/>into graph]
  C --> F[A* search]
  E --> F
  F --> G[Waypoint sequence]
```

1. **Road graph.** 14 surveyed junctions and landmarks are connected by *directed* segments, so one-way roads are respected.
2. **Map matching.** The vehicle position is projected onto each segment. Segments closer than 10 m are split at the projection, which becomes the start node.
3. **Search.** A* minimizes $f(n) = g(n) + h(n)$. Both edge cost and heuristic are haversine distances, so the heuristic never overestimates the remaining distance along the graph and the route is optimal.
4. **Lane geometry.** The route is expanded into recorded waypoints, stored separately for each driving direction (`THUAN` and `NGHICH`).

## Quick start

```bash
git clone https://github.com/hoanganhidi0822/ASTAR-HD-MAP.git
cd ASTAR-HD-MAP/Astar
pip install numpy matplotlib networkx pyserial opencv-python
python main.py            # A* on a small example graph, no hardware needed
python main_atar_gps.py   # campus map
```

Some scripts contain absolute Windows paths (for example `base_folder` in `nearest_waypoints.py`). Change them to your local copy of `Astar/MAP`.

## Repository structure

| Path | Purpose |
|---|---|
| `Astar/main.py` | Minimal A* example with visualization |
| `Astar/main_atar_gps.py` | Campus graph, map matching and routing |
| `Astar/nearest_waypoints.py` | Nearest-segment lookup in the waypoint files |
| `Astar/location_finder.py` | Place names to graph nodes |
| `Astar/GPS_module.py` | NMEA parser for `GPGGA` and `GPHDT` |
| `Astar/MAP/`, `Astar/UTE_MAP/` | Recorded waypoints |

## Adapting it to another site

Replace `coordinates` and `segments` in `main_atar_gps.py` with your own junctions and directed roads, then record waypoint files for each lane.

## Reference

P. E. Hart, N. J. Nilsson and B. Raphael, "A Formal Basis for the Heuristic Determination of Minimum Cost Paths," *IEEE Transactions on Systems Science and Cybernetics*, 1968.

---

<div align="center"><sub>Maintained by <a href="https://github.com/hoanganhidi0822">Phan Van Hoang Anh</a> · Questions and bug reports are welcome in Issues.</sub></div>
