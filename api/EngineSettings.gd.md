<!-- Auto-generated from JSON by GDScript docs maker. Do not edit this document directly. -->

# EngineSettings.gd

**Extends:** [Node](../Node)

## Description

Read all engine configuration file

engine.cfg, engine_override_osx.cfg, engine_override_x11.cfg
contains all configurable fields and their call back action

keylist.cfg
provide a readable key (and gamepad) event system
e.g. KEY_ESCAPE = 16777217 ; Escape key.

keyboard.cfg
contains all differents key input for every supported
keyboard layout (qwerty, azerty)

keyboard_ui.cfg
contains all differents ui  key input for every supported
keyboard layout (qwerty, azerty)

gamepad.cfg
contains all differents gamepad input for every supported
gamepad supported (xbox, nintendo, sony, generic)

## Constants Descriptions

### DEFAULT\_KEYBOARD

```gdscript
const DEFAULT_KEYBOARD: String = "qwerty"
```

### ENGINE\_FILE\_PATH

```gdscript
const ENGINE_FILE_PATH: String = "res://engine/engine.cfg"
```

### ENGINE\_FILE\_PATH\_OSX

```gdscript
const ENGINE_FILE_PATH_OSX: String = "res://engine/engine_override_osx.cfg"
```

### ENGINE\_FILE\_PATH\_X11

```gdscript
const ENGINE_FILE_PATH_X11: String = "res://engine/engine_override_x11.cfg"
```

### GAMEPAD\_FILE\_PATH

```gdscript
const GAMEPAD_FILE_PATH: String = "res://engine/gamepad.cfg"
```

### KEYBOARD\_FILE\_PATH

```gdscript
const KEYBOARD_FILE_PATH: String = "res://engine/keyboard.cfg"
```

### KEYBOARD\_UI\_FILE\_PATH

```gdscript
const KEYBOARD_UI_FILE_PATH: String = "res://engine/keyboard_ui.cfg"
```

### KEYLIST\_FILE\_PATH

```gdscript
const KEYLIST_FILE_PATH: String = "res://engine/keylist.cfg"
```

### MOUSE\_INDEX\_TO\_STRING

```gdscript
const MOUSE_INDEX_TO_STRING: Dictionary = {"BUTTON_LEFT":"mouse.left_mouse_button","BUTTON_MASK_LEFT":"mouse.mask_left_mouse_button","BUTTON_MASK_MIDDLE":"mouse.mask_middle_mouse_button","BUTTON_MASK_RIGHT":"mouse.mask_right_mouse_button","BUTTON_MASK_XBUTTON1":"mouse.mask_xbutton1_mouse_button","BUTTON_MASK_XBUTTON2":"mouse.mask_xbutton2_mouse_button","BUTTON_MIDDLE":"mouse.middle_mouse_button","BUTTON_RIGHT":"mouse.right_mouse_button","BUTTON_WHEEL_DOWN":"mouse.wheel_down_mouse_button","BUTTON_WHEEL_LEFT":"mouse.wheel_left_mouse_button","BUTTON_WHEEL_RIGHT":"mouse.wheel_right_mouse_button","BUTTON_WHEEL_UP":"mouse.wheel_up_mouse_button","BUTTON_XBUTTON1":"mouse.mouse_xbutton1","BUTTON_XBUTTON2":"mouse.mouse_xbutton2"}
```

workaround to map mouse input to translation key

## Property Descriptions

### gamepad\_regex

```gdscript
var gamepad_regex: Dictionary
```

### data

```gdscript
var data: Dictionary
```

contains data of all .cfg file from engine folder

### default

```gdscript
var default: Dictionary
```

all default field value from engine.cfg

### keyboard

```gdscript
var keyboard: Dictionary
```

keyboard input

### gamepad

```gdscript
var gamepad: Dictionary
```

gamepad input

### keylist

```gdscript
var keylist: Dictionary
```

readable keylist

## Method Descriptions

### get\_option

```gdscript
func get_option(section: String, key: String, value: String) -> Dictionary
```

return the option list for a specific field (Section > Key) of engine.cfg

### get\_properties

```gdscript
func get_properties(section: String, key: String, value: String) -> Dictionary
```

return properties for a specific field (Section > Key) of engine.cfg

### get\_default

```gdscript
func get_default() -> Dictionary
```

return all default value of every fields of engine.cfg

### get\_keyboard\_or\_mouse\_key\_from\_keyboard\_variant

```gdscript
func get_keyboard_or_mouse_key_from_keyboard_variant() -> Dictionary
```

### get\_keyboard\_or\_mouse\_key\_from\_scancode

```gdscript
func get_keyboard_or_mouse_key_from_scancode(scancode: int) -> String
```

return the corresponding event of keylist.cfg

### get\_gamepad\_layout

```gdscript
func get_gamepad_layout() -> Dictionary
```

### get\_gamepad\_button\_from\_joy\_string

```gdscript
func get_gamepad_button_from_joy_string(value: int, joy_string: String = "", type: String = "") -> String
```

return the matching event of keylist.cfg based on the joy_string and gamepad type

### get\_mouse\_button\_string

```gdscript
func get_mouse_button_string(key: String) -> String
```

return the mouse translation key