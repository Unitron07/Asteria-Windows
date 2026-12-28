# Asteria v0.4.0 — Windows streaming preview

This preview updates the Moonlight base, improves high-refresh PyroWave
retry scheduling and makes the statistics overlay clearer.

## Changes since v0.3.0

- Native Vulkan PyroWave retries a pending draw after a delay based on the
  negotiated frame rate (4–16 ms). At 120 FPS the delay falls from 16 to 8 ms.
  This changes scheduling only. Actual latency depends on the workload.
- The PyroWave overlay now reports **Presentation/pacing drops** as a percentage
  of decoded frames. This includes local drops such as replaced frames. The old
  label attributed every drop to network jitter. The network loss counter and
  both calculations are unchanged.
- Automatic PyroWave bitrate is capped at 800 Mbps. Enter a lower bitrate
  manually if the connection cannot sustain the default. A new hint helps
  diagnose streams that receive no video.
- Updated Moonlight PC through `15b25fa0`, common-c to `b926036`, Windows
  dependencies to v27 and the controller database. Pairing and host identity
  handling now use common-c. See [compatibility notes](COMMON_C_B926036.md).

## Installation and limits

Extract the unsigned Windows portable ZIP for your architecture into a fresh
folder and run `Asteria.exe`. Use ARM64 for Snapdragon PCs or x64 for Intel
and AMD PCs. Keep your previous installation available for comparison.

PyroWave remains **Experimental** and requires explicit selection and a
compatible host. Automatic uses standard codecs. This release retains Vibepollo
wire values. Hosts older than protocol 7.1.431 are no longer supported.
Amaterasu qualification and MultiSeat are outside this release.

Report the architecture, host version, codec, resolution, frame rate and
bitrate with any regression. The overlay's native decode time measures CPU
submission. It does not measure GPU execution or end-to-end latency.
