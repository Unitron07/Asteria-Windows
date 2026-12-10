# common-c ff76040 compatibility review

This bump moves common-c from `94c65fd364d17b223f00a8763c9a5d94a66cb8dd` to
`ff760406382ab819c1d371e954ac6a3de4f9984a`, the version Moonlight `3311ef3b`
pins. It replaces Dependabot #84 and goes with the upstream sync for #82.

## Reviewed upstream range

`94c65fd` → `ff76040` contains three commits:

| Commit | Change | Effect on this integration |
| --- | --- | --- |
| `b4ee1ce` | MPEG-2 and H.263+ negotiation (#175). Codec selection moves to `chooseVideoFormat()` in the new `VideoFormats.c`; `getVideoBitStreamFormat()` sends 3/4 for MPEG-2/H.263+. | Takes values PyroWave already uses; see below. The P1a hunks in `RtspConnection.c`, `SdpGenerator.c` and `VideoDepacketizer.c` were rewritten for the new structure. |
| `b618ef2` | C23 const-correctness fixes. | No internal signature that the test stubs replace changed. |
| `ff76040` | enet submodule update. | None for PyroWave. |

## The PyroWave value collision

`b4ee1ce` assigns values that Vibepollo and Asteria already used for PyroWave:

| Value | Upstream meaning | PyroWave meaning |
| --- | --- | --- |
| SCM `0x00800000` | `SCM_MPEG2` | `SCM_PYROWAVE` (Vibepollo wire value) |
| SCM `0x02000000` | `SCM_H263P` | `SCM_PYROWAVE_HDR10` (reserved) |
| `bitStreamFormat` 3 | MPEG-2 | PyroWave (Vibepollo wire value) |
| `VIDEO_FORMAT` `0x010000` | `VIDEO_FORMAT_MPEG2` | previous Asteria client-local value |

New values are proposed upstream in moonlight-common-c#179 (Nonary/Vibepollo#790).
Vibepollo keeps its current values for now (Nonary/Vibepollo#791 was closed), so
Asteria must keep sending them. The patch therefore:

- **Moves the client-local value** `VIDEO_FORMAT_PYROWAVE` to `0x01000000` and
  `VIDEO_FORMAT_MASK_PYROWAVE` to `0x0F000000`, matching #179. These never leave the
  client, so the move is safe and clears `VIDEO_FORMAT_MPEG2`/`H263P`.
- **Keeps the Vibepollo wire values**: `SCM_PYROWAVE = 0x00800000` and
  `bitStreamFormat=3`.
- **Tells PyroWave and MPEG-2 apart by DESCRIBE.** PyroWave is negotiated only when
  the client selected PyroWave alone and DESCRIBE carries exactly
  `a=rtpmap:99 PYROWAVE/90000` and one matching `a=x-ss-pyrowave.bitstream:186f0393`.
  An MPEG-2/H.263+ host never sends these, and Asteria never offers MPEG-2 or H.263+,
  so `bitStreamFormat=3` cannot be misread in either direction.

Known side effect: Session's SCM mapping treats `0x00800000` as PyroWave, so an
upstream Sunshine host with MPEG-2 enabled appears PyroWave-capable before launch.
Selecting PyroWave against such a host fails at DESCRIBE with
"DESCRIBE lacks a=rtpmap:99 PYROWAVE/90000". Standard codecs are unaffected.

If #179 merges with different SCM values, a later bump will need to handle both the
upstream `SCM_PYROWAVE*` definitions and Vibepollo's current wire values.

## P1a patch on ff76040

| File | Change |
| --- | --- |
| `Limelight.h` | Client-local PyroWave format and error codes after the upstream format masks; Vibepollo SCM values after `SCM_H263P`, with a comment on the overlap. |
| `PyroWave.h` (new) | Unchanged `validatePyroWaveSdp()` policy. |
| `RtspConnection.c` | PyroWave validation runs before, and instead of, `chooseVideoFormat()` when the client selected PyroWave. |
| `SdpGenerator.c` | PyroWave sends `bitStreamFormat=3` before the upstream AV1/MPEG-2/H.263+ branch. |
| `VideoDepacketizer.c` | PyroWave joins `isBitstreamPassthroughFormat()`, which upstream uses only for the same picture-data assertion the old patch changed. |

Forward and reverse `git apply --check` pass against a clean `ff76040`.

## Pins and tests updated

- Gitlink, `pyrowave_patch.pri`, `apply-common-c-p1a.ps1`, `test-common-c-p1a.ps1`
  and the patch header move to `ff76040`.
- `tests/pyrowave/CMakeLists.txt`: the SDP-generator and RTSP-handshake suites also
  compile `VideoFormats.c`, which `SdpGenerator.c` and `RtspConnection.c` now call.
- `negotiation_tests.c`: new client-local values; the client mask must not overlap
  MPEG-2/H.263+; `SCM_PYROWAVE == SCM_MPEG2` is asserted as the documented overlap;
  an MPEG-2 host DESCRIBE with `SCM_MPEG2|SCM_H263P` is refused as PyroWave; and an
  MPEG-2 client format never enters PyroWave policy.

## Validation and limits

No local C/C++ toolchain: compilation and the CMake/CTest suites rely on CI. A live
check against Vibepollo should confirm PyroWave still negotiates with the unchanged
wire values. MPEG-2/H.263+ hosts were not tested live.
