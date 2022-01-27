All fields need to have at least a [Updater](https://github.com/Levrault/Godot-Menu-Template/wiki/Filter-and-Updater#updater) to works
It can also have an optional [Filter](https://github.com/Levrault/Godot-Menu-Template/wiki/Filter-and-Updater#filter)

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