# PID-Controlled Multi-Robot Maze Navigation in Webots

A digital control and robotics project focused on the coordinated navigation of two e-puck robots in maze environments using PID control, Wall Following, Depth-First Search, LiDAR, and ground sensors.

## Project Overview

This project implements a navigation and motion-control system for two e-puck mobile robots in the Webots simulation environment.

The robots are required to complete a sequence of dependent tasks in two maze environments. The first robot starts from a predefined position and navigates through the first maze until it reaches a blue tile.

Reaching the blue tile activates the second robot, which starts navigating through the second maze. After completing its route, the second robot returns to the blue tile. Once the second robot reaches the blue tile, the first robot begins returning to its original starting position.

During navigation, whenever either robot passes over a red tile, an alarm must be activated.

At the end of the simulation, the routes traveled by both robots are recorded and displayed as an output image.

## Main Objectives

- Implement PID-based motion control for e-puck robots
- Navigate two robots through separate maze environments
- Coordinate dependent tasks between the robots
- Use Wall Following for local navigation
- Use Depth-First Search for maze exploration
- Detect obstacles using LiDAR sensors
- Detect colored floor tiles using ground sensors
- Activate an alarm when a robot reaches a red tile
- Detect blue tiles as synchronization points
- Return the first robot to its starting position
- Generate a visual representation of the traveled paths
- Improve robot movement accuracy through PID tuning

## Task Sequence

The overall task is performed in the following order:

1. The first robot starts from its predefined position.
2. The first robot navigates through the first maze.
3. The first robot reaches and captures the blue tile.
4. Reaching the blue tile activates the second robot.
5. The second robot starts navigating through the second maze.
6. The second robot completes its assigned path.
7. The second robot returns to the blue tile.
8. Reaching the blue tile activates the return task of the first robot.
9. The first robot returns to its original starting position.
10. The traveled paths of both robots are displayed as the final output.

## PID Motion Control

A PID controller is used to improve the motion accuracy of the robots.

The controller calculates the control signal based on the difference between the desired robot behavior and the measured response.

The three PID components are:

- Proportional action for responding to the current error
- Integral action for reducing accumulated error
- Derivative action for improving damping and reducing rapid changes

Proper tuning of the PID coefficients is required to achieve:

- Smooth movement
- Reduced oscillations
- Accurate wall following
- Improved turning behavior
- Stable navigation
- Reduced path deviation

## Wall Following Algorithm

The Wall Following algorithm allows the robot to navigate by maintaining a suitable distance from one side of the maze wall.

LiDAR or proximity measurements are used to estimate the robot's distance from nearby walls.

The PID controller adjusts the wheel speeds to reduce the wall-distance error and maintain stable motion.

## Depth-First Search

Depth-First Search is used to explore maze paths and manage navigation decisions.

The algorithm explores a path until it reaches a dead end and then returns to the previous decision point to investigate another available path.

DFS is useful for:

- Maze exploration
- Path recording
- Dead-end detection
- Backtracking
- Returning through previously explored paths

## Sensor System

### LiDAR Sensor

The LiDAR sensor is used to detect the surrounding environment and estimate distances from walls and obstacles.

The collected measurements support:

- Obstacle detection
- Wall following
- Turning decisions
- Path navigation
- Collision prevention

### Ground Sensors

Ground sensors are used to identify the color of the tiles under the robot.

They are responsible for detecting:

- Blue synchronization tiles
- Red alarm tiles
- Normal path surfaces

## Multi-Robot Coordination

The two robots perform dependent tasks.

The movement of the second robot depends on the first robot reaching the blue tile. Similarly, the return movement of the first robot depends on the second robot completing its route and returning to the blue tile.

This task dependency requires synchronization between robot states.

Example robot states may include:

- Waiting
- Navigating
- Blue tile reached
- Second robot activated
- Returning
- Mission completed

## Alarm System

Whenever a robot detects a red tile using its ground sensors, the system activates an alarm.

The alarm indicates that the robot has entered a predefined warning area.

## Path Visualization

During the simulation, the positions of the robots are recorded.

After completing the tasks, the traveled routes are displayed as an output image.

The path visualization helps evaluate:

- Navigation accuracy
- Maze coverage
- Robot trajectories
- Turning behavior
- Return-path performance
- Differences between planned and actual motion

## Main Challenges

The main challenges of the project include:

- Coordinating dependent robot tasks
- Accurate PID coefficient tuning
- Reducing oscillations near walls
- Detecting maze intersections
- Distinguishing floor colors
- Managing dead ends and backtracking
- Returning to previously visited locations
- Synchronizing robot activation
- Recording and displaying robot paths

## Results

The simulation results demonstrate that the implemented algorithms successfully allow the e-puck robots to navigate through the maze environments.

The combination of PID control, Wall Following, DFS, LiDAR sensing, and ground-sensor data improves robot movement and navigation accuracy.

The synchronization techniques also allow the two robots to complete their dependent tasks in the required order.

## Technologies and Concepts

- Webots
- e-puck Mobile Robot
- Digital Control
- PID Control
- Mobile Robotics
- Multi-Robot Coordination
- Wall Following
- Depth-First Search
- Maze Solving
- LiDAR
- Ground Sensors
- Path Planning
- Robot Navigation
- Simulation

## Repository Structure

```text
