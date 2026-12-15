# Cookie Clicker Part 6 - Saving Progress
## Introduction
Our game actually feels like a real clicker now!
We’ve got passive units, scaling upgrades, 9-slice UI cards, and a project theme. There is just one massive problem: the second you refresh the browser tab or close the window, your gold and all your hard-earned Pawns and Monks vanish into thin air.

Since we’re mainly testing and publishing this as an **HTML5 web build** (on itch.io or similar), we need a save system that works reliably in a browser, while still working cleanly if you ever export the game to Windows, macOS, Linux, or mobile later.

To wrap up the project, we’re going to:
1. Build a **Save & Load system** in `GameManager` using `user://` and JSON.
2. Add an **Autosave Timer** so closing a browser tab doesn't wipe your passive gold.
3. Add a **Reset** button for testing, and inspect how browser saves actually work under the hood.

## Where Do Saves Live? (`res://` vs `user://`)
Up until now, every file we’ve touched has lived inside `res://` (your project's **Resources** folder). That’s great while we're building the game in the editor, **but you must never save player data to `res://`**. 

When you export a game to the web, mobile, or a desktop executable, Godot packs `res://` into a read-only archive—trying to write a save file there will silently fail or crash.

Instead, Godot gives us a special virtual path prefix called **`user://`**. The beauty of `user://` is that you write the exact same GDScript once, and Godot automatically translates it to the proper safe storage location for whatever platform the player is running on:

| Platform / Distro | Where `user://` Actually Saves |
| :--- | :--- |
| **Web / HTML5 (itch.io)** | Inside the browser's **IndexedDB** storage (under a virtual `/user` folder). |
| **Windows** | `%APPDATA%\Godot\app_userdata\CookieClicker\` |
| **macOS** | `~/Library/Application Support/Godot/app_userdata/CookieClicker/` |
| **Linux** | `~/.local/share/godot/app_userdata/CookieClicker/` |
| **Android / iOS** | The app’s private sandboxed internal storage folder. |

> [!NOTE] Important quirks when testing on itch.io / Web
> Because web builds store `user://` inside your browser's local database, there are three things to keep in mind:
> 1. **Saves are locked to that specific browser and device** 
> 2. **Closing a tab is instant:** Unlike a desktop program, browsers don't reliably wait for Godot to run "on quit" code when you close a tab (`Ctrl+W`). That's why we're going to use a **10-second autosave timer** instead of only saving on exit!
> 3. **Keep the same itch.io page:** When uploading new versions of your game to itch.io, update your existing project rather than deleting and creating a new one. itch.io gives every project its own embed subdomain, so a new page means a brand-new empty save database.

### Golden Rule: Save State, Not Definitions
Remember back in Part 4 when we separated permanent stats (`UpgradeData` `.tres` files) from changing runtime numbers (`GameManager`)? This is where that pays off.

We are **only** going to save the player's current state (`total_gold` and `unit_levels`) into a JSON file—we will **never** save unit prices or gold-per-tick values. That way, if we decide next week that Pawns should cost `20` gold instead of `15`, we just edit `pawn_upgrade.tres` and everyone's existing save files still work without breaking.

## Adding Save & Load to `GameManager`
Because `GameManager` already holds `total_gold` and `unit_levels`, it’s the cleanest place to put our save and load logic. 

Even better: because `GameManager` is an **Autoload**, its `_ready()` function runs *before* `Main` or any of our units and shop cards load into the scene. That means if `GameManager` loads the save file as soon as the game boots, `LblCount`, `Pawn`, `Monk`, and `UpgradeCard` will all wake up with the saved numbers automatically—without us having to change a single line of code in any of them!

### Updating `game_manager.gd`
Open `game_manager.gd` and update it to the following:

```gdscript
extends Node

const SAVE_PATH: String = "user://save.json"

var total_gold: int = 0
var unit_levels: Dictionary = {
	"pawn": 0,
	"monk": 0
}

var is_dirty: bool = false

func _ready() -> void:
	SignalBus.gold_earned.connect(_on_gold_earned)
	load_game()
	
	# Create an autosave timer in code so web tabs don't lose passive gold on close
	var autosave_timer: Timer = Timer.new()
	autosave_timer.wait_time = 10.0
	autosave_timer.autostart = true
	autosave_timer.timeout.connect(_on_autosave_timeout)
	add_child(autosave_timer)

func _on_gold_earned(amount: int) -> void:
	total_gold += amount
	is_dirty = true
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
	save_game()
	return true

func _on_autosave_timeout() -> void:
	if is_dirty:
		save_game()

func save_game() -> void:
	var save_data: Dictionary = {
		"total_gold": total_gold,
		"unit_levels": unit_levels
	}
	
	var file: FileAccess = FileAccess.open(SAVE_PATH, FileAccess.WRITE)
	if file != null:
		file.store_string(JSON.stringify(save_data, "\t"))
		is_dirty = false

func load_game() -> void:
	if not FileAccess.file_exists(SAVE_PATH):
		return
	
	var file: FileAccess = FileAccess.open(SAVE_PATH, FileAccess.READ)
	if file == null:
		return
	
	var parsed = JSON.parse_string(file.get_as_text())
	if parsed is Dictionary:
		total_gold = int(parsed.get("total_gold", 0))
		
		var saved_levels: Dictionary = parsed.get("unit_levels", {})
		for unit_id in saved_levels:
			unit_levels[unit_id] = int(saved_levels[unit_id])

func reset_game() -> void:
	total_gold = 0
	unit_levels = {
		"pawn": 0,
		"monk": 0
	}
	is_dirty = false
	if FileAccess.file_exists(SAVE_PATH):
		DirAccess.remove_absolute(SAVE_PATH)

func _notification(what: int) -> void:
	# Extra fallback for desktop window close or mobile app switching
	if what == NOTIFICATION_WM_CLOSE_REQUEST or what == NOTIFICATION_APPLICATION_PAUSED:
		save_game()
```

There’s a few neat tricks worth pointing out in here:
* **Creating a `Timer` in code (`Timer.new()`):** Remember that `GameManager` is just a standalone `.gd` script registered as an Autoload—it doesn't have a `.tscn` scene tree where we can click **Add Child Node**. Creating `Timer.new()` and calling `add_child(autosave_timer)` builds the exact same timer node purely through code.
* **The `is_dirty` flag:** Instead of blindly rewriting `save.json` every 10 seconds even when the player is sitting idle with `0` units, we flip `is_dirty = true` whenever gold changes and reset it to `false` once saved. It’s a classic game-dev trick to avoid unnecessary disk/database writes.
* **`JSON.stringify(save_data, "\t")`:** Adding `"\t"` formats the JSON with tabs and line breaks instead of squashing it onto one unreadable line, which makes it way easier to inspect.
* **Casting back to `int(...)`:** JSON doesn't distinguish between integers and decimals, so when Godot reads numbers back from JSON, it treats everything as a `float` (`15.0` instead of `15`). Wrapping values in `int()` stops your gold counter from suddenly showing `.0` on reload!

Give it a test, and it actually works already!
![[save_test.gif]]

## Adding a Reset Progress Button
Once saving works, testing your game from scratch becomes annoying unless you have a quick way to wipe your save. Let's add a small reset button in the top-right corner of our HUD.

### 1. Adding the Button in `Main`
1. Open `main.tscn` and select your `HUD` node inside `UI`.
2. Add a **`Button`** child node and rename it `BtnReset`.
3. Set its **Anchors Preset** to **Top Right**, and drag it slightly inward from the top-right corner so it has a nice margin (or give it the Tiny Swords red `X` icon from *UI Elements* if you want it looking slick!).
4. Set its **Text** to `Reset` (or leave it blank if you used the `X` icon).

![[reset_button_setup.png]]

### 2. Wiring it up in `main.gd`
Open `main.gd`, grab a reference to `BtnReset`, and connect its `pressed` signal so it wipes the save and reloads the scene:

```gdscript
extends Node2D

@export var available_upgrades: Array[UpgradeData] = []
@export var upgrade_card_scene: PackedScene

@onready var shop_container: VBoxContainer = $UI/HUD/ShopContainer

func _ready() -> void:
	for data in available_upgrades:
		if data == null or upgrade_card_scene == null:
			continue
		
		var card = upgrade_card_scene.instantiate()
		shop_container.add_child(card)
		card.setup(data)


func _on_btn_reset_pressed():
	GameManager.reset_game()
	get_tree().reload_current_scene()
```

Look how clean `get_tree().reload_current_scene()` is here: because we reset `GameManager` first, reloading `Main` automatically resets `LblCount` to `0`, hides the Pawn and Monk back to Level 0, and rebuilds the shop cards at their starting prices.

![[reset_test.gif]]

## Testing & Hacking Your Save (Editor vs. Browser)
### 1. Testing in the Godot Editor
To inspect the file on your computer, click **Project > Open User Data Folder** in Godot's top menu and open `save.json` in Notepad or VS Code:

```json
{
	"total_gold": 12,
	"unit_levels": {
		"monk": 0,
		"pawn": 2
	}
}
```

4. Change `"total_gold"` to `999999`, save the text file, and run your game again. Congrats—you just hacked your own game in five seconds.

![[messing_around_saves.gif]]

### 2. Testing in a Web / HTML5 Build (itch.io)
*(Quick export tip: When exporting for Web in **Project > Export**, make sure **Thread Support** is left **off**. Single-threaded Web exports run smoothly on itch.io without needing special server headers, and our **Compatibility** renderer from Part 1 is already good to go.)*

Once your game is running in a browser (either via Godot’s **Run in Browser** button in the top-right or uploaded to itch.io):
1. Earn some gold, buy an upgrade, and hit **Refresh (`F5`)** on the webpage—your save should survive the page reload!
2. Want to see where that save is hiding in the browser? Press **`F12`** (or right-click > **Inspect**) to open **Browser DevTools**:
   * Open the **Application** tab (Chrome/Edge) or **Storage** tab (Firefox).
   * Expand **IndexedDB** on the left, click into `/user` > `FILE_DATA`, and you’ll see your `/user/save.json` entry stored inside the browser database!

## Local Saves vs. Server-Based Saves
Testing on the web makes the trade-offs of local saving super obvious. If you switch computers at school, your progress stays behind on the old machine, and anyone who knows how to press `F12` can poke around in their save data.

| Feature | Local Saves (`user://` / IndexedDB) | Server-Based Saves (Cloud Backend) |
| :--- | :--- | :--- |
| **Offline Play** | Works anywhere (planes, trains, no reception). | Requires an internet connection to sync or validate. |
| **Running Costs** | Free—stored on the player's device/browser. | Costs money to host databases and API servers. |
| **Security / Anti-Cheat** | Easy for players to edit or clone save files. | Server verifies every purchase and gold gain (**Authoritative**). |
| **Cross-Device Sync** | Trapped on one browser/device; lost if cleared. | Log into an account on any device and your progress is there. |

For a single-player web/mobile clicker like ours, local saves are completely fine, nobody gets hurt if a player edits their own JSON file. The moment a game adds **leaderboards, multiplayer, or real-money In-App Purchases (IAP)**, studios have to move save state onto a secure backend server.