<p align="center"><img src="media/banner.png" alt="Converter O’Matic. Local media tools for Windows, with a preview of the actual app." width="100%"></p>

<p align="center"><img alt="Windows x64" src="https://img.shields.io/badge/platform-Windows%20x64-c4ff72?style=flat-square"> <img alt="Release in verification" src="https://img.shields.io/badge/release-in%20verification-4d5664?style=flat-square"></p>

**Convert, edit and inspect media on your PC.** Converter O’Matic runs in your browser, backed by a local Windows app. It does not upload your files to a processing service, even for AI upscaling or vocal isolation.

## Windows installer

The first signed Windows release is still being verified. There is no public installer yet. Verified builds will appear under [Releases](https://github.com/AlbertinoTheCoder/Converter-OMatic-Releases/releases).

## See it in action

<table>
  <tr><th>Exact pixels, not interpolation</th><th>Real-ESRGAN, right on your PC</th></tr>
  <tr>
    <td width="50%"><a href="media/pixel-art-scaler.png"><img alt="Actual pixel art scaler screenshot showing an 8× nearest-neighbor export" src="media/demo-pixel-scaler.gif" width="100%"></a></td>
    <td width="50%"><a href="media/ai-image-upscaler.png"><img alt="Actual local AI upscaler comparison slider after a 4× run" src="media/demo-ai-upscaler.gif" width="100%"></a></td>
  </tr>
</table>

<details>
<summary>More app screenshots</summary>

| Video trimmer | Audio cleaner | Media inspector |
| :--- | :--- | :--- |
| [![Frame-accurate trim preview](media/video-trimmer.png)](media/video-trimmer.png) | [![Local audio cleanup with before and after playback](media/audio-cleaner.png)](media/audio-cleaner.png) | [![Video metadata and copy controls](media/media-inspector.png)](media/media-inspector.png) |

All screenshots and demos show the real app. The sample media was created for these captures.
</details>

## Tools

| Use it to… | Included tools |
| :--- | :--- |
| **Convert and compress** | Convert video, audio and image files, queue a batch, or compress a video to a target size. |
| **Edit video** | Trim with lossless or frame-accurate options, merge clips, and make GIFs. |
| **Work with audio** | Extract an audio track, reduce background noise, or isolate vocals and backing tracks with local AI. Preview before and after cleanup. |
| **Restore images or preserve pixel art** | Run local 2× and 4× Real-ESRGAN with a comparison slider. For pixel art, use exact nearest-neighbor scaling, cleanEdge, xBR or Scale2x. Export lossless PNG or WebP, or keep animation in GIFs. |
| **Inspect and find** | Check media properties with FFprobe. Use Word Finder to find words in YouTube transcripts and copy timestamps. |
| **Download from a link** | Save supported videos as MP4 or MP3. Choose quality and frame rate for video. Download only media you own or have permission to save. |

AI models run locally. A compatible GPU can accelerate supported operations; CPU fallback is available. The AI upscaler and the non-AI pixel art scaler are separate tools.

## System requirements

- Windows 10 or 11, x64, with a modern browser.
- Internet for installation, update checks, and tools that fetch online media. Local conversion and AI tools can run offline after installation.
- Free disk space for the installed tools and models, temporary files, and your exports. Large files and 4× upscaling need more working space.
- A compatible DirectX 12 GPU is optional for local AI acceleration. Model processing can take longer on CPU.

## Updates

Converter O’Matic checks for a newer stable release when it opens. To check again, open **settings → check for updates**. If an update is available, review the notes and download size, then choose **update now** or **later**. The app verifies the update before installing it and leaves your separate user data alone.

This repository hosts packaged releases and documentation only. Development source and history are kept separately.

## Support

For a bug report, include the app version, Windows version, affected tool and exact error. Do not upload private media, logs with personal information, or account details.