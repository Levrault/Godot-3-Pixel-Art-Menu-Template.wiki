<!-- Auto-generated from JSON by GDScript docs maker. Do not edit this document directly. -->

# KeyMapListenerDialog.gd

**Extends:** [WindowDialog](../WindowDialog)

## Description

## Enumerations

### Step

```gdscript
const Step: Dictionary = {"conflict":2,"new":0,"remap":1,"unbind":3}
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

## Method Descriptions

### update\_ui\_for

```gdscript
func update_ui_for(step: int, data: Dictionary)
```

### map\_mouse\_event

```gdscript
func map_mouse_event(event: InputEventMouseButton) -> void
```

### map\_keyboard\_event

```gdscript
func map_keyboard_event(event: InputEventKey) -> void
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

