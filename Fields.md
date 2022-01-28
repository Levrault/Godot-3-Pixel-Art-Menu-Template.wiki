Fields are made to be used with 
- An [Updater](https://github.com/Levrault/Godot-Menu-Template/wiki/Filter-and-Updater#updater), required for every field, **won't works without it**
- An [Filter](https://github.com/Levrault/Godot-Menu-Template/wiki/Filter-and-Updater#filter), optional


## Hlist

A horizontal carousel. Display the selected saved data, save on change.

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

Should be use to manage float and int value, auto-save with a debounce of 250ms.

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

A simple dropdown list. Should be used for actions that have a direct impact on the visual. 
- Can be used with a confirmation popup (with an updater) for fields like resolution, window mode
- Can be used without a confirmation popup like change the UI's language 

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

Manage boolean value.
Use constant string `checked` and `unchecked`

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