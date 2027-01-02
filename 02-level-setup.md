# Part 2: GravityPlayer Level Setup

**Date:** 2026-03-22  
**Engine:** Godot 4.6 (Forward Plus), tested in 4.8  
**Project name in Godot:** `GravityPlayer`

[← Part 1: First Setup](01-first-setup.md) | [Part 3: Player Setup →](03-player-setup.md)

---

## Import a level from the UE ThirdPerson template

In this part we'll set up a level, so at least we have some ground where our player can run around.

- [ ] (Optional) If you have Unreal and are experienced in it: open a ThirdPerson template, select all of the meshes in the ThirdPerson level and export them into fbx. Name the fbx `ThirdPersonMap_Meshes.fbx`
- [ ] If you don't have Unreal, grab `ThirdPersonMap_Meshes.fbx` from [this Google Drive folder](https://drive.google.com/drive/folders/1-b95_mdXPWnW5blkIouohCS6_dqL5pdb?usp=sharing)
- [ ] Create the folders `player/levels` inside `game`, and put the fbx into `gravity-player/game/player/levels/`. Then click back on the Godot window: it only imports new files once its window is active again
- These are the clicks for the next 4 steps:

  ![Creating the level, dragging in the fbx, and adding the sun and environment](images/02-level-setup/clicks-import-level.gif)

- [ ] Create a new scene using Node3D (**3D Scene**), and save it as `res://game/player/levels/level_player_test.tscn`
- [ ] Drag `ThirdPersonMap_Meshes.fbx` onto the root node in the Scene panel, and make sure its position is 0,0,0
- [ ] The view may now be stuck inside a wall. Keep `ThirdPersonMap_Meshes` selected, hover the mouse over the 3D view and press **F** to see the whole level. Scroll to zoom, hold the right mouse button + WASD to fly around (same as Unreal)
- [ ] On the toolbar above the viewport, click the **small arrow next to the sun & globe icons** (in Godot 4.6 it's three dots instead of an arrow). Press **Add Sun to Scene**, then open it again and press **Add Environment to Scene**

  <img src="images/02-level-setup/sun-arrow-menu.png" width="375" alt="The menu behind the small arrow, with Add Sun to Scene and Add Environment to Scene">

You should now have a `DirectionalLight3D` and a `WorldEnvironment` in the scene. (Some screenshots below don't show the `WorldEnvironment`, that's fine.)

---

## Make the level have collision, so our player can run around in it

![Selecting all the meshes and creating their collision](images/02-level-setup/clicks-collision.gif)

- [ ] In `level_player_test.tscn`, right click the `ThirdPersonMap_Meshes` node, then check **Editable Children**
- [ ] Select all of the meshes (click the first one, then Shift + click the last one. Don't include the `AnimationPlayer`)
- [ ] Click the red **Mesh** button on the toolbar above the viewport, then **Create Collision Shape...**

  ![The Mesh button and its menu](images/02-level-setup/mesh-button.png)

- [ ] In the dialog, set these and press **Create**:
  - **Collision Shape Placement:** `Static Body Child`
  - **Collision Shape Type:** `Trimesh`

  <img src="images/02-level-setup/collision-dialog.png" width="297" alt="The Create Collision Shape dialog with the placement list open">

> [!IMPORTANT]
> The default placement is `Sibling`. That one creates collision shapes without a `StaticBody3D`: you'll see warning signs, and the player will fall through the floor. If that happened, press Ctrl+Z and pick `Static Body Child`.

- [ ] Every mesh should now have a `StaticBody3D` with a `CollisionShape3D` under it, like this:

  <img src="images/02-level-setup/collision-on-every-mesh.png" width="288" alt="Each mesh has a StaticBody3D and CollisionShape3D">

---

## Test the physics with a blue box

Now let's make sure it works, by changing one of the 2 blue boxes into a simulated object.

### Copy the box out of the fbx

![Copying the blue box, then deleting the original's body and hiding it](images/02-level-setup/clicks-copy-box.gif)

- [ ] Click the blue box `SM_ChamferCube3` and press Ctrl+C. Then click the main parent `Node3D` node and press Ctrl+V

  <img src="images/02-level-setup/copy-mesh-to-root.png" width="312" alt="SM_ChamferCube3 copied under the root node">

- [ ] While at it, rename the main parent node to `level_player_test`
- [ ] The copy is at the very bottom of the Scene panel. There are now 2 nodes with the same name, so be careful which one you're editing
- [ ] The original box is still inside `ThirdPersonMap_Meshes`, in the same place as our copy. So on the **original** `SM_ChamferCube3`:
  - delete the `StaticBody3D` under it
  - hide it with the eye icon
- [ ] Collapse `ThirdPersonMap_Meshes` with the small arrow next to it. The list is a lot shorter now, and the only `SM_ChamferCube3` you see is our copy

### Turn the copy into a RigidBody3D

![All the steps to turn the copy into a RigidBody3D](images/02-level-setup/clicks-rigidbody.gif)

- [ ] 1. In our copy, drag the `StaticBody3D` out onto the root node, so it's no longer under `SM_ChamferCube3`
- [ ] 2. Right click that `StaticBody3D` → **Change Type...**, and change it into `RigidBody3D`

  ![Change Type into RigidBody3D](images/02-level-setup/change-type-rigidbody3d.png)

  (In this screenshot the mesh was already moved. Yours is still outside of the body, that's the next step.)

- [ ] 3. Drag `SM_ChamferCube3` onto it, so the mesh becomes its direct child
- [ ] 4. Delete the old `CollisionShape3D`. It has a warning sign now, because its trimesh shape is only meant for things that don't move, like our level. A moving body needs a simple shape, so we'll add a new one

  ![The new hierarchy](images/02-level-setup/new-hierarchy.png)

- [ ] 5. Right click the body → **Add Child Node...** → select `CollisionShape3D`

  ![CollisionShape3D shows a warning](images/02-level-setup/collisionshape3d-warning.png)

- [ ] 6. In the Inspector, make sure **Shape** is a `BoxShape3D`. The default size (1 m) already fits the box
  - **Godot 4.8** already fills in a `BoxShape3D` for you, so there's nothing to do
  - **Older versions** leave it empty and show a warning sign like above. Set it to `BoxShape3D` and the warning will be gone

  ![Setting the shape to BoxShape3D](images/02-level-setup/set-boxshape3d.png)

- [ ] 7. Rename the body to `RigidBody3D`, so the name matches the actual node. Not necessary, just for neatness sake

  ![The final RigidBody3D](images/02-level-setup/final-rigidbody.png)

### See it fall

The box already sits on the floor, and the level doesn't have a camera yet. So we need 2 small things to actually see the physics:

- [ ] Select the `RigidBody3D` and set its **Position Y** to `3`
- [ ] Add a temporary `Camera3D` to the root node, with Position `(5.5, 2, 18)` and Rotation `(0, 180, 0)`
- [ ] Save, then run the current scene (F6). The blue box should fall and land on the floor. The game runs inside the editor, in the **Game** tab

  ![The blue box falling](images/02-level-setup/box-falling.gif)

  (The ground in this GIF is darker, that's from the optional step below.)

- [ ] Press **F8** to stop the game
- [ ] **Delete the temporary `Camera3D`** and save. Our player will bring its own camera in part 3

---

## Finishing touches (optional)

- [ ] Make the level a bit wider by dragging things around. Especially the ground (`SM_Cube`), can just scale it so it covers a wider area
- [ ] Change the ground color into a darker grey: select `SM_Cube`, then in the Inspector go to **Geometry → Material Override**, create a new `StandardMaterial3D` and change **Albedo → Color**

  ![A darker color for the ground](images/02-level-setup/darker-ground.png)

- [ ] Don't forget to save

[← Part 1: First Setup](01-first-setup.md) | [Part 3: Player Setup →](03-player-setup.md)
