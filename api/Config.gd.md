<!-- Auto-generated from JSON by GDScript docs maker. Do not edit this document directly. -->

# Config.gd

**Extends:** [Node](../Node)

## Description

Manage user's settings
Sync with engine.cfg settings
Save/load, create user settings

## Constants Descriptions

### CONFIG\_FILE\_PATH

```gdscript
const CONFIG_FILE_PATH: String = "user://config.cfg"
```

save file path

## Property Descriptions

### values

```gdscript
var values: Dictionary
```

values of config.cfg

### is\_new

```gdscript
var is_new: bool
```

## Method Descriptions

### create\_file

```gdscript
func create_file(new_settings: Dictionary) -> void
```

Create a new file

### save\_file

```gdscript
func save_file(settings: Dictionary) -> void
```

Save all user data

### save\_section

```gdscript
func save_section(section: String, data: Dictionary) -> void
```

Save a section

### save\_field

```gdscript
func save_field(section: String, field: String, value) -> void
```

Save a field

### load\_file

```gdscript
func load_file() -> void
```

Load data from config.cfg

### sync\_with\_engine\_settings

```gdscript
func sync_with_engine_settings() -> void
```

Assure that both config.cfg and engine.cfg are synched