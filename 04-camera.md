# Part 4: GravityPlayer Camera

**Engine:** Godot 4.6 (Forward Plus), tested in 4.8  
**Project name in Godot:** `GravityPlayer`

[← Part 3: Player Setup](03-player-setup.md) | [Part 5: Gravity →](05-gravity.md)

---

In this part we make the camera script, so we can look around with the mouse or a gamepad. The camera is also made ready for gravity from any direction, which we add in part 5.

We use 2 separate scripts, so each one has only one job:

| Script | On which node | Its job | Part |
|---|---|---|---|
| `cam_pivot_manager.gd` | `CamPivotManager` | The camera | 4 (this one) |
| `player_tpc_gravity.gd` | `player_root` | The gravity and walking | [5](05-gravity.md) |

## The idea: 3 axes

Think of a camera on a tripod. Each axis only cares about the one below it.

| Axis | Like a tripod's | Godot node | Unreal version | What turns it |
|---|---|---|---|---|
| 1 | Legs | `CamPivotManager` | `CamPivot_Gravity` | Gravity only |
| 2 | Turning head | `CamPivot_RotateLeftRight` | `CamPivot_LR` | Mouse left & right |
| 3 | Tilt handle | `CamPivot_RotateUpDown` | `CamPivot_UD` | Mouse up & down |

When the gravity changes we only move the legs. Axis 2 and 3 ride along, because they're children of axis 1.

**Do we need to add more spring arms? No.** The 3 axes are the 3 plain `Node3D` from part 3. The 2 spring arms only hold the camera at a distance, they're not axes.

## Words you'll see in the script

You don't need to learn these first. Copy the script, and come back here when you're curious what a line means.

| Word | What it means |
|---|---|
| `extends Node3D` | This script is for a `Node3D` node |
| `@export` | Shows this number in the Inspector, so you can change it without touching the code |
| `@onready` | Wait until the scene is loaded, then fill this in |
| `get_parent()` | The node above this one. For `CamPivotManager` that's `player_root` |
| `$CamPivot_RotateLeftRight` | Find the child node with this name. `$A/B` means: B, which is inside A |
| `func` | A function, a block of code with a name. The lines that belong to it start with a **tab** |
| `_ready()` | Godot runs this once, when the game starts |
| `_process(delta)` | Godot runs this every frame. `delta` is the time since the last frame |
| `_unhandled_input(event)` | Godot runs this when you move the mouse or press something |
| `Vector3` | 3 numbers: x, y, z. A position or a direction |
| `Basis` | A rotation, stored as 3 arrows: right (x), up (y) and back (z). So `basis.y` is "which way is my up" |
| `Quaternion(a, b)` | The smallest turn that brings arrow `a` to arrow `b` |
| `global_...` | Measured from the world. Without `global_`, it's measured from the parent node |

---

## Step 1: Check the player scene

- [ ] In the **FileSystem** panel (bottom left), double click `game/player/player_tpc_gravity.tscn`
- [ ] In the **Scene** panel (top left), check that the nodes look exactly like this. The scripts find them by name, so the names must match

```text
player_root                          (RigidBody3D)
├── CollisionShape3D
├── MeshInstance3D
└── CamPivotManager                  (Node3D)        axis 1
    └── CamPivot_RotateLeftRight     (Node3D)        axis 2
        └── CamPivot_RotateUpDown    (Node3D)        axis 3
            └── SpringArm3D_Backward (SpringArm3D)
                └── SpringArm3D_Sideway (SpringArm3D)
                    └── Camera3D     (Camera3D)
```

In Godot it looks like this (long names are cut off when the panel is narrow, that's fine):

<img src="images/04-camera/player-nodes.png" width="286" alt="The player nodes in the Scene panel">

If one is missing: click its parent, press **Ctrl+A**, search the type, press **Create**, then rename it with **F2**. If one is under the wrong parent, drag it onto the right one.

- [ ] Click each node, open **Transform** in the **Inspector** (right side), and check these values:

| Node | Position | Rotation | Spring Length |
|---|---|---|---|
| The 3 `CamPivot...` nodes | `(0, 0, 0)` | `(0, 0, 0)` | – |
| `SpringArm3D_Backward` | `(0, 0, 0)` | `(0, 0, 0)` | `1.5` |
| `SpringArm3D_Sideway` | `(0, 0, 1.5)` | `(0, 90, 0)` | `0.5` |
| `Camera3D` | `(0, 0, 0.5)` | `(0, -90, 0)` | – |

---

## Step 2: Add the camera script

All the clicks of this step, in order (yellow circle = click, yellow label = key). The same steps are written out below it:

![Attaching and pasting the camera script](images/04-camera/clicks-attach-script.gif)

Before the **Ctrl+V** in the GIF, copy the script below.

- [ ] Right click `CamPivotManager` (not `player_root`) → **Attach Script...**

  <img src="images/04-camera/attach-script-menu.png" width="483" alt="Attach Script in the right click menu of CamPivotManager">

- [ ] Check that **Path** is `res://game/player/cam_pivot_manager.gd` (Godot usually fills this in for you). Leave the rest as it is, and press **Create**

  <img src="images/04-camera/attach-script-dialog.png" width="496" alt="The Attach Node Script window">

- [ ] The script editor opens with a small example script in it

  ![The new script in the script editor](images/04-camera/new-script.png)

- [ ] Click anywhere in the code, press **Ctrl+A** to select everything, and paste this over it with **Ctrl+V**:

```gdscript
extends Node3D

@export var mouse_sensitivity := 0.003
@export var gamepad_sensitivity := 3.0

@onready var player: Node3D = get_parent()
@onready var cam_left_right: Node3D = $CamPivot_RotateLeftRight
@onready var cam_up_down: Node3D = $CamPivot_RotateLeftRight/CamPivot_RotateUpDown

# Which way is up. The gravity script changes this in part 5
var up := Vector3.UP


func _ready() -> void:
	# Like Absolute Rotation in Unreal: axis 1 no longer follows the player's rotation
	top_level = true
	Input.mouse_mode = Input.MOUSE_MODE_CAPTURED


func _unhandled_input(event: InputEvent) -> void:
	if event is InputEventMouseMotion and Input.mouse_mode == Input.MOUSE_MODE_CAPTURED:
		look(event.relative * mouse_sensitivity)
	elif event is InputEventMouseButton and event.pressed:
		Input.mouse_mode = Input.MOUSE_MODE_CAPTURED
	elif event.is_action_pressed("ui_cancel"):
		Input.mouse_mode = Input.MOUSE_MODE_VISIBLE


func _process(delta: float) -> void:
	look(Input.get_vector("LookLeft", "LookRight", "LookUp", "LookDown") * gamepad_sensitivity * delta)
	# Axis 1: follow the player's position, and stand up
	global_position = player.global_position
	global_basis = stand_up(global_basis)


func look(amount: Vector2) -> void:
	# Axis 2: left & right
	cam_left_right.rotation.y -= amount.x
	# Axis 3: up & down, stops just before 90 degrees
	cam_up_down.rotation.x = clampf(cam_up_down.rotation.x - amount.y, deg_to_rad(-89), deg_to_rad(89))


# Tips a rotation over by the smallest amount, until its up matches our up
func stand_up(current: Basis) -> Basis:
	# Exactly upside down: roll over sideways, so we keep looking the same way
	var tilt := Quaternion(cam_left_right.global_basis.z, PI)
	if current.y.dot(up) > -0.999:
		tilt = Quaternion(current.y, up)
	return (Basis(tilt) * current).orthonormalized()
```

- [ ] Press **Ctrl+S**

This is the finished camera script. We don't have to change it again, also not in part 5.

**What it does:**

- `look()` changes one number on axis 2 and one number on axis 3. This is like `Add Relative Rotation` + `Clamp` in Unreal. In Godot the up axis is **Y**, so left & right is `rotation.y`, and up & down is `rotation.x`
- `top_level` lets axis 1 stop following the player's rotation. It also stops following the position, that's why we copy the position ourselves
- `up` is which way is up. For now it's just the normal up
- `stand_up()` replaces Unreal's **Make Rot from ZX**. It takes the old rotation and tips it over until it matches `up`, so it always knows which way we were facing. You won't see it do anything until part 5

---

## Step 3: Test it

- [ ] In the FileSystem panel, double click `game/player/levels/level_player_test.tscn`, then press **F6** to run it
- [ ] Move the mouse. The camera should turn around the player, and stop before it goes over the top

  ![The camera turning around the player, then up and down](images/04-camera/look-around.gif)

- [ ] Press **Esc** to get the mouse back, then **F8** to stop

> [!TIP]
> Up & down feels inverted? Change `- amount.y` into `+ amount.y`.

The player can't walk yet, that's in part 5.

---

## If something is wrong

| What you see | Fix |
|---|---|
| `Node not found: "CamPivot_RotateLeftRight..."` | A node name or its parent is different from step 1, or the script is on the wrong node. It belongs on `CamPivotManager` |
| `Unexpected indent`, or mixed tabs and spaces | Every line inside a function starts with tabs, not spaces. Paste the script again |
| The camera looks sideways | Check the rotations in step 1 |
| The camera doesn't move | Click the game window once, so it captures the mouse |
| The camera is very close to the player | There's a wall behind you. Turn the mouse |

[← Part 3: Player Setup](03-player-setup.md) | [Part 5: Gravity →](05-gravity.md)
