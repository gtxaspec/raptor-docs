# NN Pipeline — Design

Status: **decided 2026-12-11** (model trust §5, rai in raptor §8, retiring the
in-process NN detectors only once rai covers them all §2/§7). It settles how neural-network inference fits
raptor before the open pull requests that build it land: raptor-hal #31 (the
NN API), #32 (NV12 frames on a ring), #25 (onna), raptor #128 (rvd's frame
ring), #129 (rai), #117 (model keys), #141 (model lookup), and the build
switch. Background: raptor-hal #30 (one tensor API) and thingino-firmware
#2367 (an independent NN service). `28-ivs-detection.md` describes the
in-process detector this replaces.

## 1. Goals

- **Inference out of the video path.** A model crash, a slow NNA or a core
  pinning mistake must not stop the streams. rvd stays a video daemon.
- **One API for every engine.** Models load and run through
  `libraptor_hal_nn`; the engine is a build choice, not a code path in the
  daemons.
- **Open by default.** ojzdl (T31/T41 CPU) and onna (T41 NNA) need no vendor
  libraries; Uranus and libjzdl stay optional backends.
- **Detection first, not detection only.** The API takes tensors, so a
  classifier or an audio model needs no new interface.

## 2. Architecture

```
 rvd ── [motion] algorithm = ring ──> "nn" ring (NV12, RSS_CODEC_NV12, 2 slots,
         (sub stream, ≤ 1 frame per                published only while read)
          detect_interval_ms)                               │
                                                            v
                         rai ── libraptor_hal_nn ── engine (ojzdl | onna | uranus | jzdl)
                          │        resize → run → decode (YOLO, NMS)
                          v
                rai.sock: ivs-status, ivs-detections (rvd's JSON, 2 s hold)
                          │
          rod (boxes), recording triggers, the web UI, ONVIF events
```

- **rvd** publishes frames and runs no model (#128). Without a reader a
  frame costs nothing: rvd copies only while a reader holds the ring.
- **rai** (#129) owns the model: it reads the ring, runs the engine, decodes,
  and answers on its socket in the JSON rvd's detector answers today, so
  existing pollers switch by socket name only.
- **Motion stays in rvd.** `move` and `base_move` are the vendor IVS motion
  grid, not NN, and are unchanged by this design.
- **The in-process NN detectors** (rvd's `yolo` and `persondet`) stay until
  rai supports every one of them, with the same results, on every platform
  that has it today (`persondet` comes into rai as an engine of its own);
  only then do they go, with the `hal_jzdl_*` shim (§7). No platform loses a
  detector it has now.

## 3. Contracts

Two interfaces are public and versioned, because something other than rvd and
rai may use them (§8):

1. **The `nn` ring:** NV12 packed (stride = width), `RSS_CODEC_NV12` (4),
   stream id 1, `fps = 1000 / detect_interval_ms`. Any producer that writes
   this format can feed rai.
2. **`rai.sock`:** `ivs-status` and `ivs-detections`, with the fields
   documented in `28-ivs-detection.md`, plus `model`, `engine`, `runs` and
   inference times in `status`. A field is added, never renamed or removed.

## 4. Engines and the build

- **One switch, `NN_ENGINE=`** `ojzdl | onna | uranus | jzdl | none`
  (default `none`), replacing `OJZDL=1`, `ONNA=1`, `URANUS_INCLUDE` and
  `JZDL_INCLUDE` as selectors (header paths stay their own variables).
  One platform table in raptor-hal says which engines a platform takes; an
  engine it lacks stops the build with the valid list. raptor-hal exports the
  result (`nn.mk`) and raptor includes it: the engine-to-libraries mapping
  lives in one place. The old flags stay as aliases for one release, with a
  warning; old and new together are an error.
- **One model per process** where the engine requires it (onna). rai
  serializes runs; concurrency is the engine's to offer.
- **T41 core pinning.** The NNA instructions are reserved on core 1, and NN
  work next to the ISP firmware's MXU3 code can deadlock the chip, so onna
  pins `isp_fw_process` to core 0 and rai re-checks it on every ring reopen
  and every 5 s (a restarted rvd starts an unpinned one). This is a
  workaround in a daemon for a vendor-firmware hazard: it is kept, tested on
  hardware with an rvd restart loop, and named in the engine's docs, until a
  kernel-side fix makes it unnecessary.

## 5. Models

- **Where they live.** `[motion] model` names a path. A file name alone
  resolves to `/usr/share/models/<name>`. A card is searched (`/mnt/*/models`)
  **only when the config opts in** (`model_search = card`), never by default.
- **Trust.** Every engine parses the model binary as root, and the vendor
  engines' parsers are closed. A model on removable media is therefore
  untrusted input. A model found on a card loads only when the config also
  names its SHA-256 (`model_sha256`), or when the user has opted in
  explicitly (`model_search = card-any`), which logs a warning at every load.
- **Model keys.** A model's own `<model>.conf` (or `<model>.bin.conf`)
  supplies defaults for `num_classes`, thresholds, class names, anchors and
  `preprocess`; a value set in `raptor.conf` wins (#117). rvd's in-process
  detector and rai read it through one shared parser in raptor-common, not
  two copies.

## 6. Config

`[motion]` keeps the model keys (both detectors read them). `[rai]` holds
what is the daemon's own: `enabled`, the engine-independent run limits, and
the model search policy. `algorithm = ring` in `[motion]` is what makes rvd
publish; `[rai] enabled` without it logs that no frames will come.

## 7. Migration

1. raptor-hal #31 (API + ojzdl), then #32 and #25 (onna) on it.
2. raptor #128 (rvd's ring), #117 (model keys, the shared parser), then #129
   (rai).
3. The `NN_ENGINE` switch (follow-up, after #31 and #25).
4. #141's lookup, rewritten to §5's opt-in and hash rule.
5. thingino: the engine Kconfig (#2221) passes `NN_ENGINE`; `[rai]` replaces
   the in-process detector in the defaults per platform as rai is verified on
   it.
6. The in-process `yolo` and `persondet` detectors and the `hal_jzdl_*` shim
   are removed once rai covers both on every platform that has them today
   and no platform default uses them.

## 8. rai in raptor, or a streamer-neutral service

thingino-firmware #2367 proposes `nnvd`, an NN service outside any streamer,
consuming frames from raptor, timps or prudynt. rai (#129) is that service
inside raptor.

- **Recommended:** build rai in raptor now (it exists and runs on a T41),
  and keep §3's two contracts public and versioned. A streamer outside raptor
  can then feed the same `nn` ring format and read `rai.sock`; if thingino
  later wants the service outside raptor, rai moves with its contracts
  unchanged. **Decided (2026-12-11):** rai in raptor; to be agreed with the
  #2367 author before #129 lands.
- **Alternative:** stop rai and build `nnvd` in its own repository first.
  Cleaner ownership, but it rebuilds working code and delays detection for
  every streamer.

## 9. Not decided here

- An ONNX converter and model package format (raptor-hal #30's offline
  path). The camera never parses ONNX; until the converter exists, models
  are the engines' own formats.
- Audio models (mel spectrogram input from rad).
- Detections as new triggers (day/night, PTZ tracking) beyond the motion
  and recording uses that exist today.
