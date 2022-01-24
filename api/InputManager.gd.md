<!-- Auto-generated from JSON by GDScript docs maker. Do not edit this document directly. -->

# InputManager.gd

**Extends:** [Node](../Node)

## Description

Detect witch device is currently
Provide some usefull function about gamepad or keyboard action
Contains all key icons of all device
@see https://github.com/nathanhoad/godot_input_helper/blob/main/input_helper/input_helper.gd

## Constants Descriptions

### DEVICE\_GENERIC

```gdscript
const DEVICE_GENERIC: String = "generic"
```

### DEVICE\_KEYBOARD

```gdscript
const DEVICE_KEYBOARD: String = "keyboard"
```

### DEVICE\_MOUSE

```gdscript
const DEVICE_MOUSE: String = "mouse"
```

### DEVICE\_PLAYSTATION\_CONTROLLER

```gdscript
const DEVICE_PLAYSTATION_CONTROLLER: String = "dualshock"
```

### DEVICE\_SWITCH\_CONTROLLER

```gdscript
const DEVICE_SWITCH_CONTROLLER: String = "nintendo"
```

### DEVICE\_XBOX\_CONTROLLER

```gdscript
const DEVICE_XBOX_CONTROLLER: String = "xbox"
```

### GAMEPAD\_MOTION\_REGEX

```gdscript
const GAMEPAD_MOTION_REGEX: String = "_AXIS_|_ANALOG_"
```

## Property Descriptions

### dualshock\_circle

```gdscript
var dualshock_circle
```

### dualshock\_triangle

```gdscript
var dualshock_triangle
```

### xbox\_b

```gdscript
var xbox_b
```

### xbox\_y

```gdscript
var xbox_y
```

### nintendo\_a

```gdscript
var nintendo_a
```

### nintendo\_x

```gdscript
var nintendo_x
```

### keyboard\_esc

```gdscript
var keyboard_esc
```

### keyboard\_del

```gdscript
var keyboard_del
```

### keyboard\_f

```gdscript
var keyboard_f
```

### all\_gamepad\_devices

```gdscript
var all_gamepad_devices: Array
```

### device

```gdscript
var device: String
```

### device\_index

```gdscript
var device_index: int = -1
```

### default\_gamepad

```gdscript
var default_gamepad: String
```

### gamepad\_button\_regex

```gdscript
var gamepad_button_regex: Dictionary
```

## Method Descriptions

### addJoyMotionEvent

```gdscript
func addJoyMotionEvent(action: String, value: String) -> void
```

Utils function to quickly add a motion event

### addJoyButtonEvent

```gdscript
func addJoyButtonEvent(action: String, value: String) -> void
```

Utils function to add a joy button event

### get\_simplified\_device\_name

```gdscript
func get_simplified_device_name(raw_name: String) -> String
```

return a understable device name

### is\_using\_gamepad

```gdscript
func is_using_gamepad() -> bool
```

### is\_motion\_event

```gdscript
func is_motion_event(value: String) -> bool
```

### get\_device\_button\_from\_action

```gdscript
func get_device_button_from_action(action: String, for_device: String) -> String
```

return the global scope variable name from a action/device

### get\_device\_button\_texture\_from\_action

```gdscript
func get_device_button_texture_from_action(action: String, for_device: String) -> Texture
```

## Signals

- signal device_changed(device, device_index): 
