# Lax

Lax is a custom Codex desktop pet generated from image2-based cartoon character art.

## Preview

![Lax contact sheet](assets/contact-sheet.png)

## Included Files

- `lax/pet.json` - pet metadata
- `lax/spritesheet.webp` - 9-state Codex pet spritesheet
- `assets/contact-sheet.png` - visual QA contact sheet
- `assets/validation.json` - spritesheet validation result

## Install

Copy the `lax` folder into your Codex pets directory:

```bash
cp -R lax ~/.codex/pets/lax
```

Then restart or refresh Codex and select `Lax` from the pet list.

## States

- `idle`: computer-ready idle, so active work does not visually fall back to sleep
- `running-right`: carrying a laptop while moving right
- `running-left`: carrying a laptop while moving left
- `waving`: lazy greeting
- `jumping`: startled small hop
- `failed`: sad failure state
- `waiting`: waiting for user confirmation
- `running`: using a laptop while executing a task
- `review`: happy success state

## Notes

The pet was validated as a standard Codex pet spritesheet: `1536x1872`, 57 used frames, transparent background, and no validation errors.
