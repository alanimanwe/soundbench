# SoundBench

**Free audio tools that run in your browser: no uploads, no sign-up.**
👉 https://soundbench.net/

SoundBench is a set of 30+ audio tools. Every file is decoded, processed and encoded on your own device with the Web Audio API and WebAssembly, so nothing is sent to a server.

## Tools

| Convert | Edit | AI | Inspect and music |
|---|---|---|---|
| [Audio Converter](https://soundbench.net/audio-converter/) | [Trim & Ringtone](https://soundbench.net/trim-audio/) | [Vocal Remover](https://soundbench.net/vocal-remover/) | [Fake Lossless Checker](https://soundbench.net/fake-lossless-checker/) |
| [Reduce File Size](https://soundbench.net/reduce-audio-file-size/) | [Change Speed](https://soundbench.net/change-audio-speed/) | [Stem Splitter](https://soundbench.net/stem-splitter/) | [Headphone Test](https://soundbench.net/headphone-test/) |
| [Video to MP3](https://soundbench.net/video-to-mp3/) | [Equalizer](https://soundbench.net/audio-equalizer/) | [Karaoke Maker](https://soundbench.net/karaoke-maker/) | [Guitar Tuner](https://soundbench.net/guitar-tuner/) |
| [MP3 Tag Editor](https://soundbench.net/mp3-tag-editor/) | [Slowed + Reverb](https://soundbench.net/slowed-and-reverb/) | [Audio to Text](https://soundbench.net/audio-to-text/) | [Metronome](https://soundbench.net/metronome/) |

## How it works

- **Decoding:** the browser's Web Audio API, with [ffmpeg.wasm](https://github.com/ffmpegwasm/ffmpeg.wasm) loaded on demand for formats browsers can't read (ALAC, WMA, APE).
- **Encoding:** MP3 with lamejs and WAV in JavaScript; FLAC, ALAC, AAC, OGG, Opus and AIFF through ffmpeg.wasm.
- **Vocal and stem separation:** Demucs running in [ONNX Runtime Web](https://onnxruntime.ai/) (WebGPU when available, otherwise WebAssembly).
- **Speech to text:** OpenAI Whisper through [Transformers.js](https://github.com/huggingface/transformers.js), 90+ languages.

## Feedback

Found a bug or want a tool? [Open an issue](../../issues).

The site is available in English and [Persian (فارسی)](https://soundbench.net/fa/).
