# Intelligent Agents for Games

Welcome! This repository contains the Unity and C# examples that accompany *Intelligent Agents for Games*, a book series by Borja López Montilla. If you came here from the book, open an example scene, inspect how its agents are assembled, and follow their components into the source code.

<img src="docs/images/volume-1-cover-en.png" alt="English cover of Intelligent Agents for Games, Volume I: Senses and Movement, by Borja López Montilla" width="300">

## The book series

The series explores how to build agents that perceive a game world, move through it, make decisions, and learn.

- **Volume I — Senses and Movement.** Build agents that sense touch, see, hear, and smell. Explore graph-based scent diffusion and heatmap visualization, steering and obstacle avoidance, and movement smoothing with an invisible guide. Combine steering behaviors in a movement pipeline, build flocks and formations, and study hierarchical pathfinding and navigation meshes.
- **Volume II — Planned.** Decision-making algorithms for game agents.
- **Volume III — Planned.** Machine learning techniques for game agents.

Volume I assumes familiarity with Unity and object-oriented C#. The examples let you examine the trade-offs behind each implementation and see what happens when you change the setup.

## Open the project

1. Clone this repository and install Git if it is missing. Unity Package Manager uses Git to resolve some dependencies.
2. Install the Unity Editor version listed in [ProjectVersion.txt](ProjectSettings/ProjectVersion.txt). In Unity Hub, add the repository root as an existing project.
3. Open the project and let Unity import the assets and resolve the dependencies in the [package manifest](Packages/manifest.json).
4. Open a scene from [Assets/Scenes](Assets/Scenes), inspect its agents in the Hierarchy, and enter Play mode to observe the example. For a test scenario, run its corresponding Play Mode tests if it needs additional setup.

| To explore | Open |
| --- | --- |
| Hearing and smell | [TestAdvancedSensesYard](Assets/Scenes/TestScenes/TestAdvancedSensesYard.unity) |
| Flocking | [TestFlockingTiledYard](Assets/Scenes/TestScenes/TestFlockingTiledYard.unity) |
| Formations | [TestFormationYard](Assets/Scenes/TestScenes/TestFormationYard.unity) |
| Pathfinding | [TestPathFindingTiledYard](Assets/Scenes/TestScenes/TestPathFindingTiledYard.unity) |

To trace an example, select an agent in the Hierarchy, inspect its configured components in the Inspector, and open the scripts behind those components. Change a parameter in Play mode to see how it affects the behavior.

## Project layout

| Folder | Purpose |
| --- | --- |
| [Assets](Assets) | Source code, scenes, prefabs, tests, and other Unity assets for the examples. |
| [Packages](Packages) | Unity package manifest and lock file for the project's dependencies. |
| [ProjectSettings](ProjectSettings) | Shared Unity project settings, including the Editor version and graphics configuration. |
| [.idea](.idea) | Shared JetBrains Rider project configuration. |
| [Assets/Common](Assets/Common) | Shared test helpers for managing scenes and GameObjects and accessing implementation details in tests. |
| [Assets/Editor](Assets/Editor) | Custom inspectors, property drawers, and Scene view handles for configuring and visualizing components. |
| [Assets/Input](Assets/Input) | Input action assets for the Unity Input System. |
| [Assets/Prefabs](Assets/Prefabs) | Reusable configurations for agents, sensors, behaviors, and supporting objects. |
| [Assets/Scenes](Assets/Scenes) | Example environments and the scenarios under `TestScenes` used to exercise specific features. |
| [Assets/Scripts](Assets/Scripts) | C# implementations of the concepts covered in the book. |
| [Assets/Settings](Assets/Settings) | Universal Render Pipeline assets for 2D rendering. |
| [Assets/Sprites](Assets/Sprites) | 2D artwork used by agents and environments. |
| [Assets/Tests](Assets/Tests) | Edit Mode and Play Mode test suites. |
| [Assets/Tiles](Assets/Tiles) | Tile assets and supporting data for the tiled environments. |

### Scripts

| Folder under `Assets/Scripts` | What to look for |
| --- | --- |
| [Sensors](Assets/Scripts/Sensors) | Touch, ray, cone, circular, volumetric, and whisker sensors. Region-based emitters, sensors, and managers model how sound and smell signals travel through the environment. |
| [SteeringBehaviors](Assets/Scripts/SteeringBehaviors) | Agent movement and behaviors such as seek, flee, pursuit, wander, obstacle avoidance, and path following. This is also where to find weighted blending, priority and dithering, the movement pipeline, and usher-following components. |
| [Groups](Assets/Scripts/Groups) | Flock setup, formation patterns, and fixed, scalable, emergent, and two-level formations, with components for obstacle handling and tactical movement. |
| [Pathfinding](Assets/Scripts/Pathfinding) | Graphs, search algorithms such as breadth-first search, Dijkstra and A*, heuristics, region-based hierarchical search, path smoothing, and navigation mesh integration. |
| [Levels](Assets/Scripts/Levels) | Components that describe the example environments, including courtyard tiles. |
| [Tools](Assets/Scripts/Tools) | Shared targets, ranges, timers, smoothing utilities, and helpers for collision detection and finding cover. |
| [DebugTools](Assets/Scripts/DebugTools) | Sensor debugging and gizmo helpers for visualizing what agents detect. |
| [PropertyAttribute](Assets/Scripts/PropertyAttribute) | Attributes used by the custom Inspector drawers to display help and constrain component references. |

### Prefabs

| Folder under `Assets/Prefabs` | What to look for |
| --- | --- |
| [SteeringBehaviors/Agents](Assets/Prefabs/SteeringBehaviors/Agents) | Configured agents ready to inspect, from simple seek and wander examples to blended steering, formations, and navigation agents. |
| [SteeringBehaviors/Behaviors](Assets/Prefabs/SteeringBehaviors/Behaviors) | Reusable prefab setups for individual behaviors and combinations such as the movement pipeline and weighted blending. |
| [Sensors](Assets/Prefabs/Sensors) | Configured geometric sensors, sound and smell emitters and receivers, and perception managers. |
| [Groups](Assets/Prefabs/Groups) | Flock and formation setups, reusable formation patterns, and managers for obstacles and tactical movement. |
| [Pathfinding](Assets/Prefabs/Pathfinding) | Graphs, pathfinders, heuristics, and smoothing components that can be inspected or assembled into navigation examples. |
| [Tools](Assets/Prefabs/Tools) | Targets, range shapes, timers, and helpers for collision detection and finding cover. |
| [DebugTools](Assets/Prefabs/DebugTools) | The sensor debug prefab. |

### Tests

Open Unity's Test Runner and select **Edit Mode** or **Play Mode**. The [Play Mode tests](Assets/Tests/PlayTests) show how the scenarios are set up and what behavior they expect from sensors, steering, formations, and pathfinding. The [Edit Mode tests](Assets/Tests/EditTests) let you inspect smaller pieces of the implementation.
