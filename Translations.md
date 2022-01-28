The whole translation system use [Godot's translation server system](https://docs.godotengine.org/fr/stable/classes/class_translationserver.html). 

All the `.csv` are located in the folder `res://src/i18n/`.

CSV file should be divided by interface. It prevents conflicts when multiple devs work on the UI translations. Feel free to use only one if you want.



`At the first boot, the UI will match os language or English if not supported`



```python
extends Updater


func _ready() -> void:
	yield(owner, "ready")
	
	if Config.is_new:
		var os_locale = OS.get_locale().left(2)
		if TranslationServer.get_loaded_locales().find(os_locale):
			Events.connect("config_file_saved", self, "_on_Config_file_saved")
			Config.save_field(owner.form.engine_file_section, get_parent().key, os_locale)
```



## Add a new translation

- Check [Internationalizing games &mdash; Godot Engine (stable) documentation in English](https://docs.godotengine.org/en/stable/tutorials/i18n/internationalizing_games.html)

- Create a new `.csv` inside `res://src/i18n/`. 

- Add the supported locale and translations

```
,en,fr
audio.master_volume,"General Volume","Volume général"
audio.master_volume_description,"MASTER VOLUME - set the volume for all audio","VOLUME GÉNÉRAL - défini le volume pour l'ensemble des canaux audio"
```

- Open `Project > Project Settings... > Localization`

- Add your new file
