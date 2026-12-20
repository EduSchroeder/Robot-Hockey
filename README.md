# Robotic Hockey — From Recovered Motors to Competition Robots

**Phoenix Robotics | UNICAMP | 2024–2025**

A low-cost robotic hockey platform developed for university robotics competitions. The project began with eight DC motors recovered from discarded printers and evolved from a cardboard prototype into a fleet of 3D-printed competition robots.

<p align="center">
  <img src="assets/images/first_generation.jpg" alt="First generation of the 3D-printed hockey robot" width="35%">
  <img src="assets/gifs/puck_control.gif" alt="Early test of robot mobility and puck handling" width="35%">
</p>
<p align="center"><em>First 3D-printed robot and early functional testing — August 2024.</em></p>

## Project Overview

Our robotics team wanted to compete in robotic hockey, but we did not have all the required components, especially suitable motors. Rather than waiting for new hardware, I decided to explore what we already had and develop a robot around those constraints.

I led the engineering development, from the selection of components and materials to mechanical design, prototyping, integration and functional testing. The robots were developed within the university team and competed as a team project.

**Key engineering areas:** mechanical design, reverse engineering, rapid prototyping, design for additive manufacturing, differential-drive robotics and hardware integration.

## 1. Engineering Under Constraints

The team could initially borrow batteries and electronics, but motors were a major obstacle. I remembered having dismantled old printers several years earlier and recovered eight DC motors from them.

The motors were relatively large, but small enough to fit within the intended robot. Their specifications were unknown: I could not find a datasheet using the references printed on them, and I did not have access to equipment to measure their torque or rotational speed.

Instead of attempting to select motors using unavailable specifications, I decided to evaluate their suitability through a functional prototype. The objective was to determine whether the recovered motors could provide practical locomotion and puck-handling performance before committing to a complete mechanical design.

## 2. Reverse Engineering and Transmission Design

Another challenge was that each motor had a metal pinion firmly attached to its shaft. I could not remove it, so I designed a transmission around the existing pinion.

The pinions had inclined teeth consistent with a helical gear geometry. I reverse-engineered their shape and iterated on a compatible larger gear that could be manufactured using 3D printing.

The drivetrain also required:

- A custom wheel hub to connect the wheel to the driven gear.
- A printed support for the motor and wheel.
- Slotted motor mounting holes to adjust the center distance between the gears.
- Adjustable gear engagement to compensate for dimensional inaccuracies in the printed parts.

This approach allowed me to reuse both the motors and their original metal pinions while manufacturing the remaining transmission components at low cost.

<p align="center">
  <img src="assets/images/cardboard_transmission.jpg" alt="Side view of the metal pinion and printed gear transmission" width="48%">
  <img src="assets/images/cardboard_drivetrain.jpg" alt="Top view of the recovered DC motors and custom gear reduction" width="48%">
</p>
<p align="center"><em>Original metal pinions meshing with custom 3D-printed gears, mounted on the first prototype.</em></p>

## 3. Proof of Concept — Cardboard Prototype

Before printing a complete chassis, I built a low-cost prototype using cardboard, custom printed drivetrain supports and improvised wheels made from cut EVA foam.

The prototype integrated the two motors, the custom transmission and the available control electronics. A basic front geometry was cut into the cardboard to test puck handling.

The goal was to validate the concept experimentally while keeping manufacturing time, material consumption and cost low. Successful functional tests gave me the confidence to proceed with a fully designed robot.

<p align="center">
  <img src="assets/images/cardboard_prototype.jpg" alt="Functional cardboard prototype with improvised EVA wheels" width="65%">
</p>
<p align="center"><em>First functional prototype — July 2024.</em></p>

<p align="center">
  <img src="assets/images/remote_control_test.jpg" alt="DualShock controller during early radio-control testing" width="30%">
</p>
<p align="center"><em>Early remote-control testing.</em></p>

## 4. First-Generation Mechanical Design

After validating the drivetrain concept, I designed the complete robot in Autodesk Fusion 360.

The chassis was designed to integrate:

- The recovered motors and custom gear transmission.
- Wheel supports and bearings.
- A front geometry intended to guide and control the puck.
- Internal space for the battery and control electronics.
- A sliding cover for quick access to the internal components.

The parts were designed with 3D printing in mind, taking into account manufacturing constraints, assembly and the practical need to make repairs or adjustments between tests.

The first printed version retained the low-cost approach of the cardboard prototype but integrated the drivetrain and other components into a purpose-built mechanical structure.

## 5. Design Evolution

The robot continued to evolve after the initial tests. The following photographs document later chassis configurations, drivetrain integration and electronics used during development.

<p align="center">
  <img src="assets/images/mechanical_evolution.jpg" alt="Two later hockey robots with visible motors and wheel assemblies" width="48%">
  <img src="assets/images/chassis_variations.jpg" alt="Yellow and black chassis with different front geometries" width="48%">
</p>
<p align="center"><em>Different chassis and drivetrain configurations — February 2025.</em></p>

<p align="center">
  <img src="assets/images/electronics.jpg" alt="Electronic modules and wiring used during development" width="36%">
  <img src="assets/images/later_generation.jpg" alt="Later yellow hockey robot with an additional front mechanism" width="36%">
</p>
<p align="center"><em>Electronics and a later mechanical configuration — 2025.</em></p>

Detailed explanations of these later iterations and the competition hardware will be added as the documentation is expanded.

## 6. Competition Results

The team's first participation in robotic hockey resulted in **4th place out of 10 teams**. Subsequent improvements helped the team progress to a **national title**.

The project demonstrates how experimental validation, iterative design and the reuse of available components can turn a limited initial set of resources into a competitive robotic platform.

## Author

**Eduardo Schroeder** — Mechanical design, component selection, prototyping and testing.

Developed as part of the UNICAMP robotics team.
