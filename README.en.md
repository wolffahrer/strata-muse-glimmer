# Strata + Muse Glimmer: settings and measurements

Settings and measurements for Meta's Muse Glimmer 1.5 30B on [Strata](https://github.com/Niko1221/Strata) 0.2.40, plus a fix for its image input. Deutsch: [README.md](README.md)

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

MIT license. Not an official Strata or Meta project.
