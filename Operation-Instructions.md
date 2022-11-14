# Basic interface
![screenshot04](https://user-images.githubusercontent.com/78738403/201682971-d90d2a1e-5586-40e5-b9ee-51932599b7a2.png)

# Descriptions
- Url
  - Support mainstream video platforms, or videos in community articles (Youtube, bilibili, Instagram...)
  - For detailed supported list, please refer to yt-dlp ([list of supported sites](https://github.com/yt-dlp/yt-dlp/blob/master/supportedsites.md))
- Clipboard monitoring toggle
  - Since `yt-dlp` currently does not have the function of quickly detecting supported URLs, it is currently detected by GUI
  - Currently only supports youtube URLs
  - If you have other website URL requirements, please contact me
- Formats
  - After `Analyze` is clicked, you will get the various formats provided by the URL
  - If the format is that the video and audio are in the same file, a chain icon will appear at the beginning
  - GUI has its own formula for prioritizing video quality
  - You can change the preferred video and audio quality through [Configuration](Use-Configuration)