# NDI Broadcasting

EmoTracker supports [NDI®](https://ndi.video/) (Network Device Interface) for broadcasting your tracker layout as a live video source on your local network. This lets you pull the tracker into OBS, vMix, Streamlabs, or any other NDI-capable application without any screen capture or window management.

## What is NDI?

NDI is a royalty-free standard for sending high-quality, low-latency video between devices on the same network. When active, EmoTracker advertises a video source called **"EmoTracker Broadcast View"** on your local network that any NDI receiver can connect to and display.

## Prerequisites

You need the NDI runtime installed on the machine running EmoTracker. Download the **NDI Tools** package from the [NDI website](https://ndi.video/tools/) — it installs the NDI runtime libraries that EmoTracker loads at startup.

> On **macOS**, the NDI runtime is also bundled with **NDI Scan Converter** (a separate NDI Tools utility). If you have NDI Scan Converter installed, the runtime is already present.

The NDI runtime does **not** need to be installed on the machine receiving the video feed — only on the machine running EmoTracker.

## How it works

NDI is always enabled — there is no on/off switch. When a pack that defines a **Broadcast Layout** is loaded, EmoTracker automatically creates a hidden off-screen window that renders and transmits the layout as an NDI source. The **NDI logo** appears in the status bar to confirm the source is active.

> NDI requires that the loaded pack defines a Broadcast Layout. If the pack has no broadcast layout, no NDI source is created. Refer to [Authoring Layouts](Authoring-Layouts) for how to set one up.

## Settings

NDI has no in-app settings UI. Options are configured by editing `application_settings.json` in your EmoTracker data directory:

| Platform | Path |
|---|---|
| Windows | `%USERPROFILE%\Documents\EmoTracker\application_settings.json` |
| macOS | `~/Documents/EmoTracker/application_settings.json` |
| Linux | `~/Documents/EmoTracker/application_settings.json` |

If your Documents folder does not exist or is not writable, EmoTracker falls back to `%APPDATA%\EmoTracker\` (Windows) or `~/.config/EmoTracker/` (macOS / Linux).

### Available keys

| Key | Type | Default | Description |
|---|---|---|---|
| `enable_background_ndi` | boolean | `true` | When `true`, the NDI source runs in the background even when the Broadcast View window is closed. When `false`, the source is only active while the Broadcast View window is open. |
| `ndi_frame_rate` | number | `30` | Target frame rate for the NDI output in frames per second. Only written to the file if greater than 1. |
| `ndi_output_scale` | integer | `1` | Integer scale multiplier applied to the broadcast layout before sending. `2` doubles the output resolution. Only written to the file if greater than 1. |

Example:

```json
{
  "enable_background_ndi": true,
  "ndi_frame_rate": 60,
  "ndi_output_scale": 2
}
```

Edit the file while EmoTracker is closed, then relaunch for changes to take effect.

## Using the NDI source in OBS

1. In OBS, click the **+** button in the **Sources** panel.
2. Select **NDI™ Source**.
   - If NDI Source is not listed, install the [obs-ndi plugin](https://github.com/obs-ndi/obs-ndi).
3. In the source properties, set **Source Name** to `EmoTracker Broadcast View`.
4. Click **OK**. The tracker layout will appear in your scene.

The NDI source name will also include your computer's hostname, which is normal — search for `EmoTracker` in the source list if you do not see it immediately.

## Troubleshooting

**The NDI logo does not appear in the status bar**
: Confirm the NDI runtime is installed. Confirm the loaded pack defines a broadcast layout — if it does not, no NDI source is created.

**The source does not appear in OBS / vMix**
: Confirm EmoTracker and your receiving application are on the same local network segment. Some routers block mDNS/multicast traffic between Wi-Fi and wired connections — try connecting both machines to the same network type.

**The source appears but shows a black frame**
: The loaded pack may not define a broadcast layout, or the Broadcast View has never been rendered. Try opening the Broadcast View window once if `enable_background_ndi` is `false`.

**NDI worked before but stopped after a system update**
: The NDI runtime may have been uninstalled. Re-install NDI Tools from [ndi.video/tools](https://ndi.video/tools/).
