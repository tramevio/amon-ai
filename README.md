<img src="https://amon-ai.com/amon.svg" alt="AMON-AI ram" width="84">

# AMON-AI 2.0

How long can your local model sustain its initial speed? AMON-AI (formerly Atlas Expert Analyzer) tracks throughput and checks repeated responses under CPU, Vulkan GPU and combined loads.

[Explore the measurements](https://amon-ai.com/) · [Site en français](https://amon-ai.com/?lang=fr) · [Release history](https://github.com/tramevio/amon-ai/releases)

## Windows downloads

[Windows installer](https://amon-ai.com/AMON-AI-v2.0-Setup-x64.exe) · [Portable ZIP](https://amon-ai.com/AMON-AI-v2.0-Windows-x64.zip) · [Interactive demo](https://amon-ai.com/demo.html)

The installer is unsigned. Windows may display a SmartScreen warning. Check your download with `Get-FileHash -Algorithm SHA256 <file>` in PowerShell.

| Windows x64 | SHA-256 |
| --- | --- |
| Installer | `6a66d52b1bea6b3052c9a3a057e984b134749fa93440a863e2eb9049918ee5aa` |
| Portable ZIP | `1e305b0f371ada65517e188d5297e6ecd09f40ed46767a56f5de29182d3f4049` |

Requires Windows x64, AVX2/FMA, WebView2, .NET Framework 4.8 and Visual C++ x64 with OpenMP. Supply your own GGUF weights and LM Studio llama.cpp engines. The Windows builds are hosted on [amon-ai.com](https://amon-ai.com/). GitHub source archives contain documentation only.

## Run a comparison

1. Open the desktop app and choose a GGUF model. English is the default. Select FR for French. Some reports and diagnostics remain in French.
2. Record a short baseline. Keep the model, quantization, prompt, context and power mode fixed.
3. Run a longer session in Stability Center. Change one setting at a time. Compare throughput over time and matching responses separately.

![AMON-AI qualification dashboard](https://amon-ai.com/interface.webp)

## What the demo shows

The web demo displays recorded sessions. Hardware testing requires the desktop app. These measurements predate the rebrand.

- **Atlas 1.9** recorded 38 generations across five models on battery with Vulkan. [Raw measurements](https://amon-ai.com/mesures.json) · [Report in French](https://amon-ai.com/rapport.html)
- **Atlas 1.8** ran OLMoE for 30 minutes on AC with CPU, GPU and an additional 1 GiB RAM load. All 487 responses matched the reference. Five overlapping throughput alerts occurred. The cause remains unknown.

## Report an issue

[Open an issue](https://github.com/tramevio/amon-ai/issues/new) with your version, CPU, GPU, RAM, model, quantization, backend, power mode, expected result and steps to reproduce. Remove personal paths, private prompts and credentials before attaching anything.
