# OmniVoice TTS Provider for SillyTavern

## disclaimers

* I am completely blind and use a screen reader; the interface looks however it looks by default

This extension registers **OmniVoice** as a TTS provider inside SillyTavern's built-in TTS extension so it can be used for:
- character voice maps,
- automatic narration of new character messages,
- the narrate button next to character messages,
- manual test generation,
- voice design and voice cloning utilities.

## Install
1. Extract this folder into `SillyTavern/public/scripts/extensions/third-party/omnivoice-sillytavern-extension`
2. Reload SillyTavern.
3. Open **Extensions > TTS**.
4. Select **OmniVoice** as the TTS provider. You must have the following program configured: https://github.com/diogod2r/OmniVoice-FastAPI
5. Configure the base URL and advanced options.
6. Refresh voices and assign them in the voice map.

## Notes
- This extension registers a provider via SillyTavern's TTS extension API.
- It exposes OmniVoice presets and also allows free-form instruct strings.
- Voice cloning and voice design tools are included in the provider settings panel for generating and testing voices.
## issues

new voices don't show up unless you:
* press refresh voices
* press reload
* force refresh the page with control+f5

Why? Who knows! PR's are accepted!

## Hive mirror

This repository is also published on Hive, a git forge on Freenet: http://127.0.0.1:7509/v1/contract/web/AqiX61ZEVgTVWudkbTqDv8w57vsQ24ZhjytEGVwzas7A/#/h/FB5tNuSq23W7MxBPhnJkne8zCPVoXtL5AmHvyZ7is2sW/omnivoice-sillytavern-extension

Clone it from the Freenet network with:

    git clone hive://FB5tNuSq23W7MxBPhnJkne8zCPVoXtL5AmHvyZ7is2sW/omnivoice-sillytavern-extension