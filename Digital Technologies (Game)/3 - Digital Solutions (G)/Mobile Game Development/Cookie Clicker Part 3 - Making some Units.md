# Cookie Clicker Part 3 - Making some Units
## Introduction
Clicking a gold rock by hand is fun for about ten seconds, and then your wrist starts hurting. Every good clicker game needs passive units working away in the background so the numbers go up even when you aren't tapping.

Because we put in the effort to set up `SignalBus` and `GameManager` in Part 2, adding units is going to be way easier than it would have been otherwise. Neither `Clicker` nor `LblCount` needs to know that units exist. Our units are just going to quietly tick away on a timer and broadcast `SignalBus.gold_earned` whenever they finish a job.

We’re going to use two unit types from the **Tiny Swords** pack:

| Unit | Sprite | Goal |
| --- | --- | --- |
| **Pawn** | ![[pawn_eg.gif]]| Our basic workers, chipping away at the gold.|
| **Monk** | ![[monk_eg.gif]]| Our higher-tier support units, chanting away for bigger payouts. |

Instead of building two completely separate scenes from scratch, we’re going to build **one reusable `Unit` scene** and customize it for both.

## Building a Reusable Unit Scene
### Scene Setup
Let's make a brand-new scene for our generic unit.
1. Click the **+** button next to your open scene tabs (or *Scene > New Scene*) and choose **2D Scene** (`Node2D`).
2. Rename the root `Node2D` to `Unit`.
3. Add two child nodes to `Unit`:
   * An **`AnimatedSprite2D`** (leave the name as default).
	   * Select the SpriteFrames and create a New SpriteFrames in the slot (but don't edit the animations yet)
   * A **`Timer`** node — rename this one to `WorkTimer`.
4. Save the scene as `unit.tscn` (inside a `scenes` folder if you're keeping things neat).

![[unit_nodes.png]]

*(Quick note: Don't fill in animations on the `SpriteFrames` on `AnimatedSprite2D` for now! Since Pawns and Monks use different sprite sheets, we’ll assign their specific animations once we drop them into `Main`.)*

### Writing `unit.gd`
Attach a new script to the root `Unit` node and call it `unit.gd`. 

We’re going to use `@export` variables so we can tweak each unit’s stats, animation speed, and colour right in the Inspector—which is also going to make our lives way easier when we start upgrading them in Part 4.

```gdscript
extends Node2D

@export var unit_name: String = "Pawn"
@export var base_gold: int = 1
@export var tick_time: float = 2.0
@export var speed_multiplier: float = 1.0
@export var unit_tint: Color = Color.WHITE

@onready var animated_sprite: AnimatedSprite2D = $AnimatedSprite2D
@onready var work_timer: Timer = $WorkTimer

func _ready() -> void:
	work_timer.timeout.connect(_on_work_timer_timeout)
	apply_unit_stats()
	work_timer.start()

func apply_unit_stats() -> void:
	# Faster speed_multiplier = faster animation AND shorter wait time
	animated_sprite.speed_scale = speed_multiplier
	animated_sprite.modulate = unit_tint
	work_timer.wait_time = tick_time / speed_multiplier
	
	if animated_sprite.sprite_frames != null:
		animated_sprite.play("default")

func _on_work_timer_timeout() -> void:
	SignalBus.gold_earned.emit(base_gold)
```

Look at what `apply_unit_stats()` is doing for us here:
* Dividing `tick_time` by `speed_multiplier` means if a unit's speed doubles (`2.0`), its animation plays twice as fast **and** its timer ticks twice as fast.
* Setting `animated_sprite.modulate = unit_tint` lets us recolour units later when they tier up, without needing extra sprite sheets. The asset pack has a variety of different colours, but this means we're not limited to the colours that come with the pack.

## Adding Pawns and Monks to `Main`
Switch back over to your `main.tscn` scene. Let's bring our first two workers into the world!

### Setting up the Pawn
1. Drag `unit.tscn` from the project folder into the main scene.
2. Rename the new node to `Pawn`, and drag it somewhere near your Gold Stone so it looks like it’s actually working on it.
3. In the Inspector for `Pawn`, right click it and select **Editable Children** 
4. Select the **AnimatedSprite2D**, right-click the SpriteFrames resource in the inspector, and select "Make Unique"
5. Open the **SpriteFrames** panel at the bottom of the screen and click **Add frames from Sprite Sheet** (the little grid icon).
6. Navigate into your Tiny Swords folder (*Tiny Swords (Free Pack)/Units/Blue Units/Pawn* and grab the sheet for an animation you like (my recs are the "Pawn_Interact Pickaxe" or "Pawn_Run Gold")
7. Tiny Swords sheets are laid out in horizontal rows, so set **Vertical** to `1` and **Horizontal** to match the number of frames across (usually `6`), select all frames, and click **Add Frames**. Set the animation FPS to `5`, usually I'd go faster but we're going to be making it feel slow to begin with before we upgrade them.

![[pawn_frames.png]]

8. Click back on the `Pawn` root node and check its Inspector variables:
   * **Unit Name:** `Pawn`
   * **Base Gold:** `1`
   * **Tick Time:** `2.0`

### Setting up the Monk
Now repeat the exact same process to add a Monk!
1. Instance `unit.tscn` under `Main` again, rename it to `Monk`, and position it on the other side of your Gold Stone.
2. Right-click `Monk` > **Editable Children**, select its `AnimatedSprite2D`, and make the **SpriteFrames** unique again
3. Slice the Monk's sprite sheet (the `Heal` or `Idle` animation works great here) and set the FPS to `5`.
4. Click back on the `Monk` root node and give it slightly beefier stats in the Inspector:
   * **Unit Name:** `Monk`
   * **Base Gold:** `5`
   * **Tick Time:** `3.0`

![[nodes_part3.png]]

## Testing It Out
Hit **Run Project** and take your hands off the mouse!
* Your Pawn and Monk should both be animating away next to the gold stone.
* Every 2 seconds your total gold should jump by `+1` from the Pawn, and every 3 seconds it should jump by `+5` from the Monk—all while still letting you tap the rock manually.

![[units_test.gif]]

Right now, both units are just sitting there working for free as soon as the game boots up. In **Part 4**, we’re going to design the upgrade system and economy maths so the player actually has to buy and level up these units—and watch them get faster and change colour as they power up.

### Quick Challenge (If you finish early)
* Try bumping `Speed Multiplier` to `2.5` and changing `Unit Tint` to a bright gold colour on one of your units in the Inspector just to verify that `apply_unit_stats()` speeds up both the animation and the gold payout.