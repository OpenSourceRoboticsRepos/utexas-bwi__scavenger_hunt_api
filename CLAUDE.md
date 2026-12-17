# CLAUDE.md

## What this is

Robot-side API for the Scavenger Hunt benchmark (Wilkes et al., "A Scavenger Hunt for Service Robots",
ICRA 2021). The Scavenger Hunt website (https://scavenger-hunt.cs.utexas.edu) hosts hunts made of tasks
(e.g. "find object X", "conduct survey"); robots download the tasks, carry them out, and upload an image or
video *proof*, which other users validate for points. This repository contains only the ROS 1 wrapper that a
robot uses to talk to the website; the BWI-specific task behaviours live in `utexas-bwi/scavenger_hunt` and
the website itself is not released.

## Layout

- `scavenger_hunt_api/scavenger_hunt_msgs/` - catkin message package: `msg/` `Login`, `Hunt`, `Task`,
  `Parameter`, `Proof` (`TYPE_IMAGE`/`TYPE_VIDEO`/`TYPE_MAP`, `sensor_msgs/Image image`, `file_path`,
  `task_duration`); `srv/` `GetHunt` (hunt_name -> Hunt), `SendProof` (Task + Proof -> uint32 id),
  `GetProofStatus` (id -> status).
- `scavenger_hunt_api/scavenger_hunt/` - C++ package:
  - `src/scavenger_hunt_client.cpp` + `include/scavenger_hunt/scavenger_hunt_client.h` - `ScavengerHuntClient`
    (libcurl multipart POSTs to `<domain>/script/get_tasks.php`, `upload_proof.php`, `get_proof_status.php`,
    `get_proof_material_url.php`; hunt XML parsed with bundled rapidxml; password sent as a Java
    `String.hashCode()` of the password).
  - `src/scavenger_hunt_structure.cpp` - `Task` / `Proof` value classes.
  - `src/scavenger_hunt_node.cpp` - `scavenger_hunt_node`: reads `scavenger_hunt/*` params, logs in from
    params or via the `Login` topic, serves `get_hunt`, `send_proof` (image proofs are converted with
    cv_bridge and written as `<scratch_path>/proof.jpeg` before upload) and `get_proof_status`.
  - `src/client_example.cpp` - example robot client; not built (uses `bwi_scavenger_msgs`, not in this repo).
  - `config/scavenger_hunt.yaml` (credentials, website domain, topic/service names, `scratch_path`),
    `launch/scavenger_hunt.launch` (loads the yaml, starts the node).

## Build / run (upstream)

```bash
# in <catkin_ws>/src
git clone https://github.com/utexas-bwi/scavenger_hunt_api.git
catkin build            # catkin_tools; plain catkin_make fails: CMakeLists uses ${CMAKE_SOURCE_DIR}/include
roslaunch scavenger_hunt scavenger_hunt.launch   # after putting your account into config/scavenger_hunt.yaml
```

Dependencies: roscpp, rospy, std_msgs, sensor_msgs, cv_bridge, OpenCV, libcurl.

## Docker (replication)

- `Dockerfile` (`ros:noetic-ros-base-focal`): apt-installs catkin_tools, cv_bridge, libcurl/OpenCV dev,
  copies the repo to `/catkin_ws/src/scavenger_hunt_api` and runs `catkin build -j3`; runs as non-root
  user `scav`. CPU only.
- `docker/entrypoint.sh` - sources `/opt/ros/noetic` and `/catkin_ws/devel`, then execs the command.
- `docker/run_demo.sh` (default CMD) - starts `docker/mock_server.py` (local stand-in for the website,
  port `SCAV_MOCK_PORT`=8765), `roslaunch docker/demo.launch` (upstream yaml + domain/scratch overrides,
  empty start-up credentials) and `docker/demo_client.py`; outputs in `SCAV_DEMO_DIR` (default `mktemp -d`).
- `docker/demo_client.py` - robot-side client using only the ROS interface: logs in through the topic,
  downloads the "Demo Hunt" (2 tasks), uploads an image proof (synthetic `sensor_msgs/Image`) and a video
  proof (MJPG file), queries both proof statuses, checks a wrong password is rejected, and checks what the
  mock website stored (task ids, durations, JPEG vs. original image, video bytes). Prints
  `[demo] RESULT: PASS|FAIL` and exits 0/1.
- `docker/mock_server.py` - implements the four PHP endpoints with the formats the C++ client expects;
  verifies the password hash; stores uploads and `uploads.json`.

```bash
docker build -t scavenger_hunt_api .
docker run --rm scavenger_hunt_api                  # demo, ends with [demo] RESULT: PASS
docker run --rm -it scavenger_hunt_api bash         # shell with the workspace sourced
```

## Notes

- The real website returned HTTP 403 to automated requests (2026-12); the demo never contacts it.
- `operator<<` for `Task` in `scavenger_hunt_structure.cpp` lacks `return stream;` (compiler warning; not
  used by the node).
