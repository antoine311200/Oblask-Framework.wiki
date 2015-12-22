# Playlist
C'est une classe qui permet de gérer et de créer des listes de son (playlist) très facilement.
###constructor(sounds: string[])
Le constructeur prend un paramètre, une liste de chemin menant aux fichiers sonores..

```typescript
let mySounds = [
   new Sup.Audio.SoundPlayer("your sound 1"), 
   new Sup.Audio.SoundPlayer("your sound 2")
];
let myPlaylist = new Oblask.Audio.Playlist(mySounds);
```

##play(index: any, loop?: boolean)
Cette méthode a deuxparamètres dont un optionnel. L' "index" joue le son placé à cette index dans le constructeur (Attention: en typescript les index commence à 0), il peut aussi être une liste d'index pour jouer plusieurs sons à la fois. Et le second paramètre permet de rejouer le son si on refait un appel du même index sinno le son continuera de jouer sans recommencer du début si il y a un appel sur cet index.

```typescript
//La variable _mySounds_ se reporte à l'initialization plus haut
let myPlaylist = new Oblask.Audio.Playlist(mySounds); 

//Joue le premier sons de la liste ("your sound 1")
myPlaylist.play(0);

//Joue le second avec le paramètre de replay à true
myPlaylist.play(1, true);

//Joue les deux sons en même temps
myPlaylist.play([0, 1]);
```

##pause(index?: number)
Il y a un paramètre optionnel permettant de mettre en pause un son joué de la playlist. Si il n'y a pas cette argument à l'appel, alors tous les sons joués serons en pause.

```typescript
//[...] Initialisation de la variable plus haut
myPlaylist.play(0);

//Si on fait un clique gauche alors le son à l'index 0 (le premier) sera en pause
if(Sup.Input.wasMouseButtonJustPressed(0)) {
   myPlaylist.pause(0);
}
```

##stop(index?: number)
Comme pour la méthode _pause_ mais cette fois arrète le(s) son(s).

```typescript
//[...] Initialisation

//Les deux sons en position 0 et 1 sont joués
myPlaylist.play([0, 1], true);

//On arrête seulement le deuxième son, le premier (index 0) continuera d'être jouer
myPlaylist.stop(1);
```

##playAll()
Une méthode permettant de jouer tous les sons d'une playlist à la fois. Très pratique dans le cas d'une très longue playlist où on aurait besoin de jouer tous les sons.

```typescript
/*Imagine qu'il y est un playlist "myPlaylist" qui contient 50 
sons différents à la place de mettre chaque son dans un tableau 
avec une boucle for, on utlise cette méthode et on economise plusieurs 
lignes de codes*/

//Les 50 sons de la playlist seront joué en même temps
myPlaylist.playAll();
```

##add(sound: string)
Ajoute un nouveau son à la fin de la liste des sons.

```typescript
//[...] Initialisation...

myPlaylist.add(new Sup.Audio.SoundPlayer("sound special"));

let sound = new Sup.Audio.SoundPlayer("one more sound")
myPlaylist.add(sound);
```

##remove(index: number)
Pour supprimer un son
**Attention**: Ne pas réutiliser ensuite l'index ensuite car il sera vide et aucun son ne sera joué.

```typescript
//Initialisation...

//Supprime le son à l'index 0
myPlaylist.remove(0);
```

##removeAll()
Pour supprimer tous les sons de la playlist.

```typescript
//...

//Supprime tous les sons
myPlaylist.removeAll();
```