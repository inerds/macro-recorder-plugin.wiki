# Macro Recorder

Macro Recorder records the edits you make in Creator — transform changes,
fills, keyframes, structure, and more — as a named, replayable **macro**. It
replays those steps onto whatever you select.

It is published in the Creator Extensions marketplace:
[extensions.lottiefiles.com/plugin/inerds/macro-recorder](https://extensions.lottiefiles.com/plugin/inerds/macro-recorder).
Install it from there to use it; read on to build it, run it without Creator,
or use it as a reference.

This wiki mirrors the `docs/` folder of the repository; edit there, not here.

## Pages

- [Macro Recorder — user guide](User-Guide) — Macro Recorder is a LottieFiles Creator plugin.
- [Creator plugin API — runtime ground truth](Runtime-API) — This document records what the Creator plugin API really does at runtime.
- [Known limitations](Limitations) — This document lists the platform limits and the design limits that the Macro Recorder has found, with the evidence that established each one.
- [Architecture](Architecture) — This document holds the invariants that give the code its shape: why the three TypeScript projects are separate, what the QuickJS sandbox can and cannot do, where the host proxies stop, and how the recording engine and the panel fit together.
- [Design system](Design-System) — The panel wears one committed look: a vintage reel-to-reel deck above a rack of saved macros, on cream paper.
- [Documentation style guide](Contributing-Writing-Style) — All documentation in this project follows two standards
- [Trace triage](Contributing-Triage) — Every dev session writes a trace bundle per record run and per playback run.
- [ENGINE_REV and the stale-sandbox trap](Contributing-Engine-Rev) — `ENGINE_REV` in `engine/protocol.ts` is the sandbox's behaviour revision.
- [Automation backlog](Contributing-Backlog) — This document records automation this project has proposed but not built.
- [Contributing](Contributing) — Macro Recorder is a LottieFiles Creator plugin and an open-source reference for other Creator plugin developers.
- [Changelog](Changelog) — This is the user-facing record: user-visible changes per shared version, one dated block per release.
