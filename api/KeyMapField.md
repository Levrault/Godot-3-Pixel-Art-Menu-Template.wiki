<!-- Auto-generated from JSON by GDScript docs maker. Do not edit this document directly. -->

# KeyMapField

**Extends:** [HBoxContainer](../HBoxContainer)

## Description

## Property Descriptions

### action

```gdscript
export var action: String = ""
```

### description

```gdscript
export var description: String = ""
```

### required

```gdscript
export var required: bool = true
```

### alt\_placeholder

```gdscript
export var alt_placeholder: String = "alt_placeholder"
```

### placeholder

```gdscript
export var placeholder: String = "placeholder"
```

### values

```gdscript
var values: Dictionary
```

### keymap\_buttons

```gdscript
var keymap_buttons: Array
```

### is\_inner\_navigation\_activated

```gdscript
var is_inner_navigation_activated: bool
```

### last\_focused\_button

```gdscript
var last_focused_button: Button
```

### button\_to\_focus

```gdscript
var button_to_focus: Button
```

## Method Descriptions

### reset

```gdscript
func reset() -> void
```

### unmap

```gdscript
func unmap(scancode: int) -> void
```

### get\_button\_by\_scancode

```gdscript
func get_button_by_scancode(scancode: int) -> Button
```

### apply\_changes

```gdscript
func apply_changes(key: String) -> void
```

### change\_button\_focus\_by\_name

```gdscript
func change_button_focus_by_name(name: String) -> void
```

### inner\_navigation

```gdscript
func inner_navigation(next_button: Button) -> void
```

## Signals

- signal field_item_focused(index): 
- signal field_item_selected(item): 
- signal field_focus_entered(): 
- signal field_focus_exited(): 
- signal input_focus_entered(): 
- signal input_focus_exited(): 
