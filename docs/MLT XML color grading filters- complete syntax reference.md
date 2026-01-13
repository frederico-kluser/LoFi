# MLT XML color grading filters: complete syntax reference

**The MLT framework provides three primary filters for XML-based color grading**: `avfilter.lut3d` for Look-Up Tables, `avfilter.curves` for RGB curves, and `lift_gamma_gain` for color wheels. These filters process frames sequentially in top-down XML order, making filter stacking order critical for achieving intended results.

This documentation covers exact property names, value ranges, and working XML examples for 1080p 30fps video production in melt/Shotcut projects.

---

## A) LUT filter: avfilter.lut3d

The **avfilter.lut3d** filter wraps FFmpeg's lut3d implementation for applying 3D Look-Up Tables. Note that `frei0r.3dflippo` is NOT a LUT filter—it performs geometric frame rotation.

### Property reference

| Property | Type | Required | Description |
|----------|------|----------|-------------|
| `av.file` | string | **Yes** | Path to LUT file (absolute or relative) |
| `av.interp` | string | No | Interpolation: `nearest`, `trilinear`, **`tetrahedral`** (recommended), `pyramid`, `prism` |
| `av.clut` | string | No | CLUT processing: `first` or `all` |
| `av.threads` | integer | No | Thread count (0 = auto) |

### Supported LUT formats

| Extension | Format | Origin |
|-----------|--------|--------|
| `.cube` | Iridas/Adobe | Industry standard |
| `.3dl` | AfterEffects | Adobe |
| `.dat` | DaVinci | Blackmagic Design |
| `.m3d` | Pandora | Pandora International |
| `.csp` | cineSpace | Rising Sun Research |

### Basic LUT XML example

```xml
<filter id="filter_lut">
  <property name="mlt_service">avfilter.lut3d</property>
  <property name="av.file">/home/user/luts/cinematic_look.cube</property>
  <property name="av.interp">tetrahedral</property>
</filter>
```

### Windows path example

```xml
<filter id="filter_lut">
  <property name="mlt_service">avfilter.lut3d</property>
  <property name="av.file">C:/Users/Editor/Documents/LUTs/film_emulation.cube</property>
  <property name="av.interp">trilinear</property>
</filter>
```

### Adjusting LUT intensity (workaround)

The avfilter.lut3d filter has **no built-in intensity/mix property**. Use the mask filter stack approach:

```xml
<!-- Step 1: Setup mask -->
<filter id="filter_mask_start">
  <property name="mlt_service">mask_start</property>
  <property name="filter">shape</property>
  <property name="filter.rect">0%/0%:100%x100%</property>
</filter>

<!-- Step 2: Opacity control (0.5 = 50% LUT intensity) -->
<filter id="filter_opacity">
  <property name="mlt_service">brightness</property>
  <property name="alpha">0.5</property>
</filter>

<!-- Step 3: Apply LUT -->
<filter id="filter_lut">
  <property name="mlt_service">avfilter.lut3d</property>
  <property name="av.file">/path/to/lut.cube</property>
  <property name="av.interp">tetrahedral</property>
</filter>

<!-- Step 4: Apply mask -->
<filter id="filter_mask_apply">
  <property name="mlt_service">mask_apply</property>
</filter>
```

---

## B) Curves filter: avfilter.curves

Two options exist for curves: **avfilter.curves** (recommended, more flexible) and **frei0r.curves** (simpler, limited to 5 points).

### avfilter.curves property reference

| Property | Alias | Description |
|----------|-------|-------------|
| `av.master` | `av.m` | Master/luminance curve |
| `av.red` | `av.r` | Red channel curve |
| `av.green` | `av.g` | Green channel curve |
| `av.blue` | `av.b` | Blue channel curve |
| `av.all` | — | All RGB channels (not master) |
| `av.preset` | — | Built-in presets |
| `av.interp` | — | `natural` (default) or `pchip` |
| `av.psfile` | — | Photoshop .acv file path |

### Curve point format

```
x0/y0 x1/y1 x2/y2 ...
```

- **X-axis**: Input pixel value (**0-1 normalized**, 0=black, 1=white)
- **Y-axis**: Output pixel value (**0-1 normalized**)
- Space-separated pairs
- X values must be strictly increasing
- Natural cubic spline interpolation by default

### Built-in presets

`none`, `color_negative`, `cross_process`, `darker`, `increase_contrast`, `lighter`, `linear_contrast`, `medium_contrast`, `negative`, `strong_contrast`, `vintage`

### Example: S-curve for cinematic contrast

```xml
<filter id="filter_scurve">
  <property name="mlt_service">avfilter.curves</property>
  <property name="av.master">0/0 0.25/0.20 0.5/0.5 0.75/0.85 1/1</property>
</filter>
```

### Example: crushed blacks with lifted shadows

```xml
<filter id="filter_crushed">
  <property name="mlt_service">avfilter.curves</property>
  <property name="av.master">0/0.05 0.15/0.12 0.5/0.5 1/1</property>
</filter>
```

### Example: film look with faded blacks and rolled highlights

```xml
<filter id="filter_film">
  <property name="mlt_service">avfilter.curves</property>
  <property name="av.master">0/0.03 0.1/0.12 0.5/0.52 0.9/0.88 1/0.97</property>
</filter>
```

### Example: separate RGB channel adjustments

```xml
<filter id="filter_rgb_grade">
  <property name="mlt_service">avfilter.curves</property>
  <property name="av.r">0/0.05 0.4/0.35 0.6/0.7 1/1</property>
  <property name="av.g">0/0 0.5/0.45 1/0.95</property>
  <property name="av.b">0/0.1 0.5/0.55 1/0.9</property>
</filter>
```

### Example: using built-in preset

```xml
<filter id="filter_preset">
  <property name="mlt_service">avfilter.curves</property>
  <property name="av.preset">medium_contrast</property>
</filter>
```

### Alternative: frei0r.curves

Uses numbered properties instead of strings. Channel selection via property `0`:

| Value | Channel |
|-------|---------|
| 0 | Red |
| 0.1 | Green |
| 0.2 | Blue |
| 0.3 | Alpha |
| 0.4 | Luma |
| 0.5 | RGB (all) |

```xml
<filter id="filter_frei0r_scurve">
  <property name="mlt_service">frei0r.curves</property>
  <property name="0">0.5</property>        <!-- RGB channel -->
  <property name="1">0</property>          <!-- Hide overlay -->
  <property name="3">0.3</property>        <!-- 3 points -->
  <property name="6">0</property>          <!-- Point 1 in -->
  <property name="7">0</property>          <!-- Point 1 out -->
  <property name="8">0.5</property>        <!-- Point 2 in -->
  <property name="9">0.55</property>       <!-- Point 2 out -->
  <property name="10">1</property>         <!-- Point 3 in -->
  <property name="11">1</property>         <!-- Point 3 out -->
</filter>
```

---

## C) Color wheels: lift_gamma_gain

The **lift_gamma_gain** filter provides industry-standard 3-way color correction. A GPU-accelerated version exists as `movit.lift_gamma_gain`.

### Complete property reference

| Property | Type | Default | Range | Affects |
|----------|------|---------|-------|---------|
| `lift_r` | float | **0.0** | 0.0 to ~0.2 | Shadows (Red) |
| `lift_g` | float | **0.0** | 0.0 to ~0.2 | Shadows (Green) |
| `lift_b` | float | **0.0** | 0.0 to ~0.2 | Shadows (Blue) |
| `gamma_r` | float | **1.0** | 0.5 to 2.0 | Midtones (Red) |
| `gamma_g` | float | **1.0** | 0.5 to 2.0 | Midtones (Green) |
| `gamma_b` | float | **1.0** | 0.5 to 2.0 | Midtones (Blue) |
| `gain_r` | float | **1.0** | 0.5 to 2.0 | Highlights (Red) |
| `gain_g` | float | **1.0** | 0.5 to 2.0 | Highlights (Green) |
| `gain_b` | float | **1.0** | 0.5 to 2.0 | Highlights (Blue) |

### Neutral values (no effect)

```xml
lift_r="0" lift_g="0" lift_b="0"
gamma_r="1" gamma_g="1" gamma_b="1"
gain_r="1" gain_g="1" gain_b="1"
```

### Keyframe animation syntax

All 9 properties support keyframe animation:

```xml
<property name="lift_r">0=0;50=0.1;100=0</property>
```

Format: `frame=value;frame=value`

### Teal & Orange (cinema look)

Blue/cyan shadows + orange/warm highlights:

```xml
<filter id="filter_teal_orange">
  <property name="mlt_service">lift_gamma_gain</property>
  <!-- Shadows: Push toward teal -->
  <property name="lift_r">0</property>
  <property name="lift_g">0.03</property>
  <property name="lift_b">0.06</property>
  <!-- Midtones: Slight orange push -->
  <property name="gamma_r">0.95</property>
  <property name="gamma_g">1.0</property>
  <property name="gamma_b">1.05</property>
  <!-- Highlights: Warm/orange -->
  <property name="gain_r">1.1</property>
  <property name="gain_g">1.0</property>
  <property name="gain_b">0.9</property>
</filter>
```

### Vintage/Retro warm

Overall warm cast with lifted blacks:

```xml
<filter id="filter_vintage">
  <property name="mlt_service">lift_gamma_gain</property>
  <!-- Shadows: Lifted with warm tint -->
  <property name="lift_r">0.05</property>
  <property name="lift_g">0.04</property>
  <property name="lift_b">0.03</property>
  <!-- Midtones: Warm gamma -->
  <property name="gamma_r">0.92</property>
  <property name="gamma_g">0.96</property>
  <property name="gamma_b">1.04</property>
  <!-- Highlights: Slightly warm -->
  <property name="gain_r">1.05</property>
  <property name="gain_g">1.0</property>
  <property name="gain_b">0.95</property>
</filter>
```

### Nordic Cold

Blue/cyan overall feel with cool shadows:

```xml
<filter id="filter_nordic">
  <property name="mlt_service">lift_gamma_gain</property>
  <!-- Shadows: Cold/blue -->
  <property name="lift_r">0</property>
  <property name="lift_g">0.02</property>
  <property name="lift_b">0.05</property>
  <!-- Midtones: Cool overall -->
  <property name="gamma_r">1.03</property>
  <property name="gamma_g">1.0</property>
  <property name="gamma_b">0.95</property>
  <!-- Highlights: Desaturated/cool -->
  <property name="gain_r">0.95</property>
  <property name="gain_g">0.98</property>
  <property name="gain_b">1.02</property>
</filter>
```

---

## D) Filter stacking order

MLT processes filters **top-down** (first in XML = first processed). The Shotcut developer Dan Dennedy confirmed: "It was always top down."

### Recommended color grading order

```
1. White Balance (avfilter.colortemperature)
2. Levels (frei0r.levels) - technical black/white point corrections
3. Lift/Gamma/Gain (lift_gamma_gain) - primary color correction
4. Curves (avfilter.curves) - secondary adjustments
5. 3D LUT (avfilter.lut3d) - creative look/style
6. Saturation (frei0r.saturat0r) - final saturation tweak
7. Sharpness (frei0r.sharpness) - LAST (affects waveform readings)
```

### Filter attachment locations

| Location | Scope | Use case |
|----------|-------|----------|
| Inside `<producer>` or `<chain>` | Single clip | Clip-specific grading |
| Inside `<entry>` | Single playlist entry | Instance-specific |
| Inside `<tractor>` with `track` property | Specific track | Track-level grading |
| Inside `<tractor>` without `track` | All tracks/output | Global output grade |

---

## Complete working example: 1080p 30fps project with stacked filters

```xml
<?xml version="1.0" encoding="utf-8"?>
<mlt LC_NUMERIC="C" version="7.36.0" title="Color Graded Project" producer="main_bin">
  <profile description="HD 1080p 30 fps" width="1920" height="1080" 
           progressive="1" sample_aspect_num="1" sample_aspect_den="1" 
           display_aspect_num="16" display_aspect_den="9" 
           frame_rate_num="30" frame_rate_den="1" colorspace="709"/>

  <!-- Black background producer -->
  <producer id="black" in="0" out="899">
    <property name="mlt_service">color</property>
    <property name="resource">0x000000ff</property>
  </producer>

  <!-- Main video clip with stacked color grading filters -->
  <chain id="chain0" out="899">
    <property name="resource">footage.mp4</property>
    <property name="mlt_service">avformat</property>
    
    <!-- FILTER 1: Lift/Gamma/Gain (Primary Color Grading) -->
    <filter id="filter_lgg">
      <property name="mlt_service">lift_gamma_gain</property>
      <property name="lift_r">0.0</property>
      <property name="lift_g">0.03</property>
      <property name="lift_b">0.06</property>
      <property name="gamma_r">0.95</property>
      <property name="gamma_g">1.0</property>
      <property name="gamma_b">1.05</property>
      <property name="gain_r">1.1</property>
      <property name="gain_g">1.0</property>
      <property name="gain_b">0.9</property>
    </filter>
    
    <!-- FILTER 2: Curves (Cinematic S-curve) -->
    <filter id="filter_curves">
      <property name="mlt_service">avfilter.curves</property>
      <property name="av.master">0/0 0.25/0.18 0.5/0.5 0.75/0.85 1/1</property>
    </filter>
    
    <!-- FILTER 3: 3D LUT (Creative Look) -->
    <filter id="filter_lut">
      <property name="mlt_service">avfilter.lut3d</property>
      <property name="av.file">/home/user/luts/cinematic.cube</property>
      <property name="av.interp">tetrahedral</property>
    </filter>
  </chain>

  <!-- Background playlist -->
  <playlist id="background">
    <entry producer="black" in="0" out="899"/>
  </playlist>
  
  <!-- Main playlist -->
  <playlist id="playlist0">
    <property name="shotcut:video">1</property>
    <property name="shotcut:name">V1</property>
    <entry producer="chain0" in="0" out="899"/>
  </playlist>

  <!-- Main bin -->
  <playlist id="main_bin">
    <property name="shotcut:projectFolder">1</property>
  </playlist>

  <!-- Main tractor -->
  <tractor id="tractor0" in="0" out="899">
    <property name="shotcut">1</property>
    <multitrack>
      <track producer="background"/>
      <track producer="playlist0" hide="audio"/>
    </multitrack>
    <transition id="transition0">
      <property name="mlt_service">mix</property>
      <property name="a_track">0</property>
      <property name="b_track">1</property>
      <property name="always_active">1</property>
    </transition>
    <transition id="transition1">
      <property name="mlt_service">frei0r.cairoblend</property>
      <property name="a_track">0</property>
      <property name="b_track">1</property>
      <property name="disable">0</property>
    </transition>
  </tractor>
</mlt>
```

---

## Quick reference summary

| Filter | mlt_service | Key properties |
|--------|-------------|----------------|
| **LUT** | `avfilter.lut3d` | `av.file`, `av.interp` |
| **Curves** | `avfilter.curves` | `av.master`, `av.r`, `av.g`, `av.b` |
| **Color Wheels** | `lift_gamma_gain` | `lift_r/g/b`, `gamma_r/g/b`, `gain_r/g/b` |

### Value ranges at a glance

- **Lift**: 0.0 (neutral) to ~0.2 (subtle additions)
- **Gamma**: 1.0 (neutral), <1.0 brightens, >1.0 darkens
- **Gain**: 1.0 (neutral), <1.0 reduces, >1.0 boosts
- **Curves**: 0/0 to 1/1 normalized coordinates

All properties are keyframeable using the `frame=value;frame=value` syntax for animated color grades.