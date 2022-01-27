Sound is a great way to provide feedback to an user experience and should reflect the in-game experience the player will encounter.  Be sure to create or uses the correct sounds pack.

All audio file are located inside `res://src/assets/audio/UI`. They are all part of kenney's [interface sound]([Kenney &bull; Interface Sounds](https://www.kenney.nl/assets/interface-sounds)) pack and [ui-audio]([Kenney &bull; UI Audio](https://www.kenney.nl/assets/ui-audio)) pack. They are mainly there to be **placeholder**.

## Sound scene explained

I divide all my sound to small scenes located inside `res://src/UI/Audio/`. 

Those scenes were created to be use the submodule of `res://src/UI/Audio/ConnectAudio`. Those small script will connect the AudioPlayer scene to his owner and ensure that the sound is play when the correct signal is player.

e.g. UIConnectAudioToPressed.tscn use UIConnectAudioToPressed.gd. It will connect the AudioPlayer to owner's signal `Pressed`.

```python
# Decoupled system to connect an Audioplayer
# To his owner with the signal pressed
# @category: Audio
extends Node


func _ready():
    var audio_player := get_parent()

    if not audio_player.owner.has_signal("pressed"):
        print_debug(
            (
                "%s doesn't have a pressed signal for %s"
                % [audio_player.owner.get_name(), audio_player.get_name()]
            )
        )
        queue_free()
        return

    if audio_player.stream == null:
        printerr("%s stream value is null" % audio_player.get_name())

    audio_player.owner.connect("pressed", audio_player, "play")
```

This implementation was created to make all audio resusable and customizable as possible. When you encounter some specific corner case, you can just add your audio scene with a ConnectToAudio scene as a child. It will do all the job you needs. Just need to edit the owner to emit the correct signal at the correct moment.

## How to change sound

All sound are divided into 4 categories; Navigation, Negative, Neutral and positive. You are free to custom and change those folders, they are only there to make the sound library easier to read.

Let's said you want a new focus sound. Just open `res://src/UI/Audio/Navigation/UIFocusSfx.tscn`.  Drag'n drop a new audio file for UIFocusSfx audio player and voil'a. All the UI element that use UIFocusSfx will emit your new sound.
