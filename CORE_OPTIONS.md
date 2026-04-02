# Mupen64Plus-Next Core Options Reference

This document provides a complete reference of all libretro core options available in Mupen64Plus-Next. These options can be configured through your libretro frontend (RetroArch, etc.) or programmatically via the libretro API.

Core options are organized into categories for easier navigation. Options marked with a star (⭐) are newly added features.

---

## Quick Reference — Path Override Options ⭐ New

| Option Key | Default | Description |
|------------|---------|-------------|
| `mupen64plus-txHiresTexturePath` | *(empty)* | Override the hi-res texture pack directory |
| `mupen64plus-txCachePath` | *(empty)* | Override the texture cache (.htc) directory |

---

## Default Directory Layout

When using the default paths (empty values for the override options), the core uses the following directory structure under your libretro system directory:

```
{system_directory}/
└── Mupen64plus/
    ├── hires_texture/     # Hi-res texture packs (override with txHiresTexturePath)
    ├── cache/             # Texture cache files (.htc) (override with txCachePath)
    └── ...
```

---

## All Core Options

### General / Emulation

These options control core emulation behavior and are not specific to any graphics plugin.

#### `mupen64plus-rdp-plugin`
**Label**: RDP Plugin
**Default**: `gliden64`

Select a RDP Plugin. Use Angrylion (if available) for best compatibility, GLideN64 for Performance.

| Value | Label |
|-------|-------|
| `angrylion` | Angrylion *(requires HAVE_THR_AL)* |
| `parallel` | ParaLLEl-RDP *(requires HAVE_PARALLEL_RDP)* |
| `gliden64` | GLideN64 |

---

#### `mupen64plus-cpucore`
**Label**: CPU Core
**Default**: `dynamic_recompiler` *(or `cached_interpreter` without DYNAREC)*

Select the R4300 CPU Backend. Use Interpreter for best compatibility.

| Value | Label |
|-------|-------|
| `pure_interpreter` | Pure Interpreter |
| `cached_interpreter` | Cached Interpreter |
| `dynamic_recompiler` | Dynarec *(requires DYNAREC)* |

---

#### `mupen64plus-rsp-plugin`
**Label**: RSP Plugin
**Default**: `hle`

Select a RSP Plugin. Use HLE for best performance, ParaLLEl for best LLE Performance and CXD4 as LLE fallback.

| Value | Label |
|-------|-------|
| `cxd4` | CXD4 *(requires HAVE_LLE)* |
| `parallel` | ParaLLEl *(requires HAVE_PARALLEL_RSP)* |
| `hle` | HLE |

---

#### `mupen64plus-FrameDuping`
**Label**: Frame Duplication
**Default**: `False` *(or `True` on HAVE_LIBNX)*

Enable Frame duplication to improve smoothing on low-end. Different from frameskip.

| Value | Label |
|-------|-------|
| `False` | Disabled |
| `True` | Enabled |

---

#### `mupen64plus-Framerate`
**Label**: Framerate
**Default**: `Original`

Fullspeed will enforce Count per Op 1 and FBEmu settings, this will break some games!

| Value | Label |
|-------|-------|
| `Original` | Original |
| `Fullspeed` | Fullspeed |

---

#### `mupen64plus-virefresh`
**Label**: VI Refresh (Overclock)
**Default**: `Auto`

Select a VI Refresh clock. Auto does not impact behaviour, other values override CountPerScanline.

| Value | Label |
|-------|-------|
| `Auto` | Auto |
| `1500` | 1500 |
| `2200` | 2200 |

---

#### `mupen64plus-ForceDisableExtraMem`
**Label**: Disable Expansion Pak
**Default**: `False`

Force disable Expansion Pak (might improve performance for some games while reducing emulation accuracy, will break games that require it).

| Value | Label |
|-------|-------|
| `False` | Disabled |
| `True` | Enabled |

---

#### `mupen64plus-IgnoreTLBExceptions`
**Label**: Ignore emulated TLB Exceptions
**Default**: `False`

(HACK) Ignore emulated TLB Exceptions, this might fix some broken romhacks. This option might be removed in the future.

| Value | Label |
|-------|-------|
| `False` | Don't Ignore |
| `OnlyNotEnabled` | Ignore TLB Exceptions if not using TLB |
| `AlwaysIgnoreTLB` | Always Ignore TLB Exceptions |

---

#### `mupen64plus-CountPerOp`
**Label**: Count Per Op
**Default**: `0`

Count per Op is used to approximate the Counter reg, 0 will use the embedded Database (or default to 2). Changing this will break stuff!

| Value | Label |
|-------|-------|
| `0` | 0 (Use Database) |
| `1` | 1 |
| `2` | 2 |
| `3` | 3 |
| `4` | 4 |
| `5` | 5 |

---

#### `mupen64plus-CountPerOpDenomPot`
**Label**: Count Per Op Divider (Overclock)
**Default**: `0`

Denominator for Count per Op (allowing sub-1 Count per Op in practice). Changing this can break stuff!

Range: `0`–`11`

---

### Graphics — RDP Plugin Selection

#### `mupen64plus-rdp-plugin`
*(See General / Emulation section above)*

---

### Graphics — Screen & Resolution

#### `mupen64plus-43screensize`
**Label**: 4:3 Resolution
**Default**: `640x480`

(GLN64) Select Render Viewport dimensions (4:3).

| Value | Resolution |
|-------|------------|
| `320x240` | 320x240 |
| `640x480` | 640x480 |
| `960x720` | 960x720 |
| `1280x960` | 1280x960 |
| `1440x1080` | 1440x1080 |
| `1600x1200` | 1600x1200 |
| `1920x1440` | 1920x1440 |
| `2240x1680` | 2240x1680 |
| `2560x1920` | 2560x1920 |
| `2880x2160` | 2880x2160 |
| `3200x2400` | 3200x2400 |
| `3520x2640` | 3520x2640 |
| `3840x2880` | 3840x2880 |

---

#### `mupen64plus-169screensize`
**Label**: Wide Resolution
**Default**: `960x540`

(GLN64) Select Render Viewport dimensions for wider resolutions.

| Value | Resolution |
|-------|------------|
| `640x360` | 640x360 (16:9) |
| `960x540` | 960x540 (16:9) |
| `1280x720` | 1280x720 (16:9) |
| `1706x720` | 1706x720 (64:27) |
| `1366x768` | 1366x768 (16:9) |
| `1920x810` | 1920x810 (64:27) |
| `1920x1080` | 1920x1080 (16:9) |
| `2560x1080` | 2560x1080 (64:27) |
| `2560x1440` | 2560x1440 (16:9) |
| `3414x1440` | 3414x1440 (64:27) |
| `3840x2160` | 3840x2160 (16:9) |
| `4096x2160` | 4096x2160 (17:9) |
| `5120x1440` | 5120x1440 (32:9) |
| `5120x2160` | 5120x2160 (64:27) |
| `7680x3240` | 7680x3240 (64:27) |
| `7680x4320` | 7680x4320 (16:9) |
| `7680x2160` | 7680x2160 (32:9) |
| `10240x4320` | 10240x4320 (64:27) |

---

#### `mupen64plus-aspect`
**Label**: Aspect Ratio
**Default**: `4:3`

(GLN64) Select the aspect ratio. 'adjusted' means essentially Widescreen hacks.

| Value | Label |
|-------|-------|
| `4:3` | Original (4:3) |
| `16:9` | Wide (Stretched) |
| `16:9 adjusted` | Wide (Adjusted) |

---

#### `mupen64plus-EnableNativeResFactor`
**Label**: Native Resolution Factor
**Default**: `0`

(GLN64) Render at N times the native resolution.

| Value | Label |
|-------|-------|
| `0` | Disabled |
| `1` | 1x |
| `2` | 2x |
| `3` | 3x |
| `4` | 4x |
| `5` | 5x |
| `6` | 6x |
| `7` | 7x |
| `8` | 8x |

---

### Graphics — GLideN64 Rendering

#### `mupen64plus-BilinearMode`
**Label**: Bilinear filtering mode
**Default**: `standard`

(GLN64) Select a Bilinear filtering method, 3point is the original system specific way.

| Value | Label |
|-------|-------|
| `3point` | 3point |
| `standard` | standard |

---

#### `mupen64plus-HybridFilter`
**Label**: Hybrid Filter
**Default**: `True`

(GLN64) Hybrid integer scaling filter, this can be slow with low-end GPUs.

| Value | Label |
|-------|-------|
| `True` | Enabled |
| `False` | Disabled |

---

#### `mupen64plus-DitheringPattern`
**Label**: Dithering
**Default**: `False`

(GLN64) Applies dithering pattern to output image.

| Value | Label |
|-------|-------|
| `True` | Enabled |
| `False` | Disabled |

---

#### `mupen64plus-DitheringQuantization`
**Label**: Dithering Quantization
**Default**: `False`

(GLN64) Dither with color quantization.

| Value | Label |
|-------|-------|
| `True` | Enabled |
| `False` | Disabled |

---

#### `mupen64plus-RDRAMImageDitheringMode`
**Label**: Image Dithering Mode
**Default**: `False`

(GLN64) Dithering mode for image in RDRAM.

| Value | Label |
|-------|-------|
| `False` | Disabled |
| `Bayer` | Bayer |
| `MagicSquare` | Magic Square |
| `BlueNoise` | Blue Noise |

---

#### `mupen64plus-EnableLODEmulation`
**Label**: LOD Emulation
**Default**: `True`

(GLN64) Calculate per-pixel Level Of Details to select texture mip levels and blend them with each other using LOD fraction.

| Value | Label |
|-------|-------|
| `False` | Disabled |
| `True` | Enabled |

---

#### `mupen64plus-EnableHWLighting`
**Label**: Hardware per-pixel lighting
**Default**: `False`

(GLN64) Standard per-vertex lighting when disabled. Slightly different rendering.

| Value | Label |
|-------|-------|
| `False` | Disabled |
| `True` | Enabled |

---

#### `mupen64plus-CorrectTexrectCoords`
**Label**: Continuous texrect coords
**Default**: `Off`

(GLN64) Make texrect coordinates continuous to avoid black lines between them.

| Value | Label |
|-------|-------|
| `Off` | Off |
| `Auto` | Auto |
| `Force` | Force |

---

#### `mupen64plus-EnableInaccurateTextureCoordinates`
**Label**: Enable inaccurate texture coordinates
**Default**: `False`

(GLN64) Enables inaccurate texture coordinate calculations. This can improve performance and texture pack compatibility at the cost of accuracy.

| Value | Label |
|-------|-------|
| `False` | Disabled |
| `True` | Enabled |

---

#### `mupen64plus-EnableTexCoordBounds`
**Label**: Enable native-res boundaries for texture coordinates
**Default**: `False`

(GLN64) Bound texture rectangle texture coordinates to the values they take in native resolutions. It prevents garbage due to fetching out of texture bounds, but can result in hard edges.

| Value | Label |
|-------|-------|
| `False` | Disabled |
| `True` | Enabled |

---

#### `mupen64plus-EnableNativeResTexrects`
**Label**: Native res. 2D texrects
**Default**: `Disabled`

(GLN64) Render 2D texrects in native resolution to fix misalignment between parts of 2D image (example: Mario Kart driver selection portraits).

| Value | Label |
|-------|-------|
| `Disabled` | Disabled |
| `Unoptimized` | Unoptimized |
| `Optimized` | Optimized |

---

#### `mupen64plus-EnableLegacyBlending`
**Label**: Less accurate blending mode
**Default**: `False` *(or `True` on HAVE_OPENGLES)*

(GLN64) Do not use shaders to emulate N64 blending modes. Works faster on slow GPU. Can cause glitches.

| Value | Label |
|-------|-------|
| `False` | Disabled |
| `True` | Enabled |

---

#### `mupen64plus-EnableFragmentDepthWrite`
**Label**: GPU shader depth write
**Default**: `True` *(or `False` on HAVE_OPENGLES)*

(GLN64) Enable writing of fragment depth. Some mobile GPUs do not support it, thus it's optional. Leave enabled.

| Value | Label |
|-------|-------|
| `False` | Disabled |
| `True` | Enabled |

---

### Graphics — GLideN64 Frame Buffer

#### `mupen64plus-EnableFBEmulation`
**Label**: Framebuffer Emulation
**Default**: `True` *(or `False` on VC)*

(GLN64) Frame/depth buffer emulation. Disabling it can shorten input lag for particular games, but also break some special effects.

| Value | Label |
|-------|-------|
| `False` | Disabled |
| `True` | Enabled |

---

#### `mupen64plus-EnableCopyAuxToRDRAM`
**Label**: Copy auxiliary buffers to RDRAM
**Default**: `False`

(GLN64) Copy auxiliary buffers to RDRAM (fixes some Game artifacts like Paper Mario Intro).

| Value | Label |
|-------|-------|
| `False` | Disabled |
| `True` | Enabled |

---

#### `mupen64plus-EnableCopyColorToRDRAM`
**Label**: Color buffer to RDRAM
**Default**: `Async` *(or `Sync` on HAVE_OPENGLES2)*

(GLN64) Color buffer copy to RDRAM (Off will trade compatibility for Performance).

| Value | Label |
|-------|-------|
| `Off` | Off |
| `Sync` | Sync |
| `Async` | DoubleBuffer *(not on HAVE_OPENGLES2)* |
| `TripleBuffer` | TripleBuffer *(not on HAVE_OPENGLES2)* |

---

#### `mupen64plus-EnableCopyColorFromRDRAM`
**Label**: Enable color buffer copy from RDRAM
**Default**: `False`

(GLN64) Enable color buffer copy from RDRAM.

| Value | Label |
|-------|-------|
| `False` | Disabled |
| `True` | Enabled |

---

#### `mupen64plus-EnableCopyDepthToRDRAM`
**Label**: Depth buffer to RDRAM
**Default**: `Software`

(GLN64) Depth buffer copy to RDRAM (Off will trade compatibility for Performance).

| Value | Label |
|-------|-------|
| `Off` | Off |
| `Software` | Software |
| `FromMem` | FromMem |

---

#### `mupen64plus-BackgroundMode`
**Label**: Background Mode
**Default**: `OnePiece`

(GLN64) Render backgrounds mode (HLE only). One piece (fast), Stripped (precise).

| Value | Label |
|-------|-------|
| `Stripped` | Stripped |
| `OnePiece` | OnePiece |

---

### Graphics — GLideN64 Texture Filtering

#### `mupen64plus-txFilterMode`
**Label**: Texture filter
**Default**: `None`

(GLN64) Select Texture Filtering mode.

| Value | Label |
|-------|-------|
| `None` | None |
| `Smooth filtering 1` | Smooth filtering 1 |
| `Smooth filtering 2` | Smooth filtering 2 |
| `Smooth filtering 3` | Smooth filtering 3 |
| `Smooth filtering 4` | Smooth filtering 4 |
| `Sharp filtering 1` | Sharp filtering 1 |
| `Sharp filtering 2` | Sharp filtering 2 |

---

#### `mupen64plus-txEnhancementMode`
**Label**: Texture Enhancement
**Default**: `None`

(GLN64) Various Texture Filters ('As-Is' will just cache).

| Value | Label |
|-------|-------|
| `None` | None |
| `As Is` | As Is |
| `X2` | X2 |
| `X2SAI` | X2SAI |
| `HQ2X` | HQ2X |
| `HQ2XS` | HQ2XS |
| `LQ2X` | LQ2X |
| `LQ2XS` | LQ2XS |
| `HQ4X` | HQ4X |
| `2xBRZ` | 2xBRZ |
| `3xBRZ` | 3xBRZ |
| `4xBRZ` | 4xBRZ |
| `5xBRZ` | 5xBRZ |
| `6xBRZ` | 6xBRZ |

---

#### `mupen64plus-txFilterIgnoreBG`
**Label**: Don't filter background textures
**Default**: `True`

(GLN64) Ignore filtering for Background Textures.

| Value | Label |
|-------|-------|
| `False` | Disabled |
| `True` | Enabled |

---

#### `mupen64plus-txCacheCompression`
**Label**: Use High-Res Texture Cache Compression
**Default**: `True`

(GLN64) Compress created texture caches.

| Value | Label |
|-------|-------|
| `False` | Disabled |
| `True` | Enabled |

---

#### `mupen64plus-txSaveCache`
**Label**: Cache Textures
**Default**: `True`

(GLN64) Save texture cache to hard disk.

| Value | Label |
|-------|-------|
| `False` | Disabled |
| `True` | Enabled |

---

#### `mupen64plus-MaxTxCacheSize`
**Label**: Max texture cache size
**Default**: `8000` *(or 1500 on VC, 4000 on HAVE_LIBNX)*

(GLN64) Set Max texture cache size (in elements). Reduce it if you experience black textures leading to a crash.

| Value | Label |
|-------|-------|
| `1500` | 1500 |
| `4000` | 4000 |
| `8000` | 8000 |

---

#### `mupen64plus-MaxHiResTxVramLimit`
**Label**: Max High-Res VRAM Limit
**Default**: `0`

(GLN64) Limit High-Res textures size in VRAM (in MB, 0 = no limit).

| Value | Label |
|-------|-------|
| `0` | 0 (No limit) |
| `500` | 500 MB |
| `1000` | 1000 MB |
| `1500` | 1500 MB |
| `2000` | 2000 MB |
| `2500` | 2500 MB |
| `3000` | 3000 MB |
| `3500` | 3500 MB |
| `4000` | 4000 MB |

---

#### `mupen64plus-EnableEnhancedTextureStorage`
**Label**: Use enhanced Texture Storage
**Default**: `False`

(GLN64) Use in addition to Texture cache, will use lazy loading and trade memory consumption against loading speeds.

| Value | Label |
|-------|-------|
| `False` | Disabled |
| `True` | Enabled |

---

#### `mupen64plus-EnableEnhancedHighResStorage`
**Label**: Use enhanced Hi-Res Storage
**Default**: `False`

(GLN64) Use in addition to High-Res textures, will use lazy loading and trade memory consumption against loading speeds.

| Value | Label |
|-------|-------|
| `False` | Disabled |
| `True` | Enabled |

---

### Graphics — GLideN64 Hi-Res Textures

#### `mupen64plus-txHiresEnable`
**Label**: Use High-Res textures
**Default**: `False`

(GLN64) Enable High-Res Texture packs if available.

| Value | Label |
|-------|-------|
| `False` | Disabled |
| `True` | Enabled |

---

#### `mupen64plus-txHiresFullAlphaChannel`
**Label**: Use High-Res Full Alpha Channel
**Default**: `False`

(GLN64) This should be enabled unless it's a old RICE Texture pack.

| Value | Label |
|-------|-------|
| `False` | Disabled |
| `True` | Enabled |

---

#### `mupen64plus-EnableHiResAltCRC`
**Label**: Use alternative method for High-Res Checksums
**Default**: `False`

(GLN64) Use an alternative method for High-Res paletted textures CRC calculations.

| Value | Label |
|-------|-------|
| `False` | Disabled |
| `True` | Enabled |

---

### Graphics — GLideN64 Path Overrides ⭐ New

#### `mupen64plus-txHiresTexturePath`
**Label**: Custom Hi-Res Texture Path
**Default**: *(empty)*

(GLN64) Override the hi-res texture pack directory. Set to an absolute path, or leave empty for default ({system}/Mupen64plus/hires_texture). Set via frontend.

| Value | Label |
|-------|-------|
| *(empty)* | Default |

**Path Requirements:**
- Must be an **absolute path** (e.g., `/storage/emulated/0/textures/hires`)
- Relative paths are treated as empty (default fallback applies via `osal_is_absolute_path()` check)
- Maximum **259 characters** (PLUGIN_PATH_SIZE − 1)
- No trailing slash needed

**Lifecycle:**
Must be set **before** `retro_load_game()`. Values are read in `update_variables()` at game load. Mid-game changes take effect on next load.

**Usage Example:**
```c
// Set before retro_load_game()
struct retro_variable var;
var.key   = "mupen64plus-txHiresTexturePath";
var.value = "/storage/emulated/0/Android/data/com.example.app/files/textures";
environ_cb(RETRO_ENVIRONMENT_SET_VARIABLE, &var);

// Then load the game normally
retro_load_game(&game_info);
```

**To restore default:**
```c
var.key   = "mupen64plus-txHiresTexturePath";
var.value = "";   /* empty string = use default path */
environ_cb(RETRO_ENVIRONMENT_SET_VARIABLE, &var);
```

---

#### `mupen64plus-txCachePath`
**Label**: Custom Texture Cache Path
**Default**: *(empty)*

(GLN64) Override the texture cache (.htc) directory. Set to an absolute path, or leave empty for default ({system}/Mupen64plus/cache). Set via frontend.

| Value | Label |
|-------|-------|
| *(empty)* | Default |

**Path Requirements:**
- Must be an **absolute path** (e.g., `/storage/emulated/0/textures/cache`)
- Relative paths are treated as empty (default fallback applies via `osal_is_absolute_path()` check)
- Maximum **259 characters** (PLUGIN_PATH_SIZE − 1)
- No trailing slash needed

**Lifecycle:**
Must be set **before** `retro_load_game()`. Values are read in `update_variables()` at game load. Mid-game changes take effect on next load.

**Usage Example:**
```c
// Set before retro_load_game()
struct retro_variable var;
var.key   = "mupen64plus-txCachePath";
var.value = "/storage/emulated/0/Android/data/com.example.app/files/cache";
environ_cb(RETRO_ENVIRONMENT_SET_VARIABLE, &var);

// Then load the game normally
retro_load_game(&game_info);
```

**To restore default:**
```c
var.key   = "mupen64plus-txCachePath";
var.value = "";   /* empty string = use default path */
environ_cb(RETRO_ENVIRONMENT_SET_VARIABLE, &var);
```

---

### Graphics — GLideN64 Overscan

#### `mupen64plus-EnableOverscan`
**Label**: Overscan
**Default**: `Enabled`

(GLN64) Crop black borders from the overscan region around the screen.

| Value | Label |
|-------|-------|
| `Disabled` | Disabled |
| `Enabled` | Enabled |

---

#### `mupen64plus-OverscanTop`
**Label**: Overscan Offset (Top)
**Default**: `0`

(GLN64) Overscan Top Offset.

Range: `0`–`50`

---

#### `mupen64plus-OverscanLeft`
**Label**: Overscan Offset (Left)
**Default**: `0`

(GLN64) Overscan Left Offset.

Range: `0`–`50`

---

#### `mupen64plus-OverscanRight`
**Label**: Overscan Offset (Right)
**Default**: `0`

(GLN64) Overscan Right Offset.

Range: `0`–`50`

---

#### `mupen64plus-OverscanBottom`
**Label**: Overscan Offset (Bottom)
**Default**: `0`

(GLN64) Overscan Bottom Offset.

Range: `0`–`50`

---

### Graphics — GLideN64 Misc

#### `mupen64plus-ThreadedRenderer`
**Label**: Threaded Renderer
**Default**: `False`

(GLN64) Use the Threaded Renderer, improves performance but increases input lag.

| Value | Label |
|-------|-------|
| `True` | Enabled |
| `False` | Disabled |

---

#### `mupen64plus-FXAA`
**Label**: FXAA
**Default**: `0`

(GLN64) Fast Approximate Anti-Aliasing shader, moderately blur textures (0 = disabled).

| Value | Label |
|-------|-------|
| `0` | 0 (Disabled) |
| `1` | 1 |

---

#### `mupen64plus-MultiSampling`
**Label**: MSAA level
**Default**: `0`

(GLN64) Anti-Aliasing level (0 = disabled).

| Value | Label |
|-------|-------|
| `0` | 0 (Disabled) |
| `2` | 2x |
| `4` | 4x |
| `8` | 8x |
| `16` | 16x |

**Note:** Not available on HAVE_OPENGLES2 builds.

---

#### `mupen64plus-EnableN64DepthCompare`
**Label**: N64 Depth Compare
**Default**: `False`

(GLN64) Enable N64 depth compare instead of OpenGL standard one. Experimental, Fast mode will have more glitches.

| Value | Label |
|-------|-------|
| `False` | Off |
| `True` | Fast |
| `Compatible` | Compatible |

**Note:** Not available on VC or HAVE_OPENGLES builds.

---

#### `mupen64plus-EnableShadersStorage`
**Label**: Cache GPU Shaders
**Default**: `True`

(GLN64) Use persistent storage for compiled shaders.

| Value | Label |
|-------|-------|
| `False` | Disabled |
| `True` | Enabled |

**Note:** Not available on VC or HAVE_OPENGLES builds.

---

#### `mupen64plus-GLideN64IniBehaviour`
**Label**: INI Behaviour
**Default**: `late`

(GLN64) Specifies INI Settings behaviour. This should really only contain essential options. Changing this can and will break ROM's, if the correct options aren't set manually. Some options may only be set via INI (fbInfoDisabled).

| Value | Label |
|-------|-------|
| `late` | Prioritize INI over Core Options |
| `early` | Prioritize Core Options over INI |
| `disabled` | Disable INI |

---

### Graphics — ParaLLEl-RDP

*(Requires HAVE_PARALLEL_RDP build flag)*

#### `mupen64plus-parallel-rdp-synchronous`
**Label**: (ParaLLEl-RDP) Synchronous RDP
**Default**: *(see source)*

Synchronous RDP. Enable full accuracy for CPU accessed frame buffers.

| Value | Label |
|-------|-------|
| `True` | Enabled |
| `False` | Disabled |

---

#### `mupen64plus-parallel-rdp-overscan`
**Label**: (ParaLLEl-RDP) Crop overscan
**Default**: *(see source)*

Crop pixels around edge of screen.

Range: `0`–`64` (in steps of 2)

---

#### `mupen64plus-parallel-rdp-divot-filter`
**Label**: (ParaLLEl-RDP) VI Divot filter
**Default**: *(see source)*

Allow VI divot filter, cleans up stray black pixels.

| Value | Label |
|-------|-------|
| `True` | Enabled |
| `False` | Disabled |

---

#### `mupen64plus-parallel-rdp-gamma-dither`
**Label**: (ParaLLEl-RDP) VI Gamma dither
**Default**: *(see source)*

Allow VI gamma dither.

| Value | Label |
|-------|-------|
| `True` | Enabled |
| `False` | Disabled |

---

#### `mupen64plus-parallel-rdp-vi-aa`
**Label**: (ParaLLEl-RDP) VI anti-aliasing
**Default**: *(see source)*

Allow VI anti-aliased fetch filter, smooths polygon edges.

| Value | Label |
|-------|-------|
| `True` | Enabled |
| `False` | Disabled |

---

#### `mupen64plus-parallel-rdp-vi-bilinear`
**Label**: (ParaLLEl-RDP) VI bilinear
**Default**: *(see source)*

Allow VI bilinear scaling on scanout.

| Value | Label |
|-------|-------|
| `True` | Enabled |
| `False` | Disabled |

---

#### `mupen64plus-parallel-rdp-dither-filter`
**Label**: (ParaLLEl-RDP) VI dither filter
**Default**: *(see source)*

Allow VI de-dither filter, recovers significant color depth.

| Value | Label |
|-------|-------|
| `True` | Enabled |
| `False` | Disabled |

---

#### `mupen64plus-parallel-rdp-upscaling`
**Label**: (ParaLLEl-RDP) Upscaling factor (restart)
**Default**: *(see source)*

Apply internal upscaling factor. Requires restart.

| Value | Label |
|-------|-------|
| `1x` | 1x |
| `2x` | 2x |
| `4x` | 4x |
| `8x` | 8x |

---

#### `mupen64plus-parallel-rdp-super-sampled-read-back`
**Label**: (ParaLLEl-RDP) SSAA framebuffer effects (restart)
**Default**: *(see source)*

Super sample framebuffer effects. May introduce artifacts. Requires restart.

| Value | Label |
|-------|-------|
| `False` | Disabled |
| `True` | Enabled |

---

#### `mupen64plus-parallel-rdp-super-sampled-read-back-dither`
**Label**: (ParaLLEl-RDP) Dither SSAA framebuffer effects (restart)
**Default**: *(see source)*

Dither super sampled framebuffer effects. Requires restart.

| Value | Label |
|-------|-------|
| `True` | Enabled |
| `False` | Disabled |

---

#### `mupen64plus-parallel-rdp-downscaling`
**Label**: (ParaLLEl-RDP) Downsampling factor
**Default**: *(see source)*

Downscales output after VI, equivalent to SSAA.

| Value | Label |
|-------|-------|
| `disable` | Disable |
| `1/2` | 1/2 |
| `1/4` | 1/4 |
| `1/8` | 1/8 |

---

#### `mupen64plus-parallel-rdp-native-texture-lod`
**Label**: (ParaLLEl-RDP) Native texture LOD
**Default**: *(see source)*

Use native texture LOD computation when upscaling, effectively a LOD bias.

| Value | Label |
|-------|-------|
| `False` | Disabled |
| `True` | Enabled |

---

#### `mupen64plus-parallel-rdp-native-tex-rect`
**Label**: (ParaLLEl-RDP) Native resolution TEX_RECT
**Default**: *(see source)*

TEX_RECT primitives should generally be rendered at native resolution to avoid seams.

| Value | Label |
|-------|-------|
| `True` | Enabled |
| `False` | Disabled |

---

#### `mupen64plus-parallel-rdp-deinterlace-method`
**Label**: (ParaLLEl-RDP) Deinterlacing method
**Default**: *(see source)*

Weave should only be used with 1x scaling factor and special CRT shaders.

| Value | Label |
|-------|-------|
| `Bob` | Bob |
| `Weave` | Weave |

---

### Graphics — Angrylion

*(Requires HAVE_THR_AL build flag)*

#### `mupen64plus-angrylion-vioverlay`
**Label**: VI Overlay
**Default**: `Filtered`

(AL) Select VI Overlay filtering. 'Filtered' is the original system rendering.

| Value | Label |
|-------|-------|
| `Filtered` | Filtered |
| `AA+Blur` | AA+Blur |
| `AA+Dedither` | AA+Dedither |
| `AA only` | AA only |
| `Unfiltered` | Unfiltered |
| `Depth` | Depth |
| `Coverage` | Coverage |

---

#### `mupen64plus-angrylion-sync`
**Label**: Thread sync level
**Default**: `Low`

(AL) Select Sync level (trades accuracy for performance).

| Value | Label |
|-------|-------|
| `Low` | Low |
| `Medium` | Medium |
| `High` | High |

---

#### `mupen64plus-angrylion-multithread`
**Label**: Multi-threading
**Default**: `all threads`

(AL) Default 'all threads' is preferred to have it match your Physical CPU Core count. '1' should behave as the original angrylion, possibly fixing some bugs.

| Value | Label |
|-------|-------|
| `all threads` | all threads |
| `1` | 1 |
| `2`–`63` | 2–63 threads |
| `75` | 75 |

---

#### `mupen64plus-angrylion-overscan`
**Label**: Hide overscan
**Default**: `disabled`

(AL) Hide overscan borders.

| Value | Label |
|-------|-------|
| `disabled` | disabled |
| `enabled` | enabled |

---

### Input / Controllers

#### `mupen64plus-astick-deadzone`
**Label**: Analog Deadzone (percent)
**Default**: `15`

Size of the non responsive area around an analog stick.

| Value | Label |
|-------|-------|
| `0` | 0% |
| `5` | 5% |
| `10` | 10% |
| `15` | 15% |
| `20` | 20% |
| `25` | 25% |
| `30` | 30% |

---

#### `mupen64plus-astick-sensitivity`
**Label**: Analog Sensitivity (percent)
**Default**: `100`

Adjust how far the stick needs to be moved to reach its max value.

Range: `50`–`150` (in steps of 5)

---

#### `mupen64plus-r-cbutton`
**Label**: Right C Button
**Default**: `C1`

Select Right C Button mapping.

| Value | Label |
|-------|-------|
| `C1` | C1 |
| `C2` | C2 |
| `C3` | C3 |
| `C4` | C4 |

---

#### `mupen64plus-l-cbutton`
**Label**: Left C Button
**Default**: `C2`

Select Left C Button mapping.

| Value | Label |
|-------|-------|
| `C1` | C1 |
| `C2` | C2 |
| `C3` | C3 |
| `C4` | C4 |

---

#### `mupen64plus-d-cbutton`
**Label**: Down C Button
**Default**: `C3`

Select Down C Button mapping.

| Value | Label |
|-------|-------|
| `C1` | C1 |
| `C2` | C2 |
| `C3` | C3 |
| `C4` | C4 |

---

#### `mupen64plus-u-cbutton`
**Label**: Up C Button
**Default**: `C4`

Select Up C Button mapping.

| Value | Label |
|-------|-------|
| `C1` | C1 |
| `C2` | C2 |
| `C3` | C3 |
| `C4` | C4 |

---

#### `mupen64plus-alt-map`
**Label**: Independent C-button Controls
**Default**: `False`

Use an alternate control scheme, useful for some 3rdparty controllers.

| Value | Label |
|-------|-------|
| `False` | Disabled |
| `True` | Enabled |

---

#### `mupen64plus-pak1`
**Label**: Player 1 Pak
**Default**: `memory`

Select Player 1 Controller Pak.

| Value | Label |
|-------|-------|
| `none` | none |
| `memory` | memory |
| `rumble` | rumble |
| `transfer` | transfer |

---

#### `mupen64plus-pak2`
**Label**: Player 2 Pak
**Default**: `none`

Select Player 2 Controller Pak.

| Value | Label |
|-------|-------|
| `none` | none |
| `memory` | memory |
| `rumble` | rumble |
| `transfer` | transfer |

---

#### `mupen64plus-pak3`
**Label**: Player 3 Pak
**Default**: `none`

Select Player 3 Controller Pak.

| Value | Label |
|-------|-------|
| `none` | none |
| `memory` | memory |
| `rumble` | rumble |
| `transfer` | transfer |

---

#### `mupen64plus-pak4`
**Label**: Player 4 Pak
**Default**: `none`

Select Player 4 Controller Pak.

| Value | Label |
|-------|-------|
| `none` | none |
| `memory` | memory |
| `rumble` | rumble |
| `transfer` | transfer |

---

## Build Flags Reference

The following build flags affect which options are available:

| Flag | Description |
|------|-------------|
| `HAVE_PARALLEL_RDP` | Enables ParaLLEl-RDP graphics plugin and its options |
| `HAVE_THR_AL` | Enables Angrylion graphics plugin and its options |
| `HAVE_OPENGLES` / `HAVE_OPENGLES2` | Affects GLideN64 defaults and availability of some features |
| `HAVE_LIBNX` | Nintendo Switch platform specific defaults |
| `DYNAREC` | Enables dynamic recompiler CPU core option |
| `HAVE_LLE` | Enables CXD4 RSP plugin option |
| `HAVE_PARALLEL_RSP` | Enables ParaLLEl RSP plugin option |
| `VC` | VideoCore/Raspberry Pi specific defaults |

---

## Version History

- **Current**: Added `mupen64plus-txHiresTexturePath` and `mupen64plus-txCachePath` path override options for custom hi-res texture and cache directories.
