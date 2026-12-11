<p align="center"><img src="media/banner.png" alt="Converter O’Matic. Local media tools for Windows, with a preview of the actual app." width="100%"></p>

<p align="center">
  <a href="https://github.com/AlbertinoTheCoder/Converter-OMatic-Releases/releases/latest"><img alt="Latest stable version" src="https://img.shields.io/github/v/release/AlbertinoTheCoder/Converter-OMatic-Releases?sort=semver&amp;style=flat-square&amp;label=stable&amp;color=c4ff72"></a>
  <a href="https://github.com/AlbertinoTheCoder/Converter-OMatic-Releases/releases"><img alt="GitHub release asset downloads" src="https://img.shields.io/github/downloads/AlbertinoTheCoder/Converter-OMatic-Releases/total?style=flat-square&amp;label=asset%20downloads&amp;color=c4ff72"></a>
  <img alt="Windows 10 and 11 x64" src="https://img.shields.io/badge/platform-Windows%2010%20%2F%2011%20x64-c4ff72?style=flat-square">
  <a href="https://github.com/AlbertinoTheCoder/Converter-OMatic-Releases/releases"><img alt="GitHub releases" src="https://img.shields.io/badge/releases-GitHub-4d5664?style=flat-square&amp;logo=github"></a>
</p>

**Convert, edit and inspect media on your PC.** Converter O’Matic runs in your browser, backed by a local Windows app. It does not upload your files to a processing service, even for AI upscaling or vocal isolation.

## Install with one command

Open **PowerShell** and paste:

```powershell
$p=Join-Path $env:TEMP ('converter-omatic-'+[guid]::NewGuid()+'.ps1'); try { Invoke-WebRequest -UseBasicParsing 'https://github.com/AlbertinoTheCoder/Converter-OMatic-Releases/releases/download/v1.0.3/Install.ps1' -OutFile $p -ErrorAction Stop; if((Get-FileHash -LiteralPath $p -Algorithm SHA256).Hash -ne '4855D07CAD39FAD52E33A44D7CF485A37B6A393E7448967893174C3389CD44C8'){throw 'Installer checksum mismatch'}; & ([ScriptBlock]::Create([IO.File]::ReadAllText($p))) -BootstrapPath $p } finally { Remove-Item -LiteralPath $p -Force -ErrorAction SilentlyContinue }
```

The command verifies the installer before running it. The first install downloads about 983 MB, including the offline AI models. Later updates reuse unchanged files. Installation adds a **Converter O’Matic** desktop shortcut; double-click it to open the app in your default browser. No GitHub account or developer tools required.

| [Latest stable release](https://github.com/AlbertinoTheCoder/Converter-OMatic-Releases/releases/latest) | [Changelog](CHANGELOG.md) | [Third-party notices](THIRD-PARTY-NOTICES.md) |
| :--- | :--- | :--- |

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
| **Inspect and find** | Check media properties with FFprobe. Use Word Finder to search whole words, partial matches or phrases across local clips and supported public video links. Read clickable transcripts, preview matches and copy word-level timestamps. |
| **Download from a link** | Save supported videos as MP4 or MP3. Choose quality and frame rate for video. Download only media you own or have permission to save. |

AI models run locally. A compatible GPU can accelerate supported operations; CPU fallback is available. Word Finder uses NVIDIA CUDA when available and falls back to CPU. Its GPU mode needs the compatible CUDA 12 cuBLAS and cuDNN 9 libraries; they are not bundled. The AI upscaler and the non-AI pixel art scaler are separate tools.

## System requirements

- Windows 10 or 11, x64, with a modern browser.
- Internet for installation, update checks, and tools that fetch online media. Local conversion and AI tools work offline after installation.
- Free disk space for the installed tools and models, temporary files, and your exports. Large files and 4× upscaling need more working space.
- A compatible DirectX 12 GPU is optional for local AI acceleration. Model processing can take longer on CPU.

## Updates

Once the app is visible, Converter O'Matic quietly checks for a newer stable release. If one is available, a small button fades in at the bottom right. Open it to review the release notes and download size, then choose **update now** or **later**. You can also check manually under **settings → check for updates**. The app verifies the update before installing it and leaves your separate user data alone.

This repository hosts packaged releases and documentation only. Development source and history are kept separately.

## Support

For a bug report, include the app version, Windows version, affected tool and exact error. Do not upload private media, logs with personal information, or account details.