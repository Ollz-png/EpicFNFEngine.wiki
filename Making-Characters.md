# Making Your Own EAR Characters

This page will teach you how to **edit or create your own EAR characters** for EpicFNFEngine.

---

## Note Strums (for broadcasts)

Each note in the game corresponds to a number for broadcasting animations:

1. Opponent Left → `1`
2. Opponent Down → `2`
3. Opponent Up → `3`
4. Opponent Right → `4`
5. Player Left → `5`
6. Player Down → `6`
7. Player Up → `7`
8. Player Right → `8`

---

## Making an Opponent

1. Download the [template character](https://github.com/Ollz-png/EpicFNFEngine/raw/refs/heads/main/public/files/characters/template.pms).  
2. Open [PenguinMod](https://studio.penguinmod.com/) and load the `.pms` sprite.

You will see a few things:

![Custom block example](https://github.com/user-attachments/assets/9e6c0c29-5470-4879-9eda-f58825a53566)

The **custom block** triggers an animation to play with the specified prefix:  

- If the prefix is `Left`, the frames played will be:
  ```
  Left1, Left2, Left3, ...
  ```
- Similarly, `Right`, `Up`, `Down`, or any custom prefix will play the frames that match that prefix.

---

## Making the Boyfriend Character

When creating a **Boyfriend** character, you need to account for **singing directions and miss animations**.

1. Download the [boyfriend character](https://github.com/Ollz-png/EpicFNFEngine/raw/refs/heads/main/public/files/characters/boyfriend.pms).  
2. Open [PenguinMod](https://studio.penguinmod.com/) and load the `.pms` sprite.

- Standard frame prefixes: `Left`, `Down`, `Up`, `Right`  
- **Miss frames** (triggered when a note is missed) use the same direction prefixes with a `miss` suffix, e.g., `5miss`, `6miss`.  
- Idle frames are usually named `Idle`.


## Tips for Editing Characters

- Keep **frame sizes consistent** across all animations.  
- Use **clear naming conventions** (`Idle`, `Left`, `Leftmiss`, etc.).  
- Test in small increments to ensure offsets and animations look correct.

---