# Windows distribution: third-party components

- **Node.js 24.13.0**: [official x64 Windows release](https://nodejs.org/dist/v24.13.0/) (MIT and aggregated notices). Ship only the binary and the full license text.
- **Python 3.13.15**: [official embeddable Python x64](https://www.python.org/downloads/release/python-31315/) from the Python Software Foundation, with its license as included.
- **MSVC C++ app-local Windows runtime**: named, Microsoft-signed and [eligible redistribution DLLs](https://aka.ms/vs/18/redistribution), sourced from the licensed Visual Studio installation’s Redist tree, copied next to Python using [Microsoft's app-local method](https://learn.microsoft.com/en-us/cpp/windows/choosing-a-deployment-method). No Windows system files copied. No admin installation.
- **Python wheels**: pinned individual publisher wheels with SHA-256 and source metadata in the installed wheels.json; wheel license trees remain intact. [ONNX Runtime DirectML](https://onnxruntime.ai/docs/execution-providers/DirectML-ExecutionProvider.html) official distribution supplies GPU inference with CPU fallback.
- **FFmpeg / FFprobe**: [Gyan’s official 9.0.2 Windows ZIP](https://github.com/GyanD/codexffmpeg/releases/tag/9.0.2), [FFmpeg licensing](https://ffmpeg.org/legal.html), [upstream source tag](https://github.com/FFmpeg/FFmpeg/tree/n9.0.2). The GPL distribution is fetched directly from the publisher, not rehosted.
- **yt-dlp 2026.12.06**: [official Windows executable](https://github.com/yt-dlp/yt-dlp/releases/tag/2026.12.06), downloaded intact from its publisher, not rehosted. The [binary and included dependencies](https://github.com/yt-dlp/yt-dlp#license) carry GPLv3+ terms.
- **PyAV 19.0.2**: fetched directly from [upstream PyPI](https://pypi.org/project/av/19.0.2/). [PyAV source](https://github.com/PyAV-Org/PyAV/tree/v19.0.2) is BSD, but [binary wheels include GPL FFmpeg](https://github.com/PyAV-Org/PyAV/issues/2270). The binary wheel is not rehosted.
- **UVR MDX-Net Inst HQ 3**: created by [Ultimate Vocal Remover](https://github.com/Anjok07/ultimatevocalremovergui#license), including Anjok07 and aufr33, who request MIT attribution for third-party model use. Weight downloaded from the [official UVR model repository](https://github.com/TRvlvr/model_repo/releases/tag/all_public_uvr_models) rather than rehosted.
- **Real-ESRGAN x2plus / x4plus**: credited to Xintao Wang and contributors under [BSD-3-Clause](https://github.com/xinntao/Real-ESRGAN/blob/master/LICENSE), [x2 checkpoint](https://github.com/xinntao/Real-ESRGAN/releases/tag/v0.2.1), [x4 checkpoint](https://github.com/xinntao/Real-ESRGAN/releases/tag/v0.1.0). Native-scale, independently exported ONNX weights with fixed hashes; neither PyTorch nor training data is shipped.
- **Faster Whisper base multilingual**: [Systran’s MIT model package](https://huggingface.co/Systran/faster-whisper-base/tree/ebe41f70d5b6dfa9166e2c581c45c9c0cfc57b66), originally OpenAI’s [MIT Whisper](https://github.com/openai/whisper). Exact published revision and file hashes are pinned.

The release manifest must sign the exact SHA-256 and size for both our separately cacheable ZIPs and every directly fetched publisher component. Changes require a fresh provenance and license review. No media is sent to any remote processing service.

## Browser tools

- [Lucide](https://lucide.dev/) icons: ISC, with Feather MIT attributions; included in the app HTML.
- [Torcado cleanEdge](https://torcado.com/cleanEdge/): MIT; the shader carries its upstream notice.
- [xBRjs](https://github.com/joseprio/xBRjs), [UPNG.js](https://github.com/photopea/UPNG.js), [pako](https://github.com/nodeca/pako) and [omggif](https://github.com/deanm/omggif): bundled with their licenses and notices as applicable.
- [Scale2x](https://www.scale2x.it/algorithm): independently implemented from the published algorithm, with attribution to the Scale2x and EPX lineage.
