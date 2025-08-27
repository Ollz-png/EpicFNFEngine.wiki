Alright, contributors — this is your cheat sheet for adding songs to the Epic AYS Remake. Follow this, and your tracks will actually play instead of breaking the engine.

## File Type
- Songs should be in **`.mp3`** format.
- Make sure the files aren’t corrupted — nothing worse than a silent track.

## Naming Conventions
- Use **lowercase letters** and **underscores** instead of spaces.  
- Songs must always contain atleast a `voices.mp3` and `inst.mp3`

## Metadata
Heres an example of what a meta.json should look like. I'm not bothered explaining allat
```json
{
  "songName": "sansational", // Song name goes here
  "bpm": 130, // Song BPM, must be accurate or camera bops might be off
  "scrollSpeed": 2, // How fast the notes scroll
  "stage": "hall", // The stage used in the song
  "characters": { // Self explanatory.
  "opChar": "template",
  "plrChar": "ic-bf"
  }
}
```


## Chart Info
- Charts map notes to the song. Right now, it uses a format which is really simple to understand.
Heres an example:
```
["5.625","2","0","281.25"]
["6","1","0","0"]
["6.375","2","0","0"]
["6.563","4","0","0"]
["6.75","3","0","0"]
["7.125","3","0","0"]
["7.313","3","0","0"]
...
```
Each note is in the format, [a, b, c, d]. with a b c and d meaning something, while also being a string.
- a: The note time.
- b: The strum the note is on. Goes 1 to 8.
- c: The custom note name, if its a custom notetype.
- d: Note hold length, in MS.

## Folder Location
- All songs go in: `public/files/songs/`  
- Keep the folder organized — no dumping 50 songs in the root.