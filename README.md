# RAIL: technical breakdown

A coil gun charges, fires and breaks a wall. This is a short, illustrated look at how the shot was put together. It contains images and notes only, no source code.

RAIL is a personal project, made in my own time as part of my R&D with AI.

[Film](https://youtu.be/g-R147RR-K0) · [Making of](https://youtu.be/rK8ahkewaBk) · [ArtStation](https://www.artstation.com/artwork/31vwWJ)

![Final, grey and wireframe](images/final-grey-wireframe.jpg)

## The explosion

![The explosion, one layer per row](images/explosion-layers.jpg)

One layer per row: the break, fire and its light, smoke, then the main sparks and debris. Fire and smoke are Houdini pyro, baked to flipbooks.

## The wall

![The wall](images/wall.jpg)

Fractured and simulated in Houdini with Bullet, then played back in Unreal as vertex animation. The top row shows three simulation tests. The film uses variant 3, shown in grey and in the final shot.

## The beam

![The beam in six layers](images/beam-layers.jpg)

Drawn by code in Unreal, in six layers: main bolt, filaments and glow, muzzle plasma, impact arcs, machine arcs, light and sparks.

## Fire and smoke

![Two of the flipbooks](images/fire-and-smoke.jpg)

Two of the flipbooks used in the film, eight frames from each, and the shot. Each colour channel stores light from one direction, so the smoke reacts to the lights in the shot. The fire flipbook is brightened here so it reads.

## The banners

![The banners](images/banners.jpg)

Vellum cloth, baked to a vertex animation texture: 5,949 points over 101 frames. Each pixel stores where a point is in one frame.

## The coil gun

![The coil gun](images/coil-gun.jpg)

Built by script, piece by piece: over 300,000 triangles of procedural geometry. A Tripo mesh was used as a proportion guide, and some of the surface maps derive from its textures.

## Who did what

I set the story, the look and the bar, and reviewed the renders. AI agents (Claude and Codex) wrote the scripts that build, light and render the scene.

Other generative tools: Patina for the floor concrete, and image models for concept and reference. Several steel, concrete and cable surfaces use CC0 materials from Poly Haven and ambientCG.

## Rights

© 2026 AF. All rights reserved. The images are here to be read, not reused.
