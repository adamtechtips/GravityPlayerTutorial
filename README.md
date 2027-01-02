# GravityPlayer Tutorial (Godot)

Step by step notes for building a third person player in Godot, using a `RigidBody3D` so we can fully use Godot's gravity and Jolt Physics. The long term goal is **relative gravity** (walking around planets).

Coming from Unreal? Same here, so there are Unreal comparisons along the way.

## What you need

- [Godot](https://godotengine.org/download) 4.6 or newer
- The test level `ThirdPersonMap_Meshes.fbx`. Part 2 explains where to get it, you don't need Unreal

## Parts

1. [First Setup](01-first-setup.md): project settings, input map, folder structure & naming
2. [Level Setup](02-level-setup.md): import a test level, give it collision, simulate a physics box
3. [Player Setup](03-player-setup.md): the player capsule and the third person camera
4. [Camera](04-camera.md): look around with the mouse or a gamepad
5. [Gravity](05-gravity.md): walk on floors, walls and planets

## What you have at the end

A player capsule with a third person camera, that can walk on floors, walls and all the way around a planet.

![The player walking all the way around a small planet](images/05-gravity/planet-lap.gif)

## Not covered yet

- [ ] Jumping
- [ ] Turning smoothly when the gravity changes
- [ ] Moving between 2 planets with overlapping gravity

## Versions

Written with Godot 4.6, and tested from an empty project with Godot 4.8. The screenshots are a mix of both, so small parts of the editor may look different.
