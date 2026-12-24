# CLAUDE.md

CERLAB UAV Autonomy Framework (Zhefan Xu, CMU): a ROS 1 framework for quadcopter navigation, exploration and
inspection. This repository holds only the README and nine git submodules (empty in a plain clone).
The replicated paper is the exploration planner HIRE: "Heuristic-based Incremental Probabilistic Roadmap for
Efficient UAV Exploration in Dynamic Environments", ICRA 2024, arXiv 2309.09121. (The README and
global_planner link this title to arXiv 2303.00132, which is the authors' obstacle-detection paper.)

## Modules

- `global_planner`: `include/global_planner/dep.cpp` is HIRE: frontier regions by blob detection on map slices
  (`detectFrontierRegion`), frontier/local/global sampling (`buildRoadMap`), node pruning, information gain,
  best path. The class keeps the name DEP of the authors' 2021 planner.
- `autonomous_flight`: the demos. Use the `simulation` branch (the submodule points to the `px4` branch).
  `dynamicExploration.cpp` runs planner, B-spline trajectory and replanning; it waits for ENTER on stdin before
  take-off, before planning and for every new path.
- `map_manager` (voxel map; explored voxels on `/dynamic_map/explored_voxel_map`), `trajectory_planner`,
  `tracking_controller`, `onboard_detector`, `time_optimizer` (linked, not called by the exploration),
  `uav_simulator` (Gazebo worlds, quadcopter plugin, depth camera), `remote_control` (RViz only, not used here).

Paper worlds (Fig. 6): Corridor = `corridor_static`, Office = `floorplan2_static`, Maze = `floorplan1_static`.

## Docker

```
docker build -t osrr/zhefan-xu__cerlab-uav-autonomy:demo .
docker run --rm --cpus=3 osrr/zhefan-xu__cerlab-uav-autonomy:demo                 # Office, one run
docker run --rm --cpus=3 -e WORLDS="corridor office maze" -e RUNS=3 -e OUT_DIR=/out -v <out>:/out \
    osrr/zhefan-xu__cerlab-uav-autonomy:demo                                       # paper comparison
```

- `docker/modules.txt`, `fetch_modules.sh`: module commits and their download.
- `docker/patches/`: two guards against a division by a zero time step with the simulated clock.
- `docker/sim.launch`: headless simulator, controller and the authors' parameters.
- `docker/worlds.yaml`: worlds, paper numbers, map size of the corridor.
- `docker/explore.py`: one run; presses ENTER for the node and records volume, track and times.
- `docker/geometry.py`: contact check against the world's boxes. `docker/summarise.py`: means and PASS/FAIL.

`SETTINGS=paper` applies Table I (0.8 rad/s, camera 86 x 57 deg as 848x480); `SETTINGS=repo` keeps the
repository's values (0.5 rad/s, 60 deg, 640x480). Changing the camera needs the intrinsics and image size in both
`/dynamic_map` and `/onboard_detector`, or the detector writes past its buffers.

## What to expect

The demo prints `RESULT: FAIL` and exits with 1: map_manager publishes the explored voxels only over the height of
the occupied ones (since April 2024), so the 0.3 m above the 2.5 m walls are missing and 95 % of the paper's volume
cannot be reached. The "whole" count covers the 3 m high map; with it Office and Maze meet the same thresholds, and
the Corridor does not (one stall in three runs, and one contact with the wall behind the start).
