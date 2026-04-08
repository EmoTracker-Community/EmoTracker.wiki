# Packaging Your Pack

EmoTracker accepts a pack in two physical forms: a **loose directory** (the dev mode) or a **zip archive** (the shipping form). This page covers both — when to use each, where to put them on disk, and how to prepare a clean zip without the most common packaging mistake.

It also covers EmoTracker's **`-dev` command-line flag**, which gives you a separate sandboxed user directory so you can iterate on a pack without disturbing your main install.

> See [Authoring a Manifest](Authoring-Manifest) for the `manifest.json` reference and [Hosting a Package Repository](Hosting-a-Package-Repository) for publishing the finished `.zip` to other users.

## Where EmoTracker looks for packs

EmoTracker scans for installed packs at startup in **`<UserDirectory>/packs/`** (`PackInstallPath` in the source). Both forms live there as siblings:

```
<UserDirectory>/packs/
├── alttpr_emotracker_emosaru/      ← loose directory (dev mode)
│   ├── manifest.json
│   ├── scripts/
│   ├── items/
│   └── ...
└── another_pack_yourname.zip       ← shipped zip
```

The scanner walks every immediate subdirectory and every `*.zip` file at the root of `packs/`. Each becomes a candidate pack. Packs whose `manifest.json` is missing, malformed, or has no `uid` / `version` are silently rejected — see [Authoring a Manifest](Authoring-Manifest) for the parser's rules.

The location of `<UserDirectory>` depends on your platform; see [Map Location Colors → Where the file goes](Map-Location-Colors#where-the-file-goes) for the lookup order. The fastest way to find it on your system is to look for `application_settings.json`.

## Dev mode: loose directory

While you're authoring a pack, the easiest workflow is to keep it as a loose directory in your `packs/` folder. EmoTracker treats every subdirectory of `packs/` as a candidate pack and reads its files directly from disk via `DirectoryPackageSource`. No zip / unzip step, no copy step — edit a file, reload the pack, see the change.

### Setup

1. **Name the directory after your pack's `uid`.** For example, if your manifest has `"uid": "alttpr_my_tracker_yourname"`, the folder should be `alttpr_my_tracker_yourname/`. EmoTracker doesn't strictly require this, but it matches what the Package Manager produces when it installs your pack from a repository (`<uid>.zip`), keeps your dev folder distinguishable from other packs, and avoids `uid` confusion if you ever ship and re-install your own pack.
2. **Place it directly under `packs/`.** EmoTracker only scans the immediate children of `packs/`; nested folders aren't picked up.
3. **Make sure `manifest.json` is at the root of the directory.** That is, the path should be `packs/<uid>/manifest.json`, not `packs/<uid>/<uid>/manifest.json`.
4. **Reload the pack** from the gear menu's Installed Packages list to pick up your latest changes (or restart EmoTracker).

```
packs/
└── alttpr_my_tracker_yourname/
    ├── manifest.json
    ├── scripts/
    │   └── init.lua
    ├── items/
    ├── locations/
    ├── layouts/
    └── images/
```

### Reloading after edits

EmoTracker doesn't watch the filesystem for changes — when you edit a file, you need to manually reload the pack so the runtime re-runs `init.lua` and re-parses the JSON. The fastest path is to switch away from the pack and back via the gear menu's **Installed Packages** list. Restarting EmoTracker also works but is slower.

For Lua-script edits, the standard pattern is to keep EmoTracker open in one window and your editor open in another, and reload after every iteration. The script console (developer view) is where any errors and `print` calls go — leave it visible while you iterate.

## Shipping form: zip archive

When you're ready to publish your pack, you bundle it into a single `.zip` file and host that file somewhere. The zip is what users actually download — the [Package Manager](Installing-And-Loading-Packages) saves it as `<uid>.zip` in their `packs/` directory and loads it via `ZipPackageSource`.

### Preparing the zip

The zip's internal structure must match what EmoTracker's `ZipPackageSource` expects: file paths inside the zip are looked up directly with `mArchive.GetEntry(path)`, with no folder prefix. **Your `manifest.json` must be at the root of the zip**, not nested inside a directory.

The right structure looks like this (`unzip -l` view):

```
my_pack.zip:
  manifest.json          ← at the root
  scripts/init.lua
  items/common.json
  locations/dungeons.json
  layouts/tracker.json
  images/...
```

The wrong structure looks like this:

```
my_pack.zip:
  alttpr_my_tracker_yourname/      ← UNWANTED top-level directory
    manifest.json
    scripts/init.lua
    ...
```

When EmoTracker tries to open `manifest.json`, the zip lookup returns `null` because the actual entry is `alttpr_my_tracker_yourname/manifest.json`, not `manifest.json`. The pack silently fails to load.

### The most common mistake

The most common way to produce a broken zip is:

> Right-click your pack folder → "Compress" / "Send to → Compressed (zipped) folder"

Most operating-system zip tools, when given a folder, create a zip whose **first entry is the folder itself**. That puts every file one level too deep. Even though your zip looks fine when you double-click it (you see the folder, then your files inside), EmoTracker sees `<uid>/manifest.json` instead of `manifest.json` and rejects it.

The fix is to compress the **contents** of the folder, not the folder itself. Two reliable ways:

**Option A — `cd` into the folder first** (Windows / macOS / Linux command line):

```
cd packs/alttpr_my_tracker_yourname
zip -r ../alttpr_my_tracker_yourname.zip .
```

The `.` tells `zip` to add everything in the current directory, with paths relative to here, so `manifest.json` ends up at the zip root.

**Option B — select all files inside the folder, then compress:**

Open the folder, select every file and subfolder inside (`Ctrl+A`), and right-click → Compress / Send to → Compressed folder. This zips the **selected items**, not the parent folder, so paths inside the zip are correct.

After zipping, **always verify** with `unzip -l my_pack.zip` (or by opening the zip in any archive viewer): you should see `manifest.json` listed at the top level, not under a folder.

### Naming the zip

Name your zip after your pack's `uid` — `<uid>.zip`. Three reasons:

1. **The Package Manager uses `<uid>.zip` as the install filename** when it downloads your pack from a repository. Matching that on the source side keeps the file's identity consistent across hosting, downloading, and installation.
2. **`uid` collisions overwrite each other** at install time. Two zips with the same `uid` can't coexist; naming the file after the `uid` makes the intended identity obvious.
3. **It avoids confusion** if you ever drop your shipping zip into a `packs/` folder that already has the loose dev directory — both have the same identity, so the runtime picks one consistently.

### Validating the zip end-to-end

Before publishing, do a full round-trip on your own machine:

1. Build the zip as described above.
2. Drop it into your `<UserDirectory>/packs/` folder (or, if you want to test the install path, host it locally and add a one-pack `repository.json` as an Additional Repository in the Package Manager — see [Hosting a Package Repository → Test your repository locally](Hosting-a-Package-Repository#step-4-test-your-repository-locally)).
3. Restart EmoTracker (or reload the package list from the Package Manager).
4. Confirm the pack appears in **Installed Packages** under the gear menu, loads cleanly, and behaves the same as the loose directory you authored against.

If the pack doesn't show up, check the script console for errors and re-verify the zip structure with `unzip -l`.

## The `-dev` command-line flag

Launching EmoTracker with **`-dev`** on the command line redirects EmoTracker's user data directory to a **separate `dev` sandbox**. Instead of using the normal `Documents/EmoTracker/` (or `%APPDATA%/EmoTracker/`) directory, the runtime uses `Documents/EmoTracker/dev/` (or `%APPDATA%/EmoTracker/dev/`).

This is implemented in `EmoTracker.Core/UserDirectory.cs` — when the command line contains `-dev`, the user-data path has `dev` appended and the runtime exposes an `IsDevMode` flag.

### What that means for you

The dev sandbox is a **complete second copy** of everything user-data-related. It has its own:

- `packs/` directory
- `saves/` directory
- `application_settings.json`
- `application_colors.json`
- `application_version.json` (legacy)
- Pack overrides
- Logs

Nothing in the dev directory affects your normal install, and vice versa. You can install different packs, use different colors, save different runs, and reset the dev directory at any time without losing your main tracker state.

### When to use it

- **Authoring a new pack** — drop your dev directory in `<UserDirectory>/dev/packs/` and run EmoTracker with `-dev`. Your main install's pack list stays clean, and your pack's settings and saves don't pollute your normal usage.
- **Testing pre-release versions** of someone else's pack without removing the stable version from your main install.
- **Reproducing a bug from scratch** — wipe the dev directory between runs without losing your real saves.

### How to launch with `-dev`

The exact syntax depends on how EmoTracker is installed.

| Platform | Launch |
|---|---|
| Windows (installed via the installer) | Open a Command Prompt or PowerShell, navigate to the install folder, and run `EmoTracker.exe -dev`. Or create a shortcut and append ` -dev` to the Target field. |
| Windows (portable) | Same — append ` -dev` to the executable invocation or shortcut. |
| macOS | `open -a EmoTracker.app --args -dev` from Terminal, or invoke the binary directly inside the `.app` bundle. |
| Linux | Run the EmoTracker binary with `-dev` as an argument. |

The tracker title bar / window doesn't currently advertise that you're in dev mode visually, so the easiest way to confirm is to check the path of `application_settings.json` next to it — it'll be under a `dev/` subdirectory.

### Tips

- **Set up a dedicated shortcut** (`EmoTracker (Dev)`) so you can launch the dev sandbox with one click. Append `-dev` to the Target field on Windows or pass it as an argument in your launcher of choice.
- **Symlink your pack folder** if you want to share data between dev and main installs. On Windows you can `mklink /D <UserDirectory>/dev/packs/<uid> <repo path>/<uid>` to keep your dev pack pointing at a working git repo.
- **Don't run dev and main side-by-side editing the same pack.** Both processes scan the same pack zip / folder; if both are loaded, both consume the same files and the picture gets confusing fast. Pick one at a time.

## Tips and pitfalls

- **Folder/zip name should match `uid`.** Not strictly required by the loader, but matching the Package Manager's install convention prevents identity confusion.
- **`manifest.json` must be at the root of the zip.** No folder prefix. Verify with `unzip -l` before publishing.
- **Don't right-click-compress your pack folder.** Most OS zip tools wrap the folder in another directory inside the zip. Compress the folder's *contents* instead.
- **Dev directory and zip both work — pick one per install.** EmoTracker sees both loose directories and `*.zip` files in the same `packs/` scan; if both have the same `uid`, only one is loaded and the precedence isn't guaranteed.
- **Use `-dev` while authoring.** A clean sandbox keeps your main install untouched and makes it easy to verify your pack works on a "fresh" environment without uninstalling your real packs.
- **Reload, don't restart, when iterating.** Switching the active pack via the Installed Packages menu is faster than restarting EmoTracker for every change.

## See also

- [Developer Setup](Developer-Setup) — tools, schema validation, and the pack directory layout
- [Authoring a Manifest](Authoring-Manifest) — the `manifest.json` reference, including `uid` requirements
- [Image Filters](Authoring-Image-Filters) — the filter spec used in image references
- [Hosting a Package Repository](Hosting-a-Package-Repository) — once your zip is built, publish it
- [Installing and Loading Packages](Installing-And-Loading-Packages) — how end users will install and load your finished pack
