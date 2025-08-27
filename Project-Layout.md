Alright, here’s the lowdown on how the EAR (Epic AYS Remake) project is organized. Knowing this will save you from accidentally dropping assets in the wrong place or breaking the engine.

## Root Directory
- `Project.pmp` → The main project file / engine. This is where all the code lives. Don’t mess with it unless you know what you’re doing.
- `public/files/` → All the songs, sprites, and stages live here. This is where contributors will mostly be working. This is also so vercel knows where shtick is.

## Assets Folder
- `public/files/songs/` → All the songs go here. If you’re adding a new track, this is your home.  
- `public/files/characters/` → Character sprites and animations (not fully implemented yet).  
- `public/files/stages/` → Stage backgrounds (also not fully implemented yet).
- `public/files/icons/` → Character icons (ALSO not fully implemented yet).    

## Notes on the Layout
- **Sprites and stages might not show up in-game yet**, so don’t panic if things look empty.  
- Most of your contributions will be adding songs for now, but everything else is fair game for testing and PRs.  
- Keep your folders tidy — use lowercase names, underscores instead of spaces, and descriptive file names (`epicness/`, `character_bf.pmp`, etc.).  

## Tips
- If you’re unsure where to put something, check this layout first.  
- Always test locally before submitting a PR — even if a feature isn’t fully implemented, you want to make sure your additions don’t break the engine. (Note, testing locally is really hard, so i recommend making a fork of this project, as basically EVERYTHING is hosted on vercel.)  
- Back up your work. Seriously. Backup is life.  

---

Knowing this layout will make contributing much smoother and prevent chaos in the repo. Keep this page handy while you’re adding stuff!
