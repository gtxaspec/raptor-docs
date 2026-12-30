# Raptor Streaming System -- Architecture

System-level architecture of RSS: daemon decomposition, IPC primitives,
pipeline model, startup sequence, crash recovery, and resource budgets.

RSS replaces the monolithic prudynt with a set of single-purpose daemons
communicating through shared memory and Unix sockets. Each daemon can be
restarted independently, and the failure domain of any single component
is isolated from the rest of the pipeline.

---

## 1. Daemon Decomposition

### 1.1 Producer Daemons

These daemons own hardware resources and write encoded frames into SHM
ring buffers. Exactly one instance of each runs per camera.

#### RVD -- Video Daemon

- **Role**: Initialize the HAL, configure ISP/framesource/encoder
  pipeline, pull encoded frames from the encoder, and publish them to
  SHM ring buffers (one per stream channel).
- **HAL dependency**: RVD is the HAL owner. It calls `rss_hal_create()`,
  `init()`, and builds the full video pipeline:
  `sensor -> FS -> OSD -> Enc`.
- **Optional V4L2 backend** (`[system] video_backend = v4l2`, builds
  with `V4L2_OPENIMP=1`): a zero-copy V4L2 NV12 capture → DMA-BUF →
  OpenIMP H.264 path that publishes into the same main ring, leaving
  every downstream consumer unchanged. Opt-in and deliberately
  narrow: stream0 H.264 only, an explicit ctrl allow-list instead of
  the IMP surface, keyframes derived from the bitstream. The IMP HAL
  graph is never initialized in this mode. First tranche is
  scaffolding around branch dispatch; the follow-up moves it behind
  dedicated HAL operations advertised through `get_caps`. The bridge
  (raptor-hal `hal_v4l2.c`) uses weak OpenIMP symbols so a flag-on
  build still degrades to NOTSUP against a stock libimp image, and
  its struct mirrors are pinned to a named OpenIMP commit as the ABI
  contract.
- **Sensor auto-detect**: Reads sensor name, i2c_addr, resolution, and
  max FPS from `/proc/jz/sensor/` when not set in config. Default config
  ships with `[sensor]` section commented out — works on any device.
  On platforms where `/proc/jz/sensor` is unavailable (e.g. T41), RVD
  falls back to `[stream0]` width/height config values for sensor
  resolution. T41 also requires `default_boot`, `mclk`, and
  `video_interface` fields in the `[sensor]` config section.
- **Startup info**: Logs LIBIMP version, SYSUTILS version, and CPU info
  (e.g., "T31-AL") via HAL `rss_hal_get_imp_version()` etc.
- **Ring auto-sizing**: When `main_data_mb = 0` (default), RVD
  calculates ring data region size from encoder bitrate:
  `max_frame = bitrate / 8 / fps * 4`, clamped to [8KB..8MB] per slot,
  then `data = max_frame * slot_count`, clamped to [256KB..8MB].
  This avoids over-allocating on 32MB devices and under-allocating on
  high-bitrate streams. Manual override is still supported.
- **IVDC**: IVDC (ISP-VPU Direct Connect) feeds a main channel straight
  from the ISP to the encoder, replacing full frame buffers with line
  buffers and significantly reducing rmem. On T32/T33 the ISP driver
  decides: RVD reads tx-isp's `direct_mode` (the number of sensors whose
  main is direct) through `isp_get_direct_sensors` and sets each main's
  IVDC to match, warning when `ivdc` in the config disagrees, because
  libimp cannot run against the driver either way. Elsewhere `ivdc = true`
  in `[stream0]` is passed through as configured. An IVDC main uses the
  ISP OSD, keeps its snapshot channel in the IVDC group (created IVDC
  too, as in the vendor sample), and the sensor's other channels get a
  third frame buffer when `nr_vbs` is unset: they encode behind the IVDC
  main and return buffers late, which with two cost a T32 sub stream a
  third of its frames.
- **Stream0 resolution defaults**: When `[stream0]` width/height are
  omitted, RVD defaults to the sensor's native resolution rather than
  hardcoding 1920x1080. This prevents OOM on lower-resolution sensors
  (e.g. 720p JXH63P on T23DL).
- **Outputs**: Two video SHM rings (main, sub), two JPEG SHM rings
  (jpeg0, jpeg1 — one per video stream for snapshots). Snapshots are
  served directly from JPEG rings by RHD; no disk files are written.
- **JPEG channels**: Use encoder channels 4+ (SDK convention), registered
  into video encoder groups via buffer sharing. No separate framesource.
- **JPEG on-demand encoding** (`[jpeg] idle = true`, default): JPEG
  encoder channels are created at pipeline init but NOT started. The
  JPEG encoder thread checks `rss_ring_reader_count()` — when a
  consumer acquires the ring (MJPEG viewer, snapshot, ringdump), the
  thread calls `enc_start` and begins encoding. When all consumers
  release, it calls `enc_stop`. This eliminates VPU overhead when
  nobody is viewing JPEG, which on T20 halves H.264 FPS due to shared
  encoder groups forcing IDRs. A periodic reap (every 10s) detects
  crashed consumers via PID liveness checks and reconciles the count.
  Set `idle = false` to keep JPEG encoding always-on (legacy behavior).
- **IVS integration**: When `[motion] enabled = true` and a sub-stream
  is active, RVD creates an IVS group bound into the sub-stream pipeline
  chain (`FS(1) → IVS(0) → [OSD(1) →] ENC(1)`). The IVS group is
  created before the pipeline bind, and the algo interface/channel/start
  happen before FS enable (SDK requirement). A dedicated IVS poll thread
  stores motion results atomically for RMD to query via control socket.
- **Pipeline bind chain**: The pipeline stages (FS, IVS, OSD, ENC) are
  built as an array per stream and bound in a loop. Unbind walks the
  stored chain in reverse. Adding future pipeline stages is a single
  array insert — no combinatorial if/else.
- **Code structure**: RVD is split into 6 source files:
  - `rvd_main.c` — entry point, daemonization
  - `rvd_pipeline.c` — HAL pipeline setup/teardown, bind chain
  - `rvd_frame_loop.c` — encoder thread management
  - `rvd_ctrl.c` — control socket handler (encoder, ISP, IVS, config)
  - `rvd_osd.c` — OSD region lifecycle and bitmap updates
  - `rvd_ivs.c` — IVS group/channel/algo lifecycle, poll thread
- **Thread model**: RVD runs 6-7 threads:
  - **Main thread**: control socket via epoll, handles raptorctl commands.
  - **4 encoder threads** (128KB stacks): one per channel (main H264,
    sub H264, jpeg0, jpeg1). Each thread independently runs
    enc_poll -> enc_get_frame -> ring_publish_iov -> enc_release_frame. No locks between encoder
    threads — each owns its own ring with no shared mutable state.
  - **OSD update thread** (128KB stack): polls OSD SHM dirty flags and
    calls UpdateRgnAttrData. Runs in a dedicated thread because SDK OSD
    calls can interfere with the encoder if invoked on the same thread.
  - **IVS poll thread** (64KB stack, optional): runs when `[motion]`
    enabled. Calls `ivs_poll_result` → `ivs_get_result` → stores
    motion state atomically. RMD reads via `ivs-status` control command.
- **OSD init sequence**: Follows the vendor SDK spec exactly:
  CreateGroup -> CreateRgn(NULL) -> RegisterRgn -> SetRgnAttr(pData=NULL)
  -> SetGrpRgnAttr(show=0) -> OSD_Start -> System_Bind(FS->OSD->ENC) ->
  FS_Enable. Each region gets a unique layer (1-5). Regions are created
  eagerly with transparent placeholders before the encoder starts.
  Runtime updates use UpdateRgnAttrData with a heap-allocated local_buf
  (SDK DMA requires non-SHM memory). Privacy mode uses OSD_REG_COVER at
  layer 0, toggled via raptorctl.
- **Hot restart**: Individual streams can be torn down and rebuilt at
  runtime without restarting RVD. The pipeline is split into three layers:
  - **Layer 1** (init once): HAL, sensors, framesource channels, OSD pool.
  - **Layer 2** (restartable): encoder group/channel, OSD groups/regions,
    bind chain, SHM ring. `rvd_stream_init()` / `rvd_stream_deinit()`.
  - **Layer 3** (start/stop): FS enable/disable, encoder start/stop,
    encoder thread. `rvd_stream_start()` / `rvd_stream_stop()`.
  Hot restart enables runtime codec switch (H.264↔H.265), resolution
  change, and OSD pool resize (for font size). Consumers (RSD/RWD/RMR)
  detect ring reconnection and adapt automatically. RSD disconnects
  clients on codec change (RTSP can't renegotiate SDP mid-session).
- **IVS and hot restart**: The Ingenic SDK cannot recreate IVS channels
  after destruction without full system reinit. Hot restart uses
  `rvd_ivs_pause()` / `rvd_ivs_resume()` (StopRecvPic/StartRecvPic)
  to keep the channel alive across stream restarts. Full `rvd_ivs_stop()`
  (which destroys the channel) is only used during process shutdown.
- **Why separate**: The video pipeline is the critical path. Isolating
  it means audio glitches, OSD rendering delays, or RTSP client
  disconnects cannot stall frame production.

#### ROD -- OSD Overlay Daemon

- **Role**: Render OSD overlays into BGRA bitmaps and publish them to
  OSD SHM double-buffers. Manages a dynamic element registry with up
  to 16 named elements per daemon instance, defined via `[osd.*]`
  config sections or added at runtime via control socket commands.
- **Element types**:
  - **text**: Template-driven text with variable expansion. Rendered
    at 1Hz (tick mode) or on change. Template variables: `%time%`,
    `%uptime%`, `%hostname%`, `%ip%`, `%ip6%`, plus custom variables
    set via `set-var`.
  - **image**: Static BGRA file loaded at startup (e.g., logo).
  - **receipt**: Scrolling text block fed by control socket, FIFO, or
    UART. Lines accumulate in a circular buffer (up to 32 lines x
    80 chars) with optional semi-transparent background. Used for
    POS/serial data overlay.
  - **overlay**: Full-frame transparent overlay for detection bounding
    boxes (sub-stream only).
  - **privacy**: Auto-created hidden text element, shown when privacy
    mode is activated.
- **HAL dependency**: None. ROD does not touch the HAL. It renders
  bitmaps in userspace using libschrift for font rendering with a glyph
  cache (O(1) ASCII lookup). The font file is loaded once and shared
  across all font contexts.
- **Per-element styling**: Each element can override global font_size,
  color, stroke_color, and stroke_size. Font contexts use a refcounted
  pool (up to 8 per stream) that deduplicates same-size fonts.
- **Per-stream scaling**: Font sizes auto-scale for sub-streams
  (proportional to resolution ratio) with a minimum of 12px.
- **Dynamic element management**: Elements can be added, removed, and
  modified at runtime via `add-element`, `remove-element`,
  `set-element`, `show-element`, `hide-element` commands. RVD discovers
  new elements via `/dev/shm` scanning on a 5-second cycle.
- **Element positioning**: Named positions (`top_left`, `top_center`,
  `top_right`, `bottom_left`, `bottom_center`, `bottom_right`,
  `left_center`, `right_center`, `center`) or absolute `x,y`
  coordinates. Positions are pushed to RVD at startup and on
  `add-element` via the `osd-position` IPC command.
- **Config format**: `[osd.*]` sections in raptor.conf define elements.
  Global settings (font, colors, stroke) in `[osd]`. Example:
  ```ini
  [osd.timestamp]
  type = text
  template = %time%
  position = top_left
  align = left
  ```
- **Receipt input**: FIFO (`source = fifo`, `device = /tmp/receipt`)
  or UART (`source = uart`, `device = /dev/ttyS1`). Input fd is
  registered with ROD's epoll loop. FIFO auto-reopens when writer
  closes. Line accumulator handles partial reads with configurable
  max line length and timeout-based EOL.
- **OSD pool sizing**: ROD calculates total pool from all element SHM
  dimensions and sends `pool_kb` to RVD via `osd-restart` when font
  sizes change. RVD also scans `[osd.*]` config sections at startup
  to pre-calculate the pool (SDK cannot resize after init).
- **Outputs**: OSD SHM double-buffer (one per element per stream).
  Sets dirty flag after each update; RVD's OSD thread polls dirty
  flags at 10Hz.
- **RVD coordination**: ROD communicates with RVD via control socket
  for operations that require HAL access (show/hide, positioning,
  OSD restart). RVD reads element positions from `[osd.*]` config
  sections as fallback when ROD hasn't pushed positions yet.
- **Render loop**: 1Hz cycle for text/receipt elements, 500ms for
  detection overlay. Updates SHM double-buffers.
- **Heartbeat**: ROD sends a 1Hz `rss_osd_heartbeat()` (dirty flag
  only, no buffer swap) on one region per stream, so RVD can detect
  liveness even when all OSD elements are static.
- **Input sanitization**: Control characters (< 0x20) and non-ASCII
  bytes (> 0x7E) are stripped from user-supplied text. The font
  renderer only caches ASCII 0x20-0x7E glyphs.
- **Why separate**: Font rendering is CPU-intensive relative to the
  frame path. Isolating it lets ROD run at a lower priority without
  risking frame drops. ROD can be killed and restarted -- RVD detects
  the restart via SHM inode change (clean exit) or dirty-flag timeout
  (crash/kill -9), clears the OSD to transparent, unlinks orphaned SHM,
  and reopens when ROD comes back.

#### RAD -- Audio Daemon

- **Role**: Initialize audio input and output through the HAL, read PCM
  frames, encode (PCMU, PCMA, L16, AAC, or Opus), publish to audio SHM
  ring, and play back received audio through the speaker.
- **Audio input**: Supports both analog mic (AMIC, `input=amic`,
  default) and digital mic array (DMIC, `input=dmic`). The HAL
  dispatches internally via `rss_audio_config_t.input_type` -- RAD
  uses the same `audio_init()`/`audio_read_frame()` ops for both.
  DMIC is available on T30/T31/T32/T33/T40/T41. DMIC config: `dmic_count`
  (1/2/4 mics), `dmic_aec_id` (which mic for AEC). DMIC frames are
  preallocated in the HAL context (zero per-frame allocation).
- **HAL dependency**: Calls `audio_init()`, `audio_read_frame()`,
  `audio_release_frame()` for input. Calls `ao_init()`, `ao_send_frame()`
  for output. Optionally enables NS/HPF/AGC/AEC audio effects via HAL.
  All SDK access goes through the HAL vtable.
- **Codecs**: PCMU/PCMA (G.711), L16 (uncompressed PCM), AAC-LC (via
  faac 3.0 with PNS and TNS on, compile with `AAC=1`; the decoders use the
  libfaad3 that ships with it), Opus (via libopus, compile with `OPUS=1`).
- **Audio effects**: Noise suppression, high-pass filter, AGC, and AEC
  via `libaudioProcess.so`. Compile-time flag `AUDIO_EFFECTS=1`. Runtime
  toggle via `raptorctl rad set-ns/set-hpf/set-agc/set-aec`.
- **Acoustic echo cancellation (AEC)**: When `aec_enabled=true` and
  `ao_enabled=true`, RAD enables the SDK's WebRTC-based AEC engine.
  AEC links the AI (mic) device to the AO (speaker) device and
  subtracts the speaker output from the mic input in real-time.
  Subsequent `audio_read_frame()` calls return echo-cancelled PCM
  transparently -- no changes to the capture loop. Tuning is via
  `/etc/webrtc_profile.ini` (configurable path via `aec_profile_path`);
  `delay_ms` is the critical parameter (acoustic delay between speaker
  output and mic recapture). AEC internally includes NS/AGC/HPF.
  Available on all T-series SoCs; profile path API on T23+.
- **Audio output**: When `ao_enabled=true`, RAD initializes the AO device
  and spawns an AO playback thread. The thread reads PCM16 from a
  "speaker" SHM ring (created by `rac play` or RSD backchannel) and
  calls `ao_send_frame()`. Auto-reconnects when the speaker ring is
  recreated by a new client.
- **Timestamps**: Ring timestamps use `rss_timestamp_us()` (`CLOCK_MONOTONIC`)
  as the synthetic base, incremented by `samples * 1000000 / sample_rate`
  per frame. SDK audio timestamps (`IMPAudioFrame.timeStamp`) are ignored
  on all platforms — they use a different clock domain from the encoder on
  some SoCs (T31), causing A-V sync overflow when cross-referenced.
  The synthetic clock (`rad_clock.c`, unit-pinned) is slewed toward
  `CLOCK_MONOTONIC` each chunk with a proportional law: the clock
  error is filtered through an EWMA (1/16) and a correction of
  filtered-error/16, clamped to 1 ms per chunk, is applied every
  chunk. The old deadband-and-nudge law let drift wander to the band
  edge and walked it back in steps -- a slow sawtooth that every
  consumer and every RTCP sender report faithfully reproduced.
  Hard resyncs keep asymmetric thresholds (150 ms behind, 1 s ahead
  to tolerate post-stall drain bursts) and are gated to live-paced
  reads so buffered chunks served after a stall cannot misfire them.
  Without the slew, ADC crystal error and invisible SDK-side sample
  loss accumulate as unbounded A/V drift in every consumer. Resync
  bursts are summarised per episode (`rad_resync.c`): the first is
  logged in full, the rest counted, with a cumulative report at
  quiet-close and once a minute while an episode runs, so a
  sustained loss cannot evict the syslog ring.
- **Outputs**: Audio SHM ring (input/encoding path).
- **Inputs**: Speaker SHM ring (output/playback path).
- **Thread model**: Main thread (AI read loop + control socket), AO
  playback thread (speaker ring consumer).
- **Runtime codec switch**: `raptorctl rad set-codec <pcmu|pcma|l16|aac|opus>`
  tears down the audio pipeline (codec, ring, HAL audio), reinitializes
  with the new codec and sample rate (G.711 forces 8kHz), re-applies
  audio effects, and resumes. Old codec state is saved for rollback
  on failure. Config persisted only after success. Consumers detect
  ring reconnection and re-read codec from ring header.
- **Why separate**: Audio runs on a fixed-period schedule (typically
  20ms frame intervals). Isolating it from video prevents encoder
  stalls from causing audio discontinuities and vice versa. RAD can
  also be disabled entirely on cameras without microphones.

### 1.2 Consumer Daemons

These daemons read from SHM ring buffers and deliver frames to external
sinks. Multiple consumers can attach to the same ring simultaneously.

#### RSD -- RTSP Server

- **Role**: RTSP/RTP server. Reads video and audio SHM rings, packetizes
  into RTP, serves to clients via RTSP. Receives backchannel audio from
  clients for two-way audio.
- **Inputs**: Main video ring, sub video ring, audio ring.
- **Outputs**: Speaker SHM ring (backchannel audio → RAD AO thread).
- **Dependencies**: librss_ipc (SHM ring consumer API), compy (RTSP
  protocol library). Epoll-based event loop. No HAL dependency.
- **Protocol**: Standard RTSP 1.0 (DESCRIBE/SETUP/PLAY/TEARDOWN). TCP
  interleaved and UDP transport. Audio track included when RAD is running.
  A DESCRIBE that arrives before the reader has the stream's parameter
  sets (just after rvd or rsd restarts) is parked, not answered: the
  reader asks the encoder for an IDR and the request is retried on the
  event loop's 5 ms ticks until the sets are cached or 2 s pass, then
  the SDP goes out with whatever is cached. The wait never blocks the
  loop, so other clients, accepts and the control socket keep being
  served, and it starts only after authentication.
- **Endpoints**: Default mount points: `/stream0` or `/main` (main stream),
  `/stream1` or `/sub` (sub stream), `/` (root, maps to main). Custom
  exclusive endpoints configurable via `endpoint_main` and `endpoint_sub`
  in `[rtsp]` config — when set, only the custom paths are accepted and
  all defaults are disabled. Unknown endpoints return 404 Not Found.
  The stream is resolved from the URI of every DESCRIBE, SETUP and PLAY
  (SETUP and PLAY drop the last path component, the track control such
  as `trackID=0`), so a client cannot skip DESCRIBE to reach a default
  path behind an alias, and a SETUP naming a different stream than the
  session's earlier one is refused with 404.
- **Audio codecs over RTSP**: All RAD codecs are supported. SDP and RTP
  packetization are codec-aware: PCMU/PCMA use static payload types,
  AAC uses RFC 3640 (mpeg4-generic with AU header section), Opus uses
  RFC 7587 (48kHz RTP clock), L16 uses dynamic payload type with rtpmap.
- **SEI timecode** (`[rtsp] sei_timecode`, default on): every H.264/
  H.265 frame is sent with a MISB ST 0604 Precision Time Stamp SEI
  carrying the frame's capture UTC (from the ring's v4 clock mapping).
  Built once per frame in the reader thread and spliced into each
  client's sendq copy before the first VCL NAL — refmode-safe, and the
  timecode survives client-side copy recording (ffmpeg/NVRs). Skipped
  for JPEG streams and rings without a UTC mapping.
- **Backchannel**: when the client's DESCRIBE carries the ONVIF
  Profile T `Require` tag (and `[rtsp] backchannel = true`), the SDP
  advertises one `sendonly` audio section (`a=control:backchannel`)
  offering PCMU (0), PCMA (8), opus (112, RFC 7587), AAC (113,
  RFC 3640 AAC-hbr at the ring rate, mono) and L16/16000 (114). RTSP
  has no SDP answer, so the client picks a codec by sending it and
  `rsd_backchannel.c` dispatches on the RTP payload type — mid-stream
  switches included. Everything decodes to PCM16 mono 16 kHz in the
  speaker SHM ring (G.711 sample-doubled, opus via libopus at the ring
  rate, AAC via libfaad3 in raw-block mode pinned to the
  advertised `config`, with fragmented-AU reassembly); payload types
  outside the offer are counted and dropped, never published raw. RAD's
  AO thread plays the ring through the hardware speaker. Works over TCP
  interleaved framing and over UDP, where the track owns its own socket
  pair and both fds are receive paths. RSD also sends RTCP receiver
  reports (RR + SDES, RFC 3550 §6.4.2) about the client's audio on the
  SR cadence — loss and extended-sequence fields are exact; jitter is
  computed at the 8 kHz baseline clock, and LSR/DLSR echo the client's
  own sender reports. At TEARDOWN the reporting side leaves properly:
  a final RR+SDES+BYE compound goes out ahead of the 200, the same
  discipline the sending tracks follow (owed only if an RR ever made
  this side a visible participant). `[rtsp] backchannel_codecs`
  restricts the offer (clamped to the build, read per session so
  `raptorctl rsd set-backchannel-codecs` needs no restart); which
  codec a client picked shows in `raptorctl rsd clients` alongside
  its dropped-payload counter, and `status` names the effective
  offer.
- **Client listing**: `raptorctl rsd clients` shows connected clients
  with IP, port, stream index, transport, and video/audio/backchannel state.
- **Authentication**: Digest auth (RFC 7616, MD5, qop=auth) via compy, credentials from
  `[rtsp]` config section. Empty = no auth.
- **RTSPS**: TLS-encrypted RTSP via mbedTLS (compile with `TLS=1`).
  Enabled when `tls = true` in `[rtsp]` config. Default port changes
  from 554 to 322 (IANA RTSPS). Cert/key default to the system
  uhttpd paths (`/etc/ssl/certs/uhttpd.crt`, `/etc/ssl/private/uhttpd.key`)
  so `tls = true` alone is sufficient when certs exist.
  Single-socket design — either plain RTSP or RTSPS, not both.
  All TLS code gated behind `#ifdef COMPY_HAS_TLS`. If `tls = true`
  but the cert/key cannot be loaded, RSD logs why and refuses to start
  (nothing listens): a camera set up for RTSPS never serves plaintext
  in its place.
  TLS handshakes run on threads of their own (at most
  `RSD_MAX_HANDSHAKES` = 8; when all are busy the oldest is cut), each
  bounded as a whole by `RSD_TLS_HANDSHAKE_SEC` = 5. The event loop reads
  an RTSPS client only when the whole next TLS record is queued on the
  socket, so half a record cannot park it; a record left incomplete for
  `RSD_TLS_RECORD_SEC` = 5 drops the client with a warning.
- **Connection hardening**:
  - Idle timeout (`RSD_IDLE_TIMEOUT_SEC = 60`): clients that have not
    completed RTSP setup and are not actively streaming are disconnected
    after 60 seconds of inactivity. Prevents slowloris-style DoS.
  - Buffer overflow protection: recv buffer is 4KB; connections that fill
    it without completing a request are disconnected (not reset).
  - Max clients (`RSD_MAX_CLIENTS = 8`): enforced under mutex lock to
    prevent race conditions on concurrent accepts.
  - Pre-auth allowance (`[rtsp] preauth_timeout`, default 10 s): a
    connection that has not had one request accepted (credentials
    included, when configured) is closed after that. When a client finds
    every slot taken, the oldest such connection makes way for it, with
    a warning. Silent connections therefore cannot hold the slots.
  - The event loop never waits on a client: it takes a connection's
    write lock only with a trylock, so a TCP player that stops reading
    stalls nobody else. Every write to a client has a deadline of
    `[rtsp] send_timeout` seconds (default 10); a write that fails or
    times out shuts the connection down, with a warning.
  - Requests are parsed from the receive buffer, all of those that
    arrived together, including after interleaved frames; an
    unparseable request is answered 400 and the connection closed.
  - A SETUP is validated before anything is torn down, so a refused one
    leaves the session's existing transports intact.
  - RTP-Info URLs never carry the `user:password@` of the request URI.
  - Ring header validation: division-by-zero guard on `slot_count` before
    computing frame buffer sizes.
- **Early exit**: When `enabled = false` in `[rtsp]` config, RSD logs
  "RTSP disabled in config" and exits cleanly without opening any
  sockets or rings. All consumer daemons follow this pattern.
- **Network**: Dual-stack IPv6 (AF_INET6 with IPV6_V6ONLY=0), port 554.
  Per-client RTP timestamp offsets ensure each client sees timestamps
  starting from zero on connect (set on first keyframe delivery).
  Per-client monotonic guard prevents backward PTS from offset resets.
- **Timing**: Video RTP timestamps use IMP encoder hardware timestamps
  (0.18ms jitter on T31). Audio RTP uses synthetic cadence anchored to
  CLOCK_MONOTONIC (exact frame_samples per frame — 1024 for AAC, 960
  for Opus, length/2 for L16, length for G.711). RTCP SR NTP also uses
  CLOCK_MONOTONIC. See §Timing Architecture below.
- **Write serialization**: A per-client `write_lock` mutex serializes
  RTP data (send thread) and RTSP responses (epoll thread) on TCP
  interleaved connections. Without this, RTSP keepalive responses can
  interleave bytes with RTP packets, corrupting the TCP stream.
- **Send architecture (video)**: Per-client send threads decouple the
  ring reader from network I/O. With refmode, the sendq holds zero-copy
  pointers into encoder DMA memory — no malloc, no memcpy. The send
  thread validates `buf_gen` before each send to detect encoder buffer
  recycling. Without refmode (embedded mode), the sendq holds malloc'd
  copies (copy-on-push). Each client's send thread independently drains
  its queue through blocking TLS/TCP writes. The queue is sized to
  absorb routine client-side stalls (32 mixed entries, roughly 445 ms
  at 25 fps with AAC): when video still overflows it, queued video is
  discarded and held to the next keyframe while independently
  decodable audio is retained, so video recovery does not punch an
  avoidable hole in the sound.
- **One write per NAL unit (TCP)**: on interleaved TCP and RTSPS
  connections the RTP packets of one NAL unit are gathered, up to 16 KB,
  and written at once, so the network stack (and TLS) runs once per
  NAL unit instead of once per packet. A failed write ends that frame
  for that client. Each TCP client that plays video holds a 16 KB
  buffer, allocated on first use; UDP clients never allocate it.
- **Send architecture (audio)**: Audio rides the sendq with priority
  draining — queued audio entries are drained between video NAL sends
  (every ~10 packets during large frames) and by the send thread, so
  IDR bursts cannot starve audio delivery. Each audio entry carries
  its ring capture instant through the queue; the send path hands the
  (wire timestamp, capture instant) pair to compy as the media-clock
  reference for sender reports. The audio wire timestamp itself
  advances by exact frame samples and is steered toward capture
  reality with the same filtered proportional law as the rad clock
  (EWMA/16, correction clamped to 1 ms per frame) — the deadband it
  replaced was the g711 sender-report sawtooth.
- **RTCP Sender Reports**: Configurable via `rtcp_sr` in `[rtsp]`
  (default on). SR fires every 5 seconds per track from the send
  thread, with the first one ~1s after PLAY so NVR probe windows see
  it. The NTP and RTP fields describe one sampling instant (RFC 3550
  §6.4.1): the report instant is sampled once, and the RTP timestamp
  is projected to it from a media-clock reference. Audio supplies
  that reference on every send — the frame's wire timestamp paired
  with its ring capture instant — so audio SRs describe the capture
  clock's true relationship to the wall clock; the AAC
  frame-availability weave (1024-sample frames assembled from 20 ms
  chunks) that a send-time anchor faithfully reported as ±16 ms of
  mapping wobble never enters the mapping. Video stays on the
  send-time anchor (measured ~4 ms of spread, harmless). Measured
  steady-state SR mapping spread on a T31: all codecs under 4 ms
  per 5 s interval, where the pre-reference stack showed 16-46 ms.
  NVRs (ffmpeg/Frigate/go2rtc) use the SR NTP<->RTP pair for
  cross-stream A/V sync; without periodic SRs, audio drifts from
  video in long recordings. Cost is negligible (~120 bytes per track
  per 5s; T23 rsd CPU unchanged at 3-8% streaming). On TEARDOWN,
  RTCP BYE is sent per track ahead of the 200 response (where it
  cannot race the connection close), so receivers can drop the SSRC
  immediately instead of waiting out a timeout.
- **SDP**: Includes `a=type:broadcast`, `a=range:npt=now-`, and
  `o=- 0 0 IN IP4 0.0.0.0` to match live555 format for VLC
  compatibility. PLAY response uses `Range: npt=0.000-`.
- **Why separate**: RTSP client management (socket I/O, RTP packetization,
  RTCP) is complex and has its own failure modes (slow clients, network
  errors). Isolating it means a misbehaving RTSP client cannot affect
  frame production or recording.

#### RSD-555 -- live555 RTSP Server (alternate)

- **Role**: The RTSP twin built on live555 instead of compy. Same rings,
  same streams, its own port (default 8555). It exists as the
  independent reference implementation: when the two servers disagree
  about the wire, one of them is wrong in a way a spec argument alone
  will not settle -- and its presentation-time SR anchoring measures
  microsecond-clean, which makes it the null instrument for timeline
  probes.
- **Join and drops**: Clients are held at a keyframe on join, and held
  again at the next keyframe after a send-queue drop, so a session
  never resumes mid-GOP.
- **Caching**: Stream parameters are cached at ring (re)open; the
  cached video rate is not consumed for SDP (live555 builds the SDP
  and advertises no framerate).
- **Backchannel divergence**: deliberately PCMU-only where RSD offers
  five codecs -- live555's `MultiFramedRTPSource` discards any packet
  whose payload type differs from its single configured format behind
  a non-virtual check, and vendored-library surgery is the wrong trade
  for the reference server. PCMU is ONVIF Profile T's baseline, so
  every conforming client still works; receiver reports for the
  received stream come from live555's own `RTCPInstance`.
- **Why both ship**: The battery runs each as its own pass; interop
  bugs that only one server tickles (strict gortsplib clients, VLC
  quirks) get caught by the difference.

#### RHD -- HTTP Daemon

- **Role**: HTTP server for JPEG snapshots and MJPEG streaming.
- **Inputs**: JPEG SHM rings (jpeg0, jpeg1). Zero disk I/O.
- **Dependencies**: librss_ipc (ring consumer), librss_common.
- **JPEG demand signaling**: RHD opens JPEG rings at startup for metadata
  (dimensions, buffer sizing) but does NOT acquire them — the JPEG encoder
  stays idle. When an MJPEG client connects, RHD calls `rss_ring_acquire()`
  on all JPEG rings, waking the encoder. When the last MJPEG client
  disconnects, it calls `rss_ring_release()`. For snapshots (`/snap.jpg`),
  RHD does a per-request acquire, waits up to 2s for a fresh frame
  (skipping stale data via `write_seq` baseline), then releases. The
  reconnect path re-acquires if MJPEG streaming was active.
- **Endpoints**:
  - `/snap.jpg` or `/snap.jpg?stream=0` — main stream snapshot (1920x1080)
  - `/snap.jpg?stream=1` — sub stream snapshot (640x360)
  - `/mjpeg` — MJPEG stream (multipart/x-mixed-replace from jpeg0 ring)
  - `/audio` — HTTP audio streaming
  - `/` — simple HTML index page with links and embedded MJPEG preview
- **HTTPS**: Supports `[http] https = true` with `cert`/`key` config
  options. Uses `rss_tls_init()` from raptor-common. If the cert/key
  cannot be loaded (or rhd was built without TLS), rhd logs why and
  exits with a failure status rather than serve HTTP on that port. Each
  TLS handshake runs on a thread of its own,
  bounded as a whole to 5 s (`RHD_TLS_HANDSHAKE_MS`), and the client joins
  the event loop once it is done. A stream frame that a client cannot
  take within 5 s (`RHD_STREAM_WRITE_MS`) drops it. A streaming client's
  TLS connection belongs to its send thread: the event loop only watches
  its socket for the peer leaving and never reads it through mbedTLS,
  which is not safe for a read and a write at once.
- **Connection limits**: a connection must finish its first request
  within 5 s (`RHD_RECV_TIMEOUT_MS`). When all `max_clients` slots are
  taken, the oldest connection that has not sent a request and is at
  least 1 s old (`RHD_EVICT_MIN_AGE_MS`) is closed to make room, with a
  warning; streams, parked snapshots and replies being sent are never
  evicted.
- **Snapshots**: a snapshot has no thread. The event loop writes at most
  16 KB of it in each pass (`RHD_SEND_STEP`), because over TLS a whole
  picture takes 0.3 s and more to encrypt, and `/audio` is served by the
  same loop. Several snapshots at once are sent in turns. A step ends at
  a multiple of 16 KB: mbedTLS wants a write it could not finish repeated
  with the same length. A client is dropped after it has kept its
  snapshot waiting for 3 s in all (`RHD_SEND_TIMEOUT_MS`); the time the
  camera takes to encrypt does not count.
- **Restarted producers**: while a client listens, an audio ring in which
  nothing has been written for 2 s (`RHD_AUDIO_IDLE_MS`) is closed and
  opened again, and every 2 s (`JPEG_SWEEP_MS`) RHD looks for JPEG rings
  that were replaced or are missing. A restarted RAD or RVD makes new
  rings, while RHD still holds the old ones.
- **Authentication**: HTTP Basic auth via `[http] username` and
  `[http] password` config options (defaults: `admin`/`secret`).
- **Network**: Dual-stack IPv6 (AF_INET6 with IPV6_V6ONLY=0), port 8080.
  Client sockets are set non-blocking (`O_NONBLOCK` via `fcntl`).
  MJPEG frame writes use `poll()` to retry on `EAGAIN` (up to 5 seconds)
  so large main-stream JPEGs complete without dropping the client, while
  truly stalled clients are still disconnected.
- **Request hardening**:
  - Header-line-anchored auth parsing: `Authorization: Basic` is matched
    only at the start of a header line, not inside request bodies.
  - Constant-time credential comparison (`rss_secure_compare`) prevents
    timing side-channel attacks on password checks.
  - Oversized requests (>4KB) receive `414 URI Too Long` and are closed.
  - GET-only: all other methods return `405 Method Not Allowed`.
- **Client listing**: `raptorctl rhd clients` shows connected clients
  with IP and type (mjpeg/snapshot).
- **EXIF capture time** (`[http] exif_timestamp`): snapshots and MJPEG
  frames get a fixed-layout EXIF APP1 spliced after SOI in the shared
  read buffer (in place, no extra copy): `DateTimeOriginal` (UTC),
  `OffsetTimeOriginal +00:00`, `SubSecTimeOriginal` (µs). Frame time
  is `slot.timestamp` + the ring v4 producer UTC mapping, falling
  back to the wall clock when no mapping is published. Stale ring
  frames keep their true capture time.
- **Signed snapshots** (`[http] sign_snapshots`): `/snap.jpg` gets an
  APP15 segment before EOI — raptor signing UUID, key fingerprint,
  Ed25519 signature over every preceding byte (EXIF included) with
  the device key from `[recording] sign_key` (shared with RMR,
  race-safe first-boot generation). Decoders ignore APP15; the file
  stays an ordinary JPEG. Verify: `rverify snapshot.jpg -k <pubkey>`.
  MJPEG frames are not signed (per-frame Ed25519 at stream rate is
  wasted work; sign the recording instead).
- **Send architecture**: Per-client send threads for MJPEG and audio
  streaming. Unlike RSD, RHD reads rings in the main epoll loop (not a
  dedicated reader thread), so a barrier-based zero-copy design would
  block connection handling. Instead, frames are malloc-copied into
  per-client send queues. Each streaming client gets a send thread at
  `/mjpeg` or `/audio` request time; the thread drains the queue through
  blocking HTTP writes. Send errors flag the queue for shutdown;
  the main loop detects this on the next push and removes the client.
  MJPEG frames are independent (no reference frames) so drops are
  harmless — the client just sees a slightly older image.
- **Why separate**: HTTP and RTSP are different protocols with different
  connection lifecycles. RHD can serve snapshots even if RSD is down.

#### RMR -- Recorder

- **Role**: Fragmented MP4 recording daemon. Reads H.264/H.265 and audio
  frames from SHM rings and writes fMP4 segments to SD card (or any
  writable path). Each `moof+mdat` box pair is self-contained, so a
  crash or power loss cannot corrupt already-written segments.
- **Audio codecs**: All RAD codecs — PCMU, PCMA, L16 (PCM fourcc),
  AAC-LC (mp4a + esds), Opus (Opus + dOps). Codec auto-detected from
  the audio ring header.
- **Inputs**: One to three video rings (`[recording] streams`; default
  the single `stream` index, main), the audio ring, the telematics ring.
- **Multiple streams**: each video ring is a track with its own files,
  pre-buffer, signature chains and stats; a dashcam records its front
  camera (`main`) and rear camera (`s1_main` from RCD) with
  `streams = main, s1_main:R`. The first track's files keep the plain
  names; every other track writes the same name plus `_<tag>`
  (`16-59-00.mp4` + `16-59-00_R.mp4`), the same in `clips/`. Tracks
  share one storage tree, quota and cleanup, so a pair is deleted
  together. Segments of all tracks split at the same wall-clock
  boundaries, each at its own first keyframe after it (each track asks
  its own ring for an IDR); the first track to open a file in a period
  names it and the others reuse that name, so a pair's names match
  even when the rear's key lands a second later. A track reopening in
  the same period (pause/resume) never reuses its own name. Events
  (`start`/`stop`, `pause`/`resume`, `enable`/`disable`) act on all
  tracks; each opens its clip with its own pre-roll. Audio is read once
  and written into every open file with per-file DTS steering; GPS
  records go into every open file; SEI timecodes come from each
  track's own ring UTC mapping. The timelapse samples the first track
  only. The loop reads at most a burst of frames per track per pass
  and waits at most 10 ms when no track has a frame, so a missing or
  silent ring (rear camera unplugged, RCD not running) never delays
  the others: a missing ring is retried every 200 ms; a ring with no
  frame for 2 s is reopened if its producer replaced it (new inode or
  incarnation), otherwise it stays open as idle and the track's files
  close at the next segment boundary or clip cap. When frames return
  the track waits for a keyframe (requesting one). The
  first track is required at startup (30 s wait, as before); the
  others attach when their producers appear.
- **Muxer**: Own lightweight fMP4 muxer — zero external dependencies. No
  libavformat required. The muxer is stateless per-segment; on rotation
  it closes the current file and opens a new one without touching the
  previous segment.
- **Thread model**: Single-threaded. The main loop reads rings, feeds the
  muxer, and writes directly to the file descriptor via `direct_write()`.
  No intermediate circular write buffer — each muxer output callback
  writes immediately to disk with retry on `EINTR`. This eliminates a
  prior class of corruption bugs where NAL data spanning the write
  buffer's wrap boundary could produce garbled frames.
- **Crash safety**: Each `moof+mdat` pair is self-contained and written
  directly to the file descriptor. A crash between fragments leaves all
  prior fragments intact and playable.
- **Timelapse**: A third writer samples keyframes from the video ring at
  a configured interval (`[timelapse]`) and writes them as an all-intra
  MP4 with timestamps at `playback_fps` — real time compressed by
  `interval x playback_fps`, playable anywhere with no post-processing.
  An IDR is requested when a sample comes due so the wait is one frame,
  not a GOP. Files rotate daily (or per N frames) under
  `<storage_path>/timelapse/` with their own quota, and inherit the SEI
  timecodes and signature chain, so every frame of a compressed file
  still proves its true capture time. Ring reconnects rotate the file
  and reset the sampler's sequence guard (the recreated ring restarts
  its sequence space).
- **AVCC conversion**: H.264/H.265 Annex B NAL units are converted to
  AVCC (length-prefixed) format for MP4 boxing. The conversion validates
  NAL length against available AVCC buffer space to prevent integer
  overflow on malformed input.
- **Timestamps**: Video DTS is derived from ring slot timestamps. Audio
  DTS is counter-based (sample count / sample rate), avoiding clock skew
  between ring producers.
- **SEI timecode** (`sei_timecode`, default on): every recorded H.264/
  H.265 frame is prefixed with a MISB ST 0604 Precision Time Stamp SEI
  (user_data_unregistered, codec-specific identifier, ST 0603 time
  status byte, 8-byte big-endian UTC microseconds with 0xFF guard
  interleave — no emulation prevention needed by construction). Capture
  UTC = ring slot timestamp + the producer's UTC mapping from the v4
  ring header (`utc_offset_us`, seqlock-guarded, refreshed every 5 s by
  RVD from `IMP_System_GetTimeStamp` vs `CLOCK_REALTIME`; the status
  byte reports kernel NTP discipline via `adjtimex`). Prebuffered
  frames replay with their true capture time. RSD independently sends
  the same SEI to RTSP clients (`[rtsp] sei_timecode`).
- **Provenance signing** (`sign`, default on): each file carries an
  Ed25519 hash chain in 164-byte `uuid` boxes (identifier
  `b050bf07-8856-4598-869e-44c4dc208f26`): box layout is size/type,
  16-byte identifier, version, flags (bit 0 = final), 2 reserved,
  8-byte key fingerprint (SHA-512(pubkey)[0..7]), 64-byte SHA-512 of
  the span, 64-byte signature over `hash || prev_signature` (genesis
  uses 64 zero bytes). Spans cover every byte between consecutive
  boxes: init segment (genesis), each fragment group, and the mfra
  tail (final box = clean close proof). Signing wraps the write
  callbacks, so it is agnostic to fragment structure and covers the
  SEI timecodes inside `mdat`. Key: 32-byte seed at `sign_key`,
  generated from `/dev/urandom` on first use, public half exported as
  `<sign_key>.pub` and via `raptorctl rmr export-pubkey`. Verify with
  `rverify` (host or target); tampering reports the failing span,
  truncated files verify up to the last complete box.
- **Recording modes**:
  - `continuous`: always recording, segments rotated by `segment_minutes`.
  - `motion`: records only when triggered (via RMD or `raptorctl test-motion`).
  - `both`: continuous recording plus separate motion clips in `clips/` subdir.
- **Pre-buffer**: Process-local circular buffer stores the last N seconds
  (configurable `prebuffer_sec`, max 5) of AVCC video frames and raw audio
  frames. When motion triggers, the pre-buffer is replayed into the clip
  so footage starts before the event. Each track's pre-buffer gets its
  slot count from its ring's frame rate and starts at 1 MB; after 3 s of
  frames its data region is sized once from the observed byte rate
  (`(prebuffer_sec + 1) x bytes/s x 1.25`, at least 1 MB) and may then
  double up to `prebuffer_max_mb` (default 10 MB per track) to keep the
  window. 8 Mbit/s with the default 5 s pre-roll comes to ~7.2 MB,
  16 Mbit/s to ~14.3 MB. No pre-buffer is allocated in `continuous`
  mode. A stream running above the configured bitrate
  wraps the data region before the slot ring fills; every write retires
  the frames whose bytes it overlaps, so the replayed pre-roll is shorter
  than `prebuffer_sec` rather than corrupt. Audio replay is aligned to video duration by
  frame count (not timestamps) to avoid A/V desync across rings.
- **Clip management**: Each clip has its own `clip_write` callback and file
  descriptor — no fd-swapping between continuous and clip muxers.
  Independent DTS bases ensure clip timestamps always start from zero:
  video from ring timestamp; audio a smooth sample counter steered
  toward ring timestamps (`steer_audio_dts`: snap forward on >4-frame
  gaps so the file gets an honest gap, re-base if ring time regresses,
  1ms nudge inside the band) — a free counter would inherit source-clock
  drift and turn ring-overflow gaps into a permanent A/V offset. `clip_length_sec` caps clip
  duration; if motion continues, a new clip is opened without pre-buffer.
- **Testing**: `raptorctl test-motion [seconds]` sends start/stop directly
  to RMR, bypassing RMD cooldown. Default 10 seconds.
- **Writer thread**: all file I/O (writes, the GPS index, `fdatasync`,
  close) queues in order behind a preallocated byte ring
  (`write_buffer_kb`) and runs on one thread, so a storage stall cannot
  block the ring reader. Every `sync_interval_ms` the open segment and
  clip get their GPS index and an `fdatasync`; a clip syncs as soon as
  its pre-roll is written. `frames_lost` in `rmr status` counts frames
  the encoder produced that never reached a file (gaps in the ring's
  `src_seq`). Measured on the NT98529: no gap across segment
  boundaries, 0.3-0.9 s lost per power cut on FAT32, ext4 and F2FS.
- **GPS records** (`[recording] gps`, default on): RMR reads RTD's
  `telematics` ring and writes each record as a top-level 256-byte
  `free` box in the Novatek dashcam layout (`freeGPS `: UTC time,
  fix flag, NMEA-style ddmm.mmmm latitude/longitude, speed in knots,
  course, acceleration in g/256), between fragments of segments and
  clips; clips also get the pre-roll's records. ExifTool (`-ee`),
  dashcam players and GPX converters find them through a `gps ` index
  box (`0x101`, count, then file offset/size pairs) that RMR reserves
  in `moov` directly after `mvhd` and fills in when the file closes;
  readers ignore an index placed after the tracks. The index is
  written after the genesis signature, so `rverify` zeroes its payload
  before hashing, and fails the file if an entry does not point at a
  record or the entries are out of file order; entries past the end of
  a cut file are reported as truncation. The records themselves are
  ordinary signed bytes. A file cut by power loss keeps its records
  but has an empty index. `rverify -g` lists every record (time,
  position, speed, course, satellites, acceleration, impact) with the
  verdict of the span that signs it -- signed, hash ok (no key),
  FAILED, or unsigned after the last signature -- found through the
  index and by walking the file, so it also reads unindexed raptor
  files and stock Novatek clips (unsigned). Layout: `rmr/rmr_gps.h`.
- **Storage management**: Configurable segment rotation (`segment_minutes`
  in config) and storage cleanup (oldest segments deleted when free space
  falls below threshold). Clips have separate storage limit (`clip_max_mb`).
- **Dependencies**: librss_ipc, librss_common. No HAL dependency.
- **Why separate**: File I/O can block (SD card write stalls). Isolating
  the recorder prevents storage latency from affecting the live stream.
  RMR can be started/stopped via raptorctl for event-triggered recording.

#### RWD -- WebRTC Daemon

- **Role**: Send live H.264 + Opus to browsers and go2rtc via WebRTC
  with sub-second latency. WHIP signaling over HTTP.
- **Inputs**: Main or sub video ring (selectable per client), audio ring.
- **Protocol stack**: ICE-lite (STUN binding), DTLS-SRTP (mbedTLS for
  DTLS handshake, compy for SRTP/RTP/NAL transport), WHIP over HTTP.
- **Endpoints**:
  - `GET /webrtc` — HTML5 player page loaded from `/usr/share/raptor/webrtc.html`
  - `POST /whip[?stream=N]` — SDP offer/answer exchange
  - `DELETE /whip/{session}` — session teardown
- **Ports**: UDP for STUN/DTLS/SRTP (`udp_port`, default 8443),
  TCP for HTTP signaling (`http_port`, default 8554).
- **Features**:
  - Main/sub stream selector via query parameter
  - Per-client SSRC declared in SDP for pion/go2rtc compatibility
  - sdes:mid RTP header extension for BUNDLE demux
  - PLI/FIR feedback → IDR request for fast packet loss recovery
  - Consent freshness (RFC 7675): evicts silent clients after 30s
  - SHA256 ciphersuites only (SHA384 PRF incompatible with TLS PRF workaround)
- **Browser support**: Chrome, Edge, Safari. Firefox requires mbedTLS ≥ 3.6.6
  (ClientHello defragmentation, PR #10623).
- **go2rtc**: Compatible as `webrtc:http://camera:8554/whip` source.
- **WebTorrent sharing** *(optional, `WEBTORRENT=1`)*: Enables external
  WebRTC viewing without port forwarding. Camera connects outbound to a
  public WebTorrent tracker (`wss://tracker.openwebtorrent.com`) via TLS
  WebSocket and announces a share room. Viewers open a static HTML page
  with the share key in the URL fragment (`share.html#key=...`). The
  tracker relays SDP offers/answers between viewer and camera. STUN
  discovers the camera's public address (srflx candidate), and ICE
  connectivity checks punch through NAT. Config: `[webtorrent]` section
  — `enabled`, `tracker`, `stun_server`, `stun_port`, `viewer_url`,
  `share_key` (optional, min 4 chars; auto-generated if omitted).
- **Client listing**: `raptorctl rwd clients` shows connected clients
  with IP, stream index, sending state, ICE and DTLS status.
- **Share URL**: `raptorctl rwd share` shows the current WebTorrent share
  URL. `raptorctl rwd share-rotate` generates a new random key.
- **Build**: Requires `TLS=1` and `MBEDTLS_SSL_DTLS_SRTP` enabled.
  WebTorrent requires `WEBTORRENT=1` (adds ~4KB to binary).
- **Config**: `[webrtc]` section — `enabled`, `udp_port`, `http_port`,
  `max_clients`, `cert`, `key`.
- **Dependencies**: librss_ipc, librss_common, libcompy, libmbedtls.
- **Why separate**: DTLS/SRTP state is per-client and heavyweight
  (mbedTLS contexts). Isolating WebRTC keeps the RTSP path simple.

#### RWC -- USB Webcam Daemon

- **Role**: Turns the camera into a USB webcam. Reads JPEG video
  frames from the JPEG ring and raw PCM audio from the audio ring,
  feeds them to the Linux UVC+UAC gadget via V4L2 and `/dev/uac_mic`.
  The host sees a standard USB webcam with microphone.
- **Video**: MJPEG (from jpeg ring) or H.264 (from video ring).
  Bulk USB endpoint — works through any USB hub chain. UVC PROBE/COMMIT
  format negotiation handled in userspace. 1080p/720p/360p at 30/25/15fps.
- **Audio**: 16kHz mono 16-bit PCM via custom UAC1 mic kernel function
  (no ALSA). L16 byte-swap (network→little-endian) done in daemon.
  Isochronous IN endpoint, 32 bytes per 1ms USB frame.
- **Kernel**: 3.10/4.4 use the patched `g_webcam` module with bulk UVC
  endpoint, H.264 framebased descriptors, and `f_uac_mic.c` composite
  function. Mainline kernels (7.x) have no `g_webcam`: `S31raptor-webcam`
  builds the gadget through configfs from the stock `usb_f_uvc`,
  `usb_f_uac1` and `usb_f_acm` functions (UVC with MJPEG and H.264, the
  microphone, the serial console), sized from the rings and fitted to
  the USB frames keeping the sensor's shape. That gadget is
  isochronous: rwc sizes the payload as the endpoint's maxpacket times
  mult and paces frames itself; H.264 is offered at 30 fps only, since a
  stream cannot drop frames. The microphone is the f_uac1 sound card
  (`UAC1Gadget`), written with plain PCM ioctls, mono S16_LE 16 kHz.
  `CONFIG_MEDIA_SUPPORT=m` (must be module, not built-in — built-in
  breaks I2C on Ingenic due to V4L2/tx-isp symbol conflicts).
- **USB setup**: `modprobe g_webcam` → `usb-role -m device` →
  `echo connect > .../soft_connect`. RWC must be running before host
  connects (handles UVC control requests from the host).
- **Ring reading**: rwc registers as a reader of the ring it streams, so
  an idle JPEG encoder or an `on_demand` video stream starts for it, and
  asks for a second keyframe ten frames in, since a host can miss the
  first one. After an overrun, a transfer error or a dropped frame it
  resumes on the next IDR.
- **Config**: `[webcam]` section — `enabled`, `device` (`auto`),
  `jpeg_stream`, `h264_stream`, `buffers`, `audio`, `audio_stream`,
  `console`, `maxpacket`.
- **Dependencies**: librss_ipc, librss_common. No HAL, no TLS, no compy.
- **Why separate**: USB gadget state is independent from network
  streaming. Isolating webcam keeps the RTSP/WebRTC path unaffected.

#### RSP -- Stream Push

- **Role**: Push RTMP/RTMPS streams to an external server (YouTube
  Live, Twitch, Facebook Live, custom RTMP endpoints).
- **Inputs**: Main video ring, audio ring.
- **Dependencies**: librss_ipc, rss_tls (client-side mbedTLS for
  RTMPS), libfaac (audio transcode to AAC).
- **Protocol**: Custom RTMP client implementation -- AMF0 encoding,
  chunk stream framing, FLV tag construction. No external RTMP library.
  H.264 via standard FLV video tags, H.265 via Enhanced RTMP FourCC
  (`hvc1`). RTMPS wraps the connection in TLS via `rss_tls_connect()`.
- **Audio**: AAC passthrough when the ring produces AAC. For other
  codecs (G.711 µ/A-law, L16, Opus), decodes to PCM and re-encodes
  to AAC-LC via faac with 1024-sample accumulation.
- **Ring access**: Zero-copy `rss_ring_peek()` in refmode, falls back
  to `rss_ring_read()` in embedded mode. AVCC conversion always
  requires a copy (start code → length prefix rewrite).
- **Reconnection**: Auto-reconnects on TCP/TLS/RTMP failure with
  configurable backoff (`reconnect_ms`, default 5000, clamped 1-60s).
- **UDP mode**: `url = udp://host:port` switches the whole send path
  to serverless RTP over UDP (video only). Packetization is compy's
  NAL transport, the same stack RSD's UDP transport uses, so both
  codecs fragment under MTU with SPS/PPS in-band per IDR. The socket
  is connected and non-blocking and nothing is ever queued: a send
  the socket refuses is dropped and counted, because a stale frame
  is worth less than a missing one. First send is held for a
  keyframe (an IDR is requested at open and on ring reconnect) so a
  fresh receiver never starts inside a GOP. Receivers are told the
  codec out of band: an SDP file for ffplay, caps for gstreamer, or
  nothing at all for a relay that just forwards datagrams. IPv6
  resolved first, IPv4 fallback; brackets for v6 literals.
- **Config**: `[push]` section -- `url`, `stream`, `audio`, `autostart`,
  `reconnect_ms`. Control via `raptorctl rsp start/stop/status`.
- **Why separate**: Network push is inherently unreliable (upstream
  bandwidth, server availability). Isolating it prevents network stalls
  from affecting local recording or RTSP serving.

#### RSR -- SRT Listener

- **Role**: Serve live video+audio as MPEG-TS over SRT protocol to
  remote clients (ffplay, VLC, OBS, go2rtc, NVRs).
- **Inputs**: Video rings (main, sub, multi-sensor), audio ring.
- **Dependencies**: librss_ipc, librss_common (rss_ts muxer), libsrt
  (statically linked), libstdc++.
- **Protocol**: SRT listener (Haivision libsrt reference implementation).
  UDP-based with ARQ retransmission, AES-128/192/256 encryption, TsbPd
  latency buffering. MPEG-TS muxing per ISO 13818-1 -- PAT/PMT/PES with
  PCR, PTS/DTS, registration descriptors for Opus and LPCM.
- **Multi-stream**: Clients select video stream via SRT STREAMID
  (`main`, `sub`, `s1_main`, etc.). Streams are lazily opened on first
  client, closed when last client disconnects. Default stream from config.
- **Multi-client**: Up to 8 concurrent clients, each with independent
  TS continuity counters. New clients wait for IDR before receiving data.
- **Audio**: All five Raptor codecs mapped -- AAC (stream_type 0x0F),
  Opus (0x06 + registration descriptor), G.711 µ/A-law and L16
  (0x06 + LPCM registration descriptor).
- **Networking**: Dual-stack IPv4/IPv6 (in6addr_any, IPV6_V6ONLY=0).
  Non-blocking SRT epoll for accept and error detection. Chunked sends
  at 1316 bytes (7 TS packets) matching SRT live payload size.
- **Resilience**: Ring stale detection -- closes and reopens ring after
  ~2s idle (RVD restart). Audio ring reconnect on loss. Per-client
  keyframe gating on overflow recovery.
- **Config**: `[srt]` section -- `enabled`, `port`, `latency`,
  `passphrase`, `pbkeylen`, `max_clients`, `stream`, `audio`.
  Control via `raptorctl rsr status/clients`.
- **Why separate**: SRT has its own congestion control and retransmission
  state machine (via libsrt). Isolating it prevents SRT-specific C++
  dependency and send-side buffering from affecting other daemons.

#### RV4 -- V4L2 Bridge *(planned, not yet implemented)*

- **Role**: Expose the video stream as a V4L2 output device
  (`/dev/videoN`) for local consumers (motion detection, ML inference).
- **Inputs**: Sub video ring (decoded or raw NV12 from framesource).
- **Dependencies**: librss_ipc, V4L2 output device kernel support.
- **Why separate**: V4L2 clients may misbehave or consume frames slowly.
  The bridge isolates them from the encoding pipeline.

#### RFS -- File Source

- **Role**: Replace RVD+RAD on platforms without ISP/encoder hardware
  (A1, x86 testing, development). Publishes video and audio to ring
  buffers from files, allowing all consumer daemons (RSD, RHD, RWD,
  RMR) to work unmodified against file-backed streams.
- **Input formats**:
  - **MP4/MOV containers**: H.264/H.265 video + AAC/Opus/G.711 audio
    (direct passthrough). MP3 audio decoded to PCM and re-encoded via
    RAD codec plugins. Zero-copy via mmap — only the frame index is
    stored in memory, AVCC-to-Annex B conversion done on-the-fly.
    Container PTS used for pacing and timestamps (handles B-frames).
  - **Raw Annex B files**: H.264/H.265 bitstreams with auto-detection
    of codec and resolution from SPS. B-frame display-order reordering
    via slice_type parsing. Separate raw PCM audio file, encoded
    through RAD codec plugins (L16, PCMU, PCMA, AAC, Opus).
- **Config**: `[filesource]` section — `video_file`, `audio_file`,
  `codec`, `fps`, `loop`, `audio_codec`, `audio_sample_rate`,
  ring sizing.
- **Control**: status, pause/resume, seek (by frame number).
- **Source files**: `rfs_main.c` (daemon), `rfs_annexb.c` (Annex B
  scanner + SPS parser), `rfs_mp4.c` (MP4 demuxer via libmov).
- **Dependencies**: librss_ipc, librss_common, RAD codec plugins,
  libmov (MP4 demuxer), libhelix-mp3 (MP3 transcode). No HAL.
- **Why separate**: RFS is a testing/development tool and an alternative
  producer for non-camera platforms. Keeping it separate from RVD avoids
  polluting the production video daemon with file I/O paths.

### 1.3 Control Daemons

These daemons control hardware peripherals and do not process frame data.

#### RIC -- IR/Day-Night Control

- **Role**: Monitor ISP exposure levels, drive IR-cut filter and IR LED
  GPIOs based on configurable thresholds, switch ISP running mode
  between day and night.
- **HAL dependency**: None. RIC queries ISP exposure via RVD's control
  socket (`get-exposure` command) and sets ISP running mode via
  `set-running-mode` command. GPIO control is direct sysfs. This avoids
  the libimp per-process ISP device ownership issue. The exposure query
  doubles as a liveness probe and runs in every operating mode
  (forced ones included); when rvd answers again after a gap, RIC
  re-asserts the current ISP mode — the mode lives in rvd, so a
  restart would otherwise leave a night camera streaming day-mode
  colors under lit IR until the next transition. The optional
  `night_fps` rides the same paths: entering night drops the sensor
  rate through rvd's transient `set-sensor-fps` (frame period bounds
  integration time, so AE trades gain for photons; rvd moves encoder
  rate control and GOP with it and persists nothing), day restores
  the boot rate, and the recovery re-assert re-applies it.
- **GPIO support**: Single GPIO (pin toggles high/low) or dual GPIO
  (motor driver with 100ms pulse). IR LED enable/disable.
- **PWM IR banks**: a bank wired to a PWM output instead of a pin
  (`pwm_irled`/`pwm_irled2`, or a `gpio.ir850` object with a
  `pwm_channel` in `/etc/thingino.json`) is driven through `pwmchip0`:
  lit at `pwm_irled_level` percent of `pwm_period_ns`, dark at duty 0
  with the channel left enabled. A failed duty write fails a manual
  `ir850`/`ir940` command.
- **IR level ladder**: with `ir_levels` on a PWM 850 bank, each night
  starts on the lowest step and climbs one step while the IR-lit gain
  stays above `ir_step_gain` for `hysteresis_sec` polls, never down
  within a night, so the least IR that does the job is used. A climb
  re-arms the cooldown so the night baseline is taken on the new step.
- **Algorithm**: Total gain threshold with configurable hysteresis
  debounce (consecutive seconds above/below threshold before switching).
- **IPC**: Polls RVD control socket every 1s for exposure data. Receives
  override commands via own control socket (force day, force night, auto).
- **Control commands**:
  - `raptorctl ric mode <auto|day|night>` — full switch: GPIO + ISP mode
  - `raptorctl ric isp-mode <day|night>` — ISP running mode only, no GPIO
    toggling. Useful for cameras without IR-cut hardware, or for testing
    ISP color processing independently of the filter.
  - `raptorctl ric ircut <day|night>`, `ir850 <on|off>`, `ir940 <on|off>`
    — one piece of hardware each, no ISP call, no mode change; the next
    automatic transition reasserts what auto manages. The LED commands
    ignore the enable flags: manual is explicit intent, and lighting a
    disabled bank from the shell is the bench-debugging move.
- **Why separate**: Day/night switching involves GPIO manipulation, ISP
  mode changes, and hysteresis logic. Isolating it keeps the video daemon
  simple and allows the control algorithm to be replaced or tuned without
  restarting video.

#### RMD -- Motion Detection Daemon

- **Role**: Motion detection policy daemon. Queries RVD for IVS
  (Intelligent Video Subsystem) hardware motion results, manages a
  state machine (idle/active/cooldown), and triggers actions on
  motion events.
- **IVS architecture**: RVD owns the ISP pipeline and runs the IVS
  hardware — it creates an IVS group bound to the sub-stream
  FrameSource (`FS(1) → IVS(0) → ENC(1)`) and polls results in a
  dedicated thread. RMD queries the results via RVD's control socket
  (`ivs-status` command). This follows the same split as RVD/RIC:
  RVD does hardware plumbing, RMD owns the detection policy.
- **Detection backends**: RVD supports 4 algorithms selected via
  `[motion] algorithm`:
  - `move` — SDK grid-based motion detection (default, no extra deps)
  - `base_move` — simpler motion flag, no spatial info
  - `persondet` — person detection via `libpersonDet_inf.so` + `libjzdl.so`
  - `yolo` — JZDL standalone YOLOv5 multi-class inference via
    `libjzdl.m.so` + model file
  All backends produce the same `ivs-status` and `ivs-detections`
  responses. RMD is backend-agnostic — it only reads motion/person
  state from RVD. See [28-ivs-detection.md](28-ivs-detection.md) for
  algorithm details.
- **Grid-based ROI** (move algorithm): Default 4x4 grid (16 zones,
  configurable via `grid = NxN`). Each zone reports motion independently.
  Explicit ROI regions can override the grid via `roi_count` + `roi0..roiN`
  config. Sensitivity is per-zone (0-4 for move algo, 0-5 for persondet).
- **Startup sequence**: RMD waits for RVD's IVS to become active
  (polls `ivs-status` until `active=true`), then applies motion config
  to RVD (`ivs-set-sensitivity`, `ivs-set-skip-frames`) before entering
  the main detection loop.
- **State machine**:
  - IDLE → ACTIVE: motion detected → start recording, assert GPIO
  - ACTIVE → ACTIVE: continued motion (reset cooldown timer)
  - ACTIVE → COOLDOWN: motion stops → start cooldown timer
  - COOLDOWN → IDLE: cooldown expired → stop recording, deassert GPIO
  - COOLDOWN → ACTIVE: motion resumes → cancel cooldown
- **Person tracking**: When persondet or yolo is active, RMD tracks
  `person_count` from the `ivs-status` response and reports it via its
  own control socket.
- **Actions**:
  - Recording: sends `start`/`stop` commands to RMR via control socket
  - GPIO: sysfs export/set for alarm output or LED
  - Configurable `record_post_sec` to continue recording after motion stops
- **Control commands**:
  - `status` (default) — state, recording, sensitivity, skip_frames, persons
  - `sensitivity` — set sensitivity and relay to RVD `ivs-set-sensitivity`
  - `skip-frames` — set skip count and relay to RVD `ivs-set-skip-frames`
  - Common commands: `config-get`, `config-get-section`, `config-save`
- **HAL dependency**: None. Pure IPC consumer (same as RIC, RSD, RMR).
- **Dependencies**: librss_ipc (control socket client), librss_common
  (config, logging, cJSON for ctrl command building).
- **IPC**: Polls RVD `ivs-status` every `poll_interval_ms` (default 500ms).
  Own control socket at `/var/run/rss/rmd.sock`.
- **Why separate**: Motion detection policy (cooldown, actions, sensitivity)
  is independent of the IVS hardware pipeline. RMD can be restarted or
  reconfigured without interrupting video streaming or IVS processing.

#### RTD -- Raptor Telematics Daemon

- **Role**: GPS and g-sensor for dashcams. Reads an NMEA receiver
  (RMC and GGA, any talker) and a MiraMEMS DA221 accelerometer over
  i2c-dev, both described by the camera's `/etc/thingino.json`
  (`"gps": {"uart", "baud"}`, `"gsensor": {"model", "i2c", "addr"}`).
  Exits cleanly when neither is present.
- **Output**: one `rtd_record_t` (`rtd/rtd.h`) per GPS epoch on the
  `telematics` ring: UTC time, fix, position, altitude, speed,
  course, satellites, HDOP, and the accelerometer sample furthest
  from the resting vector that second. The epoch is published 150 ms
  after RMC so the rest of the burst lands; a silent receiver falls
  back to RTD's own one-second clock so acceleration keeps flowing.
- **OSD**: sets ROD template variables through `set-var`, only on
  change: `%speed%` `%unit%` `%lat%` `%lon%` `%alt%` `%heading%`
  `%sats%` `%gps%` `%gx%` `%gy%` `%gz%` `%g%` `%event%`. The speed unit
  is read every epoch, so `set-speed-unit` applies live.
- **Impacts**: the DA221 is set to +-16 g (it powers up at +-2 g). The
  resting vector follows a ~2 s low-pass, so mounting angle and slopes
  do not count; a deviation beyond `impact_g` on two consecutive
  samples (a lone sample is a corrupted read) after a 2 s warm-up flags the record, starts an RMR clip (`start`) held
  `impact_clip_sec` past the last impact, and shows `%event%` = SOS.
- **Clock**: with a fix (4+ satellites) RTD sets the system clock and
  the RTC from GPS when they are more than 2 s off, at most every 10
  minutes; NTP and GPS agree within that, so they never fight.
- **Parking**: `set-impact-g` and `event` let the ignition handling
  (thingino's `ignition` script) lower the threshold while parked and
  give the protect button an event; RMR's `pause`/`resume` stop and
  restart continuous recording while clips go on.
- **Testing without a fix**: `gps_replay` plays an NMEA log one epoch
  per second, looping, in place of the receiver.
- **Control commands**: `status` (default) — the last record as JSON;
  `set-speed-unit kmh|mph`; common config commands.
- **Dependencies**: librss_ipc, librss_common. No HAL dependency.
- **IPC**: produces the `telematics` ring; client of ROD and RMR control
  sockets. Own control socket at `/var/run/rss/rtd.sock`.
- **Why separate**: the receiver and sensor run on their own clocks and
  can stall on serial or i2c; keeping them out of RMR and ROD means a
  dead GPS never delays recording or the overlay.

#### RCD -- Raptor Camera Daemon

- **Role**: external cameras as extra sensors. A camera in slot N
  publishes already-encoded video into `sN_main` / `sN_sub`, so RSD,
  RWD and RMR use it like an on-board second sensor. First camera type:
  Novatek EthCam rear modules over Ethernet (dashcams).
- **Structure**: a camera-neutral core (rings, timestamps, `src_seq`,
  UTC mapping, stall detection, reconnects, the camera link) and one
  driver per camera type (`rcd_driver_t` in `rcd/rcd.h`); one thread
  per camera runs its driver's session.
- **Timestamps**: the camera's own clock mapped onto `CLOCK_MONOTONIC`
  (lowest transit delay, slewed for drift, monotonic); every ring
  carries the monotonic->UTC mapping, so per-frame UTC SEI, signing and
  `rverify` work as for RVD's rings. Missing frames show up as
  `drop_source`.
- **Link**: configures the camera interface, runs `udhcpd` with a static
  lease per camera MAC, switches the camera power GPIO (power-cycles at
  start).
- **Control commands**: `status` (default) — cameras, firmware, streams
  and counters; `reconnect [n]`; common config commands.
- **Dependencies**: librss_ipc, librss_common; `raptor_hal.h` for codec
  and NAL enums only, no HAL library. BusyBox `udhcpd` when DHCP is on.
- **IPC**: produces `sN_main` / `sN_sub`. Own control socket at
  `/var/run/rss/rcd.sock`.
- **Why separate**: a camera on a cable can vanish, stall or reboot at
  any time; its sessions, reconnects and network setup stay out of RVD.
- Details, the EthCam protocol and the module firmware:
  [31 - External Cameras](31-external-cameras.md).

#### RMC -- Motor Control *(planned, not yet implemented)*

- **Role**: Drive pan/tilt/zoom motors via GPIO or UART for PTZ cameras.
- **HAL dependency**: `gpio_set()` for stepper motors, or direct UART
  for motor driver ICs.
- **IPC**: Unix control socket for PTZ commands (move, preset, home).
- **Why separate**: Motor control involves blocking sequences (step
  delays, homing routines) that must not stall any other daemon.

### 1.4 CLI Tools

#### raptorctl

- **Role**: Command-line interface for daemon management and diagnostics.
- **Communication**: Connects to each daemon's Unix control socket.
  Config commands auto-route to the correct daemon by section name
  (e.g., `config get rtsp port` routes to RSD).

**Global commands:**

| Command | Description |
|---------|-------------|
| `status` | Show running daemons (PID or stopped) |
| `memory` | Per-daemon memory usage: private, shared, RSS, thread stacks (raptor vs SDK), VSIZE. SHM rings and OSD buffers listed separately. "Actual memory" = private + SHM (counts shared once) |
| `cpu` | Per-daemon CPU usage (1s sample) with thread count |
| `config get <section> <key>` | Read live config value (routed to owning daemon) |
| `config get <section>` | Show all keys in section |
| `config set <section> <key> <value>` | Set config value |
| `config save` | Persist running config to disk |
| `<daemon> status` | Show daemon-specific details |
| `<daemon> config` | Show daemon's running config |
| `test-motion [sec]` | Trigger clip recording (default 10s, bypasses RMD) |

**RVD encoder commands:**

Basic commands (persist config, custom response format):

| Command | Description |
|---------|-------------|
| `set-bitrate <ch> <bps>` | Change bitrate |
| `set-gop <ch> <len>` | Change GOP length |
| `set-fps <ch> <fps>` | Change frame rate |
| `set-qp-bounds <ch> <min> <max>` | Change QP range |
| `set-rc-mode <ch> <mode> [bps]` | Change rate control mode |
| `get-bitrate <ch>` | Show target + average bitrate |
| `get-fps <ch>` | Show frame rate |
| `get-gop <ch>` | Show GOP length |
| `get-qp-bounds <ch>` | Show QP range |
| `get-rc-mode <ch>` | Show rate control mode |
| `request-idr [ch]` | Request keyframe |

Table-driven encoder params (14 params, SoC-dependent):

| Command | Description |
|---------|-------------|
| `enc-list [ch]` | List all params with support status (with values if channel given) |
| `enc-set <ch> <param> <value>` | Set encoder param by name |
| `enc-get <ch> <param>` | Get encoder param by name |

Params: `qp`, `qp_ip_delta`, `qp_pb_delta`, `max_psnr`, `gop_mode`,
`rc_options`, `max_same_scene`, `qpg_mode`, `entropy_mode`,
`stream_buf_size`, `jpeg_qp`, `color2grey`, `mbrc`, `resize_mode`.
NULL HAL function pointer = not supported on this SoC.

Struct commands (multi-field args, explicit handlers):

| Command | Description |
|---------|-------------|
| `set-h264-trans <ch> <offset>` | H.264 chroma QP offset |
| `set-h265-trans <ch> <cr> <cb>` | H.265 chroma QP offsets |
| `set-roi <ch> <idx> ...` | ROI region (en x y w h qp) |
| `set-super-frame <ch> <mode> ...` | Super frame (mode iThr pThr) |
| `set-pskip <ch> <en> <maxf>` | P-skip config |
| `set-srd <ch> <en> <level>` | Static refresh detection |
| `set-enc-denoise <ch> ...` | Encoder denoise (en type iQP pQP) |
| `set-gdr <ch> <en> <cycle>` | Gradual decoder refresh |
| `set-enc-crop <ch> <en> <x y w h>` | Encoder crop |
| `set-qp-bounds-per-frame <ch> ...` | Per-frame QP (iMin iMax pMin pMax) |
| `set-max-pic-size <ch> <iK> <pK>` | Max I/P frame size (kbits) |
| `get-*` variants | Getter for each struct setter above |
| `get-enc-caps` | Show encoder capabilities |

Pipeline commands:

| Command | Description |
|---------|-------------|
| `set-codec <ch> <h264\|h265>` | Change codec (requires restart) |
| `set-resolution <ch> <w> <h>` | Change resolution (requires restart) |
| `stream-stop <ch>` | Stop stream pipeline |
| `stream-start <ch>` | Start stopped stream |
| `stream-restart <ch>` | Restart stream pipeline |
| `request-pskip <ch>` | Request P-skip |
| `request-gdr <ch> <frames>` | Request GDR |

**RVD ISP commands:**

| Command | Description |
|---------|-------------|
| `set-brightness <val>` | ISP brightness (camera units, or `auto`) |
| `set-contrast <val>` | ISP contrast (camera units, or `auto`) |
| `set-saturation <val>` | ISP saturation (camera units, or `auto`) |
| `set-sharpness <val>` | ISP sharpness (camera units, or `auto`) |
| `set-hue <val>` | ISP hue (camera units, or `auto`) |
| `set-sinter <val>` | Spatial NR (camera units, or `auto`) |
| `set-temper <val>` | Temporal NR (camera units, or `auto`) |
| `set-hflip <0\|1>` | Horizontal flip |
| `set-vflip <0\|1>` | Vertical flip |
| `set-antiflicker <0\|1\|2>` | Off/50Hz/60Hz |
| `set-ae-comp <val>` | AE compensation (camera units, or `auto`) |
| `set-max-again <val>` | Max analog gain |
| `set-max-dgain <val>` | Max digital gain |
| `set-defog <0\|1>` | Defog enable |
| `set-wb <mode> [r] [b] [g]` | White balance (auto/manual/daylight/etc; g = T41 only) |
| `get-wb` / `get-rgb-coefft` / `get-isp` / `get-exposure` | Query ISP state |

**RAD commands:**

| Command | Description |
|---------|-------------|
| `set-codec <codec>` | Change audio codec (restart) |
| `set-volume <val>` | Input volume |
| `set-gain <val>` | Input gain |
| `set-alc-gain <0-7>` | ALC gain (T21/T31 only) |
| `mute` / `unmute` | Mute/unmute audio input |
| `ai-disable` / `ai-enable` | Disable/enable audio input pipeline |
| `set-aec <0\|1>` | Acoustic echo cancellation (requires ai + ao) |
| `set-ns <0\|1> [0-3]` | Noise suppression level |
| `set-hpf <0\|1>` | High-pass filter |
| `set-agc <0\|1> [target] [comp]` | Automatic gain control |
| `ao-set-volume <val>` | Speaker volume |
| `ao-set-gain <val>` | Speaker gain |
| `ao-mute` / `ao-unmute` | Mute/unmute speaker (soft fade) |
| `ao-disable` / `ao-enable` | Disable/enable audio output pipeline |

**ROD commands:**

| Command | Description |
|---------|-------------|
| `privacy [on\|off] [ch]` | Toggle privacy mode |
| `elements` | List all OSD elements (JSON) |
| `add-element <name> [key=val]...` | Create element at runtime |
| `remove-element <name>` | Remove element |
| `set-element <name> [key=val]...` | Modify element (template, position, font_size, color, etc.) |
| `show-element <name>` | Show element |
| `hide-element <name>` | Hide element |
| `set-var <name> <value>` | Set custom template variable |
| `receipt [name] <text>` | Append line to receipt element |
| `receipt-clear [name]` | Clear receipt display |
| `set-position <elem> <pos>` | Move element (named position or x,y) |
| `set-font-size <10-72>` | Global font size |
| `set-font-color <0xAARRGGBB>` | Global text color |
| `set-stroke-color <0xAARRGGBB>` | Global stroke color |
| `set-stroke-size <0-5>` | Global stroke width |

**Other daemon commands:**

| Command | Description |
|---------|-------------|
| `rsd clients` | List RTSP clients |
| `rhd clients` | List HTTP clients |
| `rwd clients` | List WebRTC clients |
| `rwd share` | Show WebTorrent share URL |
| `rwd share-rotate` | Generate new share key |
| `ric mode <auto\|day\|night>` | Set day/night mode (GPIO + ISP) |
| `ric isp-mode <day\|night>` | ISP running mode only (no GPIO) |
| `ric ircut <day\|night>` | IR-cut filter alone (auto reasserts later) |
| `ric ir850 <on\|off>` | 850nm bank alone (ignores enable flag) |
| `ric ir940 <on\|off>` | 940nm bank alone (ignores enable flag) |
| `rmd sensitivity <0-4>` | Set motion sensitivity |
| `rmd skip-frames <N>` | Set IVS skip frame count |

#### rac -- Raptor Audio Client

- **Role**: CLI tool for audio playback and recording.
- **Commands**:
  - `rac play [-r rate] <file|->` -- play audio to speaker (PCM16, MP3,
    AAC, Opus). Every format is resampled to the speaker rate rad
    reports (`ao_sample_rate` in `rac status`); `-r` is the rate of raw
    PCM input (default 16000)
  - `rac beep [-f hz] [-d ms] [-r rate]` -- synthesized sine beep to the
    speaker, no audio file needed (defaults 1000 Hz, 200 ms, 16 kHz;
    0.35 amplitude with 5 ms raised-cosine ramps against clicks)
  - `rac record <file|-> [-d sec]` -- record mic to PCM16 LE file
  - `rac status` -- show audio daemon status
  - `rac ao-volume <val>` -- set speaker volume
  - `rac ao-gain <val>` -- set speaker gain
- **Playback codecs**: Raw PCM16 LE (passthrough), MP3 (libhelix-mp3,
  compile with `MP3=1`), AAC/ADTS (libfaad3, `AAC=1`), Opus/Ogg
  (libopus, `OPUS=1`). Auto-detects format from file extension or magic
  bytes. Stereo downmixed to mono. Sample rate resampling via linear
  interpolation (MP3/AAC) or native Opus decoder rate selection.
- **Speaker path**: Creates a "speaker" SHM ring, writes PCM16 frames.
  RAD's AO playback thread reads and plays via `ao_send_frame()`.
- **Recording**: Reads from the audio SHM ring, decodes G.711/L16 to
  PCM16 LE. Duration limit with `-d` flag.

#### ringdump

- **Role**: SHM ring buffer inspector for debugging.
- **Usage**: `ringdump <ring> [-f] [-d] [-l] [-s] [-i] [-n N]`
- Reads before waiting, so a finite stream (e.g. `rac beep`) is drained
  to its final frame. `-s` starts past the newest published frame and
  waits for the next one. `-l` measures pipeline latency, `-i` raises
  the ring's IDR-request flag and exits. A frame larger than the read
  buffer is reported as skipped rather than silently absent -- the
  silent version once disguised missing keyframes as a parser bug.

---

## 2. IPC Primitives

### 2.1 SHM Ring Buffer (`rss_ipc.h`)

The primary data transport between producers and consumers. Lock-free,
single-producer multi-consumer, designed for zero-copy frame passing.

#### Struct Layout

```c
/*
 * rss_ipc.h -- SHM ring buffer for encoded frames.
 *
 * Memory layout (single contiguous mmap):
 *
 *   +-------------------+  offset 0
 *   | rss_ring_header_t |  control block (cache-line aligned)
 *   +-------------------+  offset 4096 (page-aligned)
 *   | slot[0]           |  rss_ring_slot_t
 *   | slot[1]           |
 *   | ...               |
 *   | slot[N-1]         |
 *   +-------------------+  offset 4096 + N * sizeof(slot)
 *   | data region        |  raw frame payload storage
 *   +-------------------+
 */

#define RSS_RING_MAX_SLOTS    64
#define RSS_RING_SHM_PREFIX   "/rss_ring_"   /* shm_open name prefix */

typedef struct __attribute__((aligned(64))) {
    /* Producer-written, consumer-read */
    _Atomic uint64_t  write_seq;        /* monotonic sequence (release/acquire) */
    _Atomic uint32_t  futex_seq;        /* low 32 bits of write_seq for futex wake/wait */
    uint32_t          slot_count;       /* number of slots (power of 2) */
    uint32_t          data_size;        /* total data region size in bytes */

    /* Data region allocator (producer only) */
    _Atomic uint32_t  data_head;        /* next write offset in data region (relaxed) */

    /* Stream metadata (rss_ring_set_stream_info). NOT set-once: rvd
     * rewrites the cluster in place across an encoder restart (the ring
     * is reused), under a seqlock whose generation lives in former
     * padding. Live re-readers take rss_ring_get_stream_info() for a
     * torn-proof snapshot; one-shot reads at open are ordered by the
     * magic release/acquire contract and need nothing. */
    uint32_t          stream_id;        /* 0=main, 1=sub, 2=jpeg, 0x10=audio */
    uint32_t          codec;            /* rss_codec_t value */
    uint32_t          width, height;
    uint32_t          fps_num, fps_den;
    uint8_t           profile;          /* H.264 profile_idc (66=Base,77=Main,100=High) */
    uint8_t           level;            /* H.264 level_idc (30,31,40,51...) */
    uint16_t          _reserved;

    /* Magic + version for consumer validation.
     * Magic is written last with memory_order_release as a ready flag.
     * Consumer open uses memory_order_acquire. Closes TOCTOU window. */
    _Atomic uint32_t  magic;            /* RSS_RING_MAGIC */
    uint32_t          version;          /* RSS_RING_VERSION */

    /* Incarnation counter -- incremented on each ring creation.
     * Consumers check this on every read to detect producer restart. */
    _Atomic uint32_t  incarnation;

    /* Consumer → producer IDR request. Consumer sets to 1 after
     * EOVERFLOW to get a keyframe fast. Producer checks and clears
     * in its encode loop. Avoids control socket round-trip. */
    _Atomic uint32_t  idr_request;

    /* Demand signaling for on-demand encoding (JPEG idle feature).
     * reader_count tracks active consumers via acquire/release (NOT
     * open/close — a daemon can have a ring open for metadata without
     * signaling demand). reader_pids stores PIDs for crash detection:
     * the reap function checks if stored PIDs are alive and reconciles
     * reader_count if orphaned. */
    _Atomic uint32_t  reader_count;
#define RSS_RING_MAX_READERS 4
    _Atomic uint32_t  reader_pids[RSS_RING_MAX_READERS];

    /* v4: producer UTC mapping — UTC(frame) = slot.timestamp +
     * utc_offset_us. Seqlock-guarded (utc_gen odd while updating)
     * because MIPS32 has no lock-free 64-bit atomics. offset 0 means
     * no mapping published. utc_status carries the MISB ST 0603 time
     * status byte (0x1F NTP-locked / 0x9F lock unknown). RVD
     * refreshes every 5 s; consumers read via rss_ring_get_utc(). */
    _Atomic uint32_t  utc_gen;
    uint8_t           utc_status;
    int64_t           utc_offset_us;
} rss_ring_header_t;

#define RSS_RING_MAGIC    0x52535352   /* "RSSR" */
#define RSS_RING_VERSION  4            /* v3: reference mode; v4: UTC mapping */

typedef struct {
    _Atomic uint64_t  seq;              /* sequence number when written */
    uint32_t          data_offset;      /* offset into data region */
    uint32_t          data_length;      /* frame payload size in bytes */
    int64_t           timestamp;        /* capture timestamp (us) */
    uint16_t          nal_type;         /* rss_nal_type_t for video, codec ID for audio */
    uint8_t           is_key;           /* 1 if IDR / keyframe */
    uint8_t           _pad;
} rss_ring_slot_t;
```

#### Producer API

```c
/*
 * Producer side -- used by RVD (video) and RAD (audio).
 *
 * rss_ring_create(): create and initialize a new ring.
 *   name:       SHM name suffix (e.g. "main", "sub", "audio")
 *   slot_count: number of slots (must be power of 2, typically 16-32)
 *   data_size:  data region size in bytes (typically 2-4MB for video)
 *
 * rss_ring_publish(): publish a single contiguous buffer to the ring.
 *
 * rss_ring_publish_iov(): scatter-gather publish -- writes multiple
 *   buffers contiguously into the ring in one operation. Used by RVD
 *   to publish SDK NAL units directly without an intermediate copy.
 *
 * rss_ring_set_stream_info(): set stream metadata in the ring header
 *   (codec, resolution, fps, H.264 profile/level). Called once after
 *   ring creation. Consumers read this via rss_ring_get_header().
 */

/* Scatter-gather I/O vector */
typedef struct {
    const uint8_t *data;
    uint32_t       length;
} rss_iov_t;

rss_ring_t *rss_ring_create(const char *name, uint32_t slot_count,
                             uint32_t data_size);
void         rss_ring_destroy(rss_ring_t *ring);

int          rss_ring_publish(rss_ring_t *ring,
                              const uint8_t *data, uint32_t length,
                              int64_t timestamp, uint16_t nal_type,
                              uint8_t is_key);

int          rss_ring_publish_iov(rss_ring_t *ring,
                                   const rss_iov_t *iov, uint32_t iov_count,
                                   int64_t timestamp, uint16_t nal_type,
                                   uint8_t is_key);

void         rss_ring_set_stream_info(rss_ring_t *ring,
                                       uint32_t stream_id, uint32_t codec,
                                       uint32_t width, uint32_t height,
                                       uint32_t fps_num, uint32_t fps_den,
                                       uint8_t profile, uint8_t level);
```

#### Consumer API

```c
/*
 * Consumer side -- used by RSD, RMR, RSP, RV4.
 *
 * rss_ring_open(): attach to an existing ring by name.
 *   Returns NULL if the ring does not exist yet. Consumers should
 *   retry with backoff until the producer creates the ring.
 *   Uses memory_order_acquire on magic to synchronize with the
 *   producer's release store -- closes the TOCTOU window.
 *
 * rss_ring_read(): copy-on-read API. Copies frame data into the
 *   caller's dest_buf, then re-validates the slot sequence number
 *   to ensure the data was not overwritten during the copy. This
 *   eliminates the data race inherent in returning SHM pointers.
 *   Also checks the incarnation counter on every read to detect
 *   producer restart.
 *
 *   Each consumer tracks its own read_seq. Sequences are 1-based and
 *   write_seq is release-stored after the slot is complete, so
 *   seq == write_seq (the newest published frame) is readable
 *   immediately -- consumers never run a frame behind the producer.
 *   If the consumer has fallen behind far enough that its data was
 *   overwritten, rss_ring_read() returns RSS_EOVERFLOW and advances
 *   read_seq to the oldest valid slot.
 *
 * rss_ring_wait(): block until a new frame is available.
 *   Uses futex on write_seq in shared memory. The producer calls
 *   FUTEX_WAKE after each publish, waking all blocked consumers
 *   instantly (~microseconds, vs 1-10ms with the old polling approach).
 *
 * rss_ring_get_header(): read-only access to ring metadata (codec,
 *   resolution, fps, profile/level). Used by RSD for SDP generation.
 *
 * rss_ring_stale(): true when the shm file behind this handle is no
 *   longer the file the name resolves to. A producer restart creates a
 *   NEW shm file at the same name; the old mapping stays valid but
 *   frozen, so a consumer polling write_seq or waiting on the futex
 *   never learns the producer was reborn. Stale handles never produce
 *   again -- close and reopen.
 */
rss_ring_t *rss_ring_open(const char *name);
void         rss_ring_close(rss_ring_t *ring);

int          rss_ring_read(rss_ring_t *ring, uint64_t *read_seq,
                           uint8_t *dest_buf, uint32_t dest_size,
                           uint32_t *length, rss_ring_slot_t *meta);

int          rss_ring_wait(rss_ring_t *ring, uint32_t timeout_ms);
bool         rss_ring_stale(rss_ring_t *ring);

const rss_ring_header_t *rss_ring_get_header(rss_ring_t *ring);

/* Consumer → producer fast-path IDR request (avoids control socket) */
void         rss_ring_request_idr(rss_ring_t *ring);
int          rss_ring_check_idr(rss_ring_t *ring);  /* returns 1 and clears */

/* Demand signaling -- consumers call acquire/release to indicate they
 * actively want data. open/close do NOT touch reader_count, so a
 * daemon can keep a ring mapped for metadata without activating the
 * producer. The producer checks reader_count to decide whether to
 * encode (used by JPEG on-demand feature).
 *
 * acquire: increments reader_count, stores getpid() in a PID slot.
 * release: decrements reader_count, clears own PID slot.
 * reap:    producer calls periodically to detect crashed consumers
 *          via kill(pid, 0). Reconciles reader_count to match live
 *          PIDs, fixing orphaned counts from SIGKILL/crashes. */
void         rss_ring_acquire(rss_ring_t *ring);
void         rss_ring_release(rss_ring_t *ring);
uint32_t     rss_ring_reader_count(rss_ring_t *ring);
uint32_t     rss_ring_reap_dead_readers(rss_ring_t *ring);
```

#### Frame Passing

The data region is a circular byte buffer. The producer writes frame
payloads sequentially, wrapping around when the end is reached. The
slot's `data_offset` and `data_length` describe where the payload lives.

**Data region wrap**: When a frame does not fit in the remaining space
at the tail of the data region, the tail is skipped and the frame is
written at offset 0. Bounded waste: at most one frame size per wrap
cycle.

`rss_ring_read()` uses copy-on-read semantics: it copies frame data
into the caller's destination buffer, then re-validates the slot
sequence number to ensure the data was not overwritten during the copy.
This eliminates the data race inherent in returning raw SHM pointers.

Consumers that cannot keep up (read_seq falls more than slot_count behind
write_seq) receive `RSS_EOVERFLOW` and must skip to the next keyframe.
This is the normal backpressure mechanism -- slow consumers lose frames
rather than blocking the producer.

#### Slot Management

Slots are indexed as `write_seq % slot_count`. The producer fills
slot metadata, copies payload data, issues a release fence, then
atomically stores the new `write_seq`. Consumers load `write_seq` with
an acquire fence, compare against their `read_seq`, and read slots in
order.

No mutexes are involved. The design relies on:
- Single producer (no write contention)
- Atomic `write_seq` with release/acquire ordering
- Data region sized large enough that consumers finish reading before
  the producer wraps around (typically 2-4 seconds of buffered data)

#### Reference Mode (v3, zero-copy)

When `[ring] refmode = true`, the ring operates in reference mode: frame
data lives in an external shared memory region instead of the ring's data
region. The ring carries metadata only (~9KB per stream vs ~1-2MB).

**Two backing store paths:**

| Encoder IP | SoCs | Backing store | How it works |
|---|---|---|---|
| Allegro | T31, T40, T41 | `/dev/rmem` | Encoder DMA's to reserved memory. Consumer mmaps `/dev/rmem` at the physical base offset stored in `ref_rmem_offset`. |
| Ingenic VPU | T10-T30, T32, T33 | Named POSIX SHM | HAL probes libimp's channel struct at runtime and injects a SHM buffer address before `CreateChn`. Encoder writes to SHM via DMMU-backed DMA. Consumer opens `/rss_enc_<ring_name>`. |

**Consumer paths:**

- `rss_ring_read()`: copies frame data from the backing store into a
  caller-owned buffer, then re-validates. Safe but requires a memcpy.
- `rss_ring_peek()` / `rss_ring_peek_done()`: returns a pointer directly
  into the backing store memory — zero copy. The caller must call
  `peek_done()` after use to validate the encoder didn't recycle the
  buffer. Used by RSD's zero-copy sendq to eliminate malloc+memcpy per
  frame per client.

On open, the consumer tries named SHM first, then falls back to
`/dev/rmem`.

**v3 header additions:**

```c
uint32_t flags;                    /* RSS_RING_FLAG_REFMODE (0x01) */
uint32_t ref_buf_count;            /* encoder output buffer count  */
uint32_t ref_rmem_size;            /* backing store mmap size      */
uint32_t ref_rmem_offset;          /* /dev/rmem mmap file offset   */
uint32_t ref_buf_stride;           /* per-buffer size in bytes     */
_Atomic uint32_t ref_buf_gen[8];   /* per-buffer generation counter */
```

**v3 slot additions:**

```c
uint8_t  buf_idx;   /* encoder buffer index (was _pad)      */
uint32_t buf_gen;   /* generation at publish time            */
```

The generation counter detects stale reads: the producer increments
`ref_buf_gen[buf_idx]` before publishing a new frame to the same buffer.
The consumer compares the slot's `buf_gen` against the header's current
generation after its memcpy — a mismatch means the buffer was reused
during the copy.

**Producer API:**

```c
int rss_ring_enable_refmode(rss_ring_t *ring, uint32_t rmem_size,
                            uint32_t rmem_offset, uint8_t buf_count,
                            uint32_t buf_stride);

int rss_ring_publish_ref(rss_ring_t *ring, uint32_t data_offset,
                         uint32_t length, int64_t timestamp,
                         uint16_t nal_type, uint8_t is_key,
                         uint8_t buf_idx);
```

`enable_refmode()` may be called again on a live ring: an encoder
restart on a REUSED ring (a live `set-resolution`) replaces the backing
region, and rvd re-declares it on every reuse. Each call bumps a region
generation in the header; the consumer read paths check it before
deriving any data pointer and remap transparently (new SHM object by
name, or /dev/rmem at the current offset), so frames never resolve
through a mapping of a region nobody writes anymore. Old producers
never move the generation and their consumers never remap — exactly
the historical behavior.

**Known limitation: rmem refmode + JPEG bufshare**

On Allegro-based SoCs (T31, T40, T41), rmem refmode and JPEG bufshare
are incompatible. When bufshare is enabled, the JPEG encoder writes to
the same rmem buffer pool as the H.264 encoder. Between H.264 publishes,
the JPEG encoder can overwrite an H.264 buffer with JPEG data. The
`buf_gen` validation cannot detect this because it only tracks publish
events (inside `rss_ring_publish_ref`), not raw encoder writes (which
happen in hardware DMA before RVD polls).

The result: consumers reading from the H.264 ring occasionally receive
JPEG data at an offset that was valid H.264 at publish time. High-latency
consumers (RWC/UVC) are most affected; low-latency consumers (RSD/RTSP)
rarely hit the race but are not immune.

**Workaround:** Set `bufshare = false` in `[jpeg]` when `[ring] refmode = true`
on T31/T40/T41. This gives the JPEG encoder its own buffer pool (~500KB
extra rmem) and eliminates the collision. SHM-injection refmode (T10-T30,
T32, T33) is not affected because each channel gets its own SHM region.

### 2.2 OSD SHM Double-Buffer

Used by ROD to pass rendered BGRA bitmaps to RVD without frame drops.
One double-buffer per OSD region per stream channel.

#### Struct Layout

```c
/*
 * rss_ipc.h -- double-buffered OSD bitmap transport.
 *
 * SHM name: /rss_osd_<stream>_<region>  (e.g. /rss_osd_0_ts)
 */

typedef struct {
    /* Bitmap dimensions (set at creation, immutable) */
    uint32_t        width;
    uint32_t        height;
    uint32_t        stride;          /* bytes per row (width * 4 for BGRA) */
    uint32_t        buf_size;        /* single buffer size = stride * height */

    /* Double-buffer control */
    _Atomic int     active_buf;      /* 0 or 1: which buffer RVD should read */
    _Atomic int     dirty;           /* 1 = active_buf has new data */

    /* Pixel data follows immediately */
    /* uint8_t buf[0][buf_size]; */
    /* uint8_t buf[1][buf_size]; */
} rss_osd_shm_t;
```

#### ROD -> RVD Protocol

1. ROD determines which buffer is **inactive**: `inactive = 1 - active_buf`
2. ROD renders the new bitmap into `buf[inactive]` (libschrift text, logo blit)
3. ROD atomically stores `active_buf = inactive` (release ordering)
4. ROD atomically stores `dirty = 1`

RVD side (dedicated OSD update thread):

1. RVD OSD thread polls `dirty` flags for all regions
2. RVD loads `dirty` with acquire ordering; if 0, skip
3. RVD loads `active_buf`; reads `buf[active_buf]`
4. RVD copies data to a heap-allocated local_buf (SDK DMA requires
   non-SHM memory), then calls `UpdateRgnAttrData(handle, local_buf)`
5. RVD stores `dirty = 0`

Consumer mmap uses PROT_READ|PROT_WRITE (needed for atomic_store in
the dirty flag clear operation).

The double-buffer ensures ROD never writes to the buffer that RVD is
reading. If ROD produces faster than RVD consumes, the intermediate
frames are simply skipped (latest-wins semantics, which is correct for
timestamp OSD that should always show the most recent time).

### 2.3 Control Sockets

Unix domain stream sockets for command/response communication between
raptorctl and daemons, and between daemons when needed.

#### Socket Paths

```
/var/run/rss/rvd.sock    -- RVD control socket
/var/run/rss/rod.sock    -- ROD control socket
/var/run/rss/rad.sock    -- RAD control socket
/var/run/rss/rsd.sock    -- RSD control socket
/var/run/rss/rhd.sock    -- RHD control socket
/var/run/rss/rmr.sock    -- RMR control socket
/var/run/rss/ric.sock    -- RIC control socket
/var/run/rss/rmd.sock    -- RMD control socket
/var/run/rss/rtd.sock    -- RTD control socket
/var/run/rss/rwd.sock    -- RWD control socket
/var/run/rss/rwc.sock    -- RWC control socket
```

#### Wire Protocol

Simple length-prefixed JSON messages:

```
+--------+--------+-----...-----+
| len_hi | len_lo |  JSON body  |
+--------+--------+-----...-----+
   2 bytes           len bytes
```

`len` is a 16-bit big-endian uint16 giving the JSON body length.
Maximum message size: 65535 bytes (more than sufficient for all
control messages).

Request format:
```json
{"cmd": "set-bitrate", "args": {"channel": 0, "bitrate": 2000000}}
```

Response format:
```json
{"status": "ok", "data": {"bitrate": 2000000}}
```

Error response:
```json
{"status": "error", "code": -22, "msg": "invalid channel"}
```

The protocol is synchronous: one request, one response, per connection.
raptorctl opens a connection, sends a request, reads the response, and
closes. For monitoring (e.g., `raptorctl status`), raptorctl queries
each daemon sequentially.

---

## 3. Pipeline Model

### 3.1 Video Pipeline

```
Sensor
  |
  v
ISP (tuning: brightness, contrast, WB, denoise, flip)
  |
  v
FrameSource[0] ─────────────────────────────────────── FrameSource[1]
  |                                                       |
  v                                                       v
OSD Group[0] (main stream overlays)                  OSD Group[1] (sub stream overlays)
  |                                                       |
  v                                                       v
Encoder[0] (H264/H265, 1080p/2K)                    Encoder[1] (H264, 640x360)
  |                                                       |
  v                                                       v
SHM Ring "main"                                      SHM Ring "sub"
  |                                                       |
  +---> RSD (RTSP /stream0)                                +---> RSD (RTSP /stream1)
  +---> RMR (MP4 recording)                               +---> RV4 (V4L2 bridge)
  +---> RSP (RTMP push)
```

Bindings (HAL `bind()` calls):
```
FS(0,0) -> OSD(0,0)     main framesource -> main OSD group
OSD(0,0) -> ENC(0,0)    main OSD group -> main encoder
FS(1,0) -> OSD(1,0)     sub framesource -> sub OSD group
OSD(1,0) -> ENC(1,0)    sub OSD group -> sub encoder
```

### 3.2 Audio Pipeline

```
Audio Input (AI device 0, channel 0)
  |
  v
PCM 16-bit @ 8/16kHz
  |
  v
[Optional: NS, HPF, AGC processing in HAL]
  |
  v
Audio Encoder (PCMU / PCMA / L16 / AAC / Opus)
  |
  v
SHM Ring "audio"
  |
  +---> RSD (RTSP audio track)
  +---> RMR (audio mux in MP4)
  +---> RSP (audio in RTMP push)
```

### 3.3 OSD Data Flow

```
ROD                              RVD (OSD update thread)
 |                                |
 |  render timestamp text         |
 |  into BGRA bitmap              |
 |         |                      |
 |         v                      |
 |  write to inactive buf         |
 |  in OSD SHM double-buffer      |
 |         |                      |  poll dirty flags
 |  swap active_buf (atomic)      |         |
 |  set dirty = 1  ─────────────> |  dirty == 1?
 |                                |         |
 |                         read active_buf  |
 |                         copy to local_buf (heap)
 |                         call UpdateRgnAttrData()
 |                                |
 |                         clear dirty = 0
```

### 3.4 T40/T41 Multi-Sensor Extension

On T40/T41 with dual MIPI CSI, the pipeline extends to a second sensor:

```
Sensor 0 (CSI0) ──> FS[0] ──> OSD[0] ──> Enc[0] ──> SHM Ring "main0"
                 ──> FS[1] ──> OSD[1] ──> Enc[1] ──> SHM Ring "sub0"

Sensor 1 (CSI1) ──> FS[2] ──> OSD[2] ──> Enc[2] ──> SHM Ring "main1"
                 ──> FS[3] ──> OSD[3] ──> Enc[3] ──> SHM Ring "sub1"
```

RVD manages both sensors through the same HAL context (the T40/T41 HAL
implementation uses `IMPVI_NUM` to route to the correct ISP pipeline).

---

## 4. Startup Sequence

### 4.1 Boot Order

```
1. RVD starts first (mandatory)
   - Creates HAL context
   - Initializes ISP + sensor
   - Creates framesource channels
   - Creates OSD groups (even if ROD isn't running yet -- regions empty)
   - Creates encoder channels
   - Binds pipeline: FS -> OSD -> Enc
   - Enables framesource channels
   - Starts encoder receive
   - Creates JPEG encoder channels (chn 4, 5) with bufshare, registers into video groups
   - Creates SHM rings (main, sub, jpeg0, jpeg1)
   - Creates control socket
   - Starts 4 encoder threads (one per channel): enc_poll -> enc_get_frame -> ring_publish_iov -> enc_release_frame
   - Starts OSD update thread (polls dirty flags, calls UpdateRgnAttrData)

2. RAD starts (optional, independent of RVD)
   - Opens HAL context (shares the HAL -- audio subsystem is independent)
   - Initializes audio input
   - Creates SHM ring (audio)
   - Enters audio loop: audio_read_frame -> encode -> ring_publish

3. ROD starts (optional, after RAD, before RSD)
   - Loads font (libschrift), builds glyph cache
   - Creates OSD SHM double-buffers (one per region per stream)
   - Loads logo from BGRA file (100x30)
   - Creates control socket
   - Enters 1Hz render loop: render text -> write inactive buf -> swap -> set dirty

4. Consumer daemons start (any order, after RVD)
   - RSD: opens video + audio SHM rings, starts RTSP listener on port 554
   - RHD: opens jpeg SHM rings, starts HTTP listener on port 8080 (dual-stack)
   - RMR: opens SHM rings, waits for start command or auto-starts
   - RSP: opens SHM rings, connects to push target

5. Control daemons start (any order)
   - RIC: queries HAL exposure, manages IR-cut GPIO
```

### 4.2 Dependency Graph

```
        RVD (HAL owner)
       / | \      \
     ROD RAD  [consumers]
              / |  \  \
           RSD RHD RMR RSP

     RIC (queries RVD via control socket -- no direct HAL)
     RMC (independent -- GPIO/UART only)
```

Hard dependencies (cannot start without):
- All consumers require RVD (for SHM rings to exist)
- ROD requires RVD (for OSD SHM regions to be consumed)

Soft dependencies (start without, attach when available):
- RSD/RMR/RSP can start before RAD -- they serve video-only until the
  audio ring appears, then add the audio track
- RIC requires RVD (queries exposure via control socket) but retries until available

### 4.3 Init Script

```sh
#!/bin/sh
# S31raptor -- init script for RSS

case "$1" in
    start)
        mkdir -p /var/run/rss
        # RVD must start first and signal readiness
        start-stop-daemon -S -b -x /usr/bin/rvd -- -c /etc/raptor.conf
        # Wait for RVD to create SHM rings (up to 5s)
        timeout=50
        while [ $timeout -gt 0 ] && [ ! -e /dev/shm/rss_ring_main ]; do
            usleep 100000
            timeout=$((timeout - 1))
        done
        # Start remaining daemons — each checks its own [section] enabled flag
        # and exits cleanly if disabled, so all can be started unconditionally.
        start-stop-daemon -S -b -x /usr/bin/rad -- -c /etc/raptor.conf
        start-stop-daemon -S -b -x /usr/bin/rod -- -c /etc/raptor.conf
        start-stop-daemon -S -b -x /usr/bin/rsd -- -c /etc/raptor.conf
        start-stop-daemon -S -b -x /usr/bin/rhd -- -c /etc/raptor.conf
        start-stop-daemon -S -b -x /usr/bin/rmr -- -c /etc/raptor.conf
        start-stop-daemon -S -b -x /usr/bin/ric -- -c /etc/raptor.conf
        start-stop-daemon -S -b -x /usr/bin/rmd -- -c /etc/raptor.conf
        ;;
    stop)
        # Stop consumers first, then producers, then HAL owner
        start-stop-daemon -K -x /usr/bin/rmd
        start-stop-daemon -K -x /usr/bin/rmr
        start-stop-daemon -K -x /usr/bin/rsd
        start-stop-daemon -K -x /usr/bin/rhd
        start-stop-daemon -K -x /usr/bin/ric
        start-stop-daemon -K -x /usr/bin/rod
        start-stop-daemon -K -x /usr/bin/rad
        start-stop-daemon -K -x /usr/bin/rvd   # tears down HAL last
        rm -rf /var/run/rss
        ;;
esac
```

**Stopping:** the shipped `S31raptor` (and `S31raptor-webcam`) stop each
daemon with SIGTERM and wait up to 3 s, then SIGKILL it and wait up to
5 s more for the process to be gone. A killed rvd still holds the ISP and
the sensor until its teardown ends; starting a new one over it fails in
`AddSensor` (-16, "busy") and leaves the camera without video until the
next restart. The example above is the minimal shape; read `config/S31raptor`
for the real sequence (ring gate, watch loop, hooks).

**Core vs. optional daemons:** The default init script starts the five
core daemons unconditionally: RVD, RAD, ROD, RSD, and RIC. The
remaining daemons (RHD, RMR, RMD, RTD, RWD, RWC) are optional -- enable
them in `raptor.conf` and add their `start-stop-daemon` lines to the
init script, or start them manually. Each daemon checks its own
`[section] enabled` flag and exits cleanly if disabled, so adding a
line for an optional daemon is safe even when the feature is off.

### 4.4 Environment and Hooks

`S31raptor` reads two optional per-camera files; neither is part of
`raptor.conf`.

**`/etc/default/raptor`** is sourced when it exists, and every assignment
in it is exported to the daemons. It carries settings the daemons take as
environment rather than config (for example the Infinity6C HAL's
`RSS_I6C_*` settings, [11-hal-internals.md](11-hal-internals.md#117-environment-variables)),
and `RAPTOR_HOOK_TIMEOUT` below.

**`/etc/raptor.d/`** holds hooks: executables run as `<hook> stop` before
any daemon is stopped, and as `<hook> start` once the whole stack is up, in
name order. They are for processes outside the stack that call into the
video pipeline and must be off it while rvd tears it down. On SigmaStar, a
call into a destroyed ISP channel oopses the vendor MI module and leaves
its device locked, so the next rvd hangs on opening it.

Hooks run as root while `S31raptor` holds its lock, so a hook cannot be
allowed to hang or to be replaced:

| Rule | Behavior |
|------|----------|
| Timeout | A hook is killed (SIGKILL) after `RAPTOR_HOOK_TIMEOUT` seconds, default 10. A hung hook would otherwise block every start and stop. A killed or failing hook is reported and the next one runs. |
| Ownership | A hook that is not root-owned, or is writable by group or others, is skipped and reported. If the directory itself is, no hook runs. Symlinks are judged by their target. |
| Not a file | Anything that is not an executable regular file is ignored. |
| Re-entry | A hook must not call `S31raptor`. It inherits the lock, so the call is not blocked: it runs unlocked inside the run that started it and runs the hooks again, recursing until the timeout. `S31RAPTOR_HOOK` is set in a hook's environment and `S31raptor` exits 1 when it sees it. |

A hook receives only the verb as its argument. It must return promptly: a
`start` hook that needs long-running work should start it in the
background.

---

## 5. Crash Recovery

### 5.1 Per-Daemon Restart

Each daemon is designed to be individually restartable:

| Daemon | Restart Impact | State Lost | Recovery |
|--------|---------------|------------|----------|
| RVD | **Full pipeline restart.** All consumers lose their rings. | All SHM rings destroyed. | Consumers detect stale ring (magic/version mismatch or unlink) and reconnect. |
| ROD | OSD cleared to transparent within ~3s. | Rendered bitmap state, glyph cache. | RVD detects restart (inode change) or crash (3s dirty timeout), clears OSD, unlinks orphaned SHM. New ROD recreates SHM, RVD reopens and OSD resumes. |
| RAD | Audio stream drops. | Audio encoder state. | New RAD instance creates audio ring. Consumers detect new ring and reattach. |
| RSD | RTSP clients disconnect. | Client sessions, RTP sequence numbers. | Clients reconnect. New RSD opens existing rings. |
| RMR | Current recording file may be truncated. | Muxer state, unflushed data. | New RMR starts a new file. Previous file recoverable if moov was written. |
| RSP | Push stream drops, reconnects to server. | TCP connection, RTMP handshake. | New RSP reconnects and resumes push. |
| RIC | Day/night mode freezes at last state. | Hysteresis state, threshold timers. | New RIC reads current exposure, resumes algorithm. |
| RMC | Motors stop. | Motor position tracking. | New RMC requires homing sequence. |

### 5.2 RVD Crash (Full Recovery)

RVD crashing is the worst case because it owns the HAL:

1. RVD crashes -- all SHM rings become stale (no new write_seq updates)
2. Consumers detect stale ring via timeout on `rss_ring_wait()`
3. A watchdog (or init script with `RESPAWN`) restarts RVD
4. RVD re-initializes HAL, creates new SHM rings
5. Consumers detect ring recreation (SHM name unlinked and recreated,
   or magic/version/write_seq reset) and reopen
6. ROD detects RVD restart (OSD SHM recreated), reconnects and
   re-renders OSD regions

Total recovery time: ~2-3 seconds (HAL init ~1s, pipeline setup ~0.5s,
first frame ~0.5s).

### 5.3 SHM Cleanup

If a producer crashes without unlinking its SHM:
- SHM objects persist in `/dev/shm/` until explicitly unlinked
- The new producer instance calls `shm_unlink()` before `shm_open(O_CREAT)`
- Consumers holding old mmaps see stale data; they detect this via
  incarnation counter mismatch, sequence number gaps, or magic mismatch
  after reopen

---

## 6. Memory Budget

### 6.1 T31X Memory Layout

The T31X has 128MB physical RAM, split between Linux and reserved memory:

```
Region                            Size        Notes
───────────────────────────────────────────────────────
Linux-visible (MemTotal)          ~60 MB      kernel + userspace + page cache
Encoder DMA (rmem=64M@0x4000000) ~64 MB      ISP/encoder reserved memory
Kernel reserved                    ~4 MB      kernel text, page tables, etc.
───────────────────────────────────────────────────────
Physical total                    128 MB
```

The rmem pool is NOT available to Linux. Encoder DMA buffers, ISP
firmware, and video pipeline memory come from this pool. It is
configured via bootloader `rmem=` kernel parameter.

### 6.2 Userspace Memory (measured on T31X gc4653 2560x1440)

```
Component                         RAM (KB)    Notes
───────────────────────────────────────────────────────
Kernel + drivers                  ~12,000     within Linux-visible 60MB
libimp.so (loaded by RVD/RAD)      ~2,000     vendor SDK shared library
RVD daemon                         ~7,072     6 threads (128KB stacks)
  SHM ring "main" (1080p H264)     ~4,096     32 slots, 4MB data
  SHM ring "sub"  (360p H264)      ~1,024     32 slots, 1MB data
  SHM ring "jpeg0"                    512     4 slots, 512KB data
  SHM ring "jpeg1"                    512     4 slots, 512KB data
ROD daemon                           ~512     libschrift + glyph cache + SHM
RAD daemon                         ~1,040     code + audio buffers
  SHM ring "audio"                    ~256     32 slots
RSD daemon                         ~6,076     compy + per-client state
RHD daemon                         ~2,360     HTTP + JPEG ring readers
raptorctl                              64     transient; runs and exits
───────────────────────────────────────────────────────
Subtotal userspace                ~11,000     measured with all 5 daemons running
Free + page cache                 ~49,000     available for OS/applications
───────────────────────────────────────────────────────
CPU usage                           <2%       hardware encoder does the work
```

### 6.2 Memory Diagnostics (`raptorctl memory`)

```
DAEMON    PRIVATE     SHARED        RSS   STACK raptor      STACK sdk      VSIZE
------    -------     ------        ---   ------------      ---------      -----
rvd       3472 KB    2972 KB    6444 KB    80/  756 KB   152/38836 KB  112900 KB
rsd        320 KB    2644 KB    2964 KB    28/  384 KB   112/  644 KB    5472 KB
...
```

Column definitions:

- **PRIVATE**: RSS pages not shared with other processes (heap, BSS,
  touched stack pages). From `/proc/pid/smaps` Private_Clean +
  Private_Dirty.
- **SHARED**: RSS pages shared with other processes (shared libraries,
  SHM rings). From `/proc/pid/smaps` Shared_Clean + Shared_Dirty.
- **RSS**: PRIVATE + SHARED. Total physical RAM footprint.
- **STACK raptor**: used/allocated stack for raptor-owned threads
  (identified by stack size <= 256KB, set via `pthread_attr_setstacksize`).
- **STACK sdk**: used/allocated stack for SDK/library threads (default
  ~2MB stacks from libc). On RVD, the Ingenic SDK creates ~20 internal
  threads with 2MB stacks but uses only ~8KB each.
- **VSIZE**: total virtual address space. Includes SDK kernel-mapped
  VPU/ISP/DMA regions that don't consume user RAM. RVD shows ~113MB
  VSIZE but only ~6.4MB RSS — the difference is reserved encoder memory.

Stack values show virtual allocation (used/reserved). Only touched
pages count toward PRIVATE — this is why STACK can exceed PRIVATE.

The SHM breakdown lists individual ring buffers and OSD double-buffers
with their sizes. SHM is counted once in the total (shared across
all daemons that map the same ring).

### 6.3 Optimization Strategies

- **SHM ring auto-sizing**: When `main_data_mb = 0`, RVD auto-sizes ring
  data regions from encoder bitrate. For a 720p@25fps stream at 1Mbps,
  auto-sizing allocates ~640KB vs the old fixed 4MB — an 84% reduction.
  This is critical for 32MB devices where every KB counts.
- **IVDC (ISP-VPU Direct Connect)**: replaces full frame buffers in rmem
  with line buffers, reducing encoder DMA memory by ~60%. Requires the
  kernel module parameters `direct_mode=1 ivdc_mem_line=<lines>` (T32/T33
  also `ivdc_threshold_line`) in `/etc/modules.d/20-isp`. On T32/T33 RVD
  follows `direct_mode` by itself; on T23/T41 set `ivdc = true` in
  `[stream0]` to match. Example, T32LQ + SC4336P at 2560x1440: memory
  mode needs ~30 MB rmem for three main buffers (two run at half rate);
  direct mode (`ivdc_mem_line=720 ivdc_threshold_line=540`) runs both
  streams at 30 fps in 19 MB.
- **ROD glyph cache**: Pre-render digits 0-9 and common punctuation at
  startup. Reuse bitmaps for timestamp updates (only re-render changed
  digits).
- **Single libimp.so load**: RVD and RAD both link against the vendor
  library, but as separate processes they each get a copy. If memory is
  critical, RAD audio init could be folded into RVD (sacrificing isolation).
- **Consumer-side copy-on-push**: RSD reads from SHM ring into a shared
  `frame_buf`, then pushes malloc copies to per-client send queues. The
  copy overhead is negligible compared to TLS encryption.
- **Static linking**: All daemons can be statically linked to avoid
  dynamic linker overhead and reduce per-process memory slightly.

### 6.4 T23 (32MB Systems)

On 32MB systems (T23DL: `mem=22M` + `rmem=10M`), Linux sees ~16MB.
Confirmed working with RVD + RSD + RAD (video + RTSP + audio):

```
Raptor memory breakdown (T23DL, main+sub+audio):
  RVD private:        2,524 KB
  RSD private:          396 KB
  RAD private:          596 KB
  Shared libs:          852 KB
  SHM rings:            525 KB  (main 260 + sub 132 + audio 133)
  Total:             ~3,813 KB
```

Recommended config for 32MB:

```ini
[stream0]
bitrate = 1500000
rc_mode = vbr
ivdc = true              # required for dual-stream on 10MB rmem

[stream1]
enabled = true
width = 320
height = 176             # must align to 8 (180 fails IMP SDK check)
fps = 15
bitrate = 300000
jpeg = false
osd_enabled = false

[ring]
main_slots = 4
main_data_mb = 0         # auto-size from bitrate (~260KB at 1.5Mbps)
sub_slots = 4
sub_data_mb = 0          # auto-size (~132KB at 300kbps)
```

Key optimizations for 32MB:
- **IVDC required**: Without IVDC, `IMP_FrameSource_CreateChn(1)` fails
  on 10MB rmem — the scaler framebuffer doesn't fit. IVDC bypasses
  frame buffers, enabling dual-stream.
- **Sub stream height alignment**: IMP SDK requires width aligned to 16,
  height aligned to 8. 320x180 fails; use 320x176.
- **Ring slot count**: 4 slots is sufficient for 2 RTSP clients.
  Auto-sizing (`_data_mb = 0`) sizes from bitrate, avoiding over-allocation.
- **Disable sub JPEG/OSD**: Each costs encoder channel memory in rmem
  and ring buffer memory in Linux.
- **Lower bitrate**: 1.5Mbps VBR at 720p is adequate for surveillance
  and halves ring allocation vs 3Mbps CBR.

---

## 7. Multi-Core Pinning

### 7.1 T40/T41/A1 Dual-Core Affinity

The T40, T41, and A1 have dual XBurst 2 MIPS cores. CPU affinity
assignment:

```
Core 0 (CPU0):
  - RVD frame loop (enc_poll + enc_get_frame + ring_publish)
  - ISP/encoder interrupt handling (kernel)
  - Hardirq + softirq processing

Core 1 (CPU1):
  - RSD (RTSP serving, RTP packetization, network I/O)
  - RWD (WebRTC, DTLS-SRTP, WHIP signaling)
  - RAD (audio capture + encoding)
  - RHD (HTTP server, snapshots, MJPEG)
  - ROD (OSD text rendering)
  - RMR (motion-triggered recording, file I/O)
  - RMD (motion detection state machine)
  - RTD (GPS and g-sensor)
  - RWC (USB webcam gadget)
  - RFS (file source playback)
  - RIC (IR-cut and day/night control)
```

Rationale: RVD is the latency-critical path. Pinning it to Core 0
(which also handles ISP interrupts) minimizes cache thrashing and
ensures frames are consumed from the encoder as quickly as possible.
All other daemons share Core 1, which is acceptable because their CPU
usage is modest and their latency requirements are relaxed.

### 7.2 Implementation

Scheduling is applied automatically by `rss_daemon_init()` in
`raptor-common/src/rss_daemon.c`. Each daemon reads `cpu_affinity`
and `sched_priority` from its own named section in the config file
(e.g. `[rvd]`, `[rsd]`). No per-daemon wiring is needed.

On single-core SoCs (T20, T21, T23, T30, T31, T32, T33),
`cpu_affinity` is silently ignored. Invalid CPU numbers are logged
as a warning.

Config file (`/etc/raptor.conf`):

```ini
[rvd]
cpu_affinity = 0
sched_priority = 50

[rsd]
cpu_affinity = 1
sched_priority = 30

[rad]
cpu_affinity = 1
sched_priority = 40

[rwd]
cpu_affinity = 1
sched_priority = 30

[rhd]
cpu_affinity = 1

[rod]
cpu_affinity = 1

[rmr]
cpu_affinity = 1

[rmd]
cpu_affinity = 1

[rwc]
cpu_affinity = 1

[rfs]
cpu_affinity = 1

[ric]
cpu_affinity = 1
```

### 7.3 Scheduling Policy

Every daemon runs as `SCHED_OTHER` by default (`sched_priority = -1`).
The init scripts start rvd at `nice -10` on kernels other than 3.x and
4.x: the newer scheduler otherwise gives one busy process the same CPU
share as the video (T23N, four busy loops: 920 -> 1018 of 1000 main
frames per 40 s).
The values below are the commented-out examples in the sample
`raptor.conf`, not defaults, and no measurement stands behind them.
`sched_priority` is applied to the daemon's main thread before it
creates any other, so every later thread inherits it, libimp's included
(libimp still sets its own FIFO/RR 99 threads itself). On T32 cameras in
IVDC mode, `[rvd] sched_priority = 2` kept the sub stream at full rate
on 7.x kernels in QEMU (T32LQ, 20 -> 30 fps); 1 is not enough, because the ISP firmware kthread runs at
FIFO 1.

- RVD: `SCHED_FIFO` priority 50 -- highest, must never be preempted by
  other daemons during frame processing
- RAD: `SCHED_FIFO` priority 40 -- audio frame deadlines are real-time
- RSD: `SCHED_FIFO` priority 30 -- RTSP packet deadlines matter for jitter
- RWD: `SCHED_FIFO` priority 30 -- WebRTC media deadlines match RTSP
- ROD/RHD/RMR/RMD/RTD/RWC/RFS/RIC: `SCHED_OTHER` (normal) -- periodic or
  event-driven workloads with relaxed latency requirements

---

## 8. Configuration

All daemons read from a single INI configuration file (`/etc/raptor.conf`).
Each daemon reads only the sections it needs.

### 8.1 Consistency Model (Cisco-style running/startup)

- **On-disk config** (`/etc/raptor.conf`) is the source of truth at boot.
- **Running config** is the in-memory copy each daemon holds after startup.
- `raptorctl rvd set-bitrate 0 3000000` updates the running config only.
  The on-disk file is unchanged. The change takes effect immediately.
- `raptorctl config save` tells all daemons to persist their running
  config to disk (atomic write via temp + fsync + rename).
- A crash between a runtime change and `config save` loses the change.
  This is intentional — it allows experimentation without risk.
- `raptorctl set <section> <key> <value>` writes directly to the file
  without affecting running daemons. Daemons pick it up on next restart.
- `raptorctl get <section> <key>` queries the running daemon first,
  falls back to the on-disk file if the daemon isn't running.

### 8.2 File Format

```ini
[sensor]
name = gc4653
i2c_addr = 0x29
i2c_adapter = 0
fps = 0                # 0 = auto-detect from /proc/jz/sensor/max_fps
# boot = 0             # T41: default_boot index
# mclk = 0             # T41: sensor master clock source
# video_interface = 0  # T41: video interface type (MIPI/DVP)

[stream0]
# width/height omitted = default to sensor native resolution
# width = 1920
# height = 1080
fps = 25
codec = h264           # h264, h265, jpeg
profile = 2            # 0=baseline, 1=main, 2=high
bitrate = 2000000
rc_mode = vbr          # cbr, vbr, fixqp, capped_vbr
gop = 50
min_qp = 15
max_qp = 45
ivdc = false           # ISP-VPU Direct Connect (T23/T32/T41 only)

[stream1]
enabled = true
width = 640
height = 360
fps = 25
codec = h264
profile = 0
bitrate = 500000
rc_mode = cbr
gop = 50

[jpeg]
enabled = true
jpeg0_enabled = true   # per-channel enable; each JPEG channel costs ~5fps on T20
jpeg1_enabled = true   # disable sub-stream JPEG to recover fps on T20
quality = 75           # 1-100
fps = 1                # snapshot refresh rate
bufshare = true        # share buffer pool with video encoder

[ring]
main_slots = 32
main_data_mb = 0       # 0 = auto-size from encoder bitrate
sub_slots = 32
sub_data_mb = 0        # 0 = auto-size from encoder bitrate

[audio]
enabled = true
sample_rate = 16000
codec = aac            # pcmu, pcma, l16, aac, opus
# bitrate = 32000      # for aac/opus (bits per second, max 256000)
volume = 80
gain = 25

[rtsp]
enabled = true
port = 554
max_clients = 4
# endpoint_main = ch0   # custom exclusive endpoint (disables defaults)
# endpoint_sub = ch1    # custom exclusive endpoint (disables defaults)
# username = admin       # digest auth (both required to enable)
# password = secret
# tls = false            # enable RTSPS (default port changes to 322)
# tls_cert = /etc/ssl/certs/uhttpd.crt
# tls_key = /etc/ssl/private/uhttpd.key
# tls_cipher_preference = default   # default | chacha20
#   default  — mbedtls built-in order (GCM-first in TLS 1.3); best on
#              x86/ARM with AES-NI or ARMv8-crypto.
#   chacha20 — force TLS 1.3 to ChaCha20-Poly1305 only. Optimal on slow
#              MIPS SoCs where AES runs through /dev/aes — every GCM
#              record costs an ioctl, scalar userspace ChaCha20 wins at
#              typical RTSPS bitrates (~3 Mbps).

[http]
enabled = true
port = 8080

[osd]
enabled = true
font = /usr/share/fonts/default.ttf
font_size = 24
font_color = 0xFFFFFFFF
stroke_color = 0xFF000000
font_stroke = 1
time_format = %Y-%m-%d %H:%M:%S
privacy_color = 0xFF000000

[osd.timestamp]
type = text
template = %time%
position = top_left
align = left

[osd.uptime]
type = text
template = %uptime%
position = top_right
align = right

[osd.camera]
type = text
template = Camera
position = top_center
align = center
update = change

[osd.logo]
type = image
path = /usr/share/images/thingino_100x30.bgra
width = 100
height = 30
position = bottom_right

# Receipt/POS text overlay — scrolling text block from serial, FIFO, or CLI
# [osd.receipt]
# type = receipt
# position = right_center
# align = right
# max_lines = 10
# max_line_length = 25
# font_size = 20
# bg_color = 0x80000000         # semi-transparent black background
# source = fifo                 # fifo, uart, or omit for CLI-only
# device = /tmp/osd_receipt     # FIFO path (created if missing) or UART device
# timeout = 0                   # force EOL after N seconds of silence (0 = disabled)

[ircut]
enabled = true
mode = auto
day_threshold = 25000
night_threshold = 40000
hysteresis_sec = 5
gpio_ircut = 25
gpio_irled = 26

[recording]
enabled = false
mode = continuous             # continuous, motion, or both
stream = 0
audio = true
segment_minutes = 5
storage_path = /mnt/mmcblk0p1/raptor
max_storage_mb = 0            # 0 = unlimited
prebuffer_sec = 5             # seconds of pre-event footage in motion clips (0-5)
clip_length_sec = 60          # motion clip max duration before rotation
clip_max_mb = 100             # max total clip storage

[motion]
enabled = false
algorithm = move              # move (ROI, sensitivity 0-4) or base_move (global, 0-3)
sensitivity = 3
grid = 4x4                    # auto-generate ROI grid (default 4x4 = 16 zones)
cooldown_sec = 10
poll_interval_ms = 500
record = true                 # start RMR recording on motion
record_post_sec = 30          # continue recording after motion stops
# gpio_pin = -1               # GPIO to assert on motion
# Explicit ROI override (disables grid):
# roi_count = 2
# roi0 = 0,0,319,179
# roi1 = 320,180,639,359

[log]
level = info           # fatal, error, warn, info, debug, trace
target = syslog        # stderr, syslog, file
```

---

## 9. Authentication

### 9.1 RTSP Digest Authentication (RSD)

RSD uses compy's `Compy_Auth` for RTSP Digest authentication per
RFC 7616 (MD5). The `before()` hook in the compy Controller calls
`compy_auth_check()` on each incoming RTSP request before dispatching
to the method handler.

Credentials are read from the `[rtsp]` section of the config file:

```ini
[rtsp]
username = admin
password = secret
```

If `username` or `password` is empty (or the keys are absent), auth
is skipped entirely. This keeps the default deployment backwards
compatible — cameras with no credentials set serve unauthenticated
streams as before.

When credentials are configured:
- RSD sends a `401 Unauthorized` with a `WWW-Authenticate: Digest`
  challenge offering `algorithm=MD5, qop="auth"` on the first
  unauthenticated request. Nonces are stateless (a timestamp and
  an MD5 over a per-boot secret and it), valid 60 s, and shared by every client challenged in
  the same second; an expired one draws `stale=true`, so clients retry
  without asking for the password again.
- The client retries with an `Authorization: Digest` header in either
  form:
  - **qop=auth** (RFC 7616): the response covers the client's `cnonce`
    and request counter `nc`. An `nc` not above the last one seen for
    the same nonce and `cnonce` is refused as a replay.
  - **RFC 2069** (no qop): still accepted for clients that only speak
    it; it has no counter, so it stays replayable within the nonce
    window.

  Any other `algorithm` or `qop` (SHA-256, MD5-sess, auth-int) is
  refused with a new challenge. Parameter names match in any case,
  whitespace around `=` and quoted-pair escapes are accepted, and an
  unterminated quoted value is refused.
- Auth state is per-connection, not per-session. A request RSD parks
  and dispatches again (a DESCRIBE waiting for parameter sets) is
  checked once: a second check would take a qop answer's counter for
  a replay.
- Clients verified (2026-12): ffmpeg 6.1 and Frigate 0.18.4 (qop=auth),
  go2rtc 1.9, GStreamer 1.24, live555 (`openRTSP`) and VLC 3.0.24's
  official build (RFC 2069 form). Distribution VLC builds have no RTSP
  support (`--disable-live555`).

### 9.2 HTTP Basic Authentication (RHD)

RHD uses HTTP Basic auth with base64 decode. Credentials are read
from the `[http]` section:

```ini
[http]
username = admin
password = secret
```

On each request, RHD checks for an `Authorization: Basic <b64>` header,
base64-decodes it, and compares the `user:pass` string against config
using `rss_secure_compare()` (constant-time comparison to prevent timing
side-channel attacks). The `Authorization` header is matched only at
line boundaries to prevent false matches inside request bodies.
If credentials are empty, auth is skipped (same backwards-compatible
logic as RSD).

### 9.3 CORS Policy

All HTTP responses from RHD and RWD include
`Access-Control-Allow-Origin: *`. This is intentional -- the primary
consumers of these endpoints are cross-origin by design:

- **RHD**: dashboards, NVRs, and Home Assistant embed camera feeds
  via `<img>`, `<video>`, or `fetch()` from different origins.
- **RWD**: WHIP clients (go2rtc, Home Assistant, custom web players)
  make cross-origin POST requests for SDP offer/answer exchange.

Restricting CORS would break most integrations. Authentication
protects against unauthorized access regardless of CORS policy --
the browser sends the request, but the server rejects it without
valid credentials. HTTPS (enabled by default for RWD, optional
for RHD) protects credentials in transit.

---

## 10. Latency

### 10.1 Pipeline Latency (measured)

Server-side pipeline latency from sensor capture to ring availability
is ~2ms average (measured with `ringdump main -l`):

```
--- latency ---
Min:  -1.3 ms    (jitter from frame timing)
Avg:   1.9 ms
Max:   5.3 ms
```

Full end-to-end breakdown:

| Stage | Latency |
|-------|---------|
| Sensor → ISP → Encoder → Ring | ~2ms |
| Ring → RTP packetization | <1ms |
| Network (wired LAN) | ~2ms |
| **Server total** | **~5ms** |
| WebRTC client (browser) | ~50ms |
| RTSP client jitter buffer | 100-500ms (client-dependent) |

### 10.2 Low-Latency Optimizations

The following are applied by default or configurable:

1. **ISP frame depth = 0** — frames delivered to encoder immediately,
   no ISP-side queuing (set in `rvd_pipeline.c`).

2. **Encoder immediate output** (`low_latency = true` in config) —
   sets `max_stream_cnt = 1` so the encoder releases each frame
   immediately instead of batching 2-4 frames. Saves ~40-120ms.

3. **TCP send buffer = 64KB** — reduced from 256KB. At 2Mbps, 256KB
   queues ~1 second of data in the kernel. 64KB = ~250ms. Configurable
   via `[rtsp] tcp_sndbuf`.

4. **Stale frame skip** — if the ring consumer (RSD/RWD) falls behind,
   it skips to the latest frame instead of playing through the backlog.
   Requests IDR after skipping. Prevents accumulated frames from adding
   multiple frame periods of latency.

5. **Futex-based ring wakeup** — producer wakes consumers instantly
   via `futex_wake()` on `write_seq`. No polling or sleep between
   frames.

6. **TCP_NODELAY** — set on all RTSP TCP connections to disable Nagle
   buffering.

### 10.3 Client-Side Tuning

Most perceived RTSP latency is from the client's jitter buffer:

```sh
# ffplay (~50ms)
ffplay -fflags nobuffer -flags low_delay -rtsp_transport udp rtsp://camera/stream0

# mpv (~50ms)
mpv --no-cache --untimed --profile=low-latency rtsp://camera/stream0

# VLC (~100ms with tuning, 300ms default)
vlc --network-caching=0 rtsp://camera/stream0
```

WebRTC (via RWD) has inherently low latency (~50ms total) since
browsers use minimal jitter buffering.

### 10.4 End-to-End Measurement (`rlatency`)

`rlatency` is a standalone RTSP client that measures true end-to-end
latency (sensor capture → network → receive) using RTCP Sender Report
NTP/RTP timestamp correlation per RFC 3550 §6.4.1.

How it works:
1. Connects via RTSP, receives RTP video packets + RTCP SRs over UDP
2. Each SR provides a mapping: `NTP_wall_clock ↔ RTP_timestamp`
3. For each received frame, maps its RTP timestamp to NTP time via
   the SR correlation: `frame_ntp = sr.ntp + (rtp_ts - sr.rtp_ts) / clock`
4. Latency = `local_time - frame_ntp`
5. Uses signed 32-bit RTP timestamp difference for wrap handling

Requirements: NTP-synchronized clocks on both camera and host.
Accuracy limited by NTP sync quality (~1-20ms). Relative measurements
(jitter, percentiles) are accurate regardless of clock offset.

```sh
rlatency rtsp://camera/stream0 -n 500
```

```
--- latency (500 frames) ---
  Min:     -14.94 ms    (negative = NTP offset)
  Avg:      -5.00 ms
  Max:      27.65 ms
  StdDev:   13.99 ms
  P50:     -10.84 ms
  P95:      24.34 ms
  P99:      27.21 ms
```

Adjusting for NTP offset (~14ms), real latency is ~5-27ms over wired
LAN with UDP transport.

### 10.5 Timing Architecture

**Clock sources:**

| Component | Clock | Used for |
|---|---|---|
| Video RTP | IMP encoder `stream.pack[0].timestamp` | Frame PTS (hardware capture time) |
| Audio RTP | `CLOCK_MONOTONIC` + synthetic cadence | Frame PTS (exact frame_samples/frame) |
| RTCP SR NTP | `CLOCK_MONOTONIC` + REALTIME epoch offset | NTP-RTP mapping for clients |
| Internal timing | `rss_timestamp_us()` = `CLOCK_MONOTONIC` | Stats, IDR throttle, idle detection |

**Design rationale**: Video uses IMP encoder timestamps for best precision
(0.18ms jitter on T31 — hardware capture time). Audio uses synthetic
cadence from `CLOCK_MONOTONIC` because: (a) IMP audio SDK timestamps
have ±20ms delivery jitter, (b) `IMP_System_GetTimeStamp()` may be in
a different clock domain from the encoder on some SoCs (especially after
a previous process calls `RebaseTimeStamp`), (c) synthetic cadence gives
σ=0.0ms audio jitter matching prudynt-t/live555.

**Per-client offsets**: Both video and audio per-client offsets are set on
first frame delivery, producing `client_ts = 0` at connect time. A
per-client monotonic guard (`last_video_client_ts`) prevents backward PTS
from offset resets after sendq flushes. The guard is never reset once set.

**Audio cadence**: Per-codec frame duration: 1024 samples (AAC), 960
(Opus), `length/2` (L16), `length` (G.711/PCMU/PCMA). First frame uses
`CLOCK_MONOTONIC` for initial alignment; subsequent frames increment by
exact `frame_samples`. This is the RFC-correct approach — RTP timestamps
reflect the sampling instant, and audio hardware samples at a constant
rate regardless of software delivery timing.

**A/V gating**: Audio delivery is gated on the first video keyframe
(`video_ts_base_set`) so both RTP timelines start together. A-V sync
accuracy depends on the delay between keyframe and first audio frame
(0-64ms, one audio frame duration).

**RTCP SR**: Enabled by default (`rtcp_sr` in `[rtsp]` config). Fires
every 5 seconds per track from the video/audio send path, first SR
~1s after PLAY (RFC 3550 recommends ~5s; the old 30s cadence missed
every NVR probe window). NTP timestamp derived from `CLOCK_MONOTONIC`
with a one-time offset to NTP epoch (thread-safe via `pthread_once`).
RTP timestamp extrapolated to the SR send instant via
`last_send_time_us` per RFC 3550 §6.4.1. NVR-side ffmpeg uses the SR
NTP<->RTP pair to align audio against video when SRs are present.
The audio RTP timeline itself is a smooth frame-cadence counter
steered toward ring capture time (snap forward on >4-frame gaps,
re-anchor if ring time regresses, 1ms nudge inside the band), so it
stays wall-true even for clients that never see SRs — notably go2rtc,
which strips RTCP SRs and RTP-Info from its restream (Frigate's
standard topology). Bench-proven on T23 with an injected +5000ppm
source-clock error: recordings via go2rtc with SRs off measure ~0ppm.
Cross-track SR mapping consistent to ~-30..-50ms (known audio
pipeline latency), rsd CPU unchanged while streaming.

**Measured results (T31 ethernet, 120s):**

| Metric | prudynt-t (live555) | Raptor |
|---|---|---|
| Video σ | 0.01ms | 0.18ms |
| Video backward | 0 | 0 |
| Video long gaps | 0 | 0 |
| Audio σ | 0.0ms | ~1.5ms |
| Eff FPS | 30.00 | 30.02 |

---

## 11. JPEG Encoding

### 11.1 Dynamic Buffer Sizing

RHD and ringdump size their read buffers dynamically from
`ring->data_size` — the full data region size reported in the SHM ring
header — rather than using a hardcoded constant.

This handles night mode, where high-gain JPEG frames can reach 270KB or
more. A previously hardcoded 256KB buffer silently truncated these
frames. The correct approach is to allocate `data_size` bytes (the
maximum any single frame can occupy) as the read buffer.

The same applies to ringdump: its per-frame copy buffer is sized from
`rss_ring_get_header(ring)->data_size` so it can always hold the
largest frame the producer can write.

### 11.2 On-Demand Encoding (JPEG Idle)

JPEG channels share encoder groups with H.264 on the Ingenic VPU.
Active JPEG encoding forces IDR resets on the H.264 channel, which on
T20 halves the main stream FPS from 28+ to ~14 fps. Other SoCs are
less affected but still pay a VPU cost.

The `[jpeg] idle = true` config (default) makes JPEG encoding on-demand:

- **Pipeline init**: JPEG encoder channels are created and registered
  into encoder groups, but `enc_start` is NOT called. The ring is
  created normally.
- **Encoder thread**: Checks `rss_ring_reader_count()` each iteration.
  If 0, sleeps 100ms and skips `enc_poll`. If > 0, calls `enc_start`
  (if not already started) and enters the normal encode loop.
- **Consumer lifecycle**: RHD calls `rss_ring_acquire()` when MJPEG
  clients connect or snapshot requests arrive, and `rss_ring_release()`
  when they disconnect or complete. ringdump acquires on open, releases
  on close.
- **Crash recovery**: Every 10s, the encoder thread calls
  `rss_ring_reap_dead_readers()` which checks stored PIDs via
  `kill(pid, 0)`. Dead PIDs are cleared and `reader_count` is
  reconciled to match live PIDs. Handles SIGKILL, crashes, and
  orphaned counts. Maximum 10s window of unnecessary encoding after
  a consumer crash.
- **Config**: Set `[jpeg] idle = false` for always-on JPEG encoding
  (legacy behavior, encoder starts at pipeline init).

---

## 12. Verified Platforms

The following SoC and sensor combinations have been confirmed working
end-to-end (RVD + RAD + RSD + ROD + RHD + RMR; stream plays in ffplay,
fMP4 recording verified):

| SoC | SDK Generation | Sensor | RAM | Status |
|-----|---------------|--------|-----|--------|
| T20 | Old SDK (XB1) | jxf23 | 64MB | Confirmed working (H.264 only) |
| T23DL | Old SDK (XB1) | jxh63p | 32MB | Confirmed working (720p, auto-ring sizing) |
| T30 | Old SDK (XB1) | sc1235 | 128MB | Confirmed working (H.265 + H.264) |
| T31 | New SDK (XB2) | gc2053 | 128MB | Confirmed working (primary target) |
| T40 | IMPVI SDK (XB2) | imx307 | 128MB | Confirmed build (AWB via SetAwbAttr) |
| T41 | IMPVI SDK (XB2) | gc4023 | 128MB | Confirmed working (2560x1440, dual-stream) |

T20 uses the old SDK HAL path. Notably it has no H265 encoder
and no dynamic bitrate support; RVD falls back to H264 and logs a
warning if H265 is requested in config. All consumer daemons are
codec-agnostic and work without modification.

T23DL is the most constrained platform (32MB RAM, 10MB rmem). IVDC is
required for dual-stream — without it the second framesource channel
fails to allocate. Confirmed running RVD+RSD+RAD with main 720p +
sub 320x176 + audio, ~3.8MB total raptor memory.

T41 uses the IMPVI SDK (XB2 generation). It does not need the uclibc
shim library — native uclibc libs work directly, and linking the shim
causes crashes. The Makefile auto-detects shim availability and skips
it on T40/T41. T41 requires additional sensor config fields
(`default_boot`, `mclk`, `video_interface`) and uses `[stream0]`
config values as sensor resolution fallback since `/proc/jz/sensor`
is not available.

### 11.1 T20 FPS Characteristics

On T20, JPEG encoder channels are the primary fps bottleneck due to the
SDK's shared encoder resource model:

| Configuration | Measured FPS |
|---------------|-------------|
| No JPEG channels | 30 fps |
| 1 JPEG channel (`jpeg0_enabled=true`, `jpeg1_enabled=false`) | ~25 fps |
| 2 JPEG channels (`jpeg0_enabled=true`, `jpeg1_enabled=true`) | ~23 fps |
| OSD enabled (any config) | no fps impact |

T31 runs full 30fps with all channels (both JPEG + OSD) enabled
simultaneously. Users on T20 who do not need sub-stream JPEG snapshots
should set `jpeg1_enabled = false` in `[jpeg]` config to recover the
lost frames.

Sensor FPS auto-detection reads `/proc/jz/sensor/max_fps` on startup.
Set `fps = 0` (default) in `[sensor]` to use the auto-detected value,
or set a specific integer to override.

### 11.2 T41 gc4023 FPS Characteristics

The gc4023 sensor on T41 reports 25fps capability but measures ~19fps
in low-light conditions. This is a sensor-level limitation — AE
(auto-exposure) integration time at low light produces ~54ms frame
intervals. Increasing ambient light recovers full frame rate. This is
not an encoder or OSD bottleneck — the ISP frame counter (`isp-w02`)
confirms the reduced rate originates at the sensor.
