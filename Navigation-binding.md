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

