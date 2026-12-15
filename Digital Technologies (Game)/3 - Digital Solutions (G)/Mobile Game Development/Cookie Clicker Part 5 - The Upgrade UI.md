# Cookie Clicker Part 5 - Upgrading through the UI
## Introduction
Pressing `1` and `2` on a keyboard to buy upgrades worked fine for testing in Part 4, but nobody plays a mobile clicker game with a keyboard. It’s time to build a proper **Shop UI** that sits comfortably in the thumb zone at the bottom of our portrait screen.

Instead of manually duplicating buttons for Pawns, Monks, and any future units you add, we’re going to follow the exact same modular approach we used for `unit.tscn`:
1. Build **one reusable `UpgradeCard` UI scene**.
2. Style it cleanly using **9-slice scaling** (`NinePatchRect`) with our Tiny Swords UI assets.
3. Have `Main` automatically spawn a card for every `UpgradeData` resource we give it.

## Setting up a UI Theme
Before we start building shop cards with a bunch of labels and buttons, we want them all to automatically use our Tiny Swords font without us having to manually set it on every single node.

In Godot, a **Theme** works just like a CSS stylesheet in web dev: you set your default font, sizes, and colours once in a `.tres` file, and every UI node in your game inherits it automatically. *(Don't worry about `LblCount`—because we gave it custom `LabelSettings` in Part 1, it will keep its massive 80px numbers while everything else gets our neat shop styling.)*

### 1. Creating the Theme Resource
1. In the **FileSystem** dock, right-click your `resources` folder (or `res://`) and select **Create New > Resource**.
2. Search for `Theme`, select it, and save it as `main_theme.tres`.
3. Double-click `main_theme.tres` to open the **Theme** editor panel at the bottom of the screen.
4. Look at the top-right corner of that bottom **Theme** panel—you’ll see slots for **Default Font** and **Default Font Size**:
   * Drag the Tiny Swords font file into **Default Font**.
   * Set **Default Font Size** to `24` (nice and readable on a 720px wide phone screen).
5. Press **Ctrl+S** to save the theme!

![[theme_editor.png]]

As you can see, you can set up the defaults for a variety of UI elements here, which can make life WAY easier in the long run. Let's not stress about them yet, we may come back to them, but the font defaults are the main thing for now.

### 2. Applying it Across the Whole Project
Because our `Main` scene starts with a `Node2D` and we're going to use a `CanvasLayer` for UI, the easiest way to make sure every scene uses our theme is to set it as the project's default:
1. Open **Project > Project Settings**.
2. Type `theme` into the search bar at the top so you don't have to go hunting through menus.
3. Under **GUI > Theme**, click the folder icon next to **Custom** and select `main_theme.tres`.
4. It will want to Save and Restart, do it!

From this point on, every `Label` or `Button` you add to any scene will automatically spawn with the Tiny Swords font ready to go. *(And if you ever want a specific heading to be bigger or smaller later, you can still tweak it locally under **Theme Overrides > Font Sizes** in the Inspector without messing up the rest of your UI.)*

## Building the Reusable Upgrade Card
### What is a NinePatchRect? (And Why Bother?)
If you drop a normal image into a UI and stretch it out to fit a wide shop card, everything stretches evenly, which means the nice rounded corners and metal brackets on our wooden table get pulled out of shape and look awful. 

In mobile game dev, you can't just draw a custom-sized background for every single button or screen because phones come in dozens of different aspect ratios. Instead, games use **9-Slice (or 9-Patch) Scaling**.

The philosophy is simple: you draw **one** small box, and tell the engine where to place four imaginary cut lines (Left, Top, Right, and Bottom) to slice it into a 3×3 tic-tac-toe grid:

* **The 4 Corners** never stretch at all—they stay locked at their exact original size so your details stay crisp.
* **The 4 Edges** only stretch (or tile) in *one* direction (top and bottom stretch sideways; left and right stretch up and down).
* **The Centre** stretches (or tiles) in *both* directions to fill whatever space is left.

That means one tiny texture can cleanly become a small square button, a wide banner, or a tall shop card without ever distorting the borders or wasting file size.

> [!NOTE] The asset pack needs some modification here
> Unfortunately the default assets in TinySwords are not perfect for using in Godot for this, so I've had to tweak a few assets. If you download these images here, they're the style you want for this. The way TinySwords provided them had transparent gaps between them, which isn't what Godot wants. 

|Wood Table | Banner | Regular Paper | Special Paper | 
| --- | --- | --- |  --- | 
|![[WoodTable-merged.png]]| ![[Banner-merged.png]] | ![[RegularPaper-merged.png]] | ![[SpecialPaper-merged.png]] |

I'm actually going to use the Banner for this one, I feel like it's working the nicest!

### 1. Setting up the Scene Nodes
Let's make a new scene for a single shop card.
1. Click **Scene > New Scene** and choose **User Interface** (`Control` node).
2. Rename the root `Control` node to `UpgradeCard`.
3. In the Inspector under **Layout > Transform**, set **Custom Minimum Size** `y` to `110` (so the card has enough height to be easily tapped with a thumb on mobile).
4. Add a **`NinePatchRect`** child node to `UpgradeCard` and rename it `Background`:
   * Go to **Layout > Layout Mode** and set it to **Anchors**
   * Change the **Anchors Preset** to **Full Rect** so it fills the entire card
   * Save one of the above images into your assets, and drag it into the **Texture** field (I'm using the Banner)
   * Expand **Patch Margin** in the Inspector and set **Left**, **Top**, **Right**, and **Bottom** to around `90` (or click **Edit Region** at the bottom of the screen and drag the dashed lines just inside the corners). This stops the corners from stretching weirdly when the card resizes!
1. Add a **`MarginContainer`** child node to `UpgradeCard` (sibling to `Background`), set its **Anchors Preset** to **Full Rect**, and under **Theme Overrides > Constants**, set **Margin Left, Top and Right** to `48` and **Bottom** to `64` so our text all fits inside the banner
2. Inside `MarginContainer`, add an **`HBoxContainer`**, and give it two children:
   * A **`VBoxContainer`** (rename to `InfoBox`) — in the Inspector under **Layout > Container Sizing**, set **Horizontal** to **Expand** so it pushes the buy button to the right edge.
     * Inside `InfoBox`, add two **`Label`** nodes: `LblName` and `LblStats`.
   * A **`Button`** node — rename it `BtnBuy`, and set its **Custom Minimum Size** `x` to `150` (you can also drag the Tiny Swords gold coin icon into its **Icon** slot if you want!).
7. Save the scene as `upgrade_card.tscn`.

![[upgrade_card.png]]
Looks a bit weird like this, but the way we've designed it means that it should appear great when we actually use it!

### 2. Writing `upgrade_card.gd`
Attach a new script to the root `UpgradeCard` node and call it `upgrade_card.gd`.

This card is going to be completely self-contained: once `Main` hands it an `UpgradeData` resource via `setup()`, the card will listen to `SignalBus` on its own, update its own labels, disable its button when you can't afford it, and play a quick bounce animation (`Tween`) when purchased.

```gdscript
extends Control

var upgrade_data: UpgradeData

@onready var lbl_name: Label = $MarginContainer/HBoxContainer/InfoBox/LblName
@onready var lbl_stats: Label = $MarginContainer/HBoxContainer/InfoBox/LblStats
@onready var btn_buy: Button = $MarginContainer/HBoxContainer/BtnBuy

func setup(data: UpgradeData) -> void:
	upgrade_data = data
	
	btn_buy.pressed.connect(_on_buy_pressed)
	SignalBus.gold_updated.connect(_on_state_changed)
	SignalBus.unit_upgraded.connect(_on_unit_upgraded)
	
	refresh_ui()

func _on_state_changed(_new_total: int) -> void:
	refresh_ui()

func _on_unit_upgraded(_unit_id: String, _new_level: int) -> void:
	refresh_ui()

func refresh_ui() -> void:
	if upgrade_data == null:
		return
	
	var level: int = GameManager.get_unit_level(upgrade_data.unit_id)
	var cost: int = upgrade_data.get_cost(level)
	
	lbl_name.text = upgrade_data.display_name + " (Lv " + str(level) + ")"
	
	if level == 0:
		lbl_stats.text = "Not hired yet"
	else:
		var milestones: int = floori(level / 5.0)
		var current_payout: int = roundi((upgrade_data.gold_per_level * level) * pow(1.5, milestones))
		lbl_stats.text = "+" + str(current_payout) + " gold / tick"
	
	btn_buy.text = str(cost) + " G"
	btn_buy.disabled = GameManager.total_gold < cost

func _on_buy_pressed() -> void:
	if upgrade_data == null:
		return
	
	if GameManager.try_buy_upgrade(upgrade_data):
		play_purchase_juice()

func play_purchase_juice() -> void:
	# Set pivot to the centre so it scales evenly instead of from the top-left corner
	pivot_offset = size / 2.0
	var tween: Tween = create_tween()
	tween.tween_property(self, "scale", Vector2(1.04, 1.04), 0.08)
	tween.tween_property(self, "scale", Vector2.ONE, 0.08)
```

A couple of neat tricks worth noting here:
* **`btn_buy.disabled = GameManager.total_gold < cost`:** Instead of writing an `if/else` block to enable and disable the button, we just assign the boolean comparison directly. If you don't have enough gold, `disabled` becomes `true` and Godot automatically greys the button out!
* **`pivot_offset = size / 2.0`:** UI `Control` nodes scale from their top-left corner `(0, 0)` by default. Moving the pivot to the middle first makes the `Tween` pop feel way snappier.

## Adding the Shop to `Main`
Switch over to `main.tscn`. Now let's set up a proper UI layer so our buttons sit cleanly over the game world and respect our portrait mobile layout.

### 1. Setting up the `CanvasLayer`
1. Select the root `Main` node and add a **`CanvasLayer`** child node. Rename it `UI`.
2. Because some of the things we're about to do are easier with the way Godot handles UI based layouts, let's **add a basic Control node** as a child of the `UI`, call this one **`HUD`**
	1. Set it's **Anchors Preset** to **Full Rect**
	2. Search it's inspector for **Mouse > Filter** and set it to **Ignore** (we can't have this empty holder eating up our click/touch events)
3. *(Optional cleanup)* Remember back in Part 2 when we said `SignalBus` meant we could move `LblCount` into UI containers later without breaking anything? Drag `LblCount` inside `UI`, and set its **Anchors Preset** to **Center Top** so your gold counter stays pinned to the top of any phone screen. Set the Horizontal Alignment to Centre while you're here.
4. Select `UI` and add a **`VBoxContainer`** child node. Rename it `ShopContainer`.
5. With `ShopContainer` selected:
   * Set its **Anchors Preset** to **Bottom Wide**.
   * Using the **RED HANDLES**:
	   * Drag its top edge up so it sits neatly across the bottom section of the screen, below the gold
	   * Drag the left, right, and bottom handles in a little bit to create a small margin from the edge
   * Under **Theme Overrides > Constants**, set **Separation** to `40` so our cards don't touch each other. (40 worked for me, your mileage my vary)

![[ShopContainerSetup.png]]
You may have noticed that I moved the current content up the screen a bit, you'll see why in a minute!

### 2. Updating `main.gd`
Now we can delete our temporary `KEY_1` and `KEY_2` test code from `main.gd` and replace it with a loop that spawns a card for every upgrade resource in our list.

Open `main.gd` and replace everything with:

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
```

### 3. Wiring it up in the Inspector
1. Click on `Main` in the Scene tree.
2. In the Inspector, drag `upgrade_card.tscn` into the **Upgrade Card Scene** slot.
3. Expand **Available Upgrades**, click **Add Element** twice, and drag `pawn_upgrade.tres` into Element 0 and `monk_upgrade.tres` into Element 1.

![[main_inspector part 5.png]]

## Testing It Out
Hit **Run Project**!
* Both upgrade cards should spawn automatically at the bottom of the screen, starting out disabled because you have `0` gold.
* Tap the Gold Stone until you hit `15` gold—watch the **Pawn** button light up immediately!
* Tap the Pawn button to hire your Pawn, watch the card do a little bounce, and see the price automatically climb to `17 G`.
* Keep playing until you can afford a `100 G` **Monk** and watch both units level up through their colour milestones.

![[unit_upgrades_UI_test.gif]]
(again, sped up in the middle)

Looks great! Mostly. I think we need to play with the theme a bit! Rather than explain a million steps, I'm going to let you watch the process, or google it!
![[ThemeEdits.gif]]
I only edited one state of the Button, but you get the point!

In **Part 6**, we’ll wrap up the game by saving your gold and unit levels to disk so you don't lose all your hard-earned progress every time you close the app.

### Quick Challenge (If you finish early)
* Remember `pickaxe_upgrade.tres` from the Part 4 challenge? Try dragging a third `UpgradeData` resource into **Available Upgrades** on `Main`—you'll see a third shop card appear automatically without writing a single extra line of UI code!
* Have a play with the other Tiny Swords UI elements (like putting a **Small Ribbon** behind `LblCount` at the top of the screen) to polish up the look.