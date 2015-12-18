# Welcome to the Oblask-API-for-Superpowers wiki!

# Oblask
It's my API for Superpowers which I can use to create gale and many other things with my team.
# Audio
This namespace allows to do some actions related to the **Audio**.
## Playlist
It's a class to create and manage playlist, you can use it very easily.
### constructor(sounds: Sup.Audio.SoundPlayer[])
The class constructor takes one parameter which is a list of SoundPlayer in Superpowers Audio API.

```
let mySounds = [new Sup.Audio.SoundPlayer("your sound 1"), new Sup.Audio.SoundPlayer("your sound 2")];
let myPlaylist = new Oblask.Audio.Playlist(mySounds);
```