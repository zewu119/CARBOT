# CARBOT

An autonomous racing stack built on CARLA, combining real-time control, path planning,
and scenario simulation for high-speed track driving. The project includes a modular
agent, replayable scenarios, and utilities to benchmark planning and control strategies.

## Highlights
- Real-time vehicle control loop with sensor integration.
- RRT-based path planning and obstacle avoidance experiments.
- Scenario generator for repeatable testing under traffic and hazards.
- Track waypoints and tooling for quick map switching.

## Project Structure
- `GRAIC-main/Race/agent.py` - Core driving policy and control logic.
- `GRAIC-main/Race/automatic_control_GRAIC.py` - Simulator loop, world setup, sensors.
- `GRAIC-main/Race/scenario.py` - Scenario orchestration and dynamic obstacles.
- `GRAIC-main/Race/wrapper.py` - One-command runner for controller + scenarios.
- `GRAIC-main/Race/waypoints/` - Track waypoint data.
- `GRAIC-main/Race/RRT_*` - RRT planning experiments and variants.
- `GRAIC-main/Race/logs/` - Runtime logs and outputs.

## Quick Start
1. Start the CARLA server (ensure `CARLAUE4` is running).
2. Install dependencies:
   ```bash
   python3 -m pip install numpy pygame
   ```
3. Launch the controller and scenario runner:
   ```bash
   cd GRAIC-main/Race
   python3 wrapper.py
   ```

## Map Selection
Edit `GRAIC-main/Race/wrapper.py` and set the `map` variable to one of:
`t1_triple`, `t2_triple`, `t3`, `t4`, `shanghai_intl_circuit`.

## Development Notes
- Implement your driving strategy in `agent.py`.
- Run the controller alone (no scenarios):
  ```bash
  python3 automatic_control_GRAIC.py --sync -m t3
  ```

