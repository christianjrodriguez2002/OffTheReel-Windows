# OffTheReel for Windows

Save videos, playlists and whole channels from YouTube to your PC so you always have a copy.

Made by Roki Rodriguez.

<img src="https://github.com/user-attachments/assets/774e5f38-f7dd-4b14-b103-e907f0514da7" alt="OffTheReel saving a video">

The reel fills as the video saves, with the speed and time left underneath.

<img src="https://github.com/user-attachments/assets/c40233c5-a667-40c9-81d1-563827877316" alt="The Library">

The Library sorts everything you've saved by channel. Play a video, open its folder or delete it.

<img src="https://github.com/user-attachments/assets/9c30cac5-3547-4510-85b2-14d37bddb363" alt="Settings" width="420">

Settings, with the browser button that saves any YouTube page in one click.

Looking for the phone version? See [OffTheReel for Android](../../../OffTheReel-Android).

## Download

From [Releases](../../releases/latest), get one of these:

- `OffTheReel-Setup.exe` installs OffTheReel with a Start menu shortcut, and you can uninstall it from **Settings > Apps** like any other app. It doesn't need administrator rights.
- `OffTheReel.exe` is the same app as a single file, with nothing to install. Put it anywhere and open it.

Windows may warn you the first time because the app isn't signed. Choose **More info**, then **Run anyway**.

To install without any prompts, run `OffTheReel-Setup.exe /S`. To uninstall without prompts, run `Uninstall.exe /S` from `%LOCALAPPDATA%\Programs\OffTheReel`. Uninstalling never deletes your saved videos.

## Use

1. Paste a link and press Enter, or drag links onto the window. Add as many as you like.
2. Click the reel to download. Click it again to stop.

The first time you open it, it sets itself up, which can take a few minutes.

Each link shows its title, channel and thumbnail before you download. While it runs, the reel fills with tape and you can see what's saving, how fast, and how long is left. The taskbar button fills up too.

Videos go to `Videos\OffTheReel`, with a folder for each channel and each video. Tick **Extras** on a link to also save its thumbnail, description, subtitles and info in folders beside the video. Choose whether new links start with Extras on in **Settings**.

Pick the video quality under the Video and MP3 switch. MP3s are always saved at the highest quality.

## Save from your browser

Open **Settings** and drag **Save to OffTheReel** to your browser's bookmarks bar. On any YouTube page, click it and the video starts saving. The first time, your browser asks to open OffTheReel. Tick the box to always allow it.

Turn off **Save right away** in Settings if you'd rather the button only add the link.

## Library and watching channels

Click **Library** at the top to see everything you've saved, with thumbnails, grouped by channel. Search by title or channel. Click a video to play it, or use its buttons to show it in its folder or delete it. Deleted videos go to the Recycle Bin and can be saved again later.

Videos that didn't save show up at the top of the Library with a retry button.

Click **Watch** on a channel link and OffTheReel checks that channel once a day while it's open and saves new uploads on its own. Turn on **Check watched channels at sign-in** in Settings to check every time you sign in to Windows. OffTheReel opens minimized, saves anything new and closes. Watched channels are listed in the Library, with **Check now** and **Stop watching**.

## Updates

OffTheReel checks GitHub for new versions when it opens. When one is out, click **Update**, then **Restart and update**.

## Good to know

- Stopping is safe. Download again later and it continues where it left off.
- Adding a channel again only downloads its new videos.
- Links you add while a download is running join the same run.
- If you copy a YouTube link and then switch to OffTheReel, it offers to add it.
- Turn on **Cut sponsor segments** in Settings to remove sponsor reads using SponsorBlock.
- Change where videos are saved by clicking **Saves to**.
- It keeps its downloader up to date on its own.
- Settings and the downloader live in `%LOCALAPPDATA%\OffTheReel`.

## Disclaimer

OffTheReel is for keeping personal copies of videos you have the right to save, such as your own uploads or content whose license allows it. Downloading from YouTube may go against YouTube's Terms of Service, and you are responsible for how you use this app.

OffTheReel is not affiliated with, endorsed by or sponsored by YouTube or Google. YouTube is a trademark of Google LLC.

## Credits

OffTheReel downloads these on first run:

- [yt-dlp](https://github.com/yt-dlp/yt-dlp), the downloader (Unlicense)
- [FFmpeg](https://ffmpeg.org), for merging and converting (GPL), using the [yt-dlp FFmpeg builds](https://github.com/yt-dlp/FFmpeg-Builds)
- [Deno](https://deno.com), which yt-dlp needs for YouTube (MIT)

Cutting sponsor segments uses [SponsorBlock](https://sponsor.ajay.app/) (data under CC BY-NC-SA 4.0).

And is built with:

- [go-webview2](https://github.com/jchv/go-webview2) (MIT) and [go-winloader](https://github.com/jchv/go-winloader) (ISC), which show the window using Microsoft Edge WebView2
- [Archivo](https://github.com/Omnibus-Type/Archivo), the typeface (SIL Open Font License, see [Archivo-OFL.txt](Archivo-OFL.txt))

## License

OffTheReel for Windows is released under the [GNU General Public License v3.0](LICENSE).
