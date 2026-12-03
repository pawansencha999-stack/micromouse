# Micromouse

This is an autonomous maze-solving robot that our three-member team built for the Actuators and Drives course in Semester 2 of the B.Tech in Automation and Robotics Engineering at Amrita Vishwa Vidyapeetham, Coimbatore. The robot explores an unknown maze, maps the walls it finds and reaches the goal using a flood-fill algorithm.

I worked on every part of the build: choosing components, wiring, assembly and programming.

## Hardware

| Part | Role |
|---|---|
| Teensy 4.1 | Main controller |
| N20 gear motors, 6 V, 600 rpm | Drive wheels |
| TB6612FNG dual H-bridge | Motor driver |
| VL53L0X time-of-flight sensors (I2C) | Detect the maze walls |
| 3D-printed base plate, mid plate, top plate and sensor mount | Chassis (STL files in [`cad/`](cad)) |

## How it solves the maze

The robot uses flood fill, the standard approach in micromouse competitions.

1. Every cell in the maze gets a number: its distance in cells from the goal. At the start the robot knows no walls, so the numbers assume an open grid.
2. At each cell the robot reads its sensors and records any walls it finds.
3. When a new wall blocks a shorter route, the robot recalculates the distances, spreading outwards from the goal like water filling the maze.
4. The robot then moves to the neighbouring cell with the lowest number that has no wall in the way.
5. Steps 2 to 4 repeat until the robot reaches the goal. Once the maze is mapped, the lowest numbers trace the shortest known path from start to goal.

Before choosing flood fill, we compared it with simpler maze-solving methods. The notes are in [`docs/maze-algorithms.md`](docs/maze-algorithms.md).

## Repository contents

| Path | What it holds |
|---|---|
| [`cad/`](cad) | STL files of the 3D-printed chassis parts. GitHub shows each file in an interactive 3D viewer. |
| [`docs/maze-algorithms.md`](docs/maze-algorithms.md) | Comparison of the maze-solving algorithms we considered |

The firmware is not included in this repository.
