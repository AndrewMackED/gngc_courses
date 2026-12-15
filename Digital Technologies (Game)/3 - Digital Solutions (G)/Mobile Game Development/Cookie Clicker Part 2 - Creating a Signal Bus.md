# Cookie Clicker Part 2 - Creating a Signal Bus
## Introduction
Right now we have the starting point for our game, and we could keep going down the paths we know to keep building it, but it's time to start aiming towards best practice.

If you look back at `clicker.gd` from Part 1, we grabbed our labels using direct relative paths like `@onready var lbl_count: Label = $"../LblCount"`. That’s fine when we only have four nodes in the entire project, but as soon as we start building a proper mobile UI layout, moving labels into containers, or adding upgrade buttons that also need to know how much gold you have, those `../` paths are going to break constantly.

Instead of letting every node reach into every other node's business, we’re going to set up a **Signal Bus**.

## What is a Signal Bus?
You already know how normal Godot signals work; a button emits `pressed`, and you connect it to a script. The catch is that for a normal signal to work, the two nodes usually need a direct reference to each other in the scene tree.

A **Signal Bus** (sometimes called an Event Bus) is just a global script loaded automatically when the game starts (an **Autoload**). We've used Autoload Global scripts before to hold game-wide variables, but this one is going to be enabling communication across the whole game.
Think of it like a radio station:
* `Clicker` doesn't care where `LblCount` lives. When you tap the gold, `Clicker` just broadcasts *"Hey, the player earned 1 gold!"* to the Signal Bus.
* `LblCount` tunes into the Signal Bus, hears the broadcast, and updates its own text.

If we move `LblCount` inside five different UI containers next week for mobile responsiveness, nothing breaks.

## Setting up the Globals
We’re actually going to make **two** global scripts right now so everything stays neat and tidy:
* **`SignalBus`**: Strictly for broadcasting signals (no variables, no game logic).
* **`GameManager`**: You guys already know the drill with a Game Manager—this will hold our actual game data (like `total_gold`) so it isn't stuck inside one specific scene.

### Creating the Scripts
Neither of these needs a scene, just standalone scripts.
1. In the **FileSystem** dock, right-click `res://` (or your `scripts` folder if you're being organized) and select **Create New > Script**.
2. Name the first one `signal_bus.gd`, delete the default `_ready()` and `_process()` functions, and add our two signals:

```gdscript
extends Node

signal gold_earned(amount: int)
signal gold_updated(new_total: int)
```

We’re separating these on purpose:
* `gold_earned` fires whenever something *produces* gold (tapping the rock now, passive units later).
* `gold_updated` fires whenever the player's *total* changes, so the UI knows to refresh.

3. Create a second script in the same folder and name it `game_manager.gd`. All it needs right now is a variable to store `total_gold`
```gdscript
extends Node

var total_gold : int = 0
```

### Registering the Autoloads
For every script in the project to be able to type `SignalBus` or `GameManager` from anywhere, we need to register both as Globals.
1. Open *Project > Project Settings > Globals* (or the **Autoload** tab depending on your Godot 4 subversion).
2. Click the folder icon next to **Path**, select `signal_bus.gd`, make sure **Node Name** is `SignalBus`, and click **Add**.
3. Repeat the exact same thing for `game_manager.gd` with the **Node Name** set to `GameManager`.
4. Check that **Enable** is ticked for both (and leave `SignalBus` above `GameManager` in the list).

![[globals_autoloads.png]]

Depending on your Godot version, it might look a bit more like this, I had to click "Select Script/Scene" to add the script to the autoloads.

## Refactoring the Scene
### Cleaning Up
Before we wire everything up, let’s tidy up our scene tree from Part 1:
* Delete `LblFeedback` - it did its job testing our touch events, so we don't need it cluttering the screen anymore.
* Rename the root `Node2D` to `Main` so it’s clear what it is.
* Make sure `LblCount` has its default text set to `0`.

![[nodes_part2.png]]

### Updating the Clicker
Open `clicker.gd`. We're going to completely replace the first version of the script. This version is just going to tell the SignalBus 

```gdscript
extends Area2D

var click_power: int = 1

func _input_event(viewport, event, shape_idx):
	if event is InputEventScreenTouch:
		if event.pressed:
			SignalBus.gold_earned.emit(click_power)
```

Look how clean that is. `clicker.gd`is only doing it's job, and doesn't care about any labels!

### Wiring up the Game Manager (`game_manager.gd`)
Now open up `game_manager.gd`. All it needs to do is listen for `gold_earned`, add that amount to `total_gold`, and broadcast the updated total back out so the UI can refresh.

```gdscript
extends Node

var total_gold: int = 0

func _ready() -> void:
	SignalBus.gold_earned.connect(_on_gold_earned)

func _on_gold_earned(amount: int) -> void:
	total_gold += amount
	SignalBus.gold_updated.emit(total_gold)
```

Notice that our `Main` scene node doesn't even need a script attached yet, our Global manager is handling the state cleanly in the background.

### Connecting the UI (`lbl_count.gd`)
Finally, let's make `LblCount` responsible for updating itself. Select `LblCount`, attach a new script called `lbl_count.gd`, and tune it into the `gold_updated` signal:

```gdscript
extends Label

func _ready() -> void:
	SignalBus.gold_updated.connect(_on_gold_updated)
	# Sync with GameManager right away on startup
	text = str(GameManager.total_gold)

func _on_gold_updated(new_total: int) -> void:
	text = str(new_total)
```

*(Quick tip: Grabbing `GameManager.total_gold` directly inside `_ready()` is a great habit with Autoloads, since Globals load before the main scene, `LblCount` always starts synced up even if we later load saved gold before the scene appears.)*

## Testing It Out
Run the project and tap/click on your gold stone! Every click should bump the counter up by 1.

![[click_count.gif]]

It might feel like we wrote more code just to make a number go up by 1, and right now, we did. The payoff hits next week when we start adding passive units and an upgrade shop—any unit we build can just emit `SignalBus.gold_earned.emit(5)`, `GameManager` will handle the maths, and our counter will update automatically without us touching `clicker.gd` or `lbl_count.gd` ever again.

## Tidy Up!
Before you wrap up today, PLEASE make some folders in your Project Folder and organise your current work. It's going to get messy very soon if you don't!
- Make a Scenes folder, and put your main.tscn in there (or you may have named it game.tscn)
- Make a Scripts folder, and anything with .gd on the end goes in there!