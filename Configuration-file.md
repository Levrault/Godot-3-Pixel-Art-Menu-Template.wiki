# Configuration file

All configuration files are in the `engine` folder



## Engine.cfg and override

Contains all configurable fields and their callback action 



e.g. `Video > anisotropic_filter_level` with all the available anisotropic options and wich properties it will impact.

```yaml
[video]

;hlist
anisotropic_filter_level = {
    "default": "4x",
    "options": [ {
        "key": "disabled",
        "translation_key": "cfg.disabled",
        "properties": {
            "rendering/quality/filters/anisotropic_filter_level": 1
        }
    }, {
        "key": "2x",
        "translation_key": "2x",
        "properties": {
            "rendering/quality/filters/anisotropic_filter_level": 2
        }
    }, {
        "key": "4x",
        "translation_key": "4x",
        "properties": {
            "rendering/quality/filters/anisotropic_filter_level": 4
        }
    }, {
        "key": "8x",
        "translation_key": "8x",
        "properties": {
            "rendering/quality/filters/anisotropic_filter_level": 8
        }
    }, {
        "key": "16x",
        "translation_key": "16x",
        "properties": {
            "rendering/quality/filters/anisotropic_filter_level": 16
        }
    } ]
}
```



## Keylist.cfg

Contains all global scope key related constant `keylist`, `KeyModifierMask`, `ButtonList` and `joystickList`



See [@GlobalScope documentation](https://docs.godotengine.org/en/3.4/classes/class_@globalscope.html)



## keyboard.cfg

contains all differents key input for every supported keyboard layout (qwerty, azerty)

e.g.

```yaml
[qwerty]
move_up = { "default": "KEY_W", "alt": "KEY_UP" }
move_down = { "default": "KEY_S", "alt": "KEY_DOWN" }
move_right = { "default": "KEY_D", "alt": "KEY_LEFT" }
move_left = { "default": "KEY_A", "alt": "KEY_RIGHT" }
run = { "default": "KEY_SHIFT", "alt": "" }
inventory = { "default": "KEY_TAB", "alt": "KEY_I" }
jump = { "default": "KEY_SPACE", "alt": "" }
evade = { "default": "KEY_CONTROL", "alt": "" }
attack = { "default": "BUTTON_LEFT", "alt": "" }
block = { "default" : "BUTTON_RIGHT", "alt": "" }
slot_1 = { "default" : "KEY_1", "alt": "" }
slot_2 = { "default" : "KEY_2", "alt": "" }
slot_3 = { "default" : "KEY_3", "alt": "" }
slot_4 = { "default" : "", "alt": "" }
```



## keyboard_ui.cfg

contains all differents ui  key input for every supported keyboard layout (qwerty, azerty)



e.g.

```yaml
[qwerty]
ui_left = [ "KEY_LEFT", "KEY_A" ]
ui_right = [ "KEY_RIGHT", "KEY_D" ]
ui_up = [ "KEY_UP", "KEY_W" ]
ui_down = [ "KEY_DOWN", "KEY_S" ]
ui_reset_to_default = [ "KEY_F" ]
```



## Gamepad.cfg

Contains all gamepad scheme

e.g.

```yaml
[xbox]
default = {
    "run": { "default": "JOY_XBOX_X" },
    "inventory": { "default": "JOY_XBOX_Y" },
    "jump": { "default": "JOY_XBOX_A" },
    "evade": { "default": "JOY_XBOX_B" },
    "attack": { "default": "JOY_R2" },
    "block": { "default": "JOY_L2" }
}
alt = {
    "run": { "default": "JOY_XBOX_A", "alt": "" },
    "inventory": { "default": "JOY_XBOX_B", "alt": "" },
    "jump": { "default": "JOY_XBOX_Y" },
    "evade": { "default": "JOY_XBOX_X" },
    "attack": { "default": "JOY_R" },
    "block": { "default": "JOY_L" }
}
```
