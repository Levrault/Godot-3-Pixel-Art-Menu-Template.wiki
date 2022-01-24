<!-- Auto-generated from JSON by GDScript docs maker. Do not edit this document directly. -->

# SliderField

**Extends:** [Field](../Field) < [HBoxContainer](../HBoxContainer)

## Description

Convert data to percentage
Directly save value, there is no mapping
with options

## Property Descriptions

### min\_value

```gdscript
export var min_value: float = 0
```

### max\_value

```gdscript
export var max_value: float = 100
```

### nb\_of\_step

```gdscript
export var nb_of_step: int = 10
```

### percentage\_mode

```gdscript
export var percentage_mode: bool = false
```

### placeholder

```gdscript
export var placeholder: String = "placeholder"
```

### slider

```gdscript
var slider: Node
```

### value\_label

```gdscript
var value_label: Node
```

### debounce\_timer

```gdscript
var debounce_timer: Node
```

## Method Descriptions

### initialize

```gdscript
func initialize() -> void
```

### reset

```gdscript
func reset() -> void
```

### revert

```gdscript
func revert() -> void
```

### percentage

```gdscript
func percentage(value) -> float
```

