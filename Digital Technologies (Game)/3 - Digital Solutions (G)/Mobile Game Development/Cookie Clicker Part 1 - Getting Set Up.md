# Cookie Clicker Part 1 - Getting Set Up
## Introduction

## Setting up a Mobile Project in Godot
Make a new Godot Project, name it CookieClicker or similar.
Select “Compatibility” for the project mode. It’s the most conservative in terms of rendering power, and will be able to run on basically anything. 
If you’re going to make something in 3D for mobile, then you should probably select Mobile. I actually selected Mobile for mine but it likely doesn't matter too much.

![[project_create.png]]
### Project Settings
We need to set some specific Project Settings for how we're going to work on the game:
*Viewport Width & Height*
Go with 720 x 1280 for the default, inverse it for landscape, but my suggestion is a portrait game.
*Stretch Aspect*
**Mode** - canvas_items
**Aspect** - keep OR expand
Keep is the safe option, expand looks better but you will need to be careful with anchoring UI elements
*Handheld > Orientation* 
Set either Portrait or Landscape based on your game, today we're doing portrait!

![[project_settings_window.png]]

*Input Devices > Pointing*
Emulate Touch from Mouse - ON
This is going to let us program just for touch inputs, and when we test on our computer, it will register them as touch inputs
*Input Devices - Sensors*
Want to get fancy? You can enable any phone sensors that you want to use!
Probably double check that our plan for testing it will work though…

![[project_settings_touch.png]]
## Starting the Clicker
### Assets
First things first, I'm going to be doing this with the Tiny Swords asset pack (act surprised).
Tiny swords has a bunch of different units that I am going to use for upgrade paths later, and plenty of fun elements, so I don't think I'll need to worry about. I've also included the font that Tiny Swords uses on their Itch page in the zipped folder as an addition.
[Here's the link to where I've hosted the pack on Google Classroom.](https://drive.google.com/file/d/1T9lWom-jzHloi0yOWrYjbRWLhUyu2Cid/view?usp=drive_link) Download it, unzip, and add the folder to your project folder.

### Scene Setup
Set up your scene to match my node hierarchy and screenshot!
![[nodes_start.png]]
I've given my labels some Label Settings, adding the font, changing the size to 80px, and giving it a 12px black outline.

I've just set up a Sprite2D for my image, with one of the Gold Stones from *Terrain > Resources > Gold > Gold Stones*. If you want to spend an extra couple minutes to make it cooler, make it an Animated Sprite, and make it play the little "Highlight" animation when the user clicks it!

I’m including a Feedback Label that we’re going to use to test that all our touch InputEvents work as we expect, we'll delete this later but it's useful for testing!

![[game_step1.png]]

Remember to make sure that the item you're clicking on is a convenient spot for player's to hit! You want the player to be clicking this A LOT right? Make it comfortable for them.

### Basic Clicking
#### Testing Touch InputEvents
Let’s first just make a simple script for our gold to check any touch events that it registers, and print them to the Feedback Label.
Select the Area2D, and give it a new script. I’ve named my script “clicker.gd”. Might be a good time to time to rename the Area2D to Clicker or similar.
You can test the scene locally and check that it works with the mouse, and it should print the details of the input events, and show the name of them on the feedback label!

```gdscript
extends Area2D

@onready var lbl_count: Label = $"../LblCount"
@onready var lbl_feedback: Label = $"../LblFeedback"

func _input_event(viewport, event, shape_idx):
    if event is InputEventScreenTouch:
        print(event)
        if event.double_tap:
            lbl_feedback.text = "Double Tap"
        elif event.pressed:
            lbl_feedback.text = "Pressed"
        elif event.canceled:
            lbl_feedback.text = "canceled"
        else:
            lbl_feedback.text = "ended"

```

![[click_test.gif]]
You can see that it registers Pressed, Double Click, and Ended really well. The Cancelled event never really shows up, I think it's hard to force mouse inputs emulate that input type, but it doesn't really matter.
