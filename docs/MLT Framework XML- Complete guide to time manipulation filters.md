# MLT Framework XML: Complete guide to time manipulation filters

The **timewarp producer** is the primary mechanism for speed and direction control in MLT XML, supporting speeds from **0.01x to 20x** and negative values for reverse playback. For variable speed effects (speed ramping), the **timeremap link** introduced in MLT v7.0 provides keyframe animation capabilities. MLT does **not** include native optical flow interpolation—only frame duplication or basic frame blending is available natively.

## Timewarp producer handles constant speed changes

The `timewarp` producer wraps any other producer to apply temporal effects. The key syntax uses a `speed:resource` format in the resource property, where speed values below 1.0 create slow motion and values above 1.0 create fast forward.

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `resource` | string | **yes** | — | Format: `speed:resource` (e.g., `0.5:video.mp4`) |
| `warp_pitch` | boolean | no | 0 | Enable pitch compensation (requires Rubberband library) |
| `warp_speed` | float | readonly | — | Access current speed value |
| `warp_resource` | string | readonly | — | Access wrapped resource path |

**Speed range**: Valid values span **0.01 to 20** (positive or negative). Negative values reverse playback direction while maintaining the absolute speed factor.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<mlt>
  <profile description="HD 1080p 30fps" width="1920" height="1080" 
           frame_rate_num="30" frame_rate_den="1"/>
  
  <!-- 0.5x slow motion (half speed) -->
  <producer id="slowmo_clip" mlt_service="timewarp">
    <property name="resource">0.5:video.mp4</property>
    <property name="warp_pitch">1</property>
  </producer>
  
  <!-- 2x fast forward -->
  <producer id="fast_clip" mlt_service="timewarp">
    <property name="resource">2.0:video.mp4</property>
  </producer>
  
  <!-- Extreme slow motion (0.25x) -->
  <producer id="ultra_slow" mlt_service="timewarp">
    <property name="resource">0.25:video.mp4</property>
  </producer>
  
  <playlist id="main">
    <entry producer="slowmo_clip" in="0" out="199"/>
  </playlist>
</mlt>
```

**Duration calculation formula**: When applying speed changes, the output duration follows this relationship:

```
output_frames = original_frames × (1 / speed_factor)
output_duration = original_duration × (1 / speed_factor)
```

| Speed Factor | Original 100 Frames | Output Frames |
|--------------|---------------------|---------------|
| 2.0x | 100 | 50 |
| 0.5x | 100 | 200 |
| 0.25x | 100 | 400 |
| -1.0x | 100 | 100 (reversed) |

## Reverse playback uses negative speed values

Negative speed values in the timewarp producer cause **both video and audio** to play backwards. This eliminates the need for a separate reverse filter in most cases.

```xml
<!-- Normal speed reverse (1x backwards) -->
<producer id="reverse_normal" mlt_service="timewarp">
  <property name="resource">-1.0:video.mp4</property>
</producer>

<!-- Fast reverse (2x backwards) -->
<producer id="reverse_fast" mlt_service="timewarp">
  <property name="resource">-2.0:video.mp4</property>
</producer>

<!-- Slow motion reverse (0.5x backwards) -->
<producer id="reverse_slow" mlt_service="timewarp">
  <property name="resource">-0.5:video.mp4</property>
  <property name="warp_pitch">1</property>
</producer>
```

An alternative method uses the **framebuffer producer** with `reverse=1`, though the timewarp approach is more flexible:

```xml
<!-- Alternative: framebuffer producer -->
<producer id="reverse_alt" mlt_service="framebuffer">
  <property name="resource">video.mp4</property>
  <property name="reverse">1</property>
</producer>
```

**Important**: Reverse playback requires seekable source files. Clips with B-frames should be converted to an edit-friendly format (DNxHR, ProRes, or Ut Video) for reliable reverse playback.

## Speed ramping requires the timeremap link

Variable speed effects (speed ramping) are achieved using the **timeremap link**, introduced in MLT v7.0.0. This link must be used within a `<chain>` element rather than a traditional `<producer>`.

The `map` property uses keyframe animation syntax where each keyframe maps an **output frame** to a **source frame**. The speed between keyframes is determined by the slope of the line connecting them.

```xml
<!-- Speed ramping: normal → slow motion → normal -->
<chain id="speed_ramp_example" out="149">
  <property name="resource">action_clip.mp4</property>
  <link mlt_service="timeremap">
    <!-- Frame mapping: output_frame=source_frame -->
    <!-- Frames 0-50: normal speed (1:1 mapping) -->
    <!-- Frames 50-100: slow motion (source advances 25 frames) -->  
    <!-- Frames 100-150: normal speed again -->
    <property name="map">0=0; 50=50; 100=75; 150=125</property>
    <property name="image_mode">blend</property>
  </link>
</chain>
```

**Alternative syntax** using `speed_map` (available in MLT v7.14.0+) specifies speed factors directly at keyframes:

```xml
<chain id="speed_map_example" out="149">
  <property name="resource">video.mp4</property>
  <link mlt_service="timeremap">
    <!-- Speed at keyframes (interpolated between) -->
    <property name="speed_map">0=1.0; 30=0.5; 60=0.5; 90=2.0; 120=1.0</property>
  </link>
</chain>
```

### Keyframe animation syntax reference

MLT's property animation system supports multiple time formats and interpolation types:

| Interpolation | Symbol | Description |
|---------------|--------|-------------|
| Discrete | `\|=` | No interpolation—value jumps |
| Linear | `=` | Linear interpolation between keyframes |
| Smooth (loose) | `~=` | Unity Catmull-Rom spline |
| Smooth (natural) | `$=` | Centripetal Catmull-Rom with natural slope |
| Smooth (tight) | `-=` | Centripetal Catmull-Rom with 0 slope |

**Time position formats**:
- Frame number: `50`
- Clock time: `:5.0` (5 seconds)
- SMPTE timecode: `00:00:05:00`
- Relative to end: `-7:00` (7 seconds before end)

```xml
<!-- Smooth deceleration into slow motion -->
<link mlt_service="timeremap">
  <property name="map">0~=0; 30~=30; 60~=45; 90~=52</property>
</link>
```

## Freeze filter holds a specific frame

The **freeze filter** (`mlt_service="freeze"`) holds a single frame for the duration of the clip. It works as a filter applied to producers or tractors.

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `frame` | time | 0 | Frame number or timecode to freeze |
| `freeze_after` | boolean | — | Hold all frames after specified frame |
| `freeze_before` | boolean | — | Hold all frames before specified frame |

```xml
<!-- Freeze at frame 50, hold everything after -->
<filter mlt_service="freeze">
  <property name="frame">50</property>
  <property name="freeze_after">1</property>
</filter>

<!-- Freeze at 2 seconds using timecode -->
<filter mlt_service="freeze">
  <property name="frame">00:00:02:00</property>
  <property name="freeze_after">1</property>
</filter>
```

**Complete freeze frame example**:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<mlt>
  <producer id="video_clip">
    <property name="resource">video.mp4</property>
  </producer>
  
  <playlist id="playlist0">
    <entry producer="video_clip" in="0" out="149"/>
  </playlist>
  
  <tractor id="tractor0">
    <multitrack>
      <track producer="playlist0"/>
    </multitrack>
    <filter mlt_service="freeze">
      <property name="frame">75</property>
      <property name="freeze_after">1</property>
    </filter>
  </tractor>
</mlt>
```

**Alternative freeze using timeremap** creates a flat section in the time map:

```xml
<chain id="mid_clip_freeze" out="179">
  <property name="resource">video.mp4</property>
  <link mlt_service="timeremap">
    <!-- Normal until frame 60, freeze for 60 frames, continue -->
    <property name="map">0=0; 60=60; 120=60; 180=120</property>
  </link>
</chain>
```

## Frame interpolation has limited native support

MLT provides **no native optical flow** frame interpolation. The available options for smooth slow motion are:

- **Frame duplication** (default): Repeats the nearest frame when slowing down
- **Frame blending**: Basic averaging of adjacent frames via `image_mode=blend` in timeremap

```xml
<link mlt_service="timeremap">
  <property name="map">0=0; 100=50</property>
  <!-- nearest: select closest frame (default) -->
  <!-- blend: average frames that occur during mapped time -->
  <property name="image_mode">blend</property>
</link>
```

For true optical flow interpolation, external processing is required using tools like FFmpeg's `minterpolate` filter before importing into MLT.

## Audio pitch preservation with warp_pitch

The `warp_pitch` property enables pitch compensation using the **Rubberband library** internally (via the `rbpitch` filter). When enabled, audio maintains its original pitch despite speed changes.

```xml
<producer id="slowmo_natural_audio" mlt_service="timewarp">
  <property name="resource">0.5:video.mp4</property>
  <property name="warp_pitch">1</property>
</producer>
```

**Critical limitations**:
- Pitch compensation is **disabled** for speeds ≤ 0.1x (code checks `fabs(speed) >= 0.1`)
- Requires MLT compiled with Rubberband library
- Can cause **1-2 frame audio sync drift** per clip in long playlists
- Works best in the **0.5x to 2.0x** speed range

The internal calculation applies: `pitchscale = 1.0 / abs(speed)`

## Complete project example combining techniques

```xml
<?xml version="1.0" encoding="UTF-8"?>
<mlt LC_NUMERIC="C" version="7.0.0">
  <profile description="HD 1080p 30fps" width="1920" height="1080" 
           progressive="1" frame_rate_num="30" frame_rate_den="1"/>
  
  <!-- Normal speed clip -->
  <producer id="clip_normal">
    <property name="resource">footage.mp4</property>
  </producer>
  
  <!-- Slow motion clip (0.5x with pitch preservation) -->
  <producer id="clip_slowmo" mlt_service="timewarp">
    <property name="resource">0.5:footage.mp4</property>
    <property name="warp_pitch">1</property>
  </producer>
  
  <!-- Reverse clip -->
  <producer id="clip_reverse" mlt_service="timewarp">
    <property name="resource">-1.0:footage.mp4</property>
  </producer>
  
  <!-- Fast forward clip (4x) -->
  <producer id="clip_fast" mlt_service="timewarp">
    <property name="resource">4.0:footage.mp4</property>
  </producer>
  
  <!-- Speed ramp using chain/link (MLT v7+) -->
  <chain id="clip_ramped" out="179">
    <property name="resource">footage.mp4</property>
    <link mlt_service="timeremap">
      <property name="map">0~=0; 60~=60; 90~=70; 120~=80; 180~=140</property>
      <property name="image_mode">blend</property>
    </link>
  </chain>
  
  <!-- Main timeline -->
  <playlist id="main_playlist">
    <entry producer="clip_normal" in="0" out="89"/>
    <entry producer="clip_slowmo" in="0" out="179"/>
    <entry producer="clip_ramped" in="0" out="179"/>
    <entry producer="clip_reverse" in="0" out="89"/>
    <entry producer="clip_fast" in="0" out="24"/>
  </playlist>
  
  <tractor id="main_tractor">
    <multitrack>
      <track producer="main_playlist"/>
    </multitrack>
  </tractor>
</mlt>
```

## Troubleshooting common issues

**B-frames cause seeking problems**: Convert source clips with B-frames to an intra-frame codec (DNxHR, ProRes, Ut Video) before applying time manipulation effects. B-frames prevent accurate seeking required for reverse and variable speed.

**Audio sync drift with warp_pitch**: The pitch filter introduces small delays. In long sequences, set explicit `in` and `out` points on each producer to minimize cumulative drift.

**Timewarp in/out points**: Some MLT versions have bugs where `in` points are not respected on timewarp producers. Always test with your MLT version.

**timeremap requires MLT v7.0+**: The chain/link architecture for variable speed was introduced in MLT 7.0.0 (2021). Earlier versions must use multiple timewarp producers with cuts between speed sections.

## Quick reference table

| Effect | mlt_service | Key Property | Example Value |
|--------|-------------|--------------|---------------|
| Slow motion | timewarp | resource | `0.5:video.mp4` |
| Fast forward | timewarp | resource | `2.0:video.mp4` |
| Reverse | timewarp | resource | `-1.0:video.mp4` |
| Pitch preserve | timewarp | warp_pitch | `1` |
| Freeze frame | freeze | frame, freeze_after | `50`, `1` |
| Speed ramping | timeremap | map | `0=0; 50=25; 100=100` |
| Frame blending | timeremap | image_mode | `blend` |

## Conclusion

MLT provides robust time manipulation through two primary mechanisms: the **timewarp producer** for constant speed changes (including reverse) and the **timeremap link** for variable speed keyframe animation. The speed range of **0.01x to 20x** covers most production needs, with negative values handling reverse playback. Pitch preservation via `warp_pitch` maintains natural audio within the 0.5x-2.0x range. The main limitation is the absence of optical flow interpolation—only frame duplication or basic blending is available natively, making external pre-processing necessary for high-quality slow motion from standard frame rate footage.