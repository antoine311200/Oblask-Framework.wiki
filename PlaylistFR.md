# Playlist
C'est une classe qui permet de gérer et de créer des listes de son (playlist) très facilement.
###constructor(sounds: string[], multiple?: boolean)
Le constructeur prend un paramètre, une liste de chemin menant aux fichiers sonores.. Et un optionnel permettant d'accepter les sons egaux à différents index. (CF. enableMultiple())

```typescript
let mySounds = [
   "your sound 1", 
   "your sound 2"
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

myPlaylist.add("sound special");

let sound = "one more sound";
myPlaylist.add(sound);
```

##replace(sound: string, index: number)
Pour remplacer un son dans la liste. Permet de créer un nouveau son à un index encore indéfini (par exemple si on a une liste de deux sons il est possible de créer un nouveau son à la position 4 avec cette méthode, alors les index 2 et 3 seront _null_)

```typescript

//Le son à l'index 1 sera remplacé dans le cas de cette playlist
// -> "your sound 2" sera maintenant "nouveau son"
myPlaylist.replace("nouveau son", 1)

//Crée un son à l'index 5 donc les index 2, 3 et 4 seront initializé à _null_
myPlaylist.replace("encore un son", 5);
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

##isPlaying(index?: string)
Retourne si l'index ou tous les sons sont joués ou non.

```typescript
myPlaylist.isPlaying(1); //retourne _false_

myPlaylist.play(1);
myPlaylist.isPlaying(1); //retourne _true_
```

##setTimer(time: number, loop: boolean, action: string, ...args)
Enclenche un timer qui fait une action au bout d'un certains temps donné. Peut être boubler avec le paramètre _loop_.
Action :
 * play, playAll
 * pause, stop
 * add, replace, remove, removeAll
A placer dans l'**update()**. **...args** correspond aux arguments que prend la fonction de l'action.

```typescript
update() {
  //Joue le son à l'index 1 tous les 600 tics (~10sec)
  playlist.setTimer(600, true, "play", 1);
}
```

##replay(index: number, timer?: number)
Rejoue un son tout les _timer_ secondes = _setTimer(timer, true, "play", index)
Si _timer_ n'est pas définie le son est booclé quand il se finit.

```typescript
//Rejoue le son à l'index 0 toutes les 12 secondes.
myPlaylist.replay(0, 12);
```

##setVolume(index?: number) / getVolume()
Définie ou retourne les volumes d'un son ou de tous les sons.

##setPan(index?: number) / getPan()
Définie ou retourne le pan d'un son ou de tous les sons.

##setPitch(index?: number) / getPitch()
Définie ou retourne le pitch d'un son ou de tous les sons.

##setLoop(value: boolean, index?: number)
Définie si un son (ou tous) seront répétés.

##getState(index?: number)
Retourne le Sup.Audio.SoundPlayer.State (Paused, Played, Stopped) d'un son ou de tous.

##getPath(index?: number)
Renvoie le chemin de l'asset d'un son ou de tous.

##getSounds()
Obtient une liste de tous les sons de la playlist.

##enableMultiple(restore?: boolean)
Permet d'avoir des sons égaux à différents index. True par défaut. Si la liste a été formatter par un **disableMultiple()** il est possible de la recupérer en mettant à true restore.

##disableMultiple()
Désactive les sons multiples et formatte la liste de sons pour qu'il n'y est plus de doublons. (Garde en mémoire l'ancienne liste pour la restaurer au besoin).

```typescript
myPlaylist.add("your sound 4");
myPlaylist.add("your sound 4");
myPlaylist.disableMultiple();

Oblask.System.log(myPlaylist.getPaths()); // ["your sound 1, "your sound 2, "your sound 4"]

myPlaylist.enableMultiple(true);
Oblask.System.log(myPlaylist.getPaths()); // ["your sound 1, "your sound 2, "your sound 4", "your sound 4"]
```

##checkDouble()
Vérifie si la liste comporte des doublons et renvoie une liste des doublons présents.

##getIndex(sound: string)
Trouve l'index d'un son en fonction de son chemin d'accès (chemin de l'asset).
Si la liste permet d'avoir des sons multiples alors si l'index est multiple une liste sera renvoyée.

```typescript
//...
myPlaylist.getIndex("your sound 1"); //Retourne 0

myPlaylist.add("your sound 1");
myPlaylist.getIndex("yoursound 1"); //Renvoie [0, 2]
```
