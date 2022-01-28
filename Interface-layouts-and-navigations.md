## Scene template

Scene templates are unique scenes, created to layout all interfaces. Prevent editing multiples scenes for a simple change.

e.g. `res://src/UI/Settings/SettingsPageTemplate.tscn` will layout all settings page that inherit from it. 


## Navigation

Navigation's system uses multiple scripts to manage his history and user navigation interactions.

- `res://src/Autoload/Menu.gd` - Manage history and navigation
- `res://src/UI/Commons/Navigation/NavigationRouter.gd` - Root node of your main UI node e.g. `res://src/UI/MainMenu.tscn` clear the history on load
- `res://src/UI/Commons/Navigation/NavigationButton.tscn` - Will trigger a navigation to a specific UI when pressed
- `res://src/UI/Commons/Navigation/NavigationSwitch.gd` - When navigation is triggered, the switch will evaluate if the current UI needs to be displayed or hidden. 


## Transitions

See `res://src/UI/Commons/Transition/UiTransition.tscn`

Triggered by a navigation signal, show a custom animation while navigating between two UI scenes.
