# Bildkorrektur für Muse Glimmer in Strata 0.2.40

Strata 0.2.40 presst jedes Bild in ein Quadrat, bevor Muse es sieht. Aus einem Kreis in einem breiten Bild wird ein Ei. Das ist als [Strata-Meldung 11109](https://github.com/Niko1221/Strata/issues/11109) bekannt. Beim Vergleich mit llama.cpp sind uns zwei weitere Abweichungen aufgefallen.

**Stand 24.12.2026:** Strata 0.2.41 hat Punkt 1 (Seitenverhältnis) selbst behoben. Punkt 2 (Fenster) fehlt dort noch, siehe [Meldung 11287](https://github.com/Niko1221/Strata/issues/11287). Bei Punkt 3 rechnet Strata weiter bilinear. Die Patches auf dieser Seite gelten nur für 0.2.40. Für 0.2.41 gibt es einen eigenen kleinen Patch: [Fensterteil für 0.2.41](0.2.41/README.md).

**Für wen?** Für Fortgeschrittene: Du musst die Engine selbst bauen. Ein Strata-Update überschreibt die Korrektur.

## Was sich ändert

1. Das Seitenverhältnis bleibt erhalten, ohne Rand.
2. Die meisten Schichten schauen nur in Fenster von 32 × 32 Bildteilen. Über das ganze Bild schauen nur jede vierte und die letzte Schicht. Strata rechnet bisher alle Schichten über das ganze Bild.
3. Verkleinert wird mit Lanczos statt bilinear.

## Ergebnis

Sechs selbst erzeugte Testbilder, Temperatur 0, je ein Lauf, Bildleser auf dem Prozessor:

| Bild | Strata 0.2.40 | korrigiert, bis 1.024 Token | korrigiert, bis 4.096 Token | llama.cpp |
|---|---|---|---|---|
| Formen quer | falsch, 14,4 s | richtig, 7,8 s | richtig, 7,9 s | richtig, 9,6 s |
| Formen hoch | falsch, 14,7 s | richtig, 7,7 s | richtig, 7,5 s | richtig, 9,4 s |
| Ellipse | richtig, 12,9 s | richtig, 7,2 s | richtig, 7,0 s | richtig, 9,1 s |
| Rechnung | richtig, 13,2 s | richtig, 11,7 s | richtig, 17,1 s | richtig, 16,1 s |
| Screenshot 1080p | falsch, 13,4 s | richtig, 11,9 s | richtig, 32,9 s | richtig, 15,8 s |
| Raster | richtig, 13,3 s | richtig, 12,1 s | richtig, 15,0 s | richtig, 15,5 s |
| **Summe** | **3 von 6** | **6 von 6** | **6 von 6** | **6 von 6** |

llama.cpp lief mit seiner Werkseinstellung von 1.024 Token je Bild. Alle Läufe nutzten die Q8-Bilddatei.

Empfehlung: `GLIMMER_IMAGE_MAX_TOKENS=1024` als Umgebungsvariable setzen, und zwar vor dem Start des Servers. Server und Engine müssen denselben Wert sehen. Ohne Angabe gilt 4096.

**Nicht geprüft:** Fotos, der Bildleser auf der Grafikkarte, AMD, Intel und Apple. Gebaut und getestet nur unter Windows mit einer RTX 5090 Laptop.

## Anwenden

Im entpackten Quelltext von Strata 0.2.40:

```
patch --binary -p1 < 01-engine-vision.patch
patch --binary -p1 < 02-server-token-count.patch
```

**Korrigiert am 24.12.2026:** Der erste Patch hatte falsche Zeilenenden und ließ sich unter Linux nicht anwenden.

Danach `engine/src/glimmer` nach der Strata-Anleitung bauen und die Engine austauschen. Beide Patches gehören zusammen: Der zweite sorgt dafür, dass der Server dieselbe Token-Zahl erwartet. Heb das Original auf.

## English

**As of 24 December 2026:** Strata 0.2.41 fixes the aspect ratio itself. Window attention is still missing there ([issue 11287](https://github.com/Niko1221/Strata/issues/11287)), and resizing is still bilinear. The patches on this page are for 0.2.40 only. For 0.2.41 there is a separate small patch: [window attention for 0.2.41](0.2.41/README.md).

Strata 0.2.40 squashes every image to a square before Muse Glimmer sees it ([issue 11109](https://github.com/Niko1221/Strata/issues/11109)). These patches keep the aspect ratio without padding, restore the 32 × 32 window attention (only every 4th and the last layer are global) and resize with Lanczos instead of bilinear.

On six generated test images the original got 3 right, the patched build 6, both with a 1,024-token and a 4,096-token cap. llama.cpp (default cap of 1,024 tokens) also got 6. All runs used the Q8 mmproj. We recommend `GLIMMER_IMAGE_MAX_TOKENS=1024`; the default is 4096. Set it before starting the server, because server and engine must see the same value. Only the CPU encoder on Windows with an RTX 5090 Laptop was tested. Apply both patches with `patch --binary -p1` (line endings corrected on 24 December 2026; the first version failed on Linux) in the Strata 0.2.40 source tree, then rebuild `engine/src/glimmer`.
