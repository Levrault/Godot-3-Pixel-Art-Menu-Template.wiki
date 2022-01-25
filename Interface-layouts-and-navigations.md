## Scene template

Scene template should layout what your futur interface will looks like. Every interface should inherit from it. It easier to maintains and change interface this way.



## Navigation

Navigation is managed with

- `res://src/Autoload/Menu.gd` - Manage history and navigation

- `res://src/UI/Commons/Navigation/NavigationSwitch.gd` - Used by every page to hide/show the correct page

- `res://src/UI/Commons/Navigation/NavigationButton.tscn` - Will trigger the navigation to a specific page with triggered

- `res://src/UI/Commons/Navigation/NavigationRouter.gd` - Root node of your main UI node e.g. `res://src/UI/MainMenu.tscn`



Will trigger menu transition. 



## Transitions

See `res://src/UI/Commons/Transition/UiTransition.tscn`

Will check all navigation signal and trigger itself when needed.
