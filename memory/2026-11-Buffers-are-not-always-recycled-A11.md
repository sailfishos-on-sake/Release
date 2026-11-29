# Buffers are not always recycled (droidmedia PR #111) — why sake (A11) needs it

Date: 2026-11-28
Device: sake (Asus Zenfone 8, lahaina / sm8350), LineageOS 18.1 = **Android 11 (API 30)**
(Lineage 18.1 — vendor QC2 notes in `libqcodec2*` say API 0x1e = 30; nagara says 0x20 = 32)

## Symptom

Video playback in the SailfishOS browser (gecko-camera droid plugin → droidmedia → CCodec/QC2)
leaks buffers: every decoded frame arrives in droidmedia as a *new* GraphicBuffer, and
`onBuffersReleased` never comes. With droidmedia before the squash (5952304, "Squashed commit of
the ccodec stuff" = PR #111 "Buffers are not always recycled") the slot's previous
DroidMediaBuffer was simply overwritten → fds/handles leak until fd exhaustion / OOM.

Other devices (e.g. nagara, A12L / API 32) only needed PR #138 (maxAcquiredFrames larger, for
B-frames). Sake also needs PR #111.

## Root cause chain

1. **gecko-camera** (`hybris/mw/gecko-camera/plugins/droid/droid-codec.cpp:558`,
   `DroidVideoDecoder::init`) sets `color_format = OMX_COLOR_FormatYUV420Flexible` **and** gives
   droidmedia a Surface (the droidmedia BufferQueue).
2. **droidmedia** `AsyncCodecSource.cpp:146` forwards that as `"color-format"`.
3. **CCodec** (frameworks/av): explicit color-format + Surface is passed through;
   `YUV420Flexible` maps to `raw.pixel-format` = 35 (HAL_PIXEL_FORMAT_YCbCr_420_888).
4. **Sake's QTI QC2 (lahaina, API 30)** maps 35 → YUV420P, which the V4L2 (venus) decoder can't
   output natively. It therefore decodes into VENUS_NV12_UBWC and runs a **C2D converter** into
   its own allocated blocks — blocks that do **not** come from the output BufferQueue.
   - Newer QC2 (nagara, API 32) resolves the same request to 0x7FA30C04 (linear VENUS NV12,
     `QOMX_COLOR_FormatYUV420PackedSemiPlanar32m`), and decodes straight into BufferQueue
     buffers → normal recycling, no problem.
5. **OutputBufferQueue::outputBuffer**
   (`frameworks/av/media/codec2/hidl/1.0/utils/OutputBufferQueue.cpp:260-284`): a block that
   isn't from the BufferQueue is **attached** (`attachBuffer`) into the IGBP for every frame.
6. **BufferQueue semantics**: `attachBuffer` (like dequeue-with-reallocation) resets
   `mAcquireCalled`, so the next `acquireBuffer` on the consumer side carries a **new
   `mGraphicBuffer`** in an already-used slot. `onBuffersReleased` is only fired from
   `setMaxDequeuedBufferCount`, `setAsyncMode`, `detachBuffer`, `detachNextBuffer`, `disconnect`
   — none of which happen during playback.
   (`ConsumerBase::acquireBufferLocked` would free the old slot buffer here; droidmedia's own
   consumer in `private.cpp` did not.)
7. **droidmedia `_DroidMediaBufferQueue::frameAvailable`** (pre-squash) did
   `slot = item; slot.droidBuffer = new DroidMediaBuffer(...)`, dropping the old DroidMediaBuffer
   while the client (gecko-camera `DroidGraphicBufferPool`, which only clears on
   `buffers_released`) still holds it → leak. gecko-camera's pool keeps growing.

## How to tell from logcat which situation you're in

Grep: `logcat | grep -E 'QC2ImageConverter|not a supported pixel|Output Format at frame|_color-format|raw.pixel-format|Mem-usage'`

### Sake situation (QC2 converts with C2D, blocks attached per frame → needs PR #111)

From `/mnt/datas/sake/debugging/playback/logcat-sake-playback.txt`:

```
D CCodecConfig: no c2 equivalents for color-format
D CCodecConfig:   c2::u32 raw.pixel-format.value = 35
E QC2V4l2Codec: [avcD_14]  YUV420P is not a supported pixel format!
I QC2ImageConverter: Constructing QC2C2D engine for image conversion
I QC2ImageConverter: created QC2ImageConverter: [1280x544, VENUS_NV12_UBWC] -- {do flip 0, then rotate 0} --> [1280x544, YUV420P]
D CCodecBuffers:   int32_t android._color-format = 2135033992
D CCodecBuffers:   int32_t color-format = 2135033992
```

- `QC2ImageConverter` / `QC2C2D engine` = the decoder output goes through a C2D copy into
  buffers that aren't from the BufferQueue. This is the key signal.
- `android._color-format = 2135033992` = 0x7F420888 = `YUV420Flexible`: nothing better was
  negotiated.
- The 2D output pool (`2D-<pool id>`) keeps growing during playback (22 → 65 bufs in 5 s):
  ```
  I QC2Comp : Mem-usage:  [In-1D - 5 bufs 33.750 MB] [1D-0 - 12 bufs 0.188 MB] [2D-18 - 22 bufs 24.406 MB]
  I QC2Comp : Mem-usage:  [In-1D - 5 bufs 33.750 MB] [1D-0 - 12 bufs 0.188 MB] [2D-18 - 65 bufs 72.109 MB]
  ```
- With PR #111 in, droidmedia should also log
  `Releasing only resources, keeping memory <ptr>` for each reused slot (from the code; this
  particular log was captured without it, so the line isn't in it).

### Nagara situation (QC2 decodes straight into BufferQueue buffers → PR #138 is enough)

From `/mnt/datas/nagara/hadk/logs/logcat-gecko-camera-oom.txt`:

```
I QC2PipelineCodec: Resolve conflict d2001802 [raw.pixel-format]
I QC2Comp : Output Format at frame 0: VENUS_NV12 960x1280
D CCodecBuffers:   int32_t android._color-format = 2141391876
D CCodecBuffers:   int32_t color-format = 2135033992
```

- No `QC2ImageConverter` line, and output is `VENUS_NV12` (linear), not `YUV420P`.
- `android._color-format = 2141391876` = **0x7FA30C04** (`QOMX_COLOR_FormatYUV420PackedSemiPlanar32m`):
  the vendor resolved the format to linear NV12 itself, while the requested `color-format` is
  still 0x7F420888 (Flexible).
- The 2D output pool stays flat (~20 bufs per decoder, same count 5 s later):
  ```
  I QC2Comp : [vp9D_25] Mem-usage:  [In-1D: 5 bufs 79.102 MB] [1D-47: 4 bufs 0.062 MB] [2D-49: 20 bufs 88.594 MB] [1D-47: 15 bufs 0.234 MB] | Total: 167.992 MB
  ```

Rule of thumb: **`QC2ImageConverter` present / `_color-format = 2135033992` → sake situation;
`Output Format ... VENUS_NV12` and `_color-format = 2141391876` → nagara situation.**
After the proper fix, sake should log the nagara pattern.

## What PR #111 (squash 5952304) does

- `private.cpp` `frameAvailable`: if the slot already has a `droidBuffer`, release its resources
  (`m_buffer.clear()`, `releaseBufferResources`) and park it in `m_unslotted` so the client's raw
  pointer stays valid.
- `releaseBufferResources` / `droid_media_buffer_destroy` (`droidmediabuffer.cpp`): skip the
  `decStrong` for unslotted buffers (already released).
- `buffersReleased`: call the client callback first, then clear slots and `m_unslotted`.

This is a workaround on the consumer side; it makes droidmedia behave like ConsumerBase (by analogy - both free the old slot entry when a new buffer arrives. ConsumerBase::freeBufferLocked only drops a strong pointer. droidmedia also has to keep the DroidMediaBuffer object alive in m_unslotted, because gecko-camera still holds a raw pointer to it until buffers_released.)

## Proper fix (to be confirmed on device)

Make sake's QC2 decode straight into BufferQueue buffers, like nagara:

- **gecko-camera** `droid-codec.cpp:558`: request
  `c.QOMX_COLOR_FormatYUV420PackedSemiPlanar32m` (0x7FA30C04, exposed by droidmedia
  `droidmediaconstants.h:79` / `.cpp:95`) instead of `OMX_COLOR_FormatYUV420Flexible`, e.g.
  behind an env var `GECKO_CAMERA_DROID_QCOM_LINEAR_NV12`.
- **frameworks/av** `Codec2Mapper.cpp:954-971, 986-988`: on A11 unknown color formats hit
  `default: return false` and `CCodecConfig.cpp:598-608` drops the value. Needs the
  **passthrough** from AOSP change **1585095** ("codec2: add P010 support",
  Change-Id Ibd0da668c510665a8838f0d7e6abd264814d6526):
  `repopick -g https://android-review.googlesource.com -P frameworks/av -f 1585095`
  (this tree's repopick.py:429-432 needs an `elif 'http'` branch, else KeyError on 'ssh'), or
  `git fetch https://android.googlesource.com/platform/frameworks/av refs/changes/95/1585095/3 && git cherry-pick FETCH_HEAD`.
  Expected conflict only in `media/codec2/sfplugin/Codec2Buffer.cpp` → take `--ours`.
  Rebuild `libsfplugin_ccodec_utils` (+ `libcodec2_vndk` for the gralloc P010 part).

Status: analysis done; fix **not yet applied / not confirmed** on device.

## Evidence

- `/mnt/datas/sake/debugging/playback/logcat-sake-playback.txt` (sake, C2D conversion path)
- `/mnt/datas/nagara/hadk/logs/logcat-gecko-camera-oom.txt` (nagara)
- gecko-camera media-buffer mode for testing: `GECKO_CAMERA_DROID_FORCE_MEDIA_BUFFER`
