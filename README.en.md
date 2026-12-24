# Strata + Muse Glimmer: settings and measurements

![Strata + Muse Glimmer: 24 GB VRAM, 512K context, prompt and image fix](bilder/titelbild_en.png)

Settings and measurements for Meta's Muse Glimmer 1.5 30B on [Strata](https://github.com/Niko1221/Strata) 0.2.40, plus a fix for its image input. Deutsch: [README.md](README.md)

## The video

[![Video: Strata + Muse Glimmer, 82 vs. 67 percent](bilder/video.png)](https://youtu.be/pECBEP6MZyk)

**[Watch on YouTube](https://youtu.be/pECBEP6MZyk)** (6:38 minutes, German with an English audio track)

## What we run it on

This is the only setup we have tested ourselves:

| | |
|---|---|
| Machine | XMG NEO 16 (laptop) |
| Graphics card | NVIDIA GeForce RTX 5090 Laptop, 24 GB VRAM, up to 175 W |
| Processor | AMD Ryzen 9 9955HX3D, 16 cores |
| Memory | 64 GB DDR5-5600 |
| Operating system | Windows 11 Home (build 26300) |
| NVIDIA driver | 610.88 |
| Strata | 0.2.40 |
| Model | Muse Glimmer 1.5 30B, Unsloth `UD-Q4_K_XL` |
| Drafter | DFlash `Q4_K_M` |
| Vision | mmproj `Q8_0`, on the CPU |
| VRAM in use | about 22.5 of 24 GB |
| Image fix only | CUDA 13.3, MSVC 19.44 |

> **As of 24 December 2026:** Strata 0.2.41 keeps the aspect ratio of images, so the squashed circle is fixed. The second part of our fix is still missing there ([issue 11287](https://github.com/Niko1221/Strata/issues/11287)). There is now a [small patch for 0.2.41](bildkorrektur/0.2.41/README.md). The other patches are for 0.2.40 only.

> **Please test it yourself:** The image fix is a hotfix that Claude built on the fly. It is not an official Strata update. The settings are tuned to our machine, too. If you have a different graphics card, less memory, Linux or another Strata version, test everything yourself and adjust the values. Make a backup first. We have not yet run the prompt from start to finish on a fresh machine.

## Settings (24 GB graphics card)

Unsloth `UD-Q4_K_XL`, context 524288, KV cache `q8_0`, DFlash drafter with draft length 15, vision on the CPU, reasoning effort `medium`.

## Measurements

RTX 5090 Laptop (24 GB), 64 GB RAM, 23 December 2026:

| | Muse Glimmer | Qwen4-35B-A3B |
|---|---|---|
| Our own test, 63 tasks, 3 runs | **82.5%** | 67.7% |
| of which coding, out of 12 | **11.3** | 5.3 |
| of which tool use, out of 12 | 7.0 | **8.7** |
| German prose | about 40 tokens/s | **about 190 tokens/s** |
| Code | about 120 tokens/s | **about 240 tokens/s** |

- Qwen4's test score is from 15 December on Strata 0.2.26, with a custom German draft vocabulary.
- In Muse's first run, six long-text tasks failed because our checker was missing a file. We repeated those six with the same settings.

## Image fix

See [bildkorrektur/README.md](bildkorrektur/README.md#english).

## Channel

- YouTube: [@KISouverän](https://www.youtube.com/@KISouver%C3%A4n)
- Telegram: [t.me/lokale_ki](https://t.me/lokale_ki)
- GitHub: [wolffahrer](https://github.com/wolffahrer)

MIT license. Not an official Strata or Meta project.
