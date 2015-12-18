# Audio
This namespace allows to do some actions related to the **Audio**.
## Playlist
It's a class to create and manage playlist, you can use it very easily.
###* constructor(sounds: Sup.Audio.SoundPlayer[])
The class constructor takes one parameter which is a list of SoundPlayer in Superpowers Audio API.

```typescript
let mySounds = [
   new Sup.Audio.SoundPlayer("your sound 1"), 
   new Sup.Audio.SoundPlayer("your sound 2")
];
let myPlaylist = new Oblask.Audio.Playlist(mySounds);
```

###* play(index: number | number[], loop?: boolean)
This method has two parameters including one optional. The index parameter allows to play the index of the sound register in the variable and the second one, to loop the sound and restart it at each new play method of this index.

```typescript
let myPlaylist = new Oblask.Audio.Playlist(mySounds); //mySounds refers to the variable above.

//Play the first sound in the list ("your sound 1")
myPlaylist.play(0);

//Play the second one with the loop boolean to reset it at each call.
myPlaylist.play(1, true);
```

###* pause(index?: number)
There is one optional parameter which allows to stop one sound in particular in the playlist but if it is null all the sound played are paused.

```typescript
//[...] Initialization of the variable above
myPlaylist.play(0);

if(Sup.Input.wasMouseButtonJustPressed(0)) {
   myPlaylist.paused(0); //If left click is pressed the sound at index 0 is paused.
}
```
