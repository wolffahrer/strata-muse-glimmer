# Fensterteil für Strata 0.2.41

Strata 0.2.41 behält das Seitenverhältnis selbst bei. Was noch fehlt: Die meisten Schichten von Muse sollen nur in Fenster von 32 × 32 Bildteilen schauen. Dieser Patch ergänzt genau das, sonst nichts.

## Ergebnis

Gemessen am 24.12.2026: Wie ähnlich ist die Ausgabe des Bildteils der von llama.cpp? 1,0 heißt gleiche Richtung (Kosinus, Mittel über alle Bild-Token; Strata mit der Q8-Bilddatei, llama.cpp mit F16).

| Testbild | Strata 0.2.41 | mit Patch |
|---|---|---|
| quadratisch, 896 × 896 (wird nicht skaliert) | 0,72227 | **0,99999** |
| quer, 1200 × 400 | 0,84151 | **0,97107** |
| hoch, 600 × 1100 | 0,74852 | **0,96082** |

- Der Rest bei den rechteckigen Bildern kommt sehr wahrscheinlich vom Skalieren: Strata rechnet bilinear, die Vorlage mit Lanczos. Einzelne Bild-Token weichen dort noch stark ab (kleinster Wert 0,29 bis 0,38), beim quadratischen Bild nicht (0,998). Mit Lanczos kam unser Patch für 0.2.40 beim Querformat auf 0,99999.
- Die Rechenzeit blieb etwa gleich: 7,5 bis 13,2 s mit Patch, 7,7 bis 14,7 s ohne. Je ein Lauf auf dem Prozessor.
- Stratas eigener Test `glimmer_vision_ref_test` besteht. Bilder, die in ein Fenster passen, bleiben dort bitgenau gleich.
- Die ganze Engine lässt sich mit dem Patch unter Windows bauen (CUDA, RTX 50).

### Ganze Antworten von Muse

28 Fragen zu erzeugten Bildern, Temperatur 0, je ein Lauf auf einer RTX 5090 Laptop:

| Fragen | Strata 0.2.41 | mit Patch |
|---|---|---|
| die sechs Bildfragen von 0.2.40 | 5 von 6 | 5 von 6 |
| Tabelle im Screenshot lesen | 10 von 10 | 10 von 10 |
| Feld im 8 × 8-Raster finden | 6 von 6 | 6 von 6 |
| Quadrat oder Rechteck | 3 von 6 | 2 von 6 |
| **Summe** | **24 von 28** | **23 von 28** |

**Bei diesen Fragen sehen wir also keinen Vorteil.** Der große Sprung kam mit dem Seitenverhältnis, und das behebt Strata 0.2.41 selbst. Der Patch bringt den Bildteil näher an die Vorlage, mehr belegen diese Fragen nicht. Bei „Quadrat oder Rechteck“ irrt sich auch llama.cpp (4 von 6 richtig). Fotos haben wir nicht getestet.

### Test von außen: kleiner Text im Screenshot

[alfredochuquihuaranga-hue hat den Patch am 24.12.2026 unter Linux getestet](https://github.com/Niko1221/Strata/issues/11287#issuecomment-8048062320), mit Strata 0.2.42 auf einer RTX 5060 Ti 16 GB. Aufgabe: einen Terminal-Screenshot (1920 × 1080) mit 38 Zeilen abschreiben.

| Strata 0.2.42 | Exakte Zeilen von 38, je Lauf | Mittel | Bild einlesen |
|---|---|---|---|
| ohne Patch | 8, 9, 2, 0, 13 | 6,4 | 162 s |
| **mit Patch** | 36, 36, 36, 35, 35 | **35,6** | 118 s |

Bei dichtem, kleinem Text war der Unterschied dort also groß. Zur Einordnung:

- Es war ein einziges Bild mit fünf Läufen je Version (gleiche Startwerte, Temperatur 1,0). Das Einlesen wurde je Version nur einmal gemessen.
- Die Bilddatei (Q8) war auf `image_size` 1792 angehoben, damit der Screenshot nicht verkleinert wird. Mit der Werkseinstellung ist das nicht getestet.
- Der Patch ließ sich auch auf 0.2.42 anwenden, um 39 Zeilen verschoben.

Diese Werte stammen nicht von uns, wir haben sie nicht nachgemessen.

**Nicht geprüft:** der Bildleser auf der Grafikkarte, AMD, Intel und Apple. Wir selbst haben nur unter Windows getestet.

**Nicht enthalten:** der wählbare Schnellweg `GLIMMER_VISION_GPU_FAST=1`. Er rechnet weiter ohne Fenster. Lass ihn mit diesem Patch aus.

## Anwenden

Im entpackten Quelltext von Strata 0.2.41:

```
patch --binary -p1 < window-attention.patch
```

Danach `engine/src/glimmer` nach der Strata-Anleitung bauen. Der Patch erhöht auch die Version des Bild-Zwischenspeichers, damit keine alten Ergebnisse weiterverwendet werden.

## English

Strata 0.2.41 keeps the aspect ratio by itself. This patch adds only the missing 32 × 32 window attention: every 4th and the last layer stay global, all others attend inside their window.

Mean cosine similarity to the llama.cpp image embeddings (Strata with the Q8 mmproj, llama.cpp with F16) rises from 0.72227 to 0.99999 (896 × 896, not resized), 0.84151 to 0.97107 (1200 × 400) and 0.74852 to 0.96082 (600 × 1100). The rest is most likely the bilinear resize: with Lanczos, our 0.2.40 patch reached 0.99999 at 1200 × 400. Encode time on the CPU stayed about the same (one run each). `glimmer_vision_ref_test` passes and the full CUDA engine builds on Windows.

Full Muse answers: 24 of 28 correct with stock 0.2.41, 23 of 28 with the patch (generated images, temperature 0, one run each). So we see no gain in answers on this set; the big step was the aspect ratio, which 0.2.41 already fixes. The patch brings the encoder closer to the reference.

**Outside test, small text in a screenshot:** [alfredochuquihuaranga-hue tested the patch on Linux on 24 December 2026](https://github.com/Niko1221/Strata/issues/11287#issuecomment-8048062320) with Strata 0.2.42 on an RTX 5060 Ti 16 GB. Task: transcribe a 1920 × 1080 terminal screenshot with 38 lines. Exact lines per run: 8, 9, 2, 0, 13 without the patch (mean 6.4) and 36, 36, 36, 35, 35 with it (mean 35.6). Encoding the image took 162 s without and 118 s with the patch. Limits: one image, five runs per build (same seeds, temperature 1.0), one encode per build, and the Q8 mmproj had `image_size` raised to 1792 so the picture is not downscaled; the stock setting was not tested. The patch applied to 0.2.42 with a 39-line offset. These are not our measurements and we have not repeated them.

Not tested: photos, the encoder on the GPU, AMD, Intel, Apple. Our own tests ran on Windows only. Not covered: the optional `GLIMMER_VISION_GPU_FAST=1` path still runs without windows, so leave it off. Apply with `patch --binary -p1 < window-attention.patch` in the 0.2.41 source tree and rebuild `engine/src/glimmer`.
