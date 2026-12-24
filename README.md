# Strata + Muse Glimmer: Einstellungen zum Nachmachen

![Strata + Muse Glimmer: 24 GB VRAM, 512K Kontext, Prompt und Bildkorrektur](bilder/titelbild.png)

Muse Glimmer 1.5 30B von Meta läuft mit [Strata](https://github.com/Niko1221/Strata) auf dem eigenen Rechner. Hier findest du, was wir eingestellt und gemessen haben. Du brauchst kein GitHub-Konto. English: [README.en.md](README.en.md)

## Was möchtest du?

| | |
|---|---|
| **Einfach einrichten lassen** | Öffne [PROMPT.txt](PROMPT.txt), kopier den Text und gib ihn deinem KI-Agenten. Er fragt vor jedem Download nach. |
| **Selbst einstellen** | Tabelle „Einstellungen“ weiter unten |
| **Bilder richtig erkennen lassen** | [bildkorrektur](bildkorrektur/README.md), für Fortgeschrittene |

## Das Video dazu

[![Video: Strata + Muse Glimmer, 82 gegen 67 Prozent](bilder/video.png)](https://youtu.be/pECBEP6MZyk)

**[Auf YouTube ansehen](https://youtu.be/pECBEP6MZyk)** (6:38 Minuten, Deutsch mit englischer Tonspur)

## Darauf läuft es bei uns

Nur diese Kombination haben wir selbst getestet:

| | |
|---|---|
| Rechner | XMG NEO 16 (Laptop) |
| Grafikkarte | NVIDIA GeForce RTX 5090 Laptop, 24 GB VRAM, bis 175 W |
| Prozessor | AMD Ryzen 9 9955HX3D, 16 Kerne |
| Arbeitsspeicher | 64 GB DDR5-5600 |
| Betriebssystem | Windows 11 Home (Build 26300) |
| NVIDIA-Treiber | 610.88 |
| Strata | 0.2.40 |
| Modell | Muse Glimmer 1.5 30B, Unsloth `UD-Q4_K_XL` |
| Vorausrater | DFlash `Q4_K_M` |
| Bildleser | mmproj `Q8_0`, auf dem Prozessor |
| Belegter Grafikspeicher | rund 22,5 von 24 GB |
| Nur für die Bildkorrektur | CUDA 13.3, MSVC 19.44 |

> **Stand 24.12.2026:** Seit Strata 0.2.41 bleibt das Seitenverhältnis von Bildern erhalten, der gestauchte Kreis ist damit behoben. Der zweite Teil unserer Korrektur fehlt dort noch ([Meldung 11287](https://github.com/Niko1221/Strata/issues/11287)). Dafür gibt es jetzt einen [kleinen Patch für 0.2.41](bildkorrektur/0.2.41/README.md). Die übrigen Patches gelten nur für 0.2.40.

> **Bitte selbst testen:** Die Bildkorrektur ist ein Hotfix, den Claude on the fly gebaut hat. Sie ist kein offizielles Update von Strata. Auch die Einstellungen sind auf unseren Rechner abgestimmt. Hast du eine andere Grafikkarte, weniger Speicher, Linux oder eine andere Strata-Version, dann teste alles selbst und pass die Werte an. Leg vorher eine Sicherung an. Den Prompt haben wir noch nicht von Anfang bis Ende auf einem frischen Rechner durchgespielt.

## Einstellungen

Für eine Grafikkarte mit 24 GB:

| Einstellung | Wert | Wofür |
|---|---|---|
| Modell | Unsloth `UD-Q4_K_XL` (14,61 GiB) | die Fassung, die wir gemessen haben |
| Gedächtnis (Kontext) | 524288 | 512K Token |
| KV-Cache | `q8_0` | damit 512K auf die Karte passen |
| Vorausrater (DFlash) | an, Länge 15 | rät die nächsten Wörter und beschleunigt vor allem Code |
| Bildleser | auf dem Prozessor | spart Grafikspeicher |
| Denkstufe | `medium` | „xhigh“ dachte in unserem Test länger und traf nicht öfter (ein Durchgang, mit llama.cpp) |

Mit 12 oder 16 GB nimmst du eine der kleineren Fassungen (`IQ2` oder `IQ3`). Die haben wir nicht gemessen.

## Unsere Messwerte

Laptop mit RTX 5090 (24 GB) und 64 GB RAM, Strata 0.2.40, 23.12.2026:

| | Muse Glimmer | Qwen4-35B-A3B |
|---|---|---|
| Härtetest, 63 Aufgaben, 3 Durchgänge | **82,5 %** | 67,7 % |
| davon Programmieren, von 12 | **11,3** | 5,3 |
| davon Werkzeuge, von 12 | 7,0 | **8,7** |
| Fließtext | rund 40 Token/s | **rund 190 Token/s** |
| Code | rund 120 Token/s | **rund 240 Token/s** |

Gut zu wissen:
- Der Härtetest ist unser eigener. Qwen4 lief am 15.12. auf Strata 0.2.26, mit eigenem deutschen Vokabular für den Vorausrater.
- Im ersten Muse-Durchgang fehlte dem Prüfer eine Datei. Die sechs Langtext-Aufgaben daraus haben wir mit denselben Einstellungen nachgeholt.
- Einzelwerte: [messwerte/werte.json](messwerte/werte.json)

## Kanal

- YouTube: [@KISouverän](https://www.youtube.com/@KISouver%C3%A4n)
- Telegram: [t.me/lokale_ki](https://t.me/lokale_ki)
- GitHub: [wolffahrer](https://github.com/wolffahrer)

## Lizenz

MIT, siehe [LICENSE](LICENSE). Die Bildkorrektur ändert Quelltext von Strata, der ebenfalls unter MIT steht ([Lizenztext](bildkorrektur/LICENSE-Strata)). Dies ist kein offizielles Projekt von Strata oder Meta. Für das Modell gilt die Lizenz von Meta.
