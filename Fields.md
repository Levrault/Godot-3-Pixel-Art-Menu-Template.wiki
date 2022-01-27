## Hlist

A horizontal carousel that will display the selected data. 

![hlist.png](./img/fields/hlist.png)

```yaml
;hlist
hlist = {
    "default": "option_1",
    "options": [ {
        "key": "option_1",
        "translation_key": "cfg.option_1",
        "properties": {
            "value": true
        }
    }, {
        "key": "option_2",
        "translation_key": "cfg.option_2",
        "properties": {
            "value": false
        }
    } ]
}
```

## Slider

A slider value to manage float and int value

![slider.png](./img/fields/slider.png)

```yaml
;slider
slider = {
 "default": 0,
 "properties": {
 "value": 0
 }
}
```

## Dropdown

Use  for more impactfull user choise like changing resolution or language. Those choise have a direct impact on the user. Usualy comme with an updater that display a confirmation dialog

![dropdown.png](./img/fields/dropdown.png)



```yaml
;dropdown
dropdown = {
    "default": "option_1",
    "options": [{
        "key": "option_1", 
        "translation_key": "cfg.option_1",
        "properties": {
            "test": "option",
        }
    }, {
        "key": "option_2", 
        "translation_key": "cfg.option_2",
        "properties": {
            "test": "option",
        }
    }]
}
```

## Checkbox

Simple true/false value

![checkbox.png](./img/fields/checkbox.png)



```yaml
;checkbox
checkbox = {
    "default": "checked",
    "checked": {
        "key": true,
        "properties": { 
            "value": true
        }
    },
    "unchecked": {
        "key": false,
        "properties": { 
            "value": false
        }
    }
}
```

## Filter
An `Filter`  will changes the available options for a Field

- A new `Field` should extend the `Field.gd` script

- It should be a child of a Field node

- Create a `Node` , rename it to `Filter` and assign your script to it

- Code the apply function

e.g. ResolutionFilter.gd

![filter.png](./img/step_by_step/filter.png)

```python
extends Filter

## Updater
An updater will take the dictionary `values` and apply whatever you want.

- A new `Updater` should extend the `Updater.gd` script

- It should be a child of a Field node

- Create a `Node` , rename it to `Updater` and assign your script to it

- Code the apply function

![updater.png](./img/step_by_step/updater.png)

e.g.

```python
extends Updater


func apply(properties: Dictionary, trigger_callback_action := true) -> void:
    # display
    OS.window_size = Vector2(
        properties["display/window/size/test_width"], properties["display/window/size/test_height"]
    )
    OS.center_window()

    if owner.is_current_route and trigger_callback_action:
        $ConfirmFieldValueDialog.show()
```

func apply(options: Array) -> Array:
    #    get screen ratio
    var screen_size := OS.get_screen_size()
    var screen_ratio := screen_size.x / screen_size.y
    var result := []
    for option in options:
        if option.ratio.empty():
            result.append(option)
            continue

        var ratio_arr = option.ratio.rsplit(":")
        var ratio = float(ratio_arr[0]) / float(ratio_arr[1])
        if ratio != screen_ratio:
            continue

        result.append(option)

    return result
```

