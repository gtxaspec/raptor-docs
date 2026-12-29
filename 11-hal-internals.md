# 11 -- HAL Internal Implementation Guide

This document tells an implementer **how** to write the per-SoC HAL code for the Raptor Streaming System. It covers macro definitions, file organization, and the concrete translation patterns for every area where the Ingenic SDK diverges across SoC generations.

---

## 1. SDK Generation Macros

The build system defines exactly one `PLATFORM_*` macro per target. The HAL uses these to derive generation-level macros that group SoCs by API compatibility.

```c
/* ── Per-SoC platform macros (set by build system, exactly one defined) ── */
// PLATFORM_T20  PLATFORM_T21  PLATFORM_T23  PLATFORM_T30
// PLATFORM_T31  PLATFORM_T32  PLATFORM_T40  PLATFORM_T41

/* ── SDK generation macros (derived, used by HAL internals) ── */

#if defined(PLATFORM_T20) || defined(PLATFORM_T21) || \
    defined(PLATFORM_T23) || defined(PLATFORM_T30)
  #define HAL_OLD_SDK       /* Old-style encoder structs, scalar ISP tuning */
#endif

#if defined(PLATFORM_T31) || defined(PLATFORM_T32) || \
    defined(PLATFORM_T40) || defined(PLATFORM_T41)
  #define HAL_NEW_SDK       /* New-style encoder structs, unified RC */
#endif

#if defined(PLATFORM_T40) || defined(PLATFORM_T41)
  #define HAL_IMPVI_SDK     /* ISP functions take IMPVI_NUM first param */
#endif
```

### Additional fine-grained guards used within the HAL

```c
/* T32 is a hybrid: new-style encoder internals but old-style type name */
#if defined(PLATFORM_T32)
  #define HAL_HYBRID_SDK
#endif

/* ISP tuning functions that take pointer args (not scalar) */
#if defined(PLATFORM_T32) || defined(PLATFORM_T40) || defined(PLATFORM_T41)
  #define HAL_ISP_PTR_ARGS
#endif

/* Extended OSD region types (enum values shifted) */
#if defined(PLATFORM_T23) || defined(PLATFORM_T32) || \
    defined(PLATFORM_T40) || defined(PLATFORM_T41)
  #define HAL_EXTENDED_OSD
#endif

/* Multi-sensor support via IMPVI_NUM parameter */
#if defined(PLATFORM_T32) || defined(PLATFORM_T40) || defined(PLATFORM_T41)
  #define HAL_MULTI_SENSOR
#endif
```

### Rationale

Seven derived macros cover the branching. The generation macros are NOT mutually exclusive — a SoC may have multiple macros active:

| Macro | SoCs | What it means |
|-------|------|---------------|
| `HAL_OLD_SDK` | T20, T21, T23, T30 | Old encoder structs (`IMPEncoderCHNAttr`), per-codec RC unions (`attrH264Cbr`), packs with direct `virAddr`, old RC mode enums (`ENC_RC_MODE_*`) |
| `HAL_NEW_SDK` | T31, T32, T40, T41 | Has `SetDefaultParam()`, `IMPEncoderProfile` enum. **But T32 is a hybrid** — it uses old struct names, old RC enum names, old pack access, no `gopAttr`. Always check `PLATFORM_T32` explicitly. |
| `HAL_IMPVI_SDK` | T40, T41 | ISP tuning functions take `IMPVI_NUM` as first parameter, all args become pointers |
| `HAL_HYBRID_SDK` | T32 only | New SDK `SetDefaultParam`, but old RC enum names (`ENC_RC_MODE_*` not `IMP_ENC_RC_MODE_*`), old pack access (direct `virAddr`), no `gopAttr`, old struct name `IMPEncoderCHNAttr` |
| `HAL_ISP_PTR_ARGS` | T32, T40, T41 | ISP tuning setters take pointer args (`unsigned char *bright`) not scalars |
| `HAL_EXTENDED_OSD` | T23, T32, T40, T41 | OSD enum values shifted (BITMAP=5 not 3, COVER=6 not 4, PIC=7 not 5) |
| `HAL_MULTI_SENSOR` | T32, T40, T41 | `IMP_ISP_AddSensor(IMPVI_NUM, ...)`, extended `IMPSensorInfo` with `sensor_id`, `video_interface`, `mclk` |

**Key nuance: T32 is the hardest SoC to handle.** It has `HAL_NEW_SDK` set (for `SetDefaultParam`), but its encoder and pack access behave like old SDK. The code uses `!defined(PLATFORM_T32)` guards extensively within `HAL_NEW_SDK` blocks. When adding new encoder code, always test T32 separately.

Per-SoC macro matrix:

| Macro | T20 | T21 | T23 | T30 | T31 | T32 | T40 | T41 |
|-------|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| `HAL_OLD_SDK` | Y | Y | Y | Y | | | | |
| `HAL_NEW_SDK` | | | | | Y | Y | Y | Y |
| `HAL_IMPVI_SDK` | | | | | | | Y | Y |
| `HAL_HYBRID_SDK` | | | | | | Y | | |
| `HAL_ISP_PTR_ARGS` | | | | | | Y | Y | Y |
| `HAL_EXTENDED_OSD` | | | Y | | | Y | Y | Y |
| `HAL_MULTI_SENSOR` | | | | | | Y | Y | Y |

---

## 2. File Organization

The HAL uses a per-module layout where every source file is compiled
for all platforms. Cross-SoC differences are handled by `#ifdef
PLATFORM_*` guards within each file:

```
raptor-hal/src/
    hal_common.c       # rss_hal_create/destroy, multi-sensor dispatch, shared utils
    hal_encoder.c      # encoder create/destroy/poll/get_frame, stream pack access
    hal_framesource.c  # framesource create/enable/disable, rotation, crop
    hal_isp.c          # ISP tuning (per-SoC signature dispatch via #ifdef)
    hal_audio.c        # audio input/output pipeline, AGC, NS, AEC
    hal_osd.c          # OSD region lifecycle, enum translation per generation
    hal_gpio.c         # GPIO and IR-cut control
    hal_ivs.c          # IVS motion/person detection pipeline
    hal_dmic.c         # digital microphone subsystem
    hal_caps.c         # per-SoC capability tables (static const structs)
    hal_memory.c       # DMA memory management (alloc, free, cache flush)
```

All 11 files compile for every target. The `Makefile` is trivial:

```makefile
HAL_SRCS = $(wildcard src/*.c)
```

Per-SoC divergences live inside each file as `#ifdef PLATFORM_T31` /
`PLATFORM_T40` blocks. Runtime dispatch uses the `uses_new_sdk` and
`uses_impvi` bools in `rss_hal_caps_t` rather than compile-time
generation macros.

---

## 3. Encoder Channel Creation

This is the most complex translation in the HAL. The channel attribute structs are completely different between Old and New SDK.

### 3.1 Old SDK Channel Creation (T20, T21, T23, T30)

```c
int hal_encoder_create_channel(int chn, const rss_encoder_config_t *cfg) {
    IMPEncoderCHNAttr chnAttr;
    memset(&chnAttr, 0, sizeof(chnAttr));

    /* Encoder attributes */
    chnAttr.encAttr.enType    = cfg->payload_type;    /* PT_H264, PT_JPEG, PT_H265 */
    chnAttr.encAttr.bufSize   = cfg->buf_size;        /* 0 = auto */
    chnAttr.encAttr.profile   = cfg->profile;         /* 0=baseline, 1=main, 2=high */
    chnAttr.encAttr.picWidth  = cfg->width;
    chnAttr.encAttr.picHeight = cfg->height;

    /* Rate control -- per-codec union */
    chnAttr.rcAttr.outFrmRate.frmRateNum = cfg->fps_num;
    chnAttr.rcAttr.outFrmRate.frmRateDen = cfg->fps_den;
    chnAttr.rcAttr.maxGop = cfg->gop;

    switch (cfg->rc_mode) {
    case RSS_RC_CBR:
        chnAttr.rcAttr.attrRcMode.rcMode = ENC_RC_MODE_CBR;
        if (cfg->payload_type == PT_H264) {
            chnAttr.rcAttr.attrRcMode.attrH264Cbr.outBitRate = cfg->bitrate;
            chnAttr.rcAttr.attrRcMode.attrH264Cbr.maxQp = cfg->max_qp;
            chnAttr.rcAttr.attrRcMode.attrH264Cbr.minQp = cfg->min_qp;
        }
        break;
    case RSS_RC_VBR:
        chnAttr.rcAttr.attrRcMode.rcMode = ENC_RC_MODE_VBR;
        /* ... fill attrH264Vbr / attrH265Vbr ... */
        break;
    case RSS_RC_SMART:
        chnAttr.rcAttr.attrRcMode.rcMode = ENC_RC_MODE_SMART;
        /* ... fill attrH264Smart / attrH265Smart ... */
        break;
    }

    return IMP_Encoder_CreateChn(chn, &chnAttr);
}
```

### 3.2 New SDK Channel Creation (T31, T40, T41)

```c
int hal_encoder_create_channel(int chn, const rss_encoder_config_t *cfg) {
    IMPEncoderChnAttr chnAttr;
    memset(&chnAttr, 0, sizeof(chnAttr));

    /* Use SetDefaultParam to pre-fill sensible defaults */
    IMPEncoderProfile profile = hal_translate_profile(cfg->codec, cfg->profile);
    IMPEncoderRcMode rc = hal_translate_rc_mode(cfg->rc_mode);

    IMP_Encoder_SetDefaultParam(
        &chnAttr, profile, rc,
        cfg->width, cfg->height,
        cfg->fps_num, cfg->fps_den,
        cfg->gop,
        cfg->max_same_scene_count,  /* 2 on T31/T40/T41 */
        cfg->initial_qp,
        cfg->bitrate
    );

    /* Override specific fields as needed */
    chnAttr.rcAttr.attrRcMode.attrCbr.iMinQP = cfg->min_qp;
    chnAttr.rcAttr.attrRcMode.attrCbr.iMaxQP = cfg->max_qp;

    /* GOP attributes (separate struct on new SDK) */
    chnAttr.gopAttr.uGopCtrlMode = IMP_ENC_GOP_CTRL_MODE_DEFAULT;
    chnAttr.gopAttr.uGopLength   = cfg->gop;

    return IMP_Encoder_CreateChn(chn, &chnAttr);
}
```

### 3.3 T32 Hybrid Path

T32 uses the old type name `IMPEncoderCHNAttr` but the new internal struct layout (`IMPEncoderEncAttr`, `IMPEncoderGopAttr`). Its `SetDefaultParam` takes `uBufSize` instead of `uMaxSameSenceCnt`:

```c
#if defined(PLATFORM_T32)
    IMP_Encoder_SetDefaultParam(
        &chnAttr, profile, rc,
        cfg->width, cfg->height,
        cfg->fps_num, cfg->fps_den,
        cfg->gop,
        cfg->buf_size,           /* uBufSize -- T32 only */
        cfg->initial_qp,
        cfg->bitrate
    );
#endif
```

### 3.4 Struct Field Mapping

| Old SDK Field | New SDK Field | Notes |
|---|---|---|
| `encAttr.enType` (IMPPayloadType) | `encAttr.eProfile` (IMPEncoderProfile) | Composite: `(type << 24) \| profile_idc` |
| `encAttr.picWidth` (uint32_t) | `encAttr.uWidth` (uint16_t) | Width narrowed |
| `encAttr.picHeight` (uint32_t) | `encAttr.uHeight` (uint16_t) | Height narrowed |
| `encAttr.bufSize` (uint32_t) | Absent (T31/T40), present (T41) | T41 added it back |
| `encAttr.profile` (uint32_t) | Embedded in `eProfile` | See profile encoding |
| `rcAttr.outFrmRate` (first field) | `rcAttr.outFrmRate` (second field) | Order swapped in new SDK |
| `rcAttr.maxGop` | `gopAttr.uGopLength` | Moved to separate struct |
| `ENC_RC_MODE_CBR` (=1) | `IMP_ENC_RC_MODE_CBR` (=0x1) | Same value, different name |
| `ENC_RC_MODE_VBR` (=2) | `IMP_ENC_RC_MODE_VBR` (=0x2) | Same value, different name |
| `ENC_RC_MODE_SMART` (=3) | N/A | Replaced by `CAPPED_VBR` (0x4) / `CAPPED_QUALITY` (0x8) |
| Per-codec RC: `attrH264Cbr` | Unified: `attrCbr` | Codec-agnostic on new SDK |

### 3.5 RC Mode Translation

```c
static IMPEncoderRcMode hal_translate_rc_mode(rss_rc_mode_t mode) {
#if defined(HAL_NEW_SDK)
    switch (mode) {
    case RSS_RC_FIXQP:  return IMP_ENC_RC_MODE_FIXQP;
    case RSS_RC_CBR:    return IMP_ENC_RC_MODE_CBR;
    case RSS_RC_VBR:    return IMP_ENC_RC_MODE_VBR;
    case RSS_RC_SMART:  return IMP_ENC_RC_MODE_CAPPED_VBR;   /* best equivalent */
    default:            return IMP_ENC_RC_MODE_VBR;
    }
#else
    switch (mode) {
    case RSS_RC_FIXQP:  return ENC_RC_MODE_FIXQP;
    case RSS_RC_CBR:    return ENC_RC_MODE_CBR;
    case RSS_RC_VBR:    return ENC_RC_MODE_VBR;
    case RSS_RC_SMART:  return ENC_RC_MODE_SMART;
    default:            return ENC_RC_MODE_CBR;
    }
#endif
}
```

### 3.6 Profile Translation

```c
static IMPEncoderProfile hal_translate_profile(rss_codec_t codec, int profile) {
#if defined(HAL_NEW_SDK)
    switch (codec) {
    case RSS_CODEC_H264:
        if (profile == 0) return IMP_ENC_PROFILE_AVC_BASELINE;
        if (profile == 1) return IMP_ENC_PROFILE_AVC_MAIN;
        return IMP_ENC_PROFILE_AVC_HIGH;
    case RSS_CODEC_H265:
        return IMP_ENC_PROFILE_HEVC_MAIN;
    case RSS_CODEC_JPEG:
        return IMP_ENC_PROFILE_JPEG;
    }
#else
    /* Old SDK uses enType + profile integer separately */
    /* This function is not used on old SDK path */
    (void)codec; (void)profile;
    return 0;
#endif
}
```

### 3.7 GOP Attribute Setup (New SDK Only)

On old SDK, GOP is set via `rcAttr.maxGop` (a simple integer). On new SDK, it is a separate struct:

```c
#if defined(HAL_NEW_SDK)
static void hal_set_gop_attr(IMPEncoderGopAttr *gop, int gop_length) {
    gop->uGopCtrlMode  = IMP_ENC_GOP_CTRL_MODE_DEFAULT;  /* 0x02 */
    gop->uGopLength    = gop_length;
    gop->uNumB         = 0;
    gop->bEnableLT     = false;
    gop->uFreqLT       = 0;
    gop->bLTRC         = false;
    gop->uMaxSameSenceCnt = 2;
}
#endif
```

---

## 4. Stream Pack Abstraction

The data access pattern for encoded frames is fundamentally different between the two SDK generations. This is the most critical correctness concern in the HAL.

### 4.1 Old SDK Pack Access (T20, T21, T23, T30)

Each pack carries its own virtual address. Data is contiguous.

```c
static int hal_fill_frame_old(const IMPEncoderStream *stream, rss_frame_t *frame) {
    uint8_t *dst = frame->data;
    uint32_t total = 0;

    for (uint32_t i = 0; i < stream->packCount; i++) {
        uint8_t *src = (uint8_t *)stream->pack[i].virAddr;
        uint32_t len = stream->pack[i].length;

        memcpy(dst, src, len);
        dst += len;
        total += len;
    }

    frame->size = total;
    frame->timestamp = stream->pack[0].timestamp;

    /* NAL type for keyframe detection */
    frame->nal_type = stream->pack[0].dataType.h264Type;
    return 0;
}
```

### 4.2 New SDK Pack Access (T31, T32, T40, T41)

Packs have an `offset` into a shared stream buffer. The buffer is a ring buffer and data can wrap around `streamSize`.

```c
static int hal_fill_frame_new(const IMPEncoderStream *stream, rss_frame_t *frame) {
    uint8_t *dst = frame->data;
    uint8_t *base = (uint8_t *)stream->virAddr;
    uint32_t buf_size = stream->streamSize;
    uint32_t total = 0;

    for (uint32_t i = 0; i < stream->packCount; i++) {
        uint32_t off = stream->pack[i].offset;
        uint32_t len = stream->pack[i].length;

        if (off + len <= buf_size) {
            /* Contiguous -- no wrap */
            memcpy(dst, base + off, len);
        } else {
            /* Ring-buffer wrap: copy in two parts */
            uint32_t part1 = buf_size - off;
            uint32_t part2 = len - part1;
            memcpy(dst, base + off, part1);
            memcpy(dst + part1, base, part2);
        }

        dst += len;
        total += len;
    }

    frame->size = total;
    frame->timestamp = stream->pack[0].timestamp;

    /* NAL type -- field name changed */
    frame->nal_type = stream->pack[0].nalType.h264NalType;
    return 0;
}
```

### 4.3 Unified HAL Entry Point

```c
int hal_encoder_get_frame(int chn, rss_frame_t *frame) {
    IMPEncoderStream stream;
    int ret;

    ret = IMP_Encoder_PollingStream(chn, 1000);
    if (ret < 0) return ret;

    ret = IMP_Encoder_GetStream(chn, &stream, 1);
    if (ret < 0) return ret;

#if defined(HAL_OLD_SDK)
    ret = hal_fill_frame_old(&stream, frame);
#else
    ret = hal_fill_frame_new(&stream, frame);
#endif

    IMP_Encoder_ReleaseStream(chn, &stream);
    return ret;
}
```

### 4.4 NAL Type Field Mapping

| Aspect | Old SDK | New SDK |
|---|---|---|
| Union type | `IMPEncoderDataType` | `IMPEncoderNalType` |
| H.264 member | `pack.dataType.h264Type` | `pack.nalType.h264NalType` |
| H.265 member | `pack.dataType.h265Type` | `pack.nalType.h265NalType` |
| Slice type | Not available | `pack.sliceType` |
| IDR enum value | `IMP_H264_NAL_SLICE_IDR` | `IMP_H264_NAL_SLICE_IDR` (same) |

The NAL enum values are identical across all SoCs. Only the struct access path changes.

---

## 5. ISP Tuning Dispatch

ISP tuning functions have a three-generation signature evolution. This is the widest branching point in the HAL.

### 5.1 The Three Signatures

**Gen1 (T20, T21, T30):** Scalar value, no IMPVI_NUM.
```c
int IMP_ISP_Tuning_SetBrightness(unsigned char bright);
int IMP_ISP_Tuning_GetBrightness(unsigned char *pbright);
```

**Gen2 (T23, T31):** Still scalar, no IMPVI_NUM. Functionally identical to Gen1 for basic tuning (brightness, contrast, etc.). Some functions are renamed (e.g., `SetHVFLIP` replaces `SetISPHflip` + `SetISPVflip`).
```c
int IMP_ISP_Tuning_SetBrightness(unsigned char bright);   /* same as Gen1 */
int IMP_ISP_Tuning_GetBrightness(unsigned char *pbright);
```

**Gen3 (T32, T40, T41):** IMPVI_NUM + pointer argument.
```c
int32_t IMP_ISP_Tuning_SetBrightness(IMPVI_NUM num, unsigned char *bright);
int32_t IMP_ISP_Tuning_GetBrightness(IMPVI_NUM num, unsigned char *pbright);
```

### 5.2 HAL Wrapper Pattern

Every basic tuning function follows this exact pattern:

```c
int hal_isp_set_brightness(int vi_num, unsigned char val) {
#if defined(PLATFORM_T32) || defined(PLATFORM_T40) || defined(PLATFORM_T41)
    /* Gen3: IMPVI_NUM + pointer */
    return IMP_ISP_Tuning_SetBrightness((IMPVI_NUM)vi_num, &val);
#else
    /* Gen1/Gen2: scalar, ignore vi_num */
    (void)vi_num;
    return IMP_ISP_Tuning_SetBrightness(val);
#endif
}

int hal_isp_get_brightness(int vi_num, int *val) {
    unsigned char v = 0;
    int ret;
#if defined(PLATFORM_T32) || defined(PLATFORM_T40) || defined(PLATFORM_T41)
    ret = IMP_ISP_Tuning_GetBrightness((IMPVI_NUM)vi_num, &v);
#else
    (void)vi_num;
    ret = IMP_ISP_Tuning_GetBrightness(&v);
#endif
    *val = v;   /* the getters write an int: RSS_ISP_AUTO does not fit a byte */
    return ret;
}
```

This pattern applies identically to: `SetContrast`, `SetSaturation`, `SetSharpness`, `SetBcshHue`.

### 5.3 Hue Special Case

`SetBcshHue` is only available on T23, T31, T32, T40, T41 (not T20, T21, T30):

```c
int hal_isp_set_hue(int vi_num, unsigned char val) {
#if defined(PLATFORM_T32) || defined(PLATFORM_T40) || defined(PLATFORM_T41)
    return IMP_ISP_Tuning_SetBcshHue((IMPVI_NUM)vi_num, &val);
#elif defined(PLATFORM_T23) || defined(PLATFORM_T31)
    (void)vi_num;
    return IMP_ISP_Tuning_SetBcshHue(val);
#else
    (void)vi_num; (void)val;
    return -1;  /* not supported on T20/T21/T30 */
#endif
}
```

### 5.4 Flip/Mirror Dispatch

The flip API has the most variation of any ISP function across generations:

```c
int hal_isp_set_flip(int vi_num, int hflip, int vflip) {
    int mode;
    if (hflip && vflip)      mode = 3;  /* HV */
    else if (hflip)          mode = 1;  /* H only */
    else if (vflip)          mode = 2;  /* V only */
    else                     mode = 0;  /* normal */

#if defined(PLATFORM_T20) || defined(PLATFORM_T30)
    /* Separate H + V + combined HVflip */
    (void)vi_num;
    IMPISPTuningOpsMode h = hflip ? IMPISP_TUNING_OPS_MODE_ENABLE
                                  : IMPISP_TUNING_OPS_MODE_DISABLE;
    IMPISPTuningOpsMode v = vflip ? IMPISP_TUNING_OPS_MODE_ENABLE
                                  : IMPISP_TUNING_OPS_MODE_DISABLE;
    IMP_ISP_Tuning_SetISPHflip(h);
    return IMP_ISP_Tuning_SetISPVflip(v);

#elif defined(PLATFORM_T21)
    /* Separate H + V, no combined function */
    (void)vi_num;
    IMPISPTuningOpsMode h = hflip ? IMPISP_TUNING_OPS_MODE_ENABLE
                                  : IMPISP_TUNING_OPS_MODE_DISABLE;
    IMPISPTuningOpsMode v = vflip ? IMPISP_TUNING_OPS_MODE_ENABLE
                                  : IMPISP_TUNING_OPS_MODE_DISABLE;
    int ret = IMP_ISP_Tuning_SetISPHflip(h);
    if (ret) return ret;
    return IMP_ISP_Tuning_SetISPVflip(v);

#elif defined(PLATFORM_T23) || defined(PLATFORM_T31)
    /* Combined HVFLIP with IMPISPHVFLIP enum */
    (void)vi_num;
    IMPISPHVFLIP hvflip = (IMPISPHVFLIP)mode;
    return IMP_ISP_Tuning_SetHVFLIP(hvflip);

#elif defined(PLATFORM_T40)
    /* IMPVI_NUM + IMPISPHVFLIP pointer */
    IMPISPHVFLIP hvflip = (IMPISPHVFLIP)mode;
    return IMP_ISP_Tuning_SetHVFLIP((IMPVI_NUM)vi_num, &hvflip);

#elif defined(PLATFORM_T32) || defined(PLATFORM_T41)
    /* IMPVI_NUM + IMPISPHVFLIPAttr struct pointer */
    IMPISPHVFLIPAttr attr = {0};
    attr.sensor_mode = (IMPISPHVFLIP)mode;
    attr.isp_mode[0] = (IMPISPHVFLIP)mode;
    return IMP_ISP_Tuning_SetHVFLIP((IMPVI_NUM)vi_num, &attr);
#endif
}
```

### 5.5 Sensor FPS Dispatch

```c
int hal_isp_set_fps(int vi_num, uint32_t fps_num, uint32_t fps_den) {
#if defined(PLATFORM_T20) || defined(PLATFORM_T21) || \
    defined(PLATFORM_T23) || defined(PLATFORM_T30) || defined(PLATFORM_T31)
    (void)vi_num;
    return IMP_ISP_Tuning_SetSensorFPS(fps_num, fps_den);

#elif defined(PLATFORM_T40)
    return IMP_ISP_Tuning_SetSensorFPS((IMPVI_NUM)vi_num, &fps_num, &fps_den);

#elif defined(PLATFORM_T32) || defined(PLATFORM_T41)
    IMPISPSensorFps fps = { .num = fps_num, .den = fps_den };
    return IMP_ISP_Tuning_SetSensorFPS((IMPVI_NUM)vi_num, &fps);
#endif
}
```

---

## 6. Sensor Init Sequence

### 6.1 IMPSensorInfo Construction

The sensor info struct grows across generations. The HAL abstracts this with a common config struct:

```c
typedef struct {
    const char *name;           /* sensor driver name */
    uint16_t    i2c_addr;       /* 7-bit I2C address */
    int         i2c_adapter;    /* I2C adapter number */
    uint16_t    sensor_id;      /* T23/T32/T40/T41 only */
    int         rst_gpio;       /* reset GPIO */
    int         pwdn_gpio;      /* powerdown GPIO */
    int         vin_type;       /* MIPI CSI0/CSI1/DVP -- T32/T40/T41 */
    int         mclk;           /* MCLK0/MCLK1/MCLK2 -- T32/T40/T41 */
    int         default_boot;   /* T32/T40/T41 */
} hal_sensor_config_t;
```

Translation to `IMPSensorInfo`:

```c
static void hal_fill_sensor_info(IMPSensorInfo *info, const hal_sensor_config_t *cfg) {
    memset(info, 0, sizeof(*info));
    strncpy(info->name, cfg->name, sizeof(info->name) - 1);
    info->cbus_type = TX_SENSOR_CONTROL_INTERFACE_I2C;
    strncpy(info->i2c.type, cfg->name, sizeof(info->i2c.type) - 1);
    info->i2c.addr = cfg->i2c_addr;
    info->i2c.i2c_adapter_id = cfg->i2c_adapter;

#if defined(PLATFORM_T23)
    info->sensor_id = cfg->sensor_id;
#endif

#if defined(PLATFORM_T32) || defined(PLATFORM_T40) || defined(PLATFORM_T41)
    info->rst_gpio   = cfg->rst_gpio;       /* int on T32+ */
    info->pwdn_gpio  = cfg->pwdn_gpio;
    info->sensor_id  = cfg->sensor_id;
    info->video_interface = (IMPSensorVinType)cfg->vin_type;
    info->mclk       = (IMPSensorMclk)cfg->mclk;
    info->default_boot = cfg->default_boot;
#else
    info->rst_gpio   = (unsigned short)cfg->rst_gpio;   /* unsigned short on T20-T31 */
    info->pwdn_gpio  = (unsigned short)cfg->pwdn_gpio;
#endif
}
```

### 6.2 Init Ordering

The ISP and System init sequence is the same across all SoCs, but `AddSensor` signatures differ:

```
1. IMP_ISP_Open()
2. hal_isp_add_sensor(vi_num, cfg)      -- fills IMPSensorInfo, calls IMP_ISP_AddSensor
3. IMP_ISP_EnableSensor(...)            -- IMPVI_NUM on T32/T40/T41
4. IMP_System_Init()
5. IMP_ISP_EnableTuning()               -- must be after System_Init
```

### 6.3 AddSensor Signature Differences

```c
int hal_isp_add_sensor(int vi_num, const hal_sensor_config_t *cfg) {
    IMPSensorInfo info;
    hal_fill_sensor_info(&info, cfg);

#if defined(PLATFORM_T32) || defined(PLATFORM_T40) || defined(PLATFORM_T41)
    return IMP_ISP_AddSensor((IMPVI_NUM)vi_num, &info);
#else
    (void)vi_num;
    return IMP_ISP_AddSensor(&info);
#endif
}
```

Similarly for `EnableSensor`, `DisableSensor`, `DelSensor`.

---

## 7. OSD Enum Value Mapping

The OSD region type enum undergoes a value shift between classic and extended SDK. This is a silent data corruption risk if the wrong values are used.

### 7.1 Enum Values

| Region Type | Classic (T20/T21/T30) | T31 | Extended (T23/T32/T40/T41) |
|---|---|---|---|
| INV | 0 | 0 | 0 |
| LINE | 1 | 1 | HORIZONTAL=1, VERTICAL=2, SLASH=9 |
| RECT | 2 | 2 | 3 |
| BITMAP | **3** | **3** | **5** |
| COVER | **4** | **4** | **6** |
| PIC | **5** | **5** | **7** |
| PIC_RMEM | N/A | 6 | 8 |
| FOUR_CORNER_RECT | N/A | N/A | 4 |
| ISP types | N/A | N/A | 10, 11, 12 |
| MOSAIC | N/A | N/A | 13 |

### 7.2 HAL Translation

```c
static IMPOsdRgnType hal_translate_osd_type(rss_osd_type_t type) {
    switch (type) {
    case RSS_OSD_PIC:
#if defined(HAL_EXTENDED_OSD)
        return OSD_REG_PIC;         /* value 7 on extended SDK */
#else
        return OSD_REG_PIC;         /* value 5 on classic/T31 SDK */
#endif
        /* Both use the OSD_REG_PIC symbol but the numeric value differs.
         * The HAL must use the symbol, not a hardcoded integer. */

    case RSS_OSD_COVER:
        return OSD_REG_COVER;       /* value 4 classic, 6 extended */

    case RSS_OSD_RECT:
        return OSD_REG_RECT;        /* value 2 classic, 3 extended */

    case RSS_OSD_MOSAIC:
#if defined(HAL_EXTENDED_OSD)
        return OSD_REG_MOSAIC;      /* value 13, extended only */
#else
        return (IMPOsdRgnType)-1;   /* not supported */
#endif

    default:
        return OSD_REG_INV;
    }
}
```

The key safety rule: **always use the enum symbol, never a hardcoded integer.** The compiler resolves the correct value per SDK.

### 7.3 ISP OSD Struct Differences

The `IMPIspOsdAttrAsm` type wraps platform-specific structs that vary across SoCs:

| Aspect | T23 (1.3.0) | T32 (1.0.6) / T41 (1.2.5) | T40 (1.3.1) |
|--------|-------------|---------------------------|-------------|
| Single attr type | `IMPISPOSDSingleAttr` | `IMPISPOSDSingleAttr` | `IMPISPSingleOSDAttr` |
| `chx` field | Yes | No | Yes |
| `sensornum` field | Yes | No | No |
| Channel attrs | Nested `chnOSDAttr` | Nested `chnOSDAttr` | Flat (`osd_type`, `osd_argb_type`, `osd_pixel_alpha_disable`) |
| Picture handle | `pic.pinum` | `pic.pinum` | `pic_num` (top-level) |

The HAL branches on platform defines for struct field access. Common `pic` fields (`osd_left`, `osd_top`, `osd_width`, `osd_height`, `osd_image`, `osd_stride`) are the same across all platforms.

ISP OSD mask/cover (`hal_isp_osd_set_mask`): implemented for all ISP OSD platforms. T23/T32 use `IMP_OSD_MultiCamera_SetRgnAttr_ISP` via `IMPOSDRgnAttr.stCoverAttr`. T41 uses `IMP_ISP_Tuning_SetMaskBlock` with per-block `IMPISPMaskBlockAttr`. T40 uses `IMP_ISP_Tuning_SetMask` with array-based `IMPISPMASKAttr.mask_chx[chx][pinum]`.

`IMP_OSD_SetRgnAttr_ISP` has a different signature on T23 vs T32/T40/T41:

```c
/* T23:          (prAttr, bosdshow)                        */
/* T32/T40/T41:  (sensornum, prAttr, bosdshow)             */
```

The HAL must branch on this:

```c
int hal_osd_set_isp_attr(int sensor, IMPOSDRgnAttr *attr, int show) {
#if defined(PLATFORM_T23)
    (void)sensor;
    return IMP_OSD_SetRgnAttr_ISP(attr, show);
#elif defined(PLATFORM_T32) || defined(PLATFORM_T40) || defined(PLATFORM_T41)
    return IMP_OSD_SetRgnAttr_ISP(sensor, attr, show);
#else
    (void)sensor; (void)attr; (void)show;
    return -1;  /* ISP OSD not available */
#endif
}
```

---

## 8. Audio IChnParam

The `IMPAudioIChnParam` struct has a variant across SoCs. The `aecChn` field is present on T23, T32, T40, T41 only.

### 8.1 Struct Layout

**T20, T21, T30, T31 (8 bytes):**
```c
typedef struct {
    int usrFrmDepth;    /* frame buffer depth */
    int Rev;            /* reserved */
} IMPAudioIChnParam;
```

**T23, T32, T40, T41 (12 bytes):**
```c
typedef struct {
    int usrFrmDepth;
    IMPAudioAecChn aecChn;   /* AEC channel select */
    int Rev;
} IMPAudioIChnParam;
```

### 8.2 HAL Initialization

```c
void hal_audio_init_chn_param(IMPAudioIChnParam *param) {
    memset(param, 0, sizeof(*param));
    param->usrFrmDepth = 20;

#if defined(PLATFORM_T23) || defined(PLATFORM_T32) || \
    defined(PLATFORM_T40) || defined(PLATFORM_T41)
    param->aecChn = AUDIO_AEC_CHANNEL_FIRST_LEFT;
#endif
}
```

Since the struct size differs, a single binary cannot work across both variants. This enforces compile-time selection.

---

## 9. Error Handling Pattern

### 9.1 Return Code Convention

All HAL functions return `int`:
- `0` = success
- `-1` = general failure / not supported on this platform
- Positive values are reserved for future partial-success indicators

The HAL wraps all SDK calls and normalizes error codes:

```c
#define HAL_CHECK(call, label) do { \
    int _ret = (call); \
    if (_ret != 0) { \
        HAL_LOG_ERROR("%s failed: %d", #call, _ret); \
        return -1; \
    } \
} while (0)
```

### 9.2 Unsupported Feature Pattern

When a function is not available on the current platform, the HAL returns `-1` without calling any SDK function. The caller checks capabilities via `rss_hal_caps()` before calling optional functions:

```c
int hal_isp_set_defog(int vi_num, uint8_t strength) {
#if defined(PLATFORM_T23) || defined(PLATFORM_T31)
    (void)vi_num;
    IMPISPTuningOpsMode mode = strength > 0
        ? IMPISP_TUNING_OPS_MODE_ENABLE : IMPISP_TUNING_OPS_MODE_DISABLE;
    return IMP_ISP_Tuning_EnableDefog(mode);
#else
    (void)vi_num; (void)strength;
    return -1;
#endif
}
```

### 9.3 Logging

The HAL uses a single log macro that includes function name and line:

```c
#define HAL_LOG_ERROR(fmt, ...) \
    fprintf(stderr, "[HAL ERROR] %s:%d: " fmt "\n", __func__, __LINE__, ##__VA_ARGS__)

#define HAL_LOG_DEBUG(fmt, ...) \
    fprintf(stderr, "[HAL DEBUG] %s:%d: " fmt "\n", __func__, __LINE__, ##__VA_ARGS__)
```

---

## 10. Extern "C" Stubs

Some functions exist in the SDK shared libraries (`.so`) but are not declared in the corresponding headers. The HAL must provide `extern "C"` declarations for these. This is required when linking against a specific SDK version where the header was incomplete.

### 10.1 Known Missing Declarations

```c
extern "C" {

/* IMP_OSD_SetPoolSize is present in libimp.so on all SoCs
 * but missing from some SDK header versions */
int IMP_OSD_SetPoolSize(int size);

/* IMP_ISP_Tuning_GetAwbHist is present in libimp.so on T20-T31
 * but the header prototype is absent on some versions */
#if defined(PLATFORM_T20) || defined(PLATFORM_T21) || defined(PLATFORM_T23) || \
    defined(PLATFORM_T30) || defined(PLATFORM_T31)
int IMP_ISP_Tuning_GetAwbHist(IMPISPAWBHist *awb_hist);
#endif

}
```

### 10.2 Stub Types for Missing ISP Structs

Some ISP attribute structs are referenced in headers but not defined on certain SoCs:

```c
/* Must be defined BEFORE including SDK headers */
#if defined(PLATFORM_T20) || defined(PLATFORM_T21) || \
    defined(PLATFORM_T30) || defined(PLATFORM_T40) || defined(PLATFORM_T41)
struct IMPISPAEAttr {};    /* not defined on these SoCs */
#endif

#if defined(PLATFORM_T40) || defined(PLATFORM_T41)
struct IMPISPEVAttr {};    /* not defined on T40/T41 */
#endif
```

These are zero-size stubs that allow code to compile without `#ifdef` around every usage of these types. Functions that use them return `-1` on unsupported platforms.

### 10.3 Type Name Normalization

The HAL uses `#define` to normalize type names across SDK versions:

```c
#if defined(HAL_NEW_SDK)
  /* New SDK uses mixed-case Chn */
  #define IMPEncoderCHNAttr  IMPEncoderChnAttr
  #define IMPEncoderCHNStat  IMPEncoderChnStat
#endif
```

This allows HAL code to consistently use the old-style capitalization while the preprocessor substitutes the correct type.

---

## 11. The SigmaStar Infinity6C Backend

`PLATFORM=INFINITY6C` builds raptor-hal for the SigmaStar Infinity6C SoCs
(SSC377, SSC378) over SigmaStar's MI 3.0 libraries. Nothing in sections 1
to 10 applies to it: like the Novatek backend (`src/hal_novatek.c`), it is
self-contained and never includes `hal_internal.h` or the Ingenic headers.

### 11.1 Files

```text
raptor-hal/src/infinity6c/
    i6c_internal.h     # the backend's own context and declarations
    infinity6c_state.h # the per-context state the files share
    i6c_mi.h, i6c_mi.c # one table of MI entry points per module, and the loader
    hal_caps.c         # the backend's rss_hal_caps_t
    hal_common.c       # rss_hal_create, init/deinit, the ops table, bind
    hal_framesource.c  # SNR -> VIF -> ISP -> SCL; a channel is an SCL output port
    hal_encoder.c      # VENC: H.264, H.265, JPEG
    hal_isp.c          # tuning, knob caps, orientation, sensor rate, day/night
    hal_osd.c          # OSD and covers over MI_RGN
    hal_audio.c        # MI_AI capture (the audio archive only)
```

`hal_gpio.c` (plain sysfs) is the one shared source the backend builds.

### 11.2 How it reaches MI

The backend links no vendor library and includes no vendor header. Each MI
module's libraries are opened with `dlopen(RTLD_LAZY | RTLD_GLOBAL)` and
their entry points bound from one table per module (`i6c_mi.c`): a missing
library is `RSS_ERR_NOENT`, a missing required symbol `RSS_ERR_NOTSUP` with
the module and symbol logged, a missing optional one stays NULL. No MI
library names another as a dependency, so the loader opens them in order:
`libcam_os_wrapper.so` and `libmi_common.so` before `libmi_sys.so`,
`libispalgo.so` and `libcus3a.so` before `libmi_isp.so`.

### 11.3 The `sigmastar-mi-headers` submodule

The MI 3.0 types come from `sigmastar-mi-headers`
(`thingino/sigmastar-mi-headers`, MIT), a submodule at `SIGMASTAR_HEADERS`
(default `sigmastar-mi-headers`), as the Ingenic SDK comes from
`ingenic-headers` at `INGENIC_HEADERS`. It holds declarations only, one
header per MI module, each type and field under the name MI's interface
gives it, with a `_Static_assert` on every structure size and field offset.

```sh
git submodule update --init sigmastar-mi-headers
make PLATFORM=INFINITY6C CROSS_COMPILE=arm-linux-gnueabihf-
```

The build first runs `make -C $(SIGMASTAR_HEADERS) abi-check` with the
build's own compiler, so a submodule whose layout moved fails there, at the
assertion that names the field, before any object is compiled. An Ingenic or
Novatek build never reads the submodule.

### 11.4 The datapath

SNR -> VIF -> ISP -> SCL -> VENC. A framesource channel is an SCL output
port; the main stream reaches its encoder through a ring, and a second H.26x
stream is cascaded off the main's ring. rvd's FS -> OSD -> ENC chain is
accepted and the OSD stage collapsed: text and images attach to each
encoder's input, so a main and its sub carry their own regions, and covers
attach to the scaler port, so one privacy mask covers every stream.

### 11.5 What answers `RSS_ERR_NOTSUP`

The ops table publishes only what the backend implements. Every other op is
NULL, and `RSS_HAL_CALL` answers `RSS_ERR_NOTSUP`:

| Area | Implemented | `RSS_ERR_NOTSUP` |
|---|---|---|
| System | `get_caps`, `sys_get_version`, `sys_get_timestamp`, `sys_rebase_timestamp`, `bind`, `unbind` | register access, CPU info, `sys_get_bind_by_dest` |
| Framesource | create, set attributes, destroy, enable, disable | raw frame readback (`fs_get_frame`, `fs_release_frame`, `fs_snap_frame`), rotation, FIFO, delay, pool, undistort |
| Encoder | create and destroy channel and group, register, start, stop, poll, get and release frame, IDR, fd, rate-control mode, bitrate, GOP, frame rate, query | GOP attributes (`has_gop_attr` is false), QP and rate-control extras, ROI, VUI, crop, JPEG quality, buffer sharing |
| ISP | exposure and sensor attributes; brightness, contrast, saturation, DRC, temper, defog, ae_comp and their knob caps; anti-flicker; running mode; hflip, vflip; sensor rate | sharpness, hue, sinter, DPC, highlight depress, backlight compensation, white balance, max gains, AE and AWB attributes, gamma, CCM, the per-sensor `_n` ops |
| OSD | pool size; create and destroy group; start, stop; create, destroy, register and unregister region; region attributes, data, `osd_show_region` | `osd_get_region_attr`, `osd_get_group_region_attr`, `osd_show`, `osd_set_region_attr_with_timestamp`, `osd_attach_to_group`; the ISP OSD ops |
| Audio | MI_AI capture: init, read and release frame, volume, gain, mute | noise suppression, AGC, high-pass filter, echo cancellation, audio encoder and decoder, audio output, DMIC |
| Other | GPIO and IR-cut over sysfs | IVS (detection), DMA memory (`mem_*`) |

### 11.6 Capabilities

`hal_caps.c`: H.265, rate-control modes that map capped and smart RC onto
MI's AVBR, `has_set_bitrate`; defog, DRC, temper and ae_comp; one sensor;
four encoder and four framesource channels (the scaler's four ports); 16 OSD
regions in four groups; framesource, OSD and JPEG. No rotation, no
`has_gop_attr`, no sinter, no colour-to-grey, no IVS. The knob caps are in
[12-hal-caps.md](12-hal-caps.md#64-infinity6c).

### 11.7 Environment variables

The backend reads a few settings from the environment of the daemon that
creates the HAL context. They are SigmaStar-only escape hatches, named
`RSS_I6C_*`, because `raptor.conf` has no way yet to pass a backend setting
down to the HAL; they move into `raptor.conf` once raptor's config key
registry (gtxaspec/raptor#149) gives the HAL a way to receive them. Unset,
each leaves the backend's default.

| Variable | Meaning | Default | Valid values |
|---|---|---|---|
| `RSS_I6C_OSD_PIXFMT` | Narrows the OSD pixel-format probe to one format, for bring-up. The probe creates and destroys a 2x2 region in each format in turn, once per process, and keeps the first `MI_RGN_Create` accepts. | unset: `ARGB4444`, then `ARGB1555` | `ARGB4444`, `ARGB1555`. Any other value matches no format: OSD answers `RSS_ERR_NOTSUP`, and each region rvd creates probes again and logs an error naming the two. |
| `RSS_I6C_SCL_RING_DIV` | Depth of the ring between the scaler and the main stream's encoder, as a fraction of the frame. Too shallow, and the scaler laps an encoder that is busy with the sub or an IDR: main frames are lost, the stream turns to IDRs and MI's `RewindCnt` climbs (the count alone does not show this, as MI also counts retries that lose nothing). The ring takes about capture width x height x 1.5 / N bytes of MMA; leave it unset on a 64 MB board, where a deeper ring need not fail cleanly (on an SSC377, `2` hung the system). Read when the pipeline starts. | `4` (a quarter frame) | `1` (a whole frame), `2`, `4`. Any other value, an empty one included: a warning, and `4`. |

### 11.8 Tests and CI

`tests/test_*_i6c.c` include the real `src/infinity6c` sources with MI
stubbed through the backend's function pointers, and run on the host under
ASan and UBSan: `make -C tests test-i6c` (needs `sigmastar-mi-headers`, not
`ingenic-headers`); `make -C tests test` runs them with the rest. The
`Infinity6C` workflow builds `PLATFORM=INFINITY6C` with
`arm-linux-gnueabihf-gcc` under `-Werror`, ABI check first, and runs
`test-i6c` on every pull request and push to `main`.

---

## 12. The HiSilicon Hi3516CV6xx Backend

`PLATFORM=HI3516CV6XX` builds raptor-hal for the HiSilicon Hi3516CV6xx
family over HiSilicon's MPP libraries. It has been run on the Hi3516CV610
only. Like the Novatek and Infinity6C backends it is self-contained: it
never includes `hal_internal.h` or the Ingenic headers, and nothing in
sections 1 to 10 applies to it.

### 12.1 Files

The whole backend is one file, `raptor-hal/src/hisilicon/hal_hisilicon.c`.
It is a sensor table, then the MPP loader, the pipeline, the encoders, OSD,
motion and audio.

### 12.2 How it reaches MPP

The backend links no vendor library. The MPP libraries (`libss_mpi*.so`,
`libot_mpi_isp.so`) and the sensor library are opened with `dlopen`, and
their entry points bound from one table. The sensor library is
`libsns_<sensor>.so` in `/usr/lib/sensors`; `RSS_HISI_SENSOR_DIR` names
another directory. The vendor libraries are musl, soft-float ELF, so a
process that uses this backend must run on a musl softfp userland.

The build needs the MPP headers only. They come from an `openhisilicon`
tree named by `HISILICON_SDK` (default `../openhisilicon`):

```sh
make PLATFORM=HI3516CV6XX HISILICON_SDK=/path/to/openhisilicon \
     CROSS_COMPILE=arm-linux-gnueabihf-
```

### 12.3 The datapath

MIPI -> VI -> ISP -> VPSS group. Each encoder channel owns one VPSS output
channel and one VENC channel bound to it. There is no framesource: `init`
brings up MIPI, VI, ISP and the video buffer pool, and
`enc_create_channel` builds the VPSS and VENC channels. rvd takes its
`has_framesource == false` path, as on Novatek. The pool holds two blocks of
the full sensor frame.

### 12.4 What the backend does

| Area | Implemented |
|---|---|
| Video | H.264 and H.265, CBR and VBR, IDR request |
| JPEG | Snapshots from a JPEG encoder channel, with the OSD burned in |
| Orientation | `hflip` and `vflip` in VPSS (the OS04D10 library has no flip hook) |
| OSD | Regions over `RGN` on the encoder channel, ARGB1555 |
| Motion | The IVS ops, in software: a luma difference between frames of the sub stream |
| Audio | Capture and playback through the SoC's inner codec |
| Speaker | An amp enable line on a gpio, from the board file, on while audio output runs |

Every op the backend does not implement is NULL and answers
`RSS_ERR_NOTSUP`: IR-cut, ISP tuning (including the knob caps), WDR, the
privacy mask (`RSS_OSD_COVER`), `ao_flush_buf`, `ao_soft_mute`, and more than
one sensor.

### 12.5 Capabilities

`soc_name` is `HI3516CV6XX`, `sdk_version` is `MPP`. No framesource
channels (`max_fs_channels` is 0), four encoder channels (two video, then
up to two JPEG snapshot channels), 16 OSD regions, one sensor. H.265, JPEG, OSD, `has_set_bitrate` and
`has_ivs` are true. There is no audio process library.

### 12.6 Board file and environment variables

The speaker amp is board data. The backend reads `/etc/hisi-board.conf` once,
when audio output starts. With no file, or no `spk_gpio`, there is no amp line.

| Key | Meaning | Default |
|---|---|---|
| `spk_gpio=<n>` | The sysfs gpio of the speaker amp enable line. The backend exports it and sets it as an output when audio output starts. | none |
| `spk_active_low=<0\|1>` | `1` when the amp is on at level 0. The line goes to the other level when audio output stops. | `0` |

The backend reads the settings below from the environment of the daemon that
creates the HAL context, for the same reason as the Infinity6C ones in 11.7:
`raptor.conf` cannot pass a backend setting to the HAL. Put them in
`/etc/default/raptor`. Unset, each leaves the default.

| Variable | Meaning | Default | Valid values |
|---|---|---|---|
| `RSS_HISI_SPK_GPIO` | Overrides `spk_gpio`. | board file | A gpio number. `-1` leaves the line alone. |
| `RSS_HISI_SPK_ON` | Overrides `spk_active_low`: the level that turns the amp on. | board file | `0` or `1` |
| `RSS_HISI_REF_SHARE` | Shared reconstruction buffers for the video encoders. Sharing saves one 3.8 MB buffer at 2560x1440. Without it, the 28 MB of video memory on the HQ-X06 has no room for the JPEG channel. | on | `0` turns it off. Any other value leaves it on. |
| `RSS_HISI_VB_CNT` | Number of blocks in the video buffer pool. Three blocks failed encoder creation on a 28 MB pool. | `2` | A count. A board with more video memory can raise it. |
| `RSS_HISI_SENSOR_DIR` | The directory that holds `libsns_<sensor>.so`. | `/usr/lib/sensors` | A path |

On the HQ-X06 the board file has `spk_gpio=12`, the stock firmware's
`speak_gpio = 12,0,0,1` (pin 12, high at init). A tone with the line low is
silent there.

### 12.7 Known limits

- Run on one board only: the Ruision HQ-X06 (Hi3516CV610, OS04D10 sensor,
  64 MiB of DRAM, about 30 MiB for Linux). No other sensor or Hi3516CV6xx
  part has been tried. The sensor table has the OS04D10 only.
- A JPEG of the 2560x1440 stream ran this board out of memory. Take
  snapshots from the sub stream.
- Motion is a software luma difference on the sub stream, not a hardware
  detector.
- No IR-cut, no ISP tuning, no WDR, no privacy mask, one sensor.
- Microphone input has not been tested: the HQ-X06 has no microphone signal.
- Three or more RTSP clients have not been tried.
