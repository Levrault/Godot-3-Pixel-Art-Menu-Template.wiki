## Keyboard

`keyboard_ui.cfg` is used to remap keyboard UI shortcut for all different latin keyboard variants.

- detect the current keyboard layout (if the layout is not supported, the qwerty scheme will be used)

- Change the navigation input to match the current layout

There is already an existing `res://src/engine/keyboard_ui.cfg` that map for both azerty and qwerty.

```yaml
[qwerty]
ui_left = [ "KEY_LEFT", "KEY_A" ]
ui_right = [ "KEY_RIGHT", "KEY_D" ]
ui_up = [ "KEY_UP", "KEY_W" ]
ui_down = [ "KEY_DOWN", "KEY_S" ]
ui_reset_to_default = [ "KEY_F" ]

[azerty]
ui_left = [ "KEY_LEFT", "KEY_Q" ]
ui_right = [ "KEY_RIGHT", "KEY_D" ]
ui_up = [ "KEY_UP", "KEY_W" ]
ui_down = [ "KEY_DOWN", "KEY_Z" ]
ui_reset_to_default = [ "KEY_F" ]
```

Check `res://src/engine/keylist.cfg` to check all the available global constant



## Gamepad

Every UI action for the gamepad should be directly managed through the Godot's input system `Project > Project Settings > Input Map` 



The following action must be added 

- `ui_unbind`  - Unbind an gameplay action, used by Keyboard and gamepad rebind interface

- `ui_cancel_binding` - Cancel a rebinding, , used by Keyboard and gamepad rebind interface

- `ui_reset_to_default` - Shortcut for resetting an interface to it default state



![input_map.png](./img/navigation/input_map.png)
