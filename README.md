# PadClip

[Download PadClip for Windows x64](https://github.com/BabyCRTTV/PadClip/raw/refs/heads/main/8BitTrade-PadClip-Windows.zip)


Exit the running copy of PadClip, extract this ZIP and launch PadClip.exe.
Your saved controller shortcut is retained. The default is LB + RB pressed together.
Press and release the shortcut to start. Repeat to stop and save.
Change shortcut learns a new combination. Games also receive these inputs.

For keyboard recording, open **Settings → Recording keys**. Click keys
on the on-screen keyboard to build one step, such as F8 or Ctrl + Shift + R.
Choose **Next step** for an ordered sequence, such as G then G or Ctrl + K
then Ctrl + R. Finish each next step within 1.2 seconds. You can keep a shared
modifier held between steps. Save to activate the shortcut, or choose **Clear
all** and **Save** to turn it off. The keyboard shortcut works from the tray,
alongside your controller shortcut. Games also receive the keystrokes.
Choose keys that Windows and your keyboard send to applications.

### Screenshots

Open **Settings → Screenshot shortcut**, select a key such as F8, and choose
**Save**. For a controller with a programmable button, assign that same key
in the controller's software. A press saves a full-resolution PNG of the
primary display in **Videos\PadClip**. You can take screenshots from the tray
and during recording. Wait for a save to finish before taking another shot.

Both keyboard shortcuts accept up to eight keys per step and eight steps.
Choose different shortcuts so one won't trigger while you enter the other.
For example, use F8 for screenshots and Ctrl + Shift + R for recording.
Screenshots have no shortcut until you set one. For exclusive fullscreen
games that produce black images, try borderless windowed mode.

**Disable recording** grays out the recording controls, ignores controller
and keyboard recording shortcuts, and saves any clip in progress.
**Disable screenshots** grays out the screenshot shortcut and ignores it.
These settings are independent and persist after exit. Uncheck either box
to restore its saved shortcuts.

### Recording

A brief on-screen banner appears after the encoder accepts the first frame.
The controller also pulses if it supports vibration. The status line
remains available in PadClip. Use Start recording and Stop and save in the
window to test capture independently of your controller.

Clips are saved as MP4 files under Videos\PadClip. The recorder captures
the primary display at native resolution, targeting its configured refresh
rate at the start of each clip. GPU desktop duplication and color conversion
feed the Windows H.264 encoder. Bitrate scales with resolution and refresh.
Actual frame delivery depends on game, GPU, encoder and disk throughput.
Audio comes from the default playback device. If that device cannot be
opened, the start banner says "video only". Game Bar is no longer required.
If an exclusive-fullscreen game produces a black clip or hides the banner,
try borderless windowed mode. For a failed start, the window shows the stage
and Windows error code. Exiting PadClip during recording finishes the clip.

Settings
Leave "Minimize to system tray" unchecked for normal taskbar behavior.
When checked, minimizing hides the window beside the clock. Click the
PadClip tray icon to restore, or right-click for Open and Exit. Windows
may put the icon in the hidden-icons menu. By default, closing the window exits. Enable "Close to system tray" to
keep PadClip and any active recording running when you click X. This setting
is independent of "Minimize to system tray".
On a fresh install, PadClip starts in the system tray at Windows sign-in.
The listener also returns to the tray when you lock and unlock Windows.
Startup-folder shortcuts and duplicate launches during sign-in stay in the tray.
During the first minute of sign-in, use the tray icon, a desktop shortcut, or
`PadClip.exe --open` to open the window explicitly.
Your recording shortcut is active immediately. Click the tray icon to open
the window. Clear "Start in the system tray when I sign in" to turn this off.
Upgrades keep your existing sign-in preference. Extract the app to its
permanent folder before launching it. After moving it, launch the new copy once to repair its sign-in path.
If Windows disabled the startup entry, the checkbox shows that state and can
open Windows Startup apps so you can enable PadClip there.

Opening PadClip centers a medium window on its monitor, sized to fit the available work area. The window supports resizing and maximizing. Its controls and text
adapt to monitor scaling, with stacked buttons in narrow windows and
vertical scrolling when space is limited.

Updates
Choose "Check for updates?" in Settings while PadClip is idle. If a newer
version is available, choose Yes to install and restart, or No to keep
using your copy. PadClip shows the changelog after it reopens. Older copies
without the button need the ZIP above once. Keep the extracted app in a
folder you can write to.

Only recording starts the video encoder and audio stream. Screenshots use the
Windows PNG encoder on demand and require no additional software.

### Building an update

Put the new version number and its changelog in `release.txt`. Run
`python3 build.py` with the x64 MinGW-w64 tools on PATH. Publish the generated
ZIP and `update.json` together on `main` so installed copies can verify the download.
