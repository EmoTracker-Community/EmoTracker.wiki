# NDI Broadcasting

EmoTracker supports [NDI®](https://ndi.video/) (Network Device Interface) for broadcasting your tracker layout as a live video source on your local network. This lets you pull the tracker into OBS, vMix, Streamlabs, or any other NDI-capable application without any screen capture or window management.

## What is NDI?

NDI is a royalty-free standard for sending high-quality, low-latency video between devices on the same network. When EmoTracker's NDI extension is active, it advertises a video source called **"EmoTracker Broadcast View"** on your local network that any NDI receiver can connect to and display.

## Prerequisites

You need the NDI runtime installed on the machine running EmoTracker. Download the **NDI Tools** package from the [NDI website](https://ndi.video/tools/) — it installs the NDI runtime libraries that EmoTracker loads at startup.

> On **macOS**, the NDI runtime is also bundled with **NDI Scan Converter** (a separate NDI Tools utility). If you have NDI Scan Converter installed, the runtime is already present.

The NDI runtime does **not** need to be installed on the machine receiving the video feed — only on the machine running EmoTracker.

## Enabling NDI

1. Open **Settings** (the gear icon in the status bar).
2. Under the **Extensions** section, enable **NDI**.
3. A signal-bars icon will appear in the status bar indicating the NDI source is active.

> NDI requires that your pack defines a **Broadcast Layout**. If no broadcast layout is defined in the loaded pack, the NDI source will not be created even if the extension is enabled. Refer to [Authoring Layouts](Authoring-Layouts) for how to set up a broadcast layout in your pack.

## Settings

| Setting | Description | Default |
|---|---|---|
| **NDI** | Master enable/disable switch for the NDI extension | on |
| **Background NDI** | Broadcast continuously in the background even when the Broadcast View window is closed | on |
| **Frame Rate** | Target frame rate for the NDI output, in frames per second | 30 |
| **Output Scale** | Integer scale multiplier applied to the broadcast layout before sending. `2` doubles the resolution. | 1 |

### Background NDI

With **Background NDI** enabled (the default), EmoTracker creates a hidden off-screen window that renders and sends frames whenever a receiver is connected — even if you have never opened the Broadcast View window. The hidden window is created automatically when a pack with a broadcast layout is loaded, and torn down when the pack is unloaded or Background NDI is disabled.

With Background NDI **disabled**, the NDI source is only active while the Broadcast View window is open. This is the legacy behaviour.

## Using the NDI source in OBS

1. In OBS, click the **+** button in the **Sources** panel.
2. Select **NDI™ Source**.
   - If NDI Source is not listed, install the [obs-ndi plugin](https://github.com/obs-ndi/obs-ndi).
3. In the source properties, set **Source Name** to `EmoTracker Broadcast View`.
4. Click **OK**. The tracker layout will appear in your scene.

The NDI source name will also include your computer's hostname, which is normal — search for `EmoTracker` in the source list if you do not see it immediately.

## Troubleshooting

**The NDI source does not appear in OBS / vMix**
: Confirm the NDI runtime is installed on the machine running EmoTracker. Confirm EmoTracker and your receiving application are on the same local network segment. Some routers block mDNS/multicast traffic between Wi-Fi and wired connections — try connecting both machines to the same network type.

**The source appears but shows a black frame**
: The loaded pack may not define a broadcast layout. Check the pack's documentation or contact the pack author.

**NDI worked before but stopped after a system update**
: The NDI runtime may have been uninstalled. Re-install NDI Tools from [ndi.video/tools](https://ndi.video/tools/).
