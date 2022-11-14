# Requirements
Since this software only provides GUI interface, you must obtain the application separately
* [yt-dlp](https://github.com/yt-dlp/yt-dlp) or other compatible applications.
* [FFMPEG](https://ffmpeg.org/download.html#build-windows)

# Use yt-dlp-gui
1. Download [yt-dlp-gui.exe](https://github.com/kannagi0303/yt-dlp-gui/releases)
2. Place `yt-dlp.exe` and `ffmpeg.exe` in the same folder as `yt-dlp-gui.exe`
3. Execute `yt-dlp-gui.exe`

* The first execution will generate the `yt-dlp-gui.yaml` file, which is used to store the settings. If you want to restore the default value just delete it
* You can also put `yt-dlp.exe` and `ffmpeg.exe` files in different subfolders (even nested) under the same folder as `yt-dlp-gui.exe`

# Compatible Applications
`yt-dlp-gui` will automatically find the corresponding executable file name

**Note: When placing multiple compatible apps, one will be used, please keep a single one to avoid confusion**

* [yt-dlp](https://github.com/yt-dlp/yt-dlp) (`yt-dlp.exe`, `yt-dlp_min.exe`, `yt-dlp_x86.exe`, `yt-dlp_x64.exe`)
* [youtube-dl](https://github.com/ytdl-org/youtube-dl) (`youtube-dl.exe`)
* [ytdl-patched](https://github.com/ytdl-patched/ytdl-patched) (`ytdl-patched-red.exe`, `ytdl-patched-white.exe`)