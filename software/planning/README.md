# planning

Global and local planners: A*, RRT*, costmaps, trajectory optimization.

## Learn

**Legend:** ⭐ start here · 📖 book · 🎓 course · 🎥 video · 📄 paper · 🛠 docs/tool · 💲 paid (everything else is free)
Stage 7 (planning).

| | Resource | Why |
|---|---|---|
| ⭐🛠 | [Introduction to A*, Red Blob Games](https://www.redblobgames.com/pathfinding/a-star/introduction.html) | The best interactive explanation of BFS, Dijkstra and A*. |
| ⭐📖 | [Planning Algorithms, Steven LaValle](https://lavalle.pl/planning/) | Free reference text. Ch. 2 (discrete), 5 (sampling-based), 14 (kinodynamic). |
| ⭐🛠 | [PythonRobotics: path planning](https://atsushisakai.github.io/PythonRobotics/modules/path_planning/path_planning.html) | Readable implementations of A*, RRT, RRT*, DWA, state lattice and more. |
| 🎓 | [Motion Planning for Self-Driving Cars, U of Toronto](https://www.coursera.org/learn/motion-planning-self-driving-cars) | Occupancy grids, mission/behavior/local planning. Free to audit. |
| 📄 | [Sampling-based Algorithms for Optimal Motion Planning (RRT*), Karaman & Frazzoli](https://arxiv.org/abs/1105.1186) | The RRT* paper. |
| 📄 | [The Dynamic Window Approach to Collision Avoidance, Fox et al. 1997](https://publications.ri.cmu.edu/the-dynamic-window-approach-to-collision-avoidance) | Classic local planner, the ancestor of Nav2's DWB. |
| 🛠 | [Nav2 planners and controllers](https://docs.nav2.org/plugins/index.html) | Smac (Hybrid-A*, state lattice), NavFn, MPPI, Regulated Pure Pursuit in production form. |
| 🛠 | [OMPL](https://ompl.kavrakilab.org/) | Library of sampling-based planners. |

The full sequence is in [docs/learning-plan.md](../../docs/learning-plan.md).
