# qwen3-tts.cpp local slot

This directory is reserved for your local `qwen3-tts.cpp` checkout or build output.

Expected defaults used by `server.mjs`:

- Binary: `qwen3-tts.cpp/build/bin/qwen3-tts`

If your TTS binary needs different flags, set:

- `TTS_BIN`
- `TTS_MODEL`
- `TTS_ARGS`
- `TTS_STDIN=false` if the tool reads text from arguments instead of stdin

Example:

```bash
TTS_ARGS='["--model","{model}","--text","{text}","--output","{output}"]'
```
