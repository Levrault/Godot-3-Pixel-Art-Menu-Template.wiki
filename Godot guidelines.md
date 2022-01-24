# Godot guidelines

This section contains all the articles that help me create my codebase. 

## GDscript

The code has been produced by following the official [GDScript style guide]([GDScript style guide &mdash; Godot Engine (stable) documentation in English](https://docs.godotengine.org/en/stable/getting_started/scripting/gdscript/gdscript_styleguide.html)) and using [gdformat]([Format your Code with GDFormat &#183; GDQuest](https://www.gdquest.com/tutorial/godot/gdscript/gdscript-formatter/)) to keep a good code indentation.

## Event bus

For all my global signals, I put them in the `Events.gd` script. Beside some local one (field, navigation), their are pretty much all in there. Check this article to learn more about [Event bus pattern]([Best Practices: Godot GDScript - Event Bus :: GDQuest](https://www.gdquest.com/docs/guidelines/best-practices/godot-gdscript/event-bus/)) by GDquest

## Decouple systems

I try to make all my sub-system, small and reusable or at least just small to make it easir to maintains. Check the [decouple systems]([Best Practices: Godot GDScript - Decouple Systems :: GDQuest](https://www.gdquest.com/docs/guidelines/best-practices/godot-gdscript/decouple-systems/)) guide by GDquest

## Code documentation

All inner documentation has been created with GDquest's [docs maker]([GitHub - GDQuest/gdscript-docs-maker: Create documentation and class references from your Godot GDScript code](https://github.com/GDQuest/gdscript-docs-maker)) script
