# Hosting a Package Repository

This page documents the JSON formats used by the EmoTracker client to discover game packs and how to set up your own package repository so users can install your packs from inside EmoTracker.

It is intended for **pack authors and repository hosts**. If you only want to install packs, use the in-app Package Manager instead.

> **Status:** Reflects the formats consumed by the `avalonia` branch of `EmoTracker-Community/EmoTracker`. The reference implementation lives in `EmoTracker.Data/Packages/PackageRepository.cs` and `EmoTracker.Data/Packages/PackageManager.cs`.

## Overview

When EmoTracker starts, it talks to a "service" — a static collection of JSON files (and optional images/zips) hosted over HTTPS. The service tells the client:

1. **Which games are supported** and what their metadata is (`supported_games.json`).
2. **Which package repositories the community publishes** (`package_repositories.json`).
3. For each repository, **which packs are available**, where to download them, and which features they support (`repository.json`).

The community service is hosted at:

```
https://emotracker-community.github.io/EmoTracker-Service/service/
```

…and is the default value of the `service_base_url` setting in the EmoTracker client. Anyone can host their own repository (just a `repository.json` plus the `.zip` files it links to) and either:

- Have it added to the official `package_repositories.json` so it ships with every install, or
- Have users add it manually as an "additional repository" in the EmoTracker settings.

You do **not** need to host your own copy of `supported_games.json` or `package_repositories.json` to publish a pack — only `repository.json` and the zip files it points at.

## File layout

A complete service looks like this:

```
service/
├── supported_games.json         # Master list of games + memory access policy
├── package_repositories.json    # Map of community repositories
├── games/                       # Game logo images referenced from supported_games.json
│   ├── alttpr_logo.png
│   └── ...
└── packages/
    ├── repository.json          # The official EmoTracker repository
    └── *.zip                    # Pack downloads referenced by repository.json
```

A **third-party repository** only needs:

```
your-host/
├── repository.json
└── your_pack.zip                # (Or hosted anywhere else reachable by URL)
```

## `supported_games.json`

The master list of games EmoTracker recognizes. The top-level value is an **object keyed by game key**. Each pack's `game_name` field must match one of these keys for the pack to be associated with a game in the UI.

Parsed in `PackageManager.cs:OnGameListDownloadCompleted`.

### Schema

```jsonc
{
  "<game key>": {
    "name":             "<display name>",        // optional, defaults to the key
    "series":           "<series name>",         // optional
    "image":            "games/<file>.png",      // optional, resolved against service_base_url
    "priority":         0,                       // optional int, default 10000 (lower = higher in list)
    "series_priority":  1,                       // optional int, default 10000
    "memory_watch_config": {                     // optional; controls autotracker memory access
      "memory_range_whitelist": [
        "0x00ffb0:0x00ffdf",
        "0x7e0000:0x7e00b0"
      ],
      "memory_range_blacklist": []
    }
  }
}
```

### Field notes

- **`name`** — Display name shown in the package manager. If omitted, the JSON key is used.
- **`series`** — Used to group games together in the UI. Free-form string.
- **`image`** — A path **relative to `service_base_url`** (so `games/alttpr_logo.png` resolves to `<service_base_url>games/alttpr_logo.png`). If omitted, a default banner is used.
- **`priority` / `series_priority`** — Sort order. Lower numbers appear first; the default of `10000` puts unspecified games at the bottom. Note that `Development` uses `series_priority: 10001` to push it to the very end.
- **`memory_watch_config`** — Defines which memory regions an autotracker is allowed to read for this game. This is a **security boundary**, not a hint:
  - Each entry is a string `"0xBEGIN:0xEND"` (hexadecimal, inclusive). Parsing is done by `PackageManager.Game.MemoryRange.TryParse`.
  - `END` must be `>=` `BEGIN`, otherwise the entry is rejected.
  - **If the `memory_watch_config` block exists but fails to parse, the entire address space is blacklisted** (`0x0` – `0xFFFFFFFFFFFFFFFF`). Be careful with the syntax.
  - If the block is omitted entirely, no whitelist/blacklist is applied for the game.

### Example

```json
{
  "A Link to the Past Randomizer": {
    "name": "The Legend of Zelda: A Link to the Past",
    "series": "Legend of Zelda",
    "series_priority": 1,
    "priority": 0,
    "image": "games/alttpr_logo.png",
    "memory_watch_config": {
      "memory_range_whitelist": [
        "0x00ffb0:0x00ffdf",
        "0x7e0000:0x7e00b0",
        "0x7ef000:0x7ef500"
      ],
      "memory_range_blacklist": []
    }
  }
}
```

## `package_repositories.json`

A flat object mapping a **display name** to a **URL pointing at a `repository.json`**. This is how the community curates the default list of repositories that ship with EmoTracker.

Parsed in `PackageManager.cs:OnRepositoryListDownloadCompleted`.

### Schema

```json
{
  "<display name>": "https://example.com/path/to/repository.json",
  "...": "..."
}
```

### Behavior

- The client downloads this file at startup, then for each entry constructs a `PackageRepository` and downloads its `repository.json`.
- On reload, repositories that are no longer in the list are removed; new ones are added.
- After processing the community list, any user-configured "additional repositories" (from `ApplicationSettings.AdditionalRepositories`) are loaded as well, so users can subscribe to repositories that aren't in the official list.
- The display-name key is what appears in the UI when the repository's own `name` field (see below) is missing or hasn't loaded yet.

### Adding your repository

You have two options:

1. **Have it added to the community list.** Open a PR against [`EmoTracker-Service/service/package_repositories.json`](https://github.com/EmoTracker-Community/EmoTracker-Service/blob/main/service/package_repositories.json) adding a new key/URL pair pointing at your `repository.json`. Keep the key short and recognizable (typically the host name or your handle).
2. **Tell users to add it manually.** Users can paste your `repository.json` URL into the "Additional Repositories" section of EmoTracker's settings — no PR needed.

## `repository.json`

The actual list of packs in a single repository. This is the **only file you must host** to publish packs. Parsed in `PackageRepository.cs:MWebClient_DownloadDataCompleted`.

### Schema

```jsonc
{
  "name": "<repository display name>",
  "packages": [
    {
      "name":                 "<pack display name>",       // required
      "author":               "<author>",                  // optional, defaults to "Unknown"
      "game_name":            "<key from supported_games>",
      "version":              "1.0.7.14",                  // required, System.Version format
      "required_app_version": "2.3.8.8",                   // optional, System.Version format
      "uid":                  "unique_pack_identifier",    // required
      "link":                 "https://.../pack.zip",      // required
      "documentation_url":    "https://...",               // optional
      "flags": [ "map", "pins", "chathud", "autotracker" ],
      "variants": [
        {
          "name":  "Item Tracker",
          "flags": [ "chathud", "autotracker" ]
        },
        {
          "name":  "Standard Map Tracker",
          "flags": [ "map", "pins", "chathud", "autotracker" ]
        }
      ]
    }
  ]
}
```

### Field notes

- **`name`** (root) — Display name of the repository in the UI. Falls back to the display name from `package_repositories.json` if omitted.
- **`packages`** — Array of pack entries. The client iterates them in order.
- **`name`** (entry) — Pack display name. **Required**; entries without one are silently skipped.
- **`author`** — Defaults to `"Unknown"` if omitted.
- **`game_name`** — Should match a top-level key in `supported_games.json`. The client doesn't fail if it doesn't match, but the pack will be unable to associate with a known game.
- **`version`** — Parsed with `System.Version.TryParse`, so it must be of the form `Major.Minor[.Build[.Revision]]`. **The entry is skipped entirely if this is missing or invalid** — this is the most common reason a pack fails to appear in the UI.
- **`required_app_version`** — Same format. If the user's installed EmoTracker is older than this, the pack is shown with status `AppUpdateRequired` and cannot be installed until they update.
- **`uid`** — Unique identifier for the pack. **Required**, and used as the local filename when installed (`<uid>.zip` inside the pack install directory). Must be unique across all repositories the user has loaded — collisions will cause one pack to overwrite the other on install.
- **`link`** — Direct download URL for the pack `.zip`. **Required**, must point at a real zip the client can fetch.
- **`documentation_url`** — Optional link surfaced in the UI for users who want to read pack documentation.
- **`flags`** — Array of capability strings. Recognized values (case-insensitive, from the `PackageFlags` enum):
  - `Map` — pack provides a map tracker
  - `Pins` — pack supports map pins
  - `ChatHUD` — pack supports the chat HUD overlay
  - `AutoTracker` — pack includes an autotracker script
  - `Unsafe` — pack does things the user should be warned about
  - `Official`, `Featured` — **privileged flags**. They are stripped unless the pack's `link` URL contains the configured `service_base_url`. You cannot mark your own pack as `Official` or `Featured` from a third-party host — only packs hosted on the official service can carry those flags.
- **`variants`** — Optional list of pre-configured variants the pack ships. Each variant has its own `name` and `flags` (with the same privilege rules). Variants appear as selectable options after install.

### Minimum valid entry

```json
{
  "name": "packages",
  "packages": [
    {
      "name": "My Cool Pack",
      "game_name": "A Link to the Past Randomizer",
      "version": "1.0.0",
      "uid": "my_cool_pack_authorname",
      "link": "https://example.com/packs/my_cool_pack.zip"
    }
  ]
}
```

### Common pitfalls

- **Pack doesn't appear in the UI:** check that `version` parses as a `System.Version`. `"1.0"` is fine; `"v1.0"` is not.
- **Two packs collide on install:** their `uid` values match. Pick a unique `uid` (typical convention: `<game>_<feature>_<author>`).
- **`Official` / `Featured` badges don't show:** expected from third-party hosts. They are reserved for the official service URL.
- **Autotracker can't read memory:** the relevant region isn't covered by the `memory_range_whitelist` in `supported_games.json` for that game. The whitelist is enforced by the client, not the pack.

## Setting up a new package repository

### 1. Build your pack zip

Author your pack as usual and produce a `.zip`. Note its intended `uid` — this is the identity the client will use forever, so pick something specific and namespaced (e.g., `alttpr_keysanity_yourname`, not `tracker`).

### 2. Decide where to host

Any HTTPS host that can serve a JSON file and a zip will work. Common choices:

- **GitHub Pages** — create a repo, enable Pages, commit `repository.json` and your `.zip` files. Many existing community repositories use this pattern (see entries in `package_repositories.json`).
- **Raw GitHub URLs** — point `link` and the entry in `package_repositories.json` at `https://raw.githubusercontent.com/<user>/<repo>/<branch>/repository.json`.
- **Your own web server** — serve the files statically over HTTPS.

The client uses standard HTTPS GETs and respects no-cache headers, so any static host is fine.

### 3. Write your `repository.json`

Use the schema above. Start with the **minimum valid entry** and add fields as needed. Make sure:

- `version` is a valid `System.Version` string.
- `uid` is unique and stable.
- `link` points at a real, downloadable `.zip`.
- `game_name` matches a key from [`supported_games.json`](https://github.com/EmoTracker-Community/EmoTracker-Service/blob/main/service/supported_games.json). If your game isn't listed there, open a PR adding it.

### 4. Test it locally before publishing

In EmoTracker's settings, add your `repository.json` URL as an **Additional Repository**. Reload the package list. Your pack should appear in the Package Manager with the correct name, author, version, and game association.

If it doesn't appear, the most likely causes are:

- The `version` field can't be parsed.
- One of the required fields (`name`, `uid`, `link`) is missing.
- The URL is unreachable or returning non-JSON.

### 5. (Optional) Submit to the community list

Once everything works, open a PR against [`EmoTracker-Service/service/package_repositories.json`](https://github.com/EmoTracker-Community/EmoTracker-Service/blob/main/service/package_repositories.json) adding your repository. This makes it available to all EmoTracker users by default without requiring them to paste a URL.

## Reference: client behavior summary

| File                          | Loaded from                                | Cache policy        | Failure mode                                  |
|-------------------------------|--------------------------------------------|---------------------|-----------------------------------------------|
| `supported_games.json`        | `<service_base_url>supported_games.json`   | `NoCacheNoStore`    | Game silently dropped on per-entry exception  |
| `package_repositories.json`   | `<service_base_url>package_repositories.json` | `NoCacheNoStore` | `CommunityRepositoryListError = true`         |
| `repository.json`             | URL from `package_repositories.json` or user's additional list | `NoCacheNoStore` | Repository marked `DownloadStatus.Error`      |
| Pack `.zip`                   | `link` field of a `repository.json` entry  | `BypassCache`       | Repository entry marked `DownloadError`       |

The `service_base_url` is configurable in the user's `ApplicationSettings`; everything in this document assumes the default value pointing at the community service.

## Status of `application_version.json`

The legacy WPF EmoTracker also consumed an `application_version.json` file at the service root for self-update. **This file is no longer read by the `avalonia` branch** — application self-update was removed in favor of distributing builds via GitHub releases. The file still exists in the service repo for compatibility with older WPF builds, but new repository hosts can ignore it entirely.
