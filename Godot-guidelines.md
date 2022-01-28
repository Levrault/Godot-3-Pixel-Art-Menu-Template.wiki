This section contains all the articles that help me create my codebase. 

## GDscript

The code has been produced by following the official [GDScript style guide](https://docs.godotengine.org/en/stable/getting_started/scripting/gdscript/gdscript_styleguide.html) and using [gdformat](https://www.gdquest.com/tutorial/godot/gdscript/gdscript-formatter/) to keep a good code indentation.

## Event bus

Almost all signals are inside `Events.gd` autoload script using the Event bus design pattern. Besides some exceptions like field signals, the signal bus should be prioritized. Check this article to learn more about [Event bus pattern](https://www.gdquest.com/docs/guidelines/best-practices/godot-gdscript/event-bus/) by GDquest

## Decouple systems

Decouple systems improve reusability and maintainability. Check the [decouple systems](https://www.gdquest.com/docs/guidelines/best-practices/godot-gdscript/decouple-systems/) guide by GDquest

## Code documentation

All inner documentation has been created to be use with GDquest's [docs maker](https://github.com/GDQuest/gdscript-docs-maker) script
