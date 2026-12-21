# Licences of third-party code in these update files

Update files **1.7.0, 1.7.1, 1.7.2, 1.8.0, 1.8.1 and 1.8.2** contain the app's narrator. Its engine is the file `www/js/kokoro-web.js`, the unmodified browser build of [kokoro-js 1.2.1](https://www.npmjs.com/package/kokoro-js) (sha256 `6067712fe4c43cdb36c762f860a5ab8d96ea1d9c8882466438eb9f3d0d20be8f`). These update files were first published without this notice; it was added on 20 December 2026.

| Part | Licence | Source code |
|---|---|---|
| **eSpeak NG** (compiled to JavaScript, with its data files), inside `kokoro-web.js` | **GNU GPL, version 3 or later** ([text](licenses/GPL-3.0.txt)) | https://github.com/espeak-ng/espeak-ng |
| phonemizer 1.2.1, which carries eSpeak NG, inside `kokoro-web.js` | Apache-2.0 ([text](licenses/Apache-2.0.txt)) | https://github.com/xenova/phonemizer.js |
| kokoro-js 1.2.1 | Apache-2.0 | https://github.com/hexgrad/kokoro |
| Transformers.js 3.5.1, inside `kokoro-web.js` and in `www/js/ort-jsep.js` | Apache-2.0 | https://github.com/huggingface/transformers.js |
| ONNX Runtime Web, inside `kokoro-web.js` and in `www/js/ort-jsep.js` | MIT ([text](licenses/ONNXRUNTIME-MIT.txt)) | https://github.com/microsoft/onnxruntime |

eSpeak NG is free software: you may copy, change and share it under the GNU General Public License, version 3 or later. It comes with no warranty. Its copyright belongs to the eSpeak NG authors.

**What we don't know:** the authors of phonemizer have not published which eSpeak NG version they compiled, or the build steps. We link to the sources we know of. If you need help finding the source, write to hello@builtbytariq.com.

The update files without the narrator (1.1.0 to 1.6.0) don't contain these parts.

From **1.8.3** on, update files no longer contain `kokoro-web.js` (so no eSpeak NG). The app downloads that file itself from the public npm mirror jsDelivr when someone first presses Play, and checks its sha256. `www/js/ort-jsep.js` (Transformers.js and ONNX Runtime Web) is still included.
