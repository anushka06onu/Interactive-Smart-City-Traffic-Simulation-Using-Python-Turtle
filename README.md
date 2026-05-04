# City Traffic Simulation using Python Turtle

A 2D animated **City Traffic Simulation** built with **Python Turtle Graphics**, demonstrating core **Computer Graphics concepts**, **drawing algorithms**, **2D transformations**, and **real-time animation logic** in an interactive traffic environment.

This project simulates a smart city road intersection with:

* Moving vehicles
* Functional traffic signal system
* Pedestrian crossing
* User-controlled vertical car
* Buildings, roads, trees, and park environment

It was developed as a **Computer Graphics Lab Project** to demonstrate practical implementation of graphical algorithms and animation logic using Python.

---

## Screenshots

![Simulation Scene](screenshots/simulation-output.png)
*Figure 1: Real-time City Traffic Simulation Output*

---

## Project Overview

This project creates a complete 2D traffic simulation scene using Python’s built-in `turtle` graphics module.

The simulation represents a city intersection where:

* Multiple cars move automatically on horizontal roads
* A manually controlled car moves on the vertical road
* Traffic lights control vehicle flow
* Pedestrians cross the road only when allowed
* The scene includes buildings, trees, road markings, sidewalks, and a roundabout park

The project focuses on combining **graphics algorithms**, **transformations**, and **real-time animation** into a single interactive simulation.

---

## Features

* **2D City Traffic Simulation:** A comprehensive urban environment.
* **Real-time Traffic Signal Control:** Dynamic signaling system (Green/Yellow/Red).
* **Automatic Traffic:** Horizontal cars move autonomously with signal awareness.
* **Manual Control:** User-controlled vertical car using keyboard arrows.
* **Pedestrian Interaction:** Pedestrians cross roads safely during red signals.
* **Collision-aware Logic:** Vehicles stop at boundaries and obey signals.
* **Environment Rendering:** Detailed buildings, parks, and road markings.
* **Algorithm-based Drawing:** Implementation of standard graphics algorithms.

---

## Technologies Used

* **Python 3**
* **Turtle Graphics**
* **Math Module**

---

## Concepts Implemented

### Computer Graphics Concepts
* 2D coordinate system
* Object-based scene rendering
* Primitive shape drawing
* Polygon construction
* Real-time redraw cycle
* Layered scene composition

### Graphics Algorithms Used
* **DDA Line Algorithm** → Used for dashed lane markings
* **Midpoint / Parametric Circle Logic** → Used for wheels, trees, signals, and roundabout
* **Polygon Raster Logic** → Used for cars, traffic lights, and buildings
* **Custom Ellipse Drawing** → Used for tree leaves and decorative objects

### 2D Transformations Applied
* **Translation** → Moving cars, humans, traffic lights, and objects
* **Rotation** → Rotating cars and traffic lights
* **Scaling** → Resizing circles and ellipses
* **Coordinate Transformation** → Converting local object points into world coordinates

### Animation Logic
* Timer-based animation loop using `screen.ontimer()`
* Frame redraw using `screen.update()`
* Traffic signal state machine
* Position update logic for moving vehicles
* Controlled pedestrian movement
* User keyboard interaction

---

## Project Structure

```bash
City-Traffic-Simulation/
│
├── Simulation.py              # Main Python source code
├── README.md                  # Project documentation
├── screenshots/               # Project output screenshots
│   └── simulation-output.png
└── report/                    # Academic project report (Coming Soon)
```

---

## Core Logic

### 1. Scene Rendering
The scene is divided into:
* **Static Scene:** Roads, Buildings, Trees, Park, Road markings, Sidewalks.
* **Dynamic Scene:** Moving cars, Traffic lights, Pedestrians, Manual user car.

Static objects are drawn once per frame as background, while dynamic objects are updated every frame to simulate movement.

### 2. Traffic Signal System
The traffic signal works as a **finite state machine** using:
* `signalState` (0: Green, 1: Yellow, 2: Red)
* `directionControl`
* `timer_count`

Logic:
* Green stays active for a fixed duration.
* Yellow appears as a transition.
* Red stops traffic.
* Direction changes after a full cycle.

### 3. Vehicle Movement Logic
#### Automatic Cars
* Left-to-right cars move using `x += TRAFFIC_STEP`.
* Right-to-left cars move using `x -= TRAFFIC_STEP`.
* Cars stop at signal boundaries when red and continue when green.
* Reset to starting point when exiting the screen.

#### Manual Car
The user controls one vertical car:
* **Up Arrow** → Move up
* **Down Arrow** → Move down
* **Left Arrow** → Switch left lane
* **Right Arrow** → Switch right lane

Manual car obeys lane boundaries, road limits, and traffic signal rules.

### 4. Pedestrian Logic
A pedestrian crosses only when horizontal traffic becomes red and the crossing is safe.
Movement: Moves upward, waits, and returns downward.

### 5. Object Drawing Logic
#### Cars
Each car consists of a body rectangle, top polygon, and circular wheels, rotated using transformation logic.
#### Trees
Contains a rectangular trunk and a circular/elliptical leaf crown.
#### Traffic Lights
Consists of a pole, signal box, and 3 colored lights that change dynamically.

---

## Algorithms Used in Code

### DDA Line Algorithm
Used for dashed road lane markings.
```python
def dda_dashed(x1, y1, x2, y2, dash=10, gap=10):
```
Calculates incremental points between two endpoints to create dashed segments.

### Rotation Transformation
Used for rotated cars and traffic signals.
```python
def rotate_point(x, y, angle_deg):
```
Rotates object coordinates around the origin using cosine and sine.

### Translation Transformation
```python
def transform_points(points, tx=0, ty=0, angle=0):
```
Moves local object coordinates into world positions.

---

## User Controls

| Key | Action |
| :--- | :--- |
| **Up Arrow** | Move car upward |
| **Down Arrow** | Move car downward |
| **Left Arrow** | Switch to left lane |
| **Right Arrow** | Switch to right lane |

---

## Learning Outcomes
* 2D graphics rendering and coordinate systems.
* Practical implementation of drawing algorithms and transformations.
* Real-time animation loops and event handling.
* Modular and structured graphics programming.

---

## Academic Relevance
This project was developed for a **Computer Graphics Lab** course to demonstrate:
* Implementation of graphics algorithms.
* Transformation techniques and interactive scene design.
* Animation and rendering logic.

---

## Future Improvements
* Collision detection between vehicles.
* Multiple pedestrians and vehicle turning logic.
* Day/night mode and traffic density control.
* Upgrade to OpenGL or Pygame.
* Smart signal AI system.

---

## How to Run

1. Install Python 3.
2. Clone this repository.
3. Run the simulation:

```bash
python Simulation.py
```

---

## Author

**Fateha Hossain Anushka**
Computer Science & Engineering
Computer Graphics Lab Project