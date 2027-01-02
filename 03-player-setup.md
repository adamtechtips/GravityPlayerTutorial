# Part 3: GravityPlayer Player Setup

**Date:** 2026-03-25  
**Engine:** Godot 4.6 (Forward Plus), tested in 4.8  
**Project name in Godot:** `GravityPlayer`

[← Part 2: Level Setup](02-level-setup.md) | [Part 4: Camera →](04-camera.md)

---

Let's actually start creating our third person controller with relative gravity. This part builds the player scene and its camera. The scripts come later.

## The player body

- [ ] Create a new scene: `Scene` → `New Scene`
- These are the clicks for the root and its collision:

  ![Creating player_root and its capsule collision](images/03-player-setup/clicks-player-body.gif)

- [ ] Choose **Other Node** and pick **`RigidBody3D`** as the ROOT, not CharacterBody3D. The reason is we want to fully utilize Godot's gravity and its Jolt Physics system

  ![RigidBody3D as the root](images/03-player-setup/rigidbody-as-root.png)

- [ ] Rename the root to `player_root`. This name also represents the player in the level scene, so we know which is which at a glance

  ![Renaming the root to player_root](images/03-player-setup/player-root-name.png)

  This is how it will look in the level later. No need to do this yet, we'll put the player in the level at the end of this part:

  <img src="images/03-player-setup/player-root-in-level.png" width="567" alt="How player_root looks in the level scene">

- [ ] Add a `CollisionShape3D` as a child of `player_root`. In the Inspector, click the small arrow next to **Shape** and choose `CapsuleShape3D`. (Godot 4.8 already puts a `BoxShape3D` there, just replace it)

  ![CapsuleShape3D as the collision](images/03-player-setup/capsule-collision.png)

- [ ] Set the Radius & Height to `0.3` m & `1.7` m. Don't see them? Click the `CapsuleShape3D` to open it. (Godot 4.8 already opens it for you, and a click closes it again)

  ![The capsule dimensions](images/03-player-setup/capsule-dimensions.png)

- [ ] Add a `MeshInstance3D` as a child of `player_root` (just so we can see something when we simulate). Set the mesh to `CapsuleMesh`, with the same radius & height. (Same here: Godot 4.8 starts with a `BoxMesh`, replace it)

  ![The capsule mesh](images/03-player-setup/mesh-instance.png)

- Here is the mesh step, and the **Axis Lock** step that comes next:

  ![Adding the capsule mesh and locking the 3 angular axes](images/03-player-setup/clicks-mesh-and-axis-lock.gif)

- [ ] Select `player_root`, and in the Inspector under **Axis Lock**, turn on **Angular X, Y and Z**. Without this the capsule tips over as soon as something bumps into it

---

## The camera nodes

- [ ] Add these nodes, each one as a child of the one above it. `CamPivotManager` goes directly under `player_root`. For each one: select the parent, press Ctrl+A, pick the type, then rename it with F2. The new node is already selected, so you can press Ctrl+A again right away for the next one

  ![Adding all 6 camera nodes](images/03-player-setup/clicks-camera-nodes.gif)

| # | Node name | Type | What it's for |
|---|---|---|---|
| 1 | `CamPivotManager` | `Node3D` | The base, kinda like the manager. This is where we'll attach the camera script |
| 2 | `CamPivot_RotateLeftRight` | `Node3D` | Panning, rotating left & right |
| 3 | `CamPivot_RotateUpDown` | `Node3D` | Tilt, looking up & down |
| 4 | `SpringArm3D_Backward` | `SpringArm3D` | Pushes the camera backwards |
| 5 | `SpringArm3D_Sideway` | `SpringArm3D` | Pushes the camera sideways |
| 6 | `Camera3D` | `Camera3D` | The camera itself |

Panning and tilt are separate because we want to base our movement on the panning node, so the direction of the force doesn't get interfered with by looking up & down.

- [ ] Set these values:

| Node | Position | Rotation | Spring Length |
|---|---|---|---|
| `SpringArm3D_Backward` | `(0, 0, 0)` | `(0, 0, 0)` | **1.5** m |
| `SpringArm3D_Sideway` | `(0, 0, 1.5)` | `(0, 90, 0)` | **0.5** m |
| `Camera3D` | `(0, 0, 0.5)` | `(0, -90, 0)` | – |

- [ ] On both spring arms, set **Shape** to a new `SphereShape3D`, and set its Radius to `0.2` m. Like before, click the shape if it isn't open yet. This is `SpringArm3D_Sideway` with all of its values. The other nodes work the same way:

  ![Setting the shape, spring length, position and rotation of SpringArm3D_Sideway](images/03-player-setup/clicks-spring-arm.gif)

- [ ] On the `Camera3D`, set the **FOV** to `90`

  <img src="images/03-player-setup/camera-hierarchy.png" width="900" alt="The camera node hierarchy and the camera position in the viewport">

  (The script icons next to `player_root` and `CamPivotManager` are from a later part, yours won't have them yet.)

**Why these rotations?** A spring arm always pushes its child along its own **Z** axis. The first arm isn't rotated, so it pushes straight back. The second one is turned 90° so it pushes to the right. The camera is then turned -90° to look forward again.

**Coming from Unreal?** Unlike UE, Godot only shows a teeny tiny line where the spring arm is traced (see the red arrow in the screenshot). Godot also doesn't snap the child to the end of the spring arm in the editor, it only does that when the game runs. That's why we set the positions ourselves: so what we see in the editor matches the game.

---

## Put the player in the level

![Saving the player, dragging it into the level, setting its position and running it](images/03-player-setup/clicks-player-in-level.gif)

- [ ] Save the scene as `res://game/player/player_tpc_gravity.tscn`. Careful: Godot suggests `player_root.tscn` in the main folder, so change both the folder and the name
- [ ] Open `level_player_test.tscn` and drag `player_tpc_gravity.tscn` onto the root node
- [ ] Set its Position to `(8, 1, 10)`. Don't leave it at 0,0,0: that's right at the corner of the level, and the player falls out of the map

  ![The player in the level](images/03-player-setup/player-in-level.png)

- [ ] Make sure the temporary camera from part 2 is deleted, so the level uses the player's camera
- [ ] Save, then run the current scene (F6). You should see the capsule standing a bit to the left, like this (the ground is lighter if you skipped the optional color step in part 2):

  ![The final result](images/03-player-setup/result.png)

Press **F8** to stop. The player can't move yet. And now we should be ready to script the player controller!

[← Part 2: Level Setup](02-level-setup.md) | [Part 4: Camera →](04-camera.md)
