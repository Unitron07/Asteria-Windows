# Asteria help

[Download Asteria for Windows](https://github.com/Unitron07/Asteria-Windows/releases/latest) · [Report a problem](https://github.com/Unitron07/Asteria-Windows/issues/new/choose)

Use **ARM64** on a Snapdragon PC or **x64** on an Intel or AMD PC. Extract
the entire portable ZIP to a new folder before opening `Asteria.exe`.

## Connecting to a PC

1. Start your streaming host on the gaming PC. Asteria uses Vibepollo for its
   PyroWave testing. Connect both devices to the same local network for setup.
2. On the Computers screen, select the host. If it doesn't appear, use **Add PC
   manually** and enter the host's local IP address.
3. Enter the pairing PIN shown by Asteria in the host's pairing interface.
   Select an app or desktop from the library to start streaming.

## Connection problems

If discovery or pairing fails, check that the host is running and reachable
from the client. Guest networks can prevent devices from reaching each other.
Try the host's current local address before changing network settings.

If a stream stops, check that the host is still online. Reopen the same PC
and use **Resume Game** if available. **Quit Game** closes the remote app
and can lose unsaved progress.

## Windows streaming shortcuts

| Keys | Action |
| --- | --- |
| Ctrl + Alt + Shift + S | Show or hide performance stats |
| Ctrl + Alt + Shift + Z | Release or recapture the mouse |
| Ctrl + Alt + Shift + X | Toggle fullscreen |
| Ctrl + Alt + Shift + Q | Disconnect from the stream |

To leave the game running, keep **Quit app on host PC after ending stream**
off. If enabled, a normal disconnect also asks the host to close the app.

## Video and bitrate

Open **Settings → Basic Settings**. Start with Automatic and 1080p at 60 FPS.
Once playback is smooth, raise the resolution or frame rate one step at a time.

**PyroWave (Experimental)** requires a compatible host and explicit selection.
If audio starts but the screen stays black, lower the bitrate and reconnect.
Switch back to Automatic to compare with a standard codec.

The performance overlay shows network loss separately from **Presentation/pacing
drops**. The latter counts discarded frames relative to decoded frames.
Local presentation delays can increase it even with zero network loss.

The bitrate field accepts decimal Mbps with a dot or comma. The range changes
with the codec. **Automatic** follows resolution and frame rate. **Manual**
keeps your selection within the codec limit. Choose **Use Default** to return
to automatic adjustment.

## Hardware decoding

Check that you extracted the complete package for your processor. Update the
graphics driver from the PC or GPU manufacturer and restart Asteria. Try H.264
at 1080p60 to check whether the issue is limited to a particular codec.
For PyroWave, the native Vulkan decode time shown in the overlay measures CPU
submission. It does not include all GPU work.

## Controllers

Connect the controller before starting the stream. Open `joy.cpl` in Windows
to verify that button presses register locally. If Asteria reports an unmapped
controller, see the [Moonlight controller mapping guide](https://github.com/moonlight-stream/moonlight-docs/wiki/Gamepad-Mapping)
for the inherited SDL mapping procedure.

## Reporting a problem

In development builds, **Copy error** copies the version and error message to
your clipboard. Review the text before sharing. No report is sent automatically.

Include the Asteria version shown in Settings, PC architecture, GPU, driver,
host software and version, codec, resolution, FPS and bitrate. Explain what
you expected and how to reproduce the problem. Remove private addresses, PINs
and personal details from logs or screenshots before posting.
