# Part 1: GravityPlayer Setup & Project Settings

**Date:** 2026-03-22  
**Engine:** Godot 4.6 (Forward Plus), tested in 4.8  
**Project name in Godot:** `GravityPlayer`

[Back to the start](README.md) | [Part 2: Level Setup →](02-level-setup.md)

---

> [!NOTE]
> The GIFs in this tutorial show where to click. A yellow circle is a click, and a yellow label is a key, a right click, a drag or a scroll. They play on their own, so follow the written steps at your own pace.

## Project Setup

- [ ] Create a Godot project called **GravityPlayer** in a folder named `gravity-player`, with the **Forward+** renderer and Version Control Metadata set to **Git**. When you type the project name, Godot fills in the folder name `gravity-player` for you. Use **Browse** if you want it somewhere else, then press **Create**
- [ ] Turn on TAA anti-aliasing: `Project` → `Project Settings...` → **Rendering → Anti Aliasing** → check **Use TAA**

  ![Turning on Use TAA](images/01-first-setup/clicks-use-taa.gif)

- [ ] Create a `game` folder inside the project (right click `res://` in the **FileSystem** panel → **Create New** → **Folder...**), so it's `gravity-player/game` like in this screenshot (the `diary` folder is not needed)

  ![Creating the game folder](images/01-first-setup/clicks-game-folder.gif)

  ![The game folder inside the project](images/01-first-setup/create-game-folder.png)

A new project in Godot 4.8 already comes with these, so just check them if you use an older version:

- Physics engine set to **Jolt Physics**
- **D3D12** rendering driver on Windows
- `.gitignore` and `.gitattributes`

---

## Input Map

- [ ] Open `Project` → `Project Settings...` → **Input Map** tab
- [ ] For each action below: type the name in **Add New Action** and press **Add**. Then press the **+** on the right side of that action, press the key (or move the stick), and press **OK**
- [ ] Most actions need both a key and a stick direction, so press the **+** again to add the second one

  This is `MoveForward`, with **W** and the left stick. Do the same for the others:

  ![Adding MoveForward with the W key and the left stick](images/01-first-setup/clicks-input-map.gif)

> [!TIP]
> No gamepad plugged in? After pressing **+**, type `Left Stick` or `Right Stick` in **Filter Inputs** and pick the direction from the list. Or skip the gamepad for now, parts 2 and 3 don't use any input yet.

| Action         | Keyboard | Gamepad           |
| -------------- | -------- | ----------------- |
| `MoveForward`  | W        | Left stick up     |
| `MoveBackward` | S        | Left stick down   |
| `MoveLeft`     | A        | Left stick left   |
| `MoveRight`    | D        | Left stick right  |
| `LookUp`       | —        | Right stick up    |
| `LookDown`     | —        | Right stick down  |
| `LookLeft`     | —        | Right stick left  |
| `LookRight`    | —        | Right stick right |
| `Jump`         | Space    | —                 |

---

## Godot Project Structure (Recommendation only)

### Simple Rule: Put Everything for One Feature in One Folder

If you're working on "Player", all player files go in `/player/`. If you're working on "Planets", all planet files go in `/planets/`.

**Shared stuff only** (models, textures, sounds) go in `/assets/`.

#### Pattern: Base / Components / Variants

For complex systems like ships and vehicles, use this structure:

```
feature/
├── feature_base.tscn        # Base class (root level)
├── feature_scripts/         # Folder containing all scripts of the feature
│   ├── feature_base.gd      # Base class script
│   └── feature_subfunction.gd  # Sub class scripts
├── feature_components/      # Reusable functionality scripts
│   ├── feature_controller.gd
│   └── feature_physics.gd
└── feature_variants/        # Specific types (inherit from base)
    ├── feature_variant_a.tscn
    └── feature_variant_b.tscn
```

**Why?**
- Base files at root = easy to find
- Feature Scripts = Very useful to split up complex scene/feature so it's more manageable
- Components folder = reusable scripts for that system only
- Variants folder = all specific types in one place


---

### Naming Convention

#### Prefixes: Level vs Actor

In Unreal, `.umap` = level, `.uasset` = actor. In Godot, **everything is `.tscn`**. Use prefixes to differentiate:

| Type | Prefix / suffix | Example | Unreal Equivalent |
|------|--------|---------|-------------------|
| **Level** | `level_` | `level_station_alpha.tscn` | Map (.umap) |
| **Actor/Prefab** | None | `player.tscn`, `ship_fighter.tscn` | Blueprint Actor |
| **UI Screen** | `ui_` | `ui_main_menu.tscn` | Widget Blueprint |
| **Base/Parent** | `_base` suffix | `ship_base.tscn` | Parent Blueprint |

**Examples:**

```text
# Levels (contain other scenes, loaded at runtime)
level_main.tscn            # Main game level
level_station_alpha.tscn   # Space station level
level_asteroid_field.tscn  # Asteroid field level
level_menu.tscn            # Menu scene (contains ui_main_menu.tscn)

# Actors/Prefabs (instanced inside levels)
player.tscn                # Player prefab
ship_fighter.tscn          # Ship prefab
station_console.tscn       # Station prop prefab

# UI Screens
ui_main_menu.tscn          # Main menu widget
ui_hud.tscn                # HUD widget
ui_pause_menu.tscn         # Pause menu widget

# Base classes (for inheritance)
ship_base.tscn             # Parent ship, others inherit from this
weapon_base.tscn           # Parent weapon
```

---

[Back to the start](README.md) | [Part 2: Level Setup →](02-level-setup.md)
