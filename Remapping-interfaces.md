The template contains two mains binding feature  

- Rebind for keyboard and mouse  

- Rebind for any gamepad  

Both system have their own separator code to be easier remove or add. Yes, it means a little bit of code duplication but it was the best approach at the moment.  

## Keyboard

### Add a new keyboard scheme

- Open `res://src/engine/keyboard.cfg`

- Edit the current config to match your need (name of the action, key etc.)

- Check `res://src/engine/keylist.cfg` to check all the available global constant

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

You can add any action you want. Just keep in mind that the current system does NOT support combinaison. Only a default action and a alternative key. 

Every alternative scheme like `azerty`, `drovak` of whatever layout you want to support, just be sure that all action are there.

### Add a new keyMapField

Check `res://src/UI/Settings/Page/KeyboardRebindPage.tscn` to see and complete example and use it a new template

- Add a new Fieldset and make his children editable, see [Add a Fieldset in the step by step guide](https://github.com/Levrault/Godot-Menu-Template/wiki/Step-by-step-guide#add-a-fieldset)

- Add a new `res://src/UI/Settings/Keymap/KeyMapField.tscn`

- Edit the action params to meet your need
  
  - **Action **is the corresponding key from `keyboard.cf`
  
  - **Description** will be display at the bottom of the page (check the [Translations documentation](https://github.com/Levrault/Godot-Menu-Template/wiki/Translations))
  
  - **Required** if true the user won't be allow to leave the page is the field is blank

![keymapfield.png](.\img\input\keymapfield.png)

## Gamepad

### Add a new gamepad scheme

- Open `res://src/engine/keyboard.cfg`

- Edit the current config to match your need

- Check `res://src/engine/keylist.cfg` to check all the available global constant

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
    "run": { "default": "JOY_XBOX_A" },
    "inventory": { "default": "JOY_XBOX_B" },
    "jump": { "default": "JOY_XBOX_Y" },
    "evade": { "default": "JOY_XBOX_X" },
    "attack": { "default": "JOY_R" },
    "block": { "default": "JOY_L" }
}
```

You can add any action you want. Just keep in mind that the current system does NOT support combinaison. Only a default input can be set for gamepads.

Don't forgot to create a `HlistField` to let the user select the best scheme for his needs

```yaml
;hlist
gamepad_layout = {
    "default": "default",
    "options": [ {
        "key": "default",
        "translation_key": "cfg.default",
        "properties": {
            "layout": "default"
        }
    }, {
        "key": "alt",
        "translation_key": "cfg.alt",
        "properties": {
            "layout": "alt"
        }
    }, {
        "key": "custom",
        "translation_key": "cfg.custom",
        "properties": {
            "layout": "custom"
        }
    } ]
}
```

### Managing a custom gamepad scheme

In the previous `HlistField` config, there is a custom key. This key will load the custom config set by the user and saved inside the user config. 

- When selected by the user, the system will set and load the futur custom config

- By default, if the user has never change the custom config, the default scheme will serve as template

Check `res://src/UI/Settings/Page/GamepadLayoutSettingsPage.tscn` to see how the template project manage it

![gamepad_layout_page.png](.\img\input\gamepad_layout_page.png)

## Add a new GamepadField

Check `res://src/UI/Settings/Page/GamepadRebindPage.tscn` to see and complete example and use it a new template

- Add a new Fieldset and make his children editable, see [Add a Fieldset in the step by step guide](https://github.com/Levrault/Godot-Menu-Template/wiki/Step-by-step-guide#add-a-fieldset)

- Add a new `res://src/UI/Settings/Gamepad/GamepadMapField.tscn`

- Edit the action params to meet your need
  
  - **Action **is the corresponding key from `keyboard.cf`
  
  - **Description** will be display at the bottom of the page (check the [Translations documentation](https://github.com/Levrault/Godot-Menu-Template/wiki/Translations))
  
  - **Required** if true the user won't be allow to leave the page is the field is blank

![gamepadfield.png](.\img\input\gamepadfield.png)
