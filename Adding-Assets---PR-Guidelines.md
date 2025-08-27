Alright, so you’re ready to contribute some epic stuff to EAR (Epic AYS Remake)! Here’s how to do it without turning the repo into a pile of mush.

## General Rules
- Always create a **new branch** for your changes. Don’t commit directly to `main`.  
- Keep your files tidy: lowercase, underscores instead of spaces, and descriptive names.  
- Test whatever you can locally before submitting a PR. Even if a feature isn’t fully implemented yet, you don’t want to break the engine.  

## Adding Songs
1. Place your song files in `public/files/songs/`.  
2. Make sure your file names are clear, e.g., `sansational/` or `epic/` and NOT 'supercalagfesjfisehfisehbfSEBFOEBFSE/'.  
3. Test the song in the engine to make sure it plays correctly.  

## Adding Characters
Characters aren’t fully implemented yet, but here’s the structure:  
- Put .pms files in `public/files/characters/`.  
- Test what you can locally — your sprites might not show up yet, but keeping them organized now prevents future chaos.  

## Adding Stages
Stages also aren’t fully implemented yet.  
- Place them in `public/files/stages/`.  
- Even if they don’t appear in-game yet, adding them properly now means future updates will recognize them immediately.  

## Adding Icons
- Put icons in `public/files/icons/`.  
- Naming: match the character name or stage they belong to (`bf_icon.png`, `epic_stage_icon.png`). This needs updating. 
- Again, they might not show in-game yet, but organization is key.  

## Submitting a Pull Request
1. Make sure your branch is up-to-date with `main`.  
2. Submit your PR with a **clear title** and **description of what you added/changed**.  
3. Wait for review before merging — I'll make sure nothing breaks the engine.  

## Tips
- Don’t touch `Project.pmp` unless you’re fixing bugs or adding engine features. Stick to assets.  
- Back up your work — seriously, we’ve all had that “oops I overwrote the main file” moment.  
- Have fun! This project is a mix of polished ideas and chaos, so get creative while following the wiki rules.  

---

Following these guidelines will make your contributions safe, clean, and easy to merge.
