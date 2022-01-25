Here a quick step by step guide to create a new page settings with fields

## Setting up a new scene

Create a new Inherited scene based on SettingsPageTemplate by cliquing on `Scene > New Inherited Scene` and select `res://src/UI/Settings/SettingsPageTemplate.tscn`

Find a new signiffiant name for your name and save it inside `res://src/UI/Settings/Page/`

![name_inherited_scene.png](/Users/lflangis/Devs/Godot-Menu-Template.wiki/img/step_by_step/name_inherited_scene.png)

## Add your scene to the game

Open `res://src/UI/MainMenu.tscn` 

Add your scene just before `MenuTransition` and hide it

![add_scene.png](/Users/lflangis/Devs/Godot-Menu-Template.wiki/img/step_by_step/add_scene.png)

Open `res://src/UI/Settings/SettingsListPage.tscn`

Create a new `res://src/UI/Commons/Navigation/NavigationButton.tscn`

Setting it up to navigate to your new scene. Check Interface **layout and navigation documentation**

`tldr; Put the name of your new scene at navigate to`

![navigation_button.png](/Users/lflangis/Devs/Godot-Menu-Template.wiki/img/step_by_step/navigation_button.png)

## Prepare engine.cfg

Before going further, just check the **Configuration-files documentation** to have a better understanging of `engine.cfg`

`tldr; Add all your field (with an unique id) inside a section and setup all the options.`

Here a quick mock up of how to create all 4 availables fields. Check the **Fields documentation** to have a more informations.

```yaml
[demo]

;slider
slider = {
    "default": 0,
    "properties": {
        "value": 0
    }
}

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

If you think the content will not fit the screen height, add a the scene `ScrollContent.tscn` inside the content container. Create a new `VBoxContainer` where your gonna add all your new fields.

Set `VBoxContainer` 's horizontal size flags to `Fill` and `Expand`

![scroll_content.png](/Users/lflangis/Devs/Godot-Menu-Template.wiki/img/step_by_step/scroll_content.png)

## Setting up the Form node

Check the **Form node documentation** to know more. 

`tldr; It used to save, sync and edit everything with Config singleton`

- Engine file section: Section of engine.cfg

- Section title: Used by reset to default to show a custom reset to default dialog

![form.png](/Users/lflangis/Devs/Godot-Menu-Template.wiki/img/step_by_step/form.png)

## Add a fieldset

Instanciate a new `res://src/UI/Settings/Fields/FieldSet.tscn` as a child of `VboxContainer`

![new_fieldset.png](/Users/lflangis/Devs/Godot-Menu-Template.wiki/img/step_by_step/new_fieldset.png)

`To make it easier to maintains, I always name my Fieldset, the same name as my field. My field is named based on the engine.cfg key`

Right click on the Fieldset and make his children editable

![fieldset_editable_children.png](/Users/lflangis/Devs/Godot-Menu-Template.wiki/img/step_by_step/fieldset_editable_children.png)

![fieldset_editable_children_preview.png](/Users/lflangis/Devs/Godot-Menu-Template.wiki/img/step_by_step/fieldset_editable_children_preview.png)

## Add a new field

Let's said we want to add a new slider (it's the same for every other fields)

Add a new label as child of `Fieldset > FieldContainer`. Set his horizontal size flags to `Fill` and `Expand`. Wrote the futur field name or his associated translation key.

![label_params.png](/Users/lflangis/Devs/Godot-Menu-Template.wiki/img/step_by_step/label_params.png)

Instanciate a new `res://src/UI/Settings/Fields/SliderField.tscn` as child of `Fieldset > FieldContainer` 

![new_slider_field.png](/Users/lflangis/Devs/Godot-Menu-Template.wiki/img/step_by_step/new_slider_field.png)

Now setup all the exported variables

Friendly reminder

- `key` should be same as the one in `engine.cfg`, the name of the field

- `description` the accessible description, because sometime, the user doesn't have the background to understand some settings

![setup_slider.png](/Users/lflangis/Devs/Godot-Menu-Template.wiki/img/step_by_step/setup_slider.png)



Add a new `Node` as a child of your new field, rename it to `Updater` and attach your custom `Updater` script. Check the **Updater documentation **to see what it is



`tldr; an Updater will apply the properties values of the field.`



![updater.png](/Users/lflangis/Devs/Godot-Menu-Template.wiki/img/step_by_step/updater.png)



and voila



To add an new fieeld, just duplicate the previous `Fieldset` and delete the `SliderField`. Add your new field scene and updater and this is it.





![final.png](/Users/lflangis/Devs/Godot-Menu-Template.wiki/img/step_by_step/final.png)



`don't forgot to setup the default focused field on navigation`

![focus_node.png](/Users/lflangis/Devs/Godot-Menu-Template.wiki/img/step_by_step/focus_node.png)
