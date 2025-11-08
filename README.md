# 3D Metaballs Physics Prototype

A web-based 3D liquid metal physics simulation using Three.js and marching cubes algorithm.

## Features

- **3D Environment**: Square floor with walls and a pyramid obstacle in the center
- **Marching Cubes**: Real-time metaball rendering with smooth liquid appearance
- **Gravity Physics**: Particles fall and settle on surfaces
- **Attraction Force**: Nearby particles attract each other like liquid mercury
- **Merging**: Close particles merge into larger blobs
- **Splitting**: Particles split when hitting sharp edges at high speed
- **Collision Detection**: Realistic bouncing off walls, floor, and pyramid

## How to Run

1. Open `index.html` in a modern web browser
2. The simulation starts automatically with 8 metaballs

## Controls

- **Mouse drag**: Rotate camera view
- **Mouse wheel**: Zoom in/out
- **Add Metaball button**: Add more particles to the simulation
- **Reset Scene button**: Reset to initial state

## Physics Behavior

The metaballs simulate liquid metal (like mercury) with:
- Gravitational pull causing particles to fall
- Attraction between nearby particles
- Merging when particles get very close
- Splitting into smaller drops when hitting pyramid edges at speed
- Damping and restitution for realistic bouncing

## Technical Details

- Built with Three.js for 3D rendering
- Custom marching cubes implementation for smooth metaball surfaces
- Particle-based physics system
- Real-time mesh generation from implicit surface field

## Inspired By

Archer Maclean's Mercury - liquid metal puzzle game physics
