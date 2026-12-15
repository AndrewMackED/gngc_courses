# Cookie Clicker Part 4 - Designing Unit Upgrades
## Introduction
At the end of Part 3, we had a Pawn and a Monk happily working away next to our Gold Stone—except they showed up on frame one for free, and there was no way to level them up.

Before we build a shop UI in Part 5, we need to design the **upgrade system and economy maths** underneath it. Rather than writing separate upgrade code for Pawns, Monks, and whatever extra units you might add later, we’re going to build a **reusable data-driven upgrade system** using a custom Godot `Resource`.

By the end of this part, each unit will:
* Start unpurchased (`Level 0`) until the player buys them.
* Become exponentially more expensive with every level.
* Increase its gold payout and **animation/work speed** as it levels up.
* Hit **Milestones** every 5 levels that boost its output and **change its colour**.

## Economy Maths: Scaling Without Hardcoding
If you had to manually type out the price and payout for Levels 1 through 100 for every unit in your game, you’d never finish it. Instead, games rely on mathematical formulas to generate endless progression from just a few base numbers.

### 1. Exponential Cost Growth
If a Pawn costs 15 gold at Level 0, and we just added +15 gold each time (15, 30, 45, 60...), your passive income would quickly outpace the cost and break the game's pacing. Instead, clicker games multiply the base cost by a growth factor raised to the current level:

$$\text{Cost} = \text{round}(\text{BaseCost} \times \text{Multiplier}^{\text{Level}})$$

With a `BaseCost` of `15` and a `Multiplier` of `1.15`:
* **Level 0 → 1:** $15 \times 1.15^0 = 15$ gold
* **Level 5 → 6:** $15 \times 1.15^5 = 30$ gold
* **Level 20 → 21:** $15 \times 1.15^{20} = 245$ gold
* **Level 50 → 51:** $15 \times 1.15^{50} = 16,255$ gold

Notice how gentle the curve feels at the start, and how steep it gets later, all controlled by changing a single `1.15` number.

### 2. Milestone Spikes
If upgrading only ever gives a tiny linear bump, players get bored. Adding a **Milestone bonus** every 5 or 10 levels (for example, multiplying total output by `1.5x` and shifting the unit's colour tier every 5 levels) gives players mini-goals to chase.

### Other Common Game-Dev Scaling Formulas
Clicker cost curves are just one example of using compact maths to create depth without extra manual work:

| Formula Type | Example Formula | Where You See It |
| :--- | :--- | :--- |
| **Polynomial Curves** | $\text{XP} = a \cdot \text{Level}^2 + b \cdot \text{Level}$ | RPG leveling systems that get steeper over time without exploding as fast as exponential curves. |
| **Diminishing Returns** | $\text{Reduction} = \frac{\text{Armor}}{\text{Armor} + 100}$ | Armour, cooldown reduction, or crit scaling—lets stats grow infinitely without ever reaching 100% immunity. |
| **Weighted / Seeded RNG** | Cumulative probability weights | Loot drops, enemy wave spawns, or roguelike shop rolls that create replayability from one loot table. |

## Creating a Reusable Upgrade Resource
In Godot, a **Resource** is a lightweight data container (just like `SpriteFrames` or `LabelSettings`). By writing our own custom `Resource` script, we can create `.tres` data files in the Inspector for Pawns, Monks, or any future unit without touching our code.

A bunch of our data and information about our specific units can go in either the unit specific instance of `upgrade_data.gd`, or it can go in that unit's instance of `unit.gd`, so what goes where?
- Anything that is going to be permanent data about that unit type, and is not going to be changed, will go in `upgrade_data`
- Anything that is going to be changed throughout the game will go in `unit`, or it will go in the Game Manager

### Writing `upgrade_data.gd`
1. In the **FileSystem** dock, right-click your `scripts` folder (or `res://`) and select **Create New > Script**.
2. Name it `upgrade_data.gd`.
3. Replace everything in the script with the following:

```gdscript
class_name UpgradeData
extends Resource

@export var unit_id: String = "pawn"
@export var display_name: String = "Pawn"
@export var base_cost: int = 15
@export var cost_multiplier: float = 1.15
@export var gold_per_level: int = 1
@export var speed_per_level: float = 0.08
@export var tier_colours: Array[Color] = [
	Color.WHITE,
	Color.CYAN,
	Color.GOLD,
	Color.MEDIUM_PURPLE
]

func get_cost(current_level: int) -> int:
	return roundi(base_cost * pow(cost_multiplier, current_level))
```

*(Notice `class_name UpgradeData` at the very top, we've used this before, and in this case it registers `UpgradeData` as a custom type inside Godot’s menus so we can create files from it directly.)*

### Creating the Pawn and Monk Data Files
Now let's create two separate data files using our new template:

1. In the **FileSystem** dock, right-click your project folder (or a `resources` folder if you want to stay organised) and select **Create New > Resource**.
2. Search for `UpgradeData` in the popup list, select it, and click **Create**.
3. Save it as `pawn_upgrade.tres`.
4. Double-click `pawn_upgrade.tres` to open it in the **Inspector** and set its values:
   * **Unit Id:** `pawn`
   * **Display Name:** `Pawn`
   * **Base Cost:** `15`
   * **Cost Multiplier:** `1.15`
   * **Gold Per Level:** `1`
   * **Speed Per Level:** `0.08`
1. Repeat steps 1 - 4 to create a second resource named `monk_upgrade.tres` with higher numbers:
   * **Unit Id:** `monk`
   * **Display Name:** `Monk`
   * **Base Cost:** `100`
   * **Cost Multiplier:** `1.18`
   * **Gold Per Level:** `5`
   * **Speed Per Level:** `0.06`

![[upgrade_files.png]]

*(Make sure you press **Ctrl+S** after editing `.tres` files in the Inspector so Godot saves the updated values to disk!)*

## Wiring Upgrades into `SignalBus` and `GameManager`
Next, let's update our two Global scripts so `GameManager` tracks each unit's level, checks if the player can afford an upgrade, and broadcasts when a purchase succeeds.

### Updating `signal_bus.gd`
Open `signal_bus.gd` and add a new signal at the bottom:

```gdscript
extends Node

signal gold_earned(amount: int)
signal gold_updated(new_total: int)
signal unit_upgraded(unit_id: String, new_level: int)
```

### Updating `game_manager.gd`
Open `game_manager.gd`. We’re going to add a `unit_levels` dictionary to track how many times each unit has been upgraded, plus a `try_buy_upgrade()` function that takes *any* `UpgradeData` resource.

```gdscript
extends Node

var total_gold: int = 0
var unit_levels: Dictionary = {
	"pawn": 0,
	"monk": 0
}

func _ready() -> void:
	SignalBus.gold_earned.connect(_on_gold_earned)

func _on_gold_earned(amount: int) -> void:
	total_gold += amount
	SignalBus.gold_updated.emit(total_gold)

func get_unit_level(unit_id: String) -> int:
	return unit_levels.get(unit_id, 0)

func try_buy_upgrade(data: UpgradeData) -> bool:
	var current_level: int = get_unit_level(data.unit_id)
	var cost: int = data.get_cost(current_level)
	
	if total_gold < cost:
		return false
	
	total_gold -= cost
	var new_level: int = current_level + 1
	unit_levels[data.unit_id] = new_level
	
	SignalBus.gold_updated.emit(total_gold)
	SignalBus.unit_upgraded.emit(data.unit_id, new_level)
	return true
```

Look how reusable that is: `GameManager` has zero hardcoded Pawn or Monk prices inside it. Whether we pass in `pawn_upgrade.tres`, `monk_upgrade.tres`, or a brand-new `archer_upgrade.tres` later, the exact same function handles the purchase.

## Updating the `Unit` Scene
Now let's connect `unit.gd` to our new `UpgradeData` resource so our Pawn and Monk react automatically whenever they are upgraded.

### Updating `unit.gd`
Open `unit.gd` and update it so each unit holds an `@export var upgrade_data: UpgradeData` and listens for `SignalBus.unit_upgraded`.

You can actually see that a LOT of our Unit information has now been pushed to the Upgrade Data, rather than it being inside the unit script. This can hopefully keep things nice and neat!

```gdscript
extends Node2D

@export var upgrade_data: UpgradeData
@export var tick_time: float = 2.0

var level: int = 0
var current_gold: int = 1
var speed_multiplier: float = 1.0
var unit_tint: Color = Color.WHITE

@onready var animated_sprite: AnimatedSprite2D = $AnimatedSprite2D
@onready var work_timer: Timer = $WorkTimer

func _ready() -> void:
	work_timer.timeout.connect(_on_work_timer_timeout)
	SignalBus.unit_upgraded.connect(_on_unit_upgraded)
	
	if upgrade_data != null:
		level = GameManager.get_unit_level(upgrade_data.unit_id)
	
	apply_unit_stats()

func _on_unit_upgraded(unit_id: String, new_level: int) -> void:
	if upgrade_data == null or unit_id != upgrade_data.unit_id:
		return
	
	level = new_level
	apply_unit_stats()

func apply_unit_stats() -> void:
	if upgrade_data == null or level <= 0:
		visible = false
		work_timer.stop()
		return
	
	visible = true
	
	# Every 5 levels counts as a Milestone (1.5x gold + new colour tier)
	var milestones: int = floori(level / 5.0)
	var milestone_bonus: float = pow(1.5, milestones)
	
	current_gold = roundi((upgrade_data.gold_per_level * level) * milestone_bonus)
	speed_multiplier = 1.0 + ((level - 1) * upgrade_data.speed_per_level)
	
	var tier_index: int = mini(milestones, upgrade_data.tier_colours.size() - 1)
	unit_tint = upgrade_data.tier_colours[tier_index]
	
	animated_sprite.speed_scale = speed_multiplier
	animated_sprite.modulate = unit_tint
	work_timer.wait_time = tick_time / speed_multiplier
	
	if work_timer.is_stopped():
		work_timer.start()
	if animated_sprite.sprite_frames != null and not animated_sprite.is_playing():
		animated_sprite.play("default")

func _on_work_timer_timeout() -> void:
	SignalBus.gold_earned.emit(current_gold)
```

There is a fair amount in here, so let's point out a couple key elements:
- A few new maths functions we haven't used before:
  - `roundi` for rounding to the nearest integer
  - `floori` for rounding *down* to an integer (which is how we check how many groups of 5 levels we've hit)
  - `pow` for power / exponents (`pow(1.5, 2)` is $1.5^2$)
  - `mini` returns the smaller of two values. We use this with `upgrade_data.tier_colours.size() - 1` to cap our array index so if a player hits Milestone 10, the unit just stays on the last colour instead of crashing the game with an *Index Out of Bounds* error!
- **Filtering the Signal Bus:** Remember how `SignalBus` is like a radio station? When you buy a Pawn, *both* the Pawn and the Monk hear `unit_upgraded` fire. Checking `unit_id != upgrade_data.unit_id` is how the Monk realises *"Oh, that wasn't for me"* and ignores it.
- **Dividing by `5.0` instead of `5`:** In Godot 4, dividing an integer by an integer (`level / 5`) does integer division and throws a yellow warning in the debugger. Using `5.0` forces normal decimal division first before `floori()` chops it back to a whole number.
- **Future-proofing in `_ready()`:** Grabbing `GameManager.get_unit_level(...)` as soon as the unit enters the scene might seem pointless right now since everything starts at `0`, but when we add **Save States** in Part 6, this means your units will automatically wake up at their saved level as soon as the game loads.

### Assigning the Resources in `Main`
Switch back over to `main.tscn`:
1. Click on your `Pawn` node in the Scene tree.
2. In the Inspector, drag `pawn_upgrade.tres` from the FileSystem into the **Upgrade Data** slot, and make sure **Tick Time** is `2.0`.
3. Click on your `Monk` node, drag `monk_upgrade.tres` into its **Upgrade Data** slot, and double check **Tick Time** is set to `3.0`.

## Testing It Out
We aren't building the shop buttons until **Part 5**, so let's attach a quick temporary test script to `Main` (`main.gd`) that lets us press `1` on the keyboard to buy a Pawn upgrade and `2` to buy a Monk upgrade.

Select `Main`, attach a new script called `main.gd`, and add this:

```gdscript
extends Node2D

@export var pawn_upgrade: UpgradeData
@export var monk_upgrade: UpgradeData

func _unhandled_input(event: InputEvent) -> void:
	if event is InputEventKey and event.pressed and not event.echo:
		if event.keycode == KEY_1 and pawn_upgrade != null:
			if GameManager.try_buy_upgrade(pawn_upgrade):
				var lvl: int = GameManager.get_unit_level("pawn")
				print("Pawn upgraded to Lv ", lvl, " | Next cost: ", pawn_upgrade.get_cost(lvl))
			else:
				print("Not enough gold for Pawn!")
		
		elif event.keycode == KEY_2 and monk_upgrade != null:
			if GameManager.try_buy_upgrade(monk_upgrade):
				var lvl: int = GameManager.get_unit_level("monk")
				print("Monk upgraded to Lv ", lvl, " | Next cost: ", monk_upgrade.get_cost(lvl))
			else:
				print("Not enough gold for Monk!")
```

Drag `pawn_upgrade.tres` and `monk_upgrade.tres` into the Inspector slots on `Main`, then hit **Run Project**:
1. When the game starts, both the Pawn and Monk should be hidden because they are `Level 0`.
2. Click the Gold Stone 15 times to get 15 gold, then press **1** on your keyboard—your Pawn should pop into existence and start mining!
3. Keep clicking and upgrading your Pawn to **Level 5**—watch the Output console to see the cost curve ramp up, and watch your Pawn speed up and shift to its Cyan milestone colour!

![[unit_upgrades_test.gif]]
(I sped up the gif in the middle for your sake)
In **Part 5**, we’ll ditch these temporary keyboard shortcuts and build a proper, reusable mobile shop UI card that reads straight from our `UpgradeData` resources.

### Quick Challenge (If you finish early)
* Right now, clicking the Gold Stone always gives `1` gold (`click_power = 1` in `clicker.gd`). Try creating a third `UpgradeData` resource (`pickaxe_upgrade.tres` with `unit_id = "pickaxe"`) and updating `clicker.gd` so pressing **3** upgrades your manual `click_power` using the exact same `GameManager.try_buy_upgrade()` system!