# Kiln for Mac

Drop a folder of footage, bake in your LUTs, and get a converted copy of every clip. Your originals are never changed.

**[Download Kiln](https://github.com/malloyjoshua/kiln-releases/releases/download/channel/Kiln.dmg)**

- **Just the LUT, or a full convert.** "Same as original" keeps each clip's own format and only changes the look. Or make HEVC 10-bit, H.264, or ProRes Proxy, LT, 422 or HQ, at full size, 1080p or 720p.
- **Camera conversions built in** for Sony S-Log3, DJI D-Log, Apple Log, Canon Log / 2 / 3, Panasonic V-Log, Fujifilm F-Log / F-Log2, Nikon N-Log, ARRI LogC3 / LogC4, Blackmagic Film Gen 5 and RED Log3G10. (DJI has never published D-Log M, so add DJI's own LUT file for that one. Kiln keeps it.)
- **Your own LUTs.** Stack 3D `.cube` files in any order, set each one's strength, and see before and after on any frame. Every LUT you add is kept in Kiln's library.
- **See what you're getting.** Size of the originals, size of the new files and the difference, per folder and per clip, as it works.
- **Nothing lost.** Sound, timecode (Sony's too) and rotation carry over. Every new file is checked to have every frame of its original. New clips go in their own folder, and a run with different settings never lands on top of an earlier one.
- **Fast.** Runs on the graphics chip and the Mac's own encoders. A stopped run picks up where it left off.
- Needs macOS 14 or later. Works on Apple silicon and Intel.

## Installing

1. Open `Kiln.dmg` and drag Kiln into Applications.
2. The first time, right-click Kiln and choose **Open**. If macOS still refuses, go to System Settings > Privacy & Security and click **Open Anyway**. Kiln isn't notarized by Apple yet, so macOS asks once.

Kiln updates itself. You can also check from the Kiln menu > Check for Updates.

## Good to know

- Kiln reads what QuickTime reads: MP4, MOV and M4V. MXF needs Apple's free Pro Video Formats. It does not read BRAW or R3D.
- H.264 files are MP4 with AAC sound, and MP4 can't hold a timecode track. Every other format is MOV with the original sound and timecode.
- The built-in conversions are Kiln's own, made from each camera maker's published formula. They are close to the makers' LUTs but not copies of them.
- Kiln checks for updates and otherwise never goes online.
