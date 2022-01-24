<!-- Auto-generated from JSON by GDScript docs maker. Do not edit this document directly. -->

# Field

**Extends:** [HBoxContainer](../HBoxContainer)

## Description

Generic field class
export
	key - related key from ConfigFile
	placeholder - just an optional placeholder to simulate data in the editor's UI
signals
	field_focus_entered	- use by fieldset (to hightlight the field)
	field_focus_exited 	- use by fieldset (to remove hightlight from the field)

## Property Descriptions

### key

```gdscript
export var key: String = ""
```

### description

```gdscript
export var description: String = ""
```

### values

```gdscript
var values: Dictionary
```

### is\_pristine

```gdscript
var is_pristine: bool
```

### updater

```gdscript
var updater: Node
```

### filter

```gdscript
var filter: Node
```

## Method Descriptions

### initialize

```gdscript
func initialize() -> void
```

check if the compatible with the field

### apply

```gdscript
func apply() -> void
```

### reset

```gdscript
func reset() -> void
```

Reset to Engine`s default value from Engine file

### revert

```gdscript
func revert() -> void
```

Revert to previously saved data from ConfigFile

## Signals

- signal field_focus_entered(): 
- signal field_focus_exited(): 
- signal field_item_selected(item): 
