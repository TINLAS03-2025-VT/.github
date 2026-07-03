# Jachtseizoen Robot Swarm

Robot swarm implementation of the Jachtseizoen game. The project combines physical Chariot robots, a Unity simulation, AprilTag localization, ROS 2 communication, a central Game Master and local robot movement logic.

## Features

- One runner robot and multiple hunter robots in a shared playing field.
- Physical and simulated robots in one game state.
- AprilTag-based indoor localization from an overhead camera.
- Unity simulation with ROS-TCP integration.
- ROS 2 message bus with WireGuard networking.
- micro-ROS bridge for Pico W robots.
- Central Game Master for round control, runner selection, visibility checks and win detection.
- Robot-side movement using potential-field behaviour, wall avoidance and robot avoidance.

## Repositories

| Repository | Purpose |
|---|---|
| `Server` | Runs the WireGuard server, ROS-TCP Endpoint, micro-ROS Agent, Game Master, Robot Position Merger and tracker UI proxy. |
| `Game-master` | Contains the Game Master node and Robot Position Merger source. Can also run as a standalone WireGuard client deployment. |
| `Tracking-module` | Detects AprilTags with an overhead camera and publishes physical robot positions. |
| `Robots` | Pico W firmware for the physical Chariot robots. |
| `Simulatie` | Unity simulation for simulated robots and physical robot visualization. |

## Getting started

Install the components in this order:

1. **Server** — start the shared WireGuard and ROS 2 infrastructure. See `Server/README.md`.
2. **Tracking-module** — connect the tracking laptop to WireGuard and start the AprilTag tracker. See `Tracking-module/README.md`.
3. **Robots** — flash the Pico W firmware and connect the physical robots to the micro-ROS Agent. See `Robots/README.md`.
4. **Simulatie** — open the Unity project and connect it to the ROS-TCP Endpoint. See `Simulatie/README.md`.
5. **Game-master** — use the Game Master service from the server stack, or run the standalone Game-master deployment when needed. See `Game-master/README.md`.

Top-level configuration that must match across repositories:

| Setting | Current value | Used by |
|---|---:|---|
| ROS domain ID | `0` | Server, Game Master, Tracking Module |
| WireGuard subnet | `10.13.13.0/24` | Server, Game Master, Tracking Module |
| WireGuard server address | `10.13.13.1` | Server and WireGuard clients |
| Unity ROS-TCP port | `10000` | Server and Simulatie |
| micro-ROS Agent port | `8888` | Server and Robots |
| Tracker debug stream | `8080` on tracker, `18080` through server proxy | Tracking Module and Server |
| Shared position flow | Tracking + Unity -> Robot Position Merger -> consumers | Server, Game Master, Tracking Module, Simulatie, Robots |

## User manual

### Normal startup

1. Start the server stack.
2. Start the tracking module and wait until field calibration has completed.
3. Start the Unity simulation and confirm that it connects to the ROS-TCP Endpoint.
4. Power on the physical robots and wait until they publish ready state.
5. Start the game through the Game Master.
6. Monitor the Unity scene, Game Master logs and tracker debug stream.
7. Use pause, resume or reset when needed.

### Game flow

1. Robots publish that they are ready.
2. The Game Master starts a round and randomly selects one runner.
3. The runner moves immediately.
4. Hunters start after their configured delay.
5. Hunters roam while the runner is not visible.
6. Hunters chase when the Game Master marks the runner as visible.
7. The runner flees from nearby hunters and otherwise patrols between field targets.
8. The round ends when a hunter catches the runner or when the runner survives the configured time limit.

## Common configuration

| Parameter | Current value | Effect |
|---|---:|---|
| Game Master runner win time | `300.0` seconds | Runner wins after this duration. |
| Game Master caught distance | `1.2` | Hunter catch distance. |
| Game Master caught FOV | `45.0` degrees half-angle | Hunter must face the runner to catch. |
| Game Master seen distance | `3.0` | Distance for initial runner visibility. |
| Game Master lose distance | `3.5` | Distance for keeping runner visibility. |
| Game Master seen FOV | `20.0` degrees half-angle | Hunter must face the runner to see it. |
| Robot normal movement speed | `0.6 RPS` | Physical robot movement speed. |
| Robot own-position timeout | `500 ms` | Robot stops if its own pose is missing. |
| Robot global-position timeout | `5000 ms` | Robot enters safety reset when all pose updates are missing. |
| Robot field limits | `0.0` to `10.0` on X and Y | Robot movement boundary model. |
| Tracker reference tags | `0` and `1` | Field calibration tags. |
| Tracker robot tags | `2`, `3`, `4`, `5` | Physical robot tag mapping. |
| Tracker camera profile | `sotp_cam` | Camera calibration profile. |
| Unity simulated robot IDs | `101`, `102`, `103`, `104` | Simulated robot identities in the final scene. |

## Actions

| Action | Where | Method |
|---|---|---|
| Start infrastructure | Server | `docker compose up -d --build` |
| Start tracker | Tracking-module | `docker compose -f compose.remote.yaml up -d --build` |
| Flash robot firmware | Robots | Build with `cmake -P setup.cmake`, then flash `build/src/main.uf2`. |
| Start simulation | Simulatie | Open `SampleScene` and press Play. |
| Start game | Game Master | Press Enter in an interactive terminal or send `start`. |
| Pause game | Game Master | Press Space while running or send `pause`. |
| Resume game | Game Master | Press Space while paused or send `resume`. |
| Reset game | Game Master | Press `~` or send `reset`. |
| Show status | Game Master | Send `status`. |
| View tracker stream | Browser | Open tracker port `8080` or server proxy port `18080`. |

## Calibration

### Tracking Module

The tracking module calibrates the field at startup. Keep reference tags `0` and `1` visible until calibration is complete. Robot tags must remain visible to the overhead camera during operation.

### Physical robots

Physical robots do not perform runtime calibration. The firmware must be built with the correct `TAG_NUM`, Wi-Fi credentials and micro-ROS Agent settings.

### Unity

Unity uses the shared coordinate model and does not require camera calibration. Unity X maps to ROS X, and Unity Z maps to ROS Y.

## Top-level connections

```text
Physical robots -> micro-ROS Agent -> ROS 2 graph
Unity -> ROS-TCP Endpoint -> ROS 2 graph
Tracking Module -> ROS 2 graph
Tracking Module + Unity -> Robot Position Merger -> shared robot positions
Game Master -> robot and Unity game commands
Game Master -> runner visibility state
Tracker debug stream -> Server tracker UI proxy -> browser
```
