# Saving and Loading Tracker State

EmoTracker can save the current state of your tracker — items collected, locations checked, hints, and so on — to a file, and load it back later. This is useful for pausing a long run, sharing a state with someone else, or recovering after a crash.

This page covers how to save and load through both the menu and the keyboard, where save files live, and what changes can cause an old save file to fail to load.

## Saving

You must have an **active pack loaded** to save. If no pack is active, the Save options are disabled.

### Save (overwrite the current file)

| Method | How |
|---|---|
| Menu | Click the gear/settings button → **Application → File → Save** |
| Keyboard | `Ctrl/Cmd` + `S` |

If you have already saved or loaded a file in this session, **Save** writes back to that same file with no prompt. If you haven't, it falls back to behaving like **Save As...** and asks where to put the file.

### Save As... (pick a new location)

| Method | How |
|---|---|
| Menu | Click the gear/settings button → **Application → File → Save As...** |
| Keyboard | `Ctrl/Cmd` + `Shift` + `S` |

This always opens a file dialog, lets you pick a name and folder, and writes a fresh save file there. After a successful Save As..., subsequent **Save** operations will overwrite that new file.

### Where saves go by default

The default save folder is a `saves/` directory inside EmoTracker's user data directory. EmoTracker will create it the first time you save if it doesn't exist. You can save anywhere you like — the default is just where the file dialog opens first.

Save files use the `.json` extension and are plain JSON.

## Loading

| Method | How |
|---|---|
| Menu | Click the gear/settings button → **Application → File → Open** |
| Keyboard | `Ctrl/Cmd` + `O` |

Pick a `.json` save file. If the load succeeds, your tracker is restored to the saved state and that file becomes the current save target — so a later `Ctrl/Cmd + S` will overwrite it.

If the load fails, EmoTracker shows a dialog explaining the most likely reasons and reverts to a clean reload of your active pack so you can keep playing.

> **Tip:** All of these shortcuts are also listed on the [Keyboard Shortcuts](Keyboard-Shortcuts) page.

## What can invalidate a save file?

A save file is tightly bound to the pack (and variant) it was created with. Several things can cause a previously-working save to fail to load:

- **The pack or variant no longer exists.** If you uninstalled the pack, switched to a different pack, or the variant you used was removed, the save can't be applied.
- **The pack version has changed.** Updating the pack to a newer version can change the data the save references. Old save files made with a previous version may no longer load against the new version.
- **The pack contents have changed.** Even at the same version, edits or replacement files can shift things around enough that an existing save no longer matches.
- **User overrides have been added or changed.** Certain kinds of pack overrides applied after a save was created can affect compatibility.
- **The save file is corrupted.** If the file was edited, truncated, or partially written (for example because the disk filled up mid-save), it won't parse.

When EmoTracker can't load a save, it shows a dialog listing these possibilities and reloads your current pack from scratch — your active session is not lost.

### How to avoid losing progress

A few habits help keep your saves usable:

- **Save often,** especially before updating a pack or switching variants.
- **Keep a copy** of important saves outside the default `saves/` folder if you might uninstall or update the pack.
- **Don't update mid-run** unless you're prepared for the save to be incompatible afterwards. If a pack update is available but you're partway through a tracked run, finishing the run on the current version is the safest option.
- **Match the pack to the save.** When sharing a save with someone else, make sure they have the same pack and the same version installed.
