<img src="https://amon-ai.com/medaillon.svg" alt="AMON-AI ram" width="152">

# AMON-AI 2.0.1

How long can your local model sustain its initial speed? AMON-AI (formerly Atlas Expert Analyzer) tracks throughput and checks repeated responses under CPU, Vulkan GPU and combined loads.

[Watch the 60-second demo](https://amon-ai.com/AMON-AI-2.0.1-demo-EN.mp4) · [Explore the measurements](https://amon-ai.com/) · [Site en français](https://amon-ai.com/?lang=fr) · [Release history](https://github.com/tramevio/amon-ai/releases)

## Windows downloads

[Windows installer](https://amon-ai.com/AMON-AI-v2.0.1-Setup-x64.exe) · [Portable ZIP](https://amon-ai.com/AMON-AI-v2.0.1-Windows-x64.zip) · [Interactive demo](https://amon-ai.com/demo.html)

The installer is unsigned. Windows may display a SmartScreen warning. Check your download with `Get-FileHash -Algorithm SHA256 <file>` in PowerShell.

| Windows x64 | SHA-256 |
| --- | --- |
| Installer | `da0b507d8ea29fc6b96c67ca4dc8113133b25b94fbce5954eb7749890ac330ef` |
| Portable ZIP | `71d66cd7f31734fbc5491cecbbaff7f524706642fd7fca5546a571019c1c48d3` |

Requires Windows x64, AVX2/FMA, WebView2, .NET Framework 4.8 and Visual C++ x64 with OpenMP. Supply your own GGUF weights and LM Studio llama.cpp engines. The Windows builds are hosted on [amon-ai.com](https://amon-ai.com/). GitHub source archives contain documentation only.

## Run a comparison

1. Open the desktop app and choose a GGUF model. English is the default. Select FR for French. Some reports and diagnostics remain in French.
2. Record a short baseline. Keep the model, quantization, prompt, context and power mode fixed.
3. Run a longer session in Stability Center. Change one setting at a time. Compare throughput over time and matching responses separately.

![AMON-AI qualification dashboard](https://amon-ai.com/interface.webp?v=201)

## What the demo shows

The web demo displays recorded sessions. Hardware testing requires the desktop app. These measurements predate the rebrand.

- **Atlas 1.9** recorded 38 generations across five models on battery with Vulkan. [Raw measurements](https://amon-ai.com/mesures.json) · [Report in French](https://amon-ai.com/rapport.html)
- **Atlas 1.8** ran OLMoE for 30 minutes on AC with CPU, GPU and an additional 1 GiB RAM load. All 487 responses matched the reference. Five overlapping throughput alerts occurred. The cause remains unknown.

## Report an issue

[Open an issue](https://github.com/tramevio/amon-ai/issues/new) with your version, CPU, GPU, RAM, model, quantization, backend, power mode, expected result and steps to reproduce. Remove personal paths, private prompts and credentials before attaching anything.
