# Part 5: GravityPlayer Gravity & Walking

**Engine:** Godot 4.6 (Forward Plus), tested in 4.8  
**Project name in Godot:** `GravityPlayer`

[← Part 4: Camera](04-camera.md) | [Back to the start](README.md)

---

In this part the player can walk, walk on walls, and walk around a planet. We do it in small steps, and every step ends with a test. If a test fails, fix it before going on.

## The idea

Every time the gravity changes, 3 things happen:

1. **Find up.** Up is always the opposite of the gravity
2. **Tell the camera.** The gravity script fills in `up` on the camera script from part 4, and axis 1 stands up by itself
3. **Stand the player up** the same way

The gravity script never touches axis 2 and 3. It only *reads* axis 2, to know which way to walk.

## New words in these scripts

| Word | What it means |
|---|---|
| `extends RigidBody3D` | This script is for a `RigidBody3D` node |
| `camera.up` | The `up` inside the camera script. A script can use what's in another node's script, with a dot |
| `_integrate_forces(state)` | Godot runs this every physics step. It's the safe place to move or turn a `RigidBody3D` yourself |
| `state.total_gravity` | Which way the gravity pulls the player right now, and how hard |
| `normalized()` | Keeps the direction of an arrow, but makes its length 1 |
| `@tool` | Also run this script in the editor, not only in the game |

The other words are explained in [part 4](04-camera.md#words-youll-see-in-the-script).

---

## Step 1: Follow the gravity

- [ ] In the FileSystem panel, double click `game/player/player_tpc_gravity.tscn`
- [ ] Click `player_root`. In the Inspector, open **Axis Lock** and check that **Angular X, Y and Z** are on. They stop bumps from tipping the player over. Our script can still turn the player

  <img src="images/05-gravity/axis-lock.png" width="285" alt="Angular X, Y and Z turned on under Axis Lock">

- [ ] Right click `player_root` → **Attach Script...**. These are the same clicks as [in part 4](04-camera.md#step-2-add-the-camera-script), only on another node

  <img src="images/05-gravity/attach-script-menu.png" width="422" alt="Attach Script in the right click menu of player_root">

- [ ] Check that **Path** is `res://game/player/player_tpc_gravity.gd`, and press **Create**

  <img src="images/05-gravity/attach-script-dialog.png" width="496" alt="The Attach Node Script window">

- [ ] Click in the code, press **Ctrl+A**, and paste this over it with **Ctrl+V**:

```gdscript
extends RigidBody3D

@onready var camera: Node3D = $CamPivotManager

var up := Vector3.UP
var test_wall_gravity := false


func _ready() -> void:
	can_sleep = false


# Only for testing: G switches the gravity between the floor and a wall
func _unhandled_key_input(event: InputEvent) -> void:
	if event.is_pressed() and not event.is_echo() and event.keycode == KEY_G:
		test_wall_gravity = not test_wall_gravity
		var direction := Vector3.FORWARD if test_wall_gravity else Vector3.DOWN
		PhysicsServer3D.area_set_param(get_world_3d().space, PhysicsServer3D.AREA_PARAM_GRAVITY_VECTOR, direction)


func _integrate_forces(state: PhysicsDirectBodyState3D) -> void:
	# Up is always the opposite of the gravity
	if state.total_gravity.length() > 0.01:
		up = -state.total_gravity.normalized()
	# Tell the camera, then stand the player up the same way
	camera.up = up
	state.transform.basis = camera.stand_up(state.transform.basis)
```

- [ ] Press **Ctrl+S**
- [ ] There should now be a script icon next to both `player_root` and `CamPivotManager`:

  <img src="images/05-gravity/both-scripts.png" width="286" alt="Script icons next to player_root and CamPivotManager">

**What it does:** `total_gravity` is like Unreal's **Get Gravity Direction**. Multiplied by -1, it becomes "up". The camera and the player both use the same `stand_up()` from the camera script, so they always agree.

### Test it

- [ ] Open `level_player_test.tscn` and press **F6**
- [ ] Press **G**. The player falls onto the wall in front of it, and the camera turns so that wall is now the floor
- [ ] The camera is now very close to the player. **That's correct:** the old floor became a wall right behind you, and the spring arm keeps the camera from going through it. In step 2 we can walk away from it

  <img src="images/05-gravity/wall-camera-close.png" width="600" alt="Right after pressing G, the camera is squeezed close to the player">

- [ ] Look around with the mouse. Left & right should turn around the player, just like on the floor
- [ ] Press **G** again to fall back to the real floor, then **Esc** and **F8**

---

## Step 2: Walk

The only new part is at the very bottom, under `# Walk where axis 2 is pointing`, plus the lines at the top that it needs. Here is the whole script again, so you can't paste it in the wrong place:

- [ ] Press **Script** at the top of the window, and click `player_tpc_gravity.gd` in the list on the left. Careful, `cam_pivot_manager.gd` is in that list too
- [ ] Click in the code, press **Ctrl+A**, and paste this over it with **Ctrl+V**:

```gdscript
extends RigidBody3D

@export var walk_speed := 5.0
@export var acceleration := 30.0

@onready var camera: Node3D = $CamPivotManager
@onready var cam_left_right: Node3D = $CamPivotManager/CamPivot_RotateLeftRight

var up := Vector3.UP
var test_wall_gravity := false


func _ready() -> void:
	can_sleep = false


# Only for testing: G switches the gravity between the floor and a wall
func _unhandled_key_input(event: InputEvent) -> void:
	if event.is_pressed() and not event.is_echo() and event.keycode == KEY_G:
		test_wall_gravity = not test_wall_gravity
		var direction := Vector3.FORWARD if test_wall_gravity else Vector3.DOWN
		PhysicsServer3D.area_set_param(get_world_3d().space, PhysicsServer3D.AREA_PARAM_GRAVITY_VECTOR, direction)


func _integrate_forces(state: PhysicsDirectBodyState3D) -> void:
	# Up is always the opposite of the gravity
	if state.total_gravity.length() > 0.01:
		up = -state.total_gravity.normalized()
	# Tell the camera, then stand the player up the same way
	camera.up = up
	state.transform.basis = camera.stand_up(state.transform.basis)
	# Walk where axis 2 is pointing
	var input := Input.get_vector("MoveLeft", "MoveRight", "MoveForward", "MoveBackward")
	var walk := cam_left_right.global_basis * Vector3(input.x, 0, input.y) * walk_speed
	# Keep it flat on the ground, so we don't fly off small planets
	walk = walk.slide(up)
	# Split our speed in two: falling belongs to the gravity, walking belongs to us
	var falling := state.linear_velocity.project(up)
	var walking := state.linear_velocity - falling
	state.linear_velocity = falling + walking.move_toward(walk, acceleration * state.step)
```

- [ ] Press **Ctrl+S**

This is the finished gravity script.

**What it does:** we use axis 2 for the direction, just like Get Forward Vector and Get Right Vector from `CamPivot_LR` in Unreal. Axis 3 isn't used, so looking up or down doesn't slow you down. `slide(up)` removes the part of the walk that points into the sky or into the ground.

### Test it

- [ ] Open `level_player_test.tscn` and press **F6**
- [ ] Walk with **WASD** and turn the mouse. **W** always goes where the camera looks
- [ ] Press **G**, then hold **W** for a moment. You walk up the wall, and the camera moves back to its normal distance:

  ![Pressing G, then walking up and along the wall](images/05-gravity/wall-walking.gif)

  This is the same walk, seen from the side. You can see the player really stands on the wall:

  ![The same walk, seen from the side](images/05-gravity/wall-from-the-side.gif)

  (The **W** and **G** in the corner only show which key is pressed. They're not in your game.)

- [ ] Careful near the edges: if you walk off, you'll keep falling. Press **F8** and start again

---

## Step 3: Make a planet

### Create the scene

The clicks for all the nodes, in order. The steps are written out below:

![Adding all the planet nodes](images/05-gravity/clicks-planet-nodes.gif)

- [ ] In the FileSystem panel, right click `game` → **Create New** → **Folder...**, and name it `planet`
- [ ] At the top left, press **Scene** → **New Scene**
- [ ] In the Scene panel, press **Other Node**. Type `StaticBody3D` in the search, and press **Create**

  <img src="images/05-gravity/create-node.png" width="600" alt="Searching for StaticBody3D in the Create New Node window">

- [ ] Press **F2** and rename it to `planet_gravity`

Now add its children. **Ctrl+A** always adds a child to the node you have selected, so click the right parent first.

> [!TIP]
> If the parent is already selected (grey), don't click it again, just press **Ctrl+A**. A second click starts renaming it. If that happens, press **Esc**.

- [ ] `planet_gravity` is still selected, so press **Ctrl+A** and add a `MeshInstance3D`. This is what you see
- [ ] Click `planet_gravity` again, press **Ctrl+A**, and add a `CollisionShape3D`. This is the ground you stand on
- [ ] Click `planet_gravity` again, press **Ctrl+A**, and add an `Area3D`. Rename it to `GravityArea` with **F2**. This is the gravity field
- [ ] `GravityArea` is still selected, so press **Ctrl+A** and add another `CollisionShape3D`. This is how far the gravity reaches

  <img src="images/05-gravity/planet-nodes.png" width="286" alt="The planet nodes in the Scene panel">

It must look exactly like this, because the script finds these by name too. You may see a small cube (Godot 4.8) or warning signs (older versions). Both are fine, our script replaces them.

- [ ] Press **Ctrl+S**. Double click the `game` folder, then the `planet` folder, so the path is `res://game/planet`. The file name is already `planet_gravity.tscn`, so press **Save**

  <img src="images/05-gravity/save-planet.png" width="600" alt="Saving planet_gravity.tscn in the planet folder">

### Set the gravity

![Setting Space Override, Point and Point Center](images/05-gravity/clicks-gravity-settings.gif)

- [ ] Click `GravityArea`. In the Inspector, open **Gravity**
- [ ] Set **Space Override** to `Replace`. The other settings are hidden until you do this

  <img src="images/05-gravity/space-override.png" width="432" alt="Choosing Replace in the Space Override list">

- [ ] Turn on **Point**. Now **Point Center** shows up too
- [ ] Check that everything is like this:

| Setting | Value | Why |
|---|---|---|
| **Space Override** | `Replace` | Use this gravity, not the normal one |
| **Point** | On | Pull to a point, not in one direction |
| **Point Center** | `(0, 0, 0)` | The middle of the planet. **The default is `(0, -1, 0)`, so change it** |
| **Gravity** | `9.8` | Same as Earth |

<img src="images/05-gravity/gravity-settings.png" width="285" alt="The finished gravity settings">

This replaces the tags and the For Each Loop from Unreal. Godot already knows which bodies are inside the area, and changes their gravity for us.

### Make it resizable

This works like Unreal's Construction Script: change a number, and the planet updates in the editor.

- [ ] Right click `planet_gravity` → **Attach Script...**. Check that the path is `res://game/planet/planet_gravity.gd`, and press **Create**
- [ ] Click in the code, press **Ctrl+A**, paste this over it with **Ctrl+V**, then press **Ctrl+S**:

```gdscript
@tool
extends StaticBody3D

@export var planet_radius := 10.0:
	set(value):
		planet_radius = value
		update_planet()

## How far the gravity reaches above the surface
@export var gravity_range := 10.0:
	set(value):
		gravity_range = value
		update_planet()


func _ready() -> void:
	update_planet()


func update_planet() -> void:
	if not is_node_ready():
		return
	var mesh := SphereMesh.new()
	mesh.radius = planet_radius
	mesh.height = planet_radius * 2.0
	$MeshInstance3D.mesh = mesh

	var ground := SphereShape3D.new()
	ground.radius = planet_radius
	$CollisionShape3D.shape = ground

	var field := SphereShape3D.new()
	field.radius = planet_radius + gravity_range
	$GravityArea/CollisionShape3D.shape = field
```

- [ ] Go back to the 3D view (**3D** button at the top), then **Scene** → **Reload Saved Scene**. This starts the script in the editor
- [ ] The view may look empty, because we're **inside** the planet now. Click `MeshInstance3D`, hover the mouse over the 3D view, and press **F** to see the whole planet
- [ ] Click `planet_gravity` and change **Planet Radius** in the Inspector. The planet should resize right away. Set it back to `10`

### Give it a pattern

On a plain ball you can't see that you're moving, so let's use the Godot icon for now:

![Adding the material, dragging the icon and setting the scale](images/05-gravity/clicks-planet-pattern.gif)

- [ ] Click `MeshInstance3D`. In the Inspector, open **Geometry**
- [ ] Click `<empty>` next to **Material Override**, and choose **StandardMaterial3D**. A white ball appears there. Click the ball to open its settings
- [ ] Open **Albedo**. Drag `icon.svg` from the FileSystem panel onto the `<empty>` next to **Texture**

  <img src="images/05-gravity/planet-texture.png" width="285" alt="The Godot icon as the Albedo texture">

- [ ] Scroll down and open **UV1**. Click the small **chain icon** next to **Scale** first, otherwise all 3 numbers change together. Then set X to `20` and Y to `10`

  <img src="images/05-gravity/planet-uv-scale.png" width="285" alt="UV1 Scale set to 20, 10, 1 with the chain icon off">

- [ ] Press **Ctrl+S**. The planet should look like this:

  ![The planet with the icon pattern](images/05-gravity/planet-in-editor.png)

### Make a level for it

- [ ] Press **Scene** → **New Scene**, and choose **3D Scene** in the Scene panel
- [ ] Rename the root to `level_planet_test` with **F2**
- [ ] On the toolbar above the 3D view, click the **small arrow next to the sun & globe icons** (three dots in Godot 4.6), and press **Add Sun to Scene**. Open it again, and press **Add Environment to Scene**
- [ ] Press **Ctrl+S**, and save it in the `game/planet` folder as `level_planet_test.tscn`
- Now we put the planet and the player in it. These are the clicks for the next 4 steps:

  ![Dragging the planet and the player into the level, and moving the player up](images/05-gravity/clicks-planet-level.gif)

- [ ] From the FileSystem panel, drag `game/planet/planet_gravity.tscn` onto `level_planet_test` in the Scene panel. Leave its position at `(0, 0, 0)`
- [ ] Drag `game/player/player_tpc_gravity.tscn` onto `level_planet_test` too
- [ ] The player is now in the middle of the planet, so we have to move it out. Click `player_root`, open **Transform** in the Inspector, and set **Position Y** to `12`
- [ ] Click `planet_gravity`, hover over the 3D view and press **F**. The player should be on top of the planet:

  ![The planet level with the player on top](images/05-gravity/planet-level.png)

- [ ] Press **Ctrl+S**

### Walk around it

- [ ] Press **F6**, and hold **W**. You should walk all the way around the planet

  ![The player walking on the planet](images/05-gravity/planet-walking.gif)

- [ ] Want a smaller planet? Click `planet_gravity`, set **Planet Radius** to `3`, and set the **Position Y** of `player_root` to `5`. This is a full lap, seen from outside:

  ![A full lap around a small planet](images/05-gravity/planet-lap.gif)

- [ ] Press **Esc**, then **F8** to stop

Don't press **G** here. It changes the normal gravity, and the planet replaces that anyway.

---

## If something is wrong

| What you see | Fix |
|---|---|
| `Node not found: "CamPivotManager"` | The script is on the wrong node, it belongs on `player_root`. Or the node has a different name |
| `Invalid assignment of property or key 'up'`, or `Nonexistent function 'stand_up'` | `CamPivotManager` doesn't have the camera script from part 4 |
| `Unexpected indent`, or mixed tabs and spaces | Every line inside a function starts with tabs, not spaces. Paste the script again |
| The camera is very close to the player | There's a wall behind you. Walk away from it, or turn the mouse |
| The player doesn't walk | Check that the names in **Project Settings → Input Map** are exactly like part 1, for example `MoveForward` |
| The player tips over | Axis Lock isn't on, see step 1 |
| The planet doesn't show up in the editor | You're inside it. Click `MeshInstance3D` and press **F** over the 3D view |
| The player falls past the planet | **Space Override** isn't `Replace`, or the player starts outside of the gravity range |
| The player flies off a small planet | Check that the line `walk = walk.slide(up)` is in the script. If it is, the planet is too small for your **Walk Speed**, so make the planet bigger or walk slower |
| The player leans a little on the planet | **Point Center** isn't `(0, 0, 0)` |

## Not covered yet

- [ ] Jumping
- [ ] Turning smoothly when the gravity changes (now it snaps)
- [ ] Moving between 2 planets with overlapping gravity
- [ ] Turning the character's body to where it walks (a capsule looks the same from every side)

[← Part 4: Camera](04-camera.md) | [Back to the start](README.md)
