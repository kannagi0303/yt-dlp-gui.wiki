# Requirements
Since this software only provides GUI interface, you must obtain the application separately
* [yt-dlp](https://github.com/yt-dlp/yt-dlp) or other compatible applications.
* [FFMPEG](https://ffmpeg.org/download.html#build-windows)

# Use Third Party Installer
* [youtube-dlp-gui-installer](https://github.com/kazukikasama/youtube-dlp-gui-installer) ([kazukikasama](https://github.com/kazukikasama)) - An Automatic installer for dlp-gui project

# Use yt-dlp-gui
1. Download [yt-dlp-gui.exe](https://github.com/kannagi0303/yt-dlp-gui/releases)
2. Place `yt-dlp.exe` and `ffmpeg.exe` in the same folder as `yt-dlp-gui.exe`
3. Execute `yt-dlp-gui.exe`

* The first execution will generate the `yt-dlp-gui.yaml` file, which is used to store the settings. If you want to restore the default value just delete it
* You can also put `yt-dlp.exe` and `ffmpeg.exe` files in different subfolders (even nested) under the same folder as `yt-dlp-gui.exe`
  * style 1<br/>![](https://user-images.githubusercontent.com/78738403/204699216-c8e1da7b-17d6-44a9-ba57-6be7fe5591ce.png)
  * style 2<br/>![](https://user-images.githubusercontent.com/78738403/204699219-2fe788a4-3b10-4539-a0ca-6b403e3a16d2.png)
  * style 3<br/>![](https://user-images.githubusercontent.com/78738403/204699220-94346d1e-71e9-42f8-a832-d2c80ea0ea8c.png)
  * style 4<br/>![](https://user-images.githubusercontent.com/78738403/204699221-cde25562-671d-4c3c-a70a-85afbc8ccd06.png)

# Compatible Applications
`yt-dlp-gui` will automatically find the corresponding executable file name

**Note: When placing multiple compatible apps, one will be used, please keep a single one to avoid confusion**

* [yt-dlp](https://github.com/yt-dlp/yt-dlp) (`yt-dlp.exe`, `yt-dlp_min.exe`, `yt-dlp_x86.exe`, `yt-dlp_x64.exe`)
* [youtube-dl](https://github.com/ytdl-org/youtube-dl) (`youtube-dl.exe`)
* [ytdl-patched](https://github.com/ytdl-patched/ytdl-patched) (`ytdl-patched-red.exe`, `ytdl-patched-white.exe`)