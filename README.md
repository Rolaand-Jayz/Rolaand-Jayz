# Rolaand-Jayz

**IT support and troubleshooting · AI-directed development, QA and validation · Linux**

I investigate what software actually does, not just what it is supposed to do. My background combines enterprise IT support with independent, AI-directed software R&D and test work: reproducing failures, reading logs, isolating variables, challenging apparently successful results, and documenting findings so someone else can verify them.

## How the work here is built

I am not a trained programmer, and I do not claim to have hand-written the code in these repositories. It was written by AI coding agents (Claude Code, ChatGPT/Codex, GitHub Copilot) working under my direction. My part is the part that decides whether the work is any good: defining the objective and requirements, choosing between technical approaches, structuring the agents' context, testing the results, rejecting work that only *looks* finished, and deciding what is accepted. The repositories below are evidence of that process, including the ones that ended in a documented "no."

**[QA case studies and sample test design](QA_TEST_EVIDENCE.md)** collects public evidence of defect investigation, failed hypotheses, test scope, and repeatable checks.

## Featured repositories

### [Temporal Forge Player](https://github.com/Rolaand-Jayz/Temporal-Forge-Player): closed video-reconstruction research
A Linux C++/Vulkan/FFmpeg research project testing how AMD FSR 4.1-style temporal reconstruction behaves on ordinary decoded video. The most relevant part is the test methodology: controlled experiments, source-cadence requirements, baseline comparisons, multi-frame evaluation, negative findings, and review of automated quality gates.

- A previously passing quality gate was reopened after visible lattice corruption appeared; the affected results were retained and reclassified as invalidated rather than deleted.
- The FSR-centered approach was closed on 2026-09-15 on the evidence, rather than claiming a quality advantage that was not established. See the [closure evidence ledger](https://github.com/Rolaand-Jayz/Temporal-Forge-Player/blob/main/docs/closure/CLAIM_EVIDENCE_LEDGER.md).
- The successor work is in [New Forge](https://github.com/Rolaand-Jayz/New-Forge) and the [Temporal Forge / ANVIL archive](https://github.com/Rolaand-Jayz/Temporal-Forge-ANVIL), both public.

### [AMD Video Enhancer (AMD-VE)](https://github.com/Rolaand-Jayz/AMD-VE): Linux-first AMD video application
An experimental C++ application integrating FFmpeg, ROCm/HIP, MiGraphX, and Vulkan. Testing went beyond the UI into runtime dependencies, model execution, GPU behavior, benchmarking, fallback paths, and release documentation. Its README states its own limits: beta, verified on one reference system, not production-ready.

Investigating MiGraphX behavior on RDNA3 led to **four MiGraphX pull requests submitted upstream** to AMD's ROCm project: [#4707](https://github.com/ROCm/AMDMIGraphX/pull/4707), [#4708](https://github.com/ROCm/AMDMIGraphX/pull/4708), [#4709](https://github.com/ROCm/AMDMIGraphX/pull/4709), and [#4710](https://github.com/ROCm/AMDMIGraphX/pull/4710). None is merged. As of 2026-12-09 all four are open; #4708 is approved by a reviewer and the other three have changes requested. A single measured result (11.80 ms to 8.31 ms, about 30%) applies to one workload only: one model, one input shape, FP16, one GPU architecture, measured against the preceding patch in the series rather than stock upstream. It is not a claim that MiGraphX or the application became 30% faster. My working fork is [AMDMIGraphX](https://github.com/Rolaand-Jayz/AMDMIGraphX).

### [FSR 4.1 Static Reverse Engineering](https://github.com/Rolaand-Jayz/RE-of-FSR-4.1.0-Upscaling): reproducible research
Static analysis of shader passes, binary resources, dispatch structures, neural-weight data, and resource bindings, with disassembly and comparison tooling. The repository deliberately separates statically reproducible facts, statically inferred behavior, and runtime behavior not yet observed. It is research only, not a replacement for AMD's binary.

## Other public repositories

### [New Forge](https://github.com/Rolaand-Jayz/New-Forge): successor research, with first results
After closing the FSR approach I commissioned a new reconstruction stage, FORGE: a lanczos3 base plus a small correction network and an evidence-gated temporal path, with pass/fail gates written down before any tuning. The weights are hand-constructed by a script, not trained. On scenes held out from tuning it passes its quality gate: +0.585 dB on clean input and +0.414 dB on compressed (CRF 23) input over lanczos3. On noisy input it measures +4.858 dB, but that gain is largely denoising, not recovered detail. The stage takes 9.77 ms per 4K frame on an RX 7900 GRE. The same record states what still fails: temporal stability on noisy input. Real 4K60 playback has not been measured. The [code](https://github.com/Rolaand-Jayz/New-Forge/tree/main/implementations/forge) and gate scripts are public, as is the [results record](https://github.com/Rolaand-Jayz/New-Forge/blob/main/docs/results/2026-11-17-forge-protected-scene-confirm.md).

### [RJW-Redux](https://github.com/Rolaand-Jayz/RJW-Redux): notes on directing AI agents
Notes and design documents on context curation (CCE), the Promptitect engineering spec, independent evaluation, and adversarial review (Tribunal), with the dated history of how the method changed. It is a record, not active development, and it holds documents rather than software. The core rule: *a worker saying it is finished is not evidence that the objective was achieved.*

### Smaller and supporting repositories
- [Temporal-Forge-ANVIL](https://github.com/Rolaand-Jayz/Temporal-Forge-ANVIL): research archive for the closed FSR era and the authorized successor program.
- [adrenalin-linux-native](https://github.com/Rolaand-Jayz/adrenalin-linux-native): early-stage native Qt/QML Linux desktop inspired by AMD Software: Adrenalin Edition. Independent, not affiliated with AMD.
- [modly-seg-tool-osp](https://github.com/Rolaand-Jayz/modly-seg-tool-osp): local-first 3D creation workspace being extended toward an AMD-native pipeline (in development). Several related forks of [Modly](https://github.com/Rolaand-Jayz/modly) and its extensions are also public.
- [FSR-4.0.2-reference](https://github.com/Rolaand-Jayz/FSR-4.0.2-reference): reference mirror of MIT-licensed AMD FidelityFX SDK source, kept as a structural reference for the FSR 4.1 research.
- [fsr4-rdna3-optimization](https://github.com/Rolaand-Jayz/fsr4-rdna3-optimization): fork of upstream research used for FSR4/RDNA3 experimentation.

## How I approach quality

- **Start from observable behavior:** expected result, actual result, environment, reproduction steps, evidence.
- **Test the affected scope:** normal, edge, negative, fallback, and regression scenarios as appropriate.
- **Isolate causes:** controlled comparisons, instrumentation, system logs, benchmarks, cross-platform checks.
- **Verify independently:** visual inspection can overturn an automated PASS; compiling is not the same as fixing; an agent reporting "done" is not the same as done.
- **Document uncertainty:** keep failed tests, caveats, test conditions, and enough context for others to reproduce the result.

## Background and tools

- **Certifications:** CompTIA A+, Microsoft Azure Fundamentals (AZ-900), Azure AI Fundamentals (AI-900), Linux Essentials.
- **Used directly:** Linux (Arch/CachyOS, Ubuntu Server), Windows, Git/GitHub, VS Code, the command line, FFmpeg, BMC Remedy, Microsoft 365, Oracle Cloud, networking and cross-browser diagnostics.
- **AI development:** Claude Code, ChatGPT/Codex, GitHub Copilot, with multi-agent workflows, context curation, and independent evaluation.
- **Stacks the projects use (written by agents under my direction):** C++, Python, Vulkan, ROCm/HIP, MiGraphX, Qt/QML.

Open to IT support and service desk, application and product support, software QA and technical validation, AI red teaming and model evaluation, and other roles where troubleshooting and evidence-based reasoning matter. Remote.
