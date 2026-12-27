# common-c b926036 compatibility review

This bump moves common-c from `ff760406382ab819c1d371e954ac6a3de4f9984a` to
`b9260364ceec3cdf41cd617aab11a7a0bdbdbc6c`, the version Moonlight `15b25fa0` pins.
It replaces Dependabot #94 and prepares the upstream sync for #90.

## Reviewed upstream changes that affect Asteria

| Commit | Change | Effect here |
| --- | --- | --- |
| `7a4d01a` | Reserves new PyroWave values (#179). | Names now collide with the P1a patch; see below. |
| `ec96ea0` | Logging callback leaves `CONNECTION_LISTENER_CALLBACKS`. | Moonlight `5ce44915` is picked: `main.cpp` calls `LiSetLoggingCallback()`. |
| `cd0f2f6` | Drops hosts older than 7.1.431. | GFE before 3.22 and Sunshine before 0.6.0 stop working. `SdpGenerator.c` and `RtspConnection.c` hunks were rewritten. |
| `632b66f` | FEC-recovered packets use the received size. | Fixes corrupted frames when a host sends smaller packets than requested. |
| `81cdfa0`..`b926036` | Pairing, client keypair and server identity APIs. | Not used yet. `Pairing.c` is not compiled until the #90 sync, which also brings its expat dependency. |

## Temporary Vibepollo values

Upstream's reservation and what Vibepollo sends (checked through 2.24.41) differ:

| | Reserved upstream | Sent by Vibepollo |
| --- | --- | --- |
| SDR 4:2:0 capability | `SCM_PYROWAVE` `0x08000000` | `0x00800000` |
| ANNOUNCE `bitStreamFormat` | 100 | 3 |

The patch leaves the upstream names alone and adds `SCM_VIBEPOLLO_PYROWAVE*`,
`SCM_MASK_VIBEPOLLO_PYROWAVE` and `VIBEPOLLO_PYROWAVE_BITSTREAM_FORMAT`. Session,
`PyroWave.h`, RTSP and ANNOUNCE use those, so the wire behavior is unchanged.

Session recognizes the reserved bits but does not treat them as PyroWave support:
accepting them also requires sending format 100. Remove the `VIBEPOLLO` names only
after Vibepollo sends the reserved values and older hosts no longer matter.

The overlap with `SCM_MPEG2`/`SCM_H263P` and the DESCRIBE check that resolves it are
unchanged; see [the ff76040 review](COMMON_C_FF76040.md).

## Validation and limits

Run locally with MSVC x64: the patch guards and the negotiation, RTSP parser, SDP
generator, RTSP handshake and input text suites. Negotiation tests also assert that
the reserved and Vibepollo bits stay distinct and that reserved bits alone are refused.
Full client builds rely on CI. A live Vibepollo session is still required.
