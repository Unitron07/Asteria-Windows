<p align="center">
  <img src="assets/branding/asteria-logo-readme.png" alt="Asteria logo" width="280">
</p>

# Asteria

**[Asteria v0.4.0 — Windows streaming preview](https://github.com/Unitron07/Asteria-Windows/releases/tag/v0.4.0)**
Native Vulkan is the preferred backend for explicitly selected **PyroWave
(Experimental)** on supported Windows hardware. Decoded Y/U/V stays GPU-resident
through BT.709 conversion and presentation, avoiding CPU video readback, external
handles and D3D11 video upload in the native path. Safe initialization-time
fallbacks remain; Automatic continues to select standard codecs.

The PyroWave overlay now separates presentation/pacing drops from network loss.
See the [release notes](docs/RELEASE_NOTES_v0.4.0.md) and
[build and test record](docs/VALIDATION.md#asteria-v040-release-record).

**Asteria** is a native Windows game-streaming client derived from [Moonlight PC](https://github.com/moonlight-stream/moonlight-qt). Its active direction is codec experimentation and low-latency presentation on native Windows x64/ARM64, followed by isolated remote sessions and future remote PCVR.

> Download the unsigned portable build for [Windows ARM64](https://github.com/Unitron07/Asteria-Windows/releases/download/v0.4.0/Asteria-v0.4.0-windows-arm64-portable.zip) or [Windows x64](https://github.com/Unitron07/Asteria-Windows/releases/download/v0.4.0/Asteria-v0.4.0-windows-x64-portable.zip).

[Setup and troubleshooting](docs/HELP.md) · [Report a problem](https://github.com/Unitron07/Asteria-Windows/issues/new/choose)

## Available now

- Moonlight PC's existing discovery, pairing, streaming, resolution/frame-rate controls, keyboard/mouse input, gamepad support, audio, and performance statistics.
- Inherited hardware decoding, HDR, and AV1 paths, subject to the client GPU, driver, host, and stream configuration; these are not blanket hardware qualification claims.
- Implemented Asteria application, settings, pairing, log, and Windows package identity, designed for side-by-side use with Moonlight. On-device coexistence checks remain part of release qualification.
- Separate x64 and native ARM64 CI builds and portable ZIPs. The owner reported a successful x64 baseline test; detailed hardware/host coverage remains recorded as incomplete in the [baseline report](docs/BASELINE.md).
- **M0A owner validation:** Surface Pro 11th Edition, Snapdragon X Plus, 16 GB RAM; the Asteria process was verified as native ARM64. Against the official x64 Moonlight release running under Windows ARM64 emulation on the same device, repeated same-game 2560×1440, approximately 60 FPS AV1 streams on Apollo were effectively identical, with no meaningful decode, render, or frame-queue regression. Asteria's menus/settings felt noticeably smoother and snappier (qualitative, not timed). The Windows build, GPU driver, decoder, Apollo version, artifact hash, and run durations were not recorded; this is not a broad compatibility or measured latency claim. Moonlight v6.2.0 now provides an official ARM64 portable release. The earlier comparison above used emulated x64; CI-built upstream artifacts remain internal reference builds.

The owner uses Nonary/Vibepollo (the Apollo-derived host service) for this project; Vibepollo is the primary PyroWave protocol target. The original preview baseline used Apollo. Sunshine is not a required qualification target. Apollo-specific capability handling, clipboard transfer, virtual-display controls, and server commands are deprioritized possible future integrations, not included release features.

## Current public release

[v0.4.0](https://github.com/Unitron07/Asteria-Windows/releases/tag/v0.4.0) updates Moonlight and common-c, adds typed bitrate entry and shortens native PyroWave retries at high frame rates.

Both packages use the same source revision. The internal Moonlight version is 6.2.0. PyroWave remains Experimental and requires explicit selection. [Earlier releases](https://github.com/Unitron07/Asteria-Windows/releases) remain available.

## Roadmap

Asteria stays on Moonlight PC through v1.0. The current release is **v0.4.0**
with native Vulkan presentation for Experimental PyroWave.

| Release | Focus |
| --- | --- |
| **v0.4.0** | Published for x64 and native ARM64. Matched PyroWave and AV1 measurements remain open. |
| **v0.5.0** | Test Amaterasu pairing, streaming and PyroWave negotiation while preserving Vibepollo compatibility. |
| **v1.0.0** | Polish the existing interface, improve diagnostics and qualify stability, performance and release packages on both architectures. |
| **v2.0** | Evaluate Tsuki as the new upstream, redesign the interface on the chosen foundation, add advanced profiles and integrate Amaterasu MultiSeat. |
| **v3.0** | Develop remote PCVR with host and client support. |

See the [release plan](docs/PORTING_PLAN.md#scope-and-dependency-order) and
[current checklist](docs/NEXT_STEP.md#planned-order). PyroWave remains
Experimental pending a separate decision.

### Planned Asteria VR

Asteria VR is a PC-to-PC remote PCVR feature: the host PC runs SteamVR and renders the game, while the VR headset is physically connected to a Windows client PC. This requires host support for SteamVR/OpenXR, virtual HMD integration, pose ingestion, stereo capture and session timing/lifecycle. The client handles the local headset/runtime, tracking/input transport, stereo decoding, presentation and timing/reprojection. The design is headset-agnostic; a PSVR2 with its PC adapter may eventually be one locally attached configuration, alongside other PCVR headsets.

This is separate from the PSVR2 wireless-adapter project, which uses a phone and wearable bridge. Asteria VR does not use that bridge. It also does not depend on the optional M1B PyroWave codec experiment, although later codec or transport work may be reusable. See [the VR phase in the porting plan](docs/PORTING_PLAN.md) for staged implementation and qualification.

Asteria retains Moonlight's Qt/QML UI, SDL input/session stack, hardware decoding paths, build structure, and upstream history. New behavior is added at narrow integration boundaries so upstream security and correctness fixes remain practical to merge.

See the detailed [porting plan](docs/PORTING_PLAN.md), [architecture](docs/ARCHITECTURE.md), [feature audit](docs/FEATURE_AUDIT.md), and [Windows build guide](docs/BUILD_WINDOWS.md).

## Upstream maintenance

Moonlight history is preserved. The explicit baseline is v6.2.0; weekly automation watches upstream `master`, proposes clean merges as PRs and reports conflicts for human integration. Upstream changes are never auto-merged. See [maintainer instructions](docs/UPSTREAM_SYNC.md). v0.4.0 is the current release.

## Naming and provenance

**Asteria** is the application/product name; **Asteria-Windows** is this repository.

The source remains a derivative of Moonlight PC and retains upstream history, licenses, source notices, submodules, and attribution. `docs/MOONLIGHT_README.md` preserves the upstream README. References to Artemis in the audit and roadmap refer to the separate Android project used as a behavioral reference; Asteria is an independent Windows client.

## Licensing and maintenance

The reviewed Moonlight and Artemis sources include GPLv3 licensing. Preserve all applicable notices and corresponding-source obligations when publishing builds. Keep Asteria changes small and isolated so upstream Moonlight security and correctness fixes can be integrated regularly.
