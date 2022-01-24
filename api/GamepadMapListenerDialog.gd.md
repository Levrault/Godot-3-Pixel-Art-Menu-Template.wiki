<!-- Auto-generated from JSON by GDScript docs maker. Do not edit this document directly. -->

# GamepadMapListenerDialog.gd

**Extends:** [WindowDialog](../WindowDialog)

## Description

specify for gamepad
	if the button is not disabled on the first frame, it will prevent us to rebind the ui_cancel button in conflict mode
	that why we put a set_deferred(disabled, false)

## Enumerations

### Step

```gdscript
const Step: Dictionary = {"conflict":2,"new":0,"remap":1,"unbind":3}
```

## Constants Descriptions

### ALLOWED\_AXIS\_EVENT

```gdscript
const ALLOWED_AXIS_EVENT: Array = [6,7]
```

## Property Descriptions

### message

```gdscript
var message: Node
```

### unbind\_message

```gdscript
var unbind_message: Node
```

### cancel\_binding\_message

```gdscript
var cancel_binding_message: Node
```

### buttons\_container

```gdscript
var buttons_container: Node
```

### cancel\_button

```gdscript
var cancel_button: Node
```

### rebind\_button

```gdscript
var rebind_button: Node
```

### timer

```gdscript
var timer: Node
```

### tick

```gdscript
var tick: Node
```

### progress\_bar

```gdscript
var progress_bar: Node
```

### debounce\_timer

```gdscript
var debounce_timer: Node
```

## Method Descriptions

### update\_ui\_for

```gdscript
func update_ui_for(step: int, data: Dictionary)
```

### map\_gamepad\_motion\_event

```gdscript
func map_gamepad_motion_event(event) -> void
```

### map\_gamepad\_button\_event

```gdscript
func map_gamepad_button_event(event) -> void
```

### map\_action

```gdscript
func map_action() -> void
```

### cancel\_binding

```gdscript
func cancel_binding() -> void
```

### close

```gdscript
func close() -> var
```

