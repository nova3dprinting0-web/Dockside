# Dockside

**Your 3D printer, music, lights, Discord and phone, right on the Windows 11 taskbar.**

### [⬇ Download Dockside for Windows](https://github.com/nova3dprinting0-web/Dockside/releases/latest/download/Dockside-Setup.exe)

![The Dockside progress bar in different styles, from preparing to finished](pictures/progress-bar.png)

Dockside started as a small progress bar for Bambu Lab printers. It now also controls your music, sound, lights and calls, and connects to your phone. Everything is optional, so you can switch on only what you use.

## What it does

### 3D printing
- Shows live progress on the taskbar: percent, time left, finish time and layer
- Opens a panel when you hover, with temperatures, filament (AMS), camera, files and alerts
- Pauses, resumes and stops prints, and changes speed, light and fans
- Tells you when a print finishes, fails, pauses or runs out of filament
- Browses MakerWorld and keeps a print queue
- Works with several printers, and has a demo mode if you don't have one

### Taskbar
- Widgets for media, sound, batteries, weather, clock, files, focus timer and more
- 14 notification sounds, themes, animations, and dark or light mode
- Quick settings, and a search box for everything (Ctrl+K)

### Music and sound
- Shows what's playing, with cover, controls and synced lyrics
- Switches speakers and microphones, sets the volume per app, and mutes your mic
- Equaliser through SteelSeries Sonar or Equalizer APO

### Discord
- Shows your call on the taskbar: who's speaking, mute, deafen, leave and answer
- Shows messages and mentions, with quick replies

### Lights and home
- PC lighting through OpenRGB, Corsair, Razer, Logitech, SteelSeries and ASUS
- Fan curves and temperature monitoring
- SmartThings, SONOFF, Home Assistant, Philips Hue and Nanoleaf

### Phone app (Android)
- Follow and control your print from your phone
- Wake, sleep, shut down or lock the PC, also through a smart plug
- Send photos, videos, files, links and your clipboard both ways, over an encrypted connection
- Remote control for music, volume, lights and Discord

### And more
- Dictation, a Stream Deck plugin, focus sessions, and settings backup

![Dockside settings, bar styles](pictures/settings.png)

| Home | Remote | Printer |
|---|---|---|
| ![Phone app home screen](pictures/phone-home.png) | ![Phone app remote screen](pictures/phone-remote.png) | ![Phone app printer screen](pictures/phone-printer.png) |

*The phone pictures show the demo with a made-up PC and printer.*

## Install

1. Download [Dockside-Setup.exe](https://github.com/nova3dprinting0-web/Dockside/releases/latest/download/Dockside-Setup.exe) and open it.
2. Windows may say it "protected your PC", because the file isn't signed by a company yet. Click **More info**, then **Run anyway**.
3. Click **Install**, then **Yes** when Windows asks for permission.

You need 64-bit Windows 11. To check your download, compare its SHA-256 with the one on the [release page](https://github.com/nova3dprinting0-web/Dockside/releases/latest).

**Update:** download the newest setup and run it. Your settings stay.
**Remove:** Windows Settings → Apps → Installed apps → Dockside.

## Connect your printer

Open Dockside's settings, go to **Printer**, and fill in these three things from the printer's screen:

- **IP address** and **access code:** Settings → Network / WLAN
- **Serial number:** Settings → Device

The PC and printer must be on the same network. It never asks for your Bambu account password for this. On newer firmware, some controls only work with LAN Only Mode and Developer Mode switched on.

## Get the phone app

1. Right-click the Dockside icon near the clock and choose **Phone**.
2. Switch on **Let my phone connect**.
3. Scan the download code with your phone's camera and install the app.
4. Open the app and scan the pairing code.

## Good to know

- This is the first public release, so expect some rough edges. Please report problems under [Issues](https://github.com/nova3dprinting0-web/Dockside/issues).
- On some PCs the bar can slip behind the taskbar.
- Discord needs your own free app from the Discord developer portal. SONOFF needs a free eWeLink developer app. Dockside shows the steps.
- Dockside doesn't tell you about new versions yet.

Dockside is an independent app. It isn't affiliated with Bambu Lab, Discord, Microsoft or any other brand named here.
