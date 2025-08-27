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
  "songName": "sansational",
  "bpm": 130,
  "scrollSpeed": 2,
  "stage": "hall",
  "characters": {
  "opChar": "template",
  "plrChar": "ic-bf"
  }
}
```


## Chart Info
- Charts map notes to the song. Right now, it uses a format which is really simple to understand.
Heres an example:
```

## Folder Location
- All songs go in: `public/files/songs/`  
- Keep the folder organized — no dumping 50 songs in the root.