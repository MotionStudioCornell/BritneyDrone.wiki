Welcome to the BritneyDrone wiki!

### Overview

Britney, our second quadcopter prototype, utilizes a Raspberry Pi Pico-based platform, with the intention of providing students with a hands-on, low-level study experience of a more intricate system.

The design principle is centered on exposing the inner workings of each part of the drone to its learners.

From top to bottom, the design demonstrates how to decode control data from the handheld controller via radio and translate it into control signals for the Electronic Speed Controllers (ESCs). Regarding the IMU sensor, it teaches students how to read data directly from the registers and process or filter that data into a form that is usable.

The entire project relies solely on a pure C implementation using the Pico C SDK, without any external libraries.

### Contents

* [Hardware](https://github.com/MotionStudioCornell/BritneyDrone/wiki/Hardware) : design, parts list, and build instructions

* [Software](https://github.com/MotionStudioCornell/BritneyDrone/wiki/Software) : flight controller components and libraries

* [Development](https://github.com/MotionStudioCornell/BritneyDrone/wiki/Development) : significant project updates

### Authors

Deemo Chen & Megan Wong