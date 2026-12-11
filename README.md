# Forest Fire Detection Simulation

![Java](https://img.shields.io/badge/Java-Concurrency-B07219?style=flat-square) ![Simulation](https://img.shields.io/badge/Project-Simulation-333333?style=flat-square)

A Java simulation of forest fire monitoring using concurrent sensor tasks, randomized fire events and a central response mechanism.

## Overview

The forest is represented by a shared two-dimensional grid. Sensor tasks monitor positions, react to fire events and notify neighboring sensors. A control center handles fire notifications and updates the simulated forest state.

The project explores concurrent programming and coordination of multiple components accessing shared data. It is a software simulation, not a real-world fire detection or emergency response system.

## Features

- A 30 × 30 grid representing the forest.
- Concurrent sensor monitoring using Java threads.
- Random fire generation and scheduled execution.
- Neighbor-to-neighbor notification of detected events.
- Coordinated access to the shared grid using locks and conditions.
- Console visualization and simulated fire suppression.

## Architecture

| Component | Responsibility |
| --- | --- |
| `Main.java` | Initializes the grid and launches sensor, generator and control tasks |
| `SensorNode.java` | Monitors a position, detects events and notifies neighbors |
| `FireGenerator.java` | Schedules and generates fire events |
| `ControlCenter.java` | Receives notifications and updates the grid during suppression |

The conceptual event flow is:

```text
Fire generator → Shared forest grid → Sensor detection
                                          ↓
                              Neighbor notifications
                                          ↓
                                   Control center
                                          ↓
                                  Grid state update
```

## Technical concepts

- Java object-oriented programming and `Runnable` tasks.
- Thread coordination and shared mutable state.
- `ReentrantLock` and `Condition` synchronization primitives.
- `ScheduledExecutorService` for periodic events.
- Grid-based simulation and boundary validation.

## Getting started

Install a Java Development Kit (JDK) and Git, then clone the repository:

```bash
git clone https://github.com/B1lue/Fire-Detection.git
cd Fire-Detection
```

Compile the Java source files and start the simulation:

```bash
javac -d out src/*.java
java -cp out Main
```

Alternatively, open the project in a Java IDE and run `Main.java`. Watch the console for changes to the forest grid. Stop the simulation using your terminal or IDE.

## Future improvements

- Replace the large number of sensor threads with a bounded executor or event-driven simulation.
- Add configurable grid sizes and fire generation intervals.
- Add tests for boundary handling and concurrent state updates.
- Create a graphical visualization of the simulation.
