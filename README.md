# Jarvis

A personal assistant for Macs with Apple silicon, and as a test version for Windows. The AI runs on your own computer.

- **Chat and voice:** answers questions, searches the web, sets timers and alarms, speaks with its own natural voice and listens
- **Uses its own app:** ask for any section, button or tool in your own words, like "take the car apart and spin it"
- **Web browser:** with tabs and favourites; Jarvis can summarise the open page
- **Home:** widgets you can move and resize
- **3D studio:** designs objects from your description, which you can move with the mouse or your hands
- **World:** a live map with flights, airports, weather and space stations

## Install on a Mac

1. Download the newest `Jarvis-….dmg` from [Releases](../../releases/latest).
2. Open it, start Jarvis and press **Install and restart**, or drag Jarvis into Applications.
3. The app is not notarised by Apple, so macOS blocks the first start. Go to System Settings, Privacy & Security, and choose **Open Anyway**.
4. Jarvis then offers to download an AI model, about 4 GB.

It needs macOS 13 or later; speaking to Jarvis needs macOS 26. 16 GB of memory is recommended.

After that, Jarvis tells you when a new version is ready and installs it with one click. Every update is signed, and Jarvis refuses any other.

## Install on Windows (test version)

**This version has not been tested on a real Windows PC yet.** It may not start or have faults; please report them under [Issues](../../issues).

1. Download the newest `Jarvis-Setup-….exe` from [Releases](../../releases/latest).
2. Windows warns that the file is not signed. Choose **More info**, then **Run anyway**.
3. Follow the installer, start Jarvis and download an AI model, about 4 GB.

It needs 64-bit Windows 10 (version 1903) or later. 16 GB of memory is recommended. Not available there yet: listening through the microphone, reading PDF files, changing the volume and one-click updates; Jarvis opens this page when a new version is ready.

## Privacy

Conversations, camera pictures and speech stay on your computer. For web searches, flights, weather and news, Jarvis contacts the services it needs. It asks this page for updates; you can turn that off in Settings.

This page holds the finished app only, not its source code. The licences of the software inside are in the app, in `Contents/Resources` (Mac) or `resources` (Windows), file `THIRD-PARTY.txt`.
