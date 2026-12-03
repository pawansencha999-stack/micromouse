# Maze-solving algorithms we compared

A micromouse has to find its way from a corner of the maze to the goal in the centre, and then repeat that run as fast as possible. These notes summarise the algorithms we considered and why we chose flood fill.

## Summary

| Algorithm | Memory needed | Always reaches the goal? | Finds the shortest path? | Suits a micromouse? |
|---|---|---|---|---|
| Random mouse | None | Eventually, but it can take a very long time | No | No |
| Wall follower | None | Only if the goal is connected to the outer wall | No | No |
| Pledge | A turn counter | Only for exits on the maze's outer edge | No | No |
| Trémaux | Marks on every passage it uses | Yes | No | Partly |
| Flood fill | A distance value and wall map for every cell | Yes | Yes, once the maze is explored | Yes |

## Random mouse

The robot follows the current passage until it reaches a junction, then picks a direction at random. It needs no memory and is trivial to program. In a finite maze it will reach the goal eventually, but the time this takes has no useful upper limit, so it is only a baseline for comparison.

## Wall follower

The robot keeps one hand, left or right, on a wall and follows it. This needs no memory and suits simple sensors. It always works when every wall is joined to the outer boundary. If the goal sits next to a wall section that is not connected to the boundary, the robot circles that section forever. Competition micromouse mazes put the goal in the centre for exactly this reason, so the wall follower cannot solve them.

## Pledge algorithm

The Pledge algorithm adds a counter to the wall follower. The robot picks a preferred direction and moves straight until it meets a wall. It then follows the wall, adding to the counter for each turn one way and subtracting for each turn the other way. It leaves the wall only when it faces the preferred direction again and the counter is back at zero. This lets it escape from obstacles that would trap a plain wall follower, so it reliably finds an exit on the outer edge of the maze. It cannot be used to reach a goal inside the maze, such as the centre.

## Trémaux's algorithm

The robot marks each passage entrance as it uses it. At a junction it prefers unmarked passages, turns back when it reaches a dead end or a junction it has already visited, and never enters a passage marked twice. This is a depth-first search of the maze. It is guaranteed to reach the goal, and every passage is walked at most twice, once in each direction. The route it finds is not necessarily the shortest one.

## Flood fill

Each cell stores its distance from the goal and the walls found around it. The robot always moves to the neighbouring cell with the lowest distance. Whenever it finds a new wall, it recalculates the distances. Once the maze is explored, the distances lead along the shortest known path. It needs more memory and processing than the methods above, but a 16 × 16 maze is small enough for a microcontroller such as the Teensy 4.1. Because it handles a centre goal and gives a short path for the fast run, we used flood fill.
