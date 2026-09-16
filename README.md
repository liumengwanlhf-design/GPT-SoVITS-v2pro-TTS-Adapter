# GPT-SoVITS-v2pro-TTS-Adapter

A personal `api.py` replacement and Windows launch-script example for a compatible [GPT-SoVITS](https://github.com/RVC-Boss/GPT-SoVITS) installation. It is not a standalone TTS application: this repository contains no models, dependencies, runtime, or GPT-SoVITS source tree.

The Python file provides the usual FastAPI endpoints and adds a `/tts` endpoint that accepts reference-audio fields used by Luna-compatible clients. It does not call a Luna translation service and does not use, store, or require a Luna API key.

## Setup

1. Prepare a compatible GPT-SoVITS checkout, its Python environment, pretrained assets, and the models you intend to use. Follow the upstream project's instructions for those prerequisites.
2. Back up that checkout's existing `api.py`.
3. Copy this repository's actual file, `api_50series_luna_fix.py.py`, into the checkout root and rename the copy to `api.py`.
4. Copy and edit `translator.bat` only if its layout fits your installation.

`translator.bat` is a personal configuration example. It expects `runtime\python.exe`, contains absolute `E:\AI\...` paths, and supplies one local model and reference-audio configuration. Before using it, update the runtime path, both model paths, reference audio, reference text/language, and port for your own machine. Check the non-ASCII reference text and punctuation as well; their encoding may need correction in your local copy. It starts `api.py`; it does not install dependencies or download models.

After editing it, run `translator.bat` from the GPT-SoVITS checkout root. The checked-in launcher uses port **9884**. Once startup succeeds, open `http://127.0.0.1:9884/docs` to inspect the FastAPI request schema, or configure your client to use `http://127.0.0.1:9884/tts`.

The added route is **GET `/tts`**. Its query fields are `text`, `text_lang` (default `ja`), `speed_factor` (default `1.0`), `refer_wav_path`, `prompt_text`, and `prompt_language`. Configure the last three through the request or the launcher's default reference settings; the audio path is a path on the server machine. A minimal request, after those defaults are configured, is `/tts?text=Hello&text_lang=en`. Use a language supported by your selected model.

## Scope and limitations

- The script accepts the generic `cuda` and `cpu` device settings and GPT-SoVITS precision options inherited from the API file.
- This repository does not establish compatibility with a particular GPU model, NVIDIA driver, CUDA version, or GPT-SoVITS release. Check those combinations against your installed upstream environment.
- The supplied code was syntax-checked, but an end-to-end startup and audio inference test was not performed here because the required upstream runtime, dependencies, models, and GPU environment are not part of this repository.
- The API file defaults to binding `0.0.0.0` and has no authentication layer in this script. For local use, add `-a 127.0.0.1` to the launch command; do not expose its model/control endpoints directly to an untrusted network.

## Files

- `api_50series_luna_fix.py.py` — replacement API file to copy into a compatible GPT-SoVITS checkout as `api.py`.
- `translator.bat` — editable Windows launch example with machine-specific paths.

## Attribution and license

This repository is based on [GPT-SoVITS](https://github.com/RVC-Boss/GPT-SoVITS). The launcher also acknowledges the Bilibili contributor 綾儀梨子木 (BV1naubz4EdQ). This repository is released under the included MIT License.
