# MLT XML split screen: complete technical reference

The affine transition's `rect` property accepts two primary formats: **`"X/Y:WxH:opacity"`** with percentages (e.g., `"50%/0%:50%x100%:100%"`) or **`"X Y W H opacity"`** with space-separated pixel values (e.g., `"960 0 960 1080 1"`). You cannot mix percentage and pixel values within a single rect specification—choose one format consistently. For **1080p 30fps** split screens, the approach requires a black background producer on track 0, video tracks above it, and affine transitions or filters to position each video within its designated screen region.

## Rect property format and coordinate system

The affine transition accepts geometry in these validated formats:

| Format | Example | Best For |
|--------|---------|----------|
| Percentage | `"0%/0%:50%x100%:100%"` | Resolution-independent layouts |
| Pixels (slash) | `"960/0:960x1080:100"` | Precise pixel control |
| Space-separated | `"960 0 960 1080 1"` | Shotcut compatibility |

The coordinate system places **origin (0,0) at top-left**. Width and height define the video's display size, and opacity ranges from 0-100 (percentage format) or 0-1 (space-separated format). When using percentages, the values are relative to the output frame dimensions—**50%** width on a 1920×1080 timeline equals **960 pixels**.

Position calculations for common layouts follow this pattern:
```
Left half:    X=0%,   Y=0%,  W=50%,  H=100%
Right half:   X=50%,  Y=0%,  W=50%,  H=100%
Top-left:     X=0%,   Y=0%,  W=50%,  H=50%
Bottom-right: X=50%,  Y=50%, W=50%,  H=50%
```

---

## Layout A: 2-way vertical split (left/right)

```
┌─────────────────┬─────────────────┐
│                 │                 │
│     Video A     │     Video B     │
│   (0-50% X)     │   (50-100% X)   │
│                 │                 │
└─────────────────┴─────────────────┘
```

**Rect calculations:**
- Video A: `"0%/0%:50%x100%:100%"` or `"0 0 960 1080 1"`
- Video B: `"50%/0%:50%x100%:100%"` or `"960 0 960 1080 1"`

```xml
<?xml version="1.0" encoding="utf-8"?>
<mlt LC_NUMERIC="C" version="7.0.0" title="2-Way Vertical Split">
  <profile description="HD 1080p 30fps" width="1920" height="1080" 
           progressive="1" sample_aspect_num="1" sample_aspect_den="1"
           display_aspect_num="16" display_aspect_den="9"
           frame_rate_num="30" frame_rate_den="1" colorspace="709"/>

  <!-- Black background producer -->
  <producer id="black" in="0" out="299">
    <property name="mlt_service">color</property>
    <property name="resource">black</property>
    <property name="length">300</property>
  </producer>

  <!-- Video producers -->
  <chain id="video_left" in="0" out="299">
    <property name="mlt_service">avformat</property>
    <property name="resource">left_video.mp4</property>
  </chain>
  <chain id="video_right" in="0" out="299">
    <property name="mlt_service">avformat</property>
    <property name="resource">right_video.mp4</property>
  </chain>

  <!-- Track playlists -->
  <playlist id="background">
    <entry producer="black" in="0" out="299"/>
  </playlist>
  <playlist id="track_left">
    <entry producer="video_left" in="0" out="299"/>
  </playlist>
  <playlist id="track_right">
    <entry producer="video_right" in="0" out="299"/>
  </playlist>

  <!-- Main tractor with compositing -->
  <tractor id="main" in="0" out="299">
    <multitrack>
      <track producer="background"/>
      <track producer="track_left"/>
      <track producer="track_right" hide="audio"/>
    </multitrack>

    <!-- Composite left video onto background -->
    <transition id="comp_left" in="0" out="299">
      <property name="a_track">0</property>
      <property name="b_track">1</property>
      <property name="mlt_service">affine</property>
      <property name="rect">0%/0%:50%x100%:100%</property>
      <property name="fill">1</property>
      <property name="distort">0</property>
    </transition>

    <!-- Composite right video -->
    <transition id="comp_right" in="0" out="299">
      <property name="a_track">0</property>
      <property name="b_track">2</property>
      <property name="mlt_service">affine</property>
      <property name="rect">50%/0%:50%x100%:100%</property>
      <property name="fill">1</property>
      <property name="distort">0</property>
    </transition>
  </tractor>
</mlt>
```

---

## Layout B: 2-way horizontal split (top/bottom)

```
┌─────────────────────────────────────┐
│             Video A                 │
│           (0-50% Y)                 │
├─────────────────────────────────────┤
│             Video B                 │
│          (50-100% Y)                │
└─────────────────────────────────────┘
```

**Rect calculations:**
- Video A: `"0%/0%:100%x50%:100%"` or `"0 0 1920 540 1"`
- Video B: `"0%/50%:100%x50%:100%"` or `"0 540 1920 540 1"`

```xml
<?xml version="1.0" encoding="utf-8"?>
<mlt LC_NUMERIC="C" version="7.0.0" title="2-Way Horizontal Split">
  <profile description="HD 1080p 30fps" width="1920" height="1080" 
           progressive="1" sample_aspect_num="1" sample_aspect_den="1"
           display_aspect_num="16" display_aspect_den="9"
           frame_rate_num="30" frame_rate_den="1" colorspace="709"/>

  <producer id="black" in="0" out="299">
    <property name="mlt_service">color</property>
    <property name="resource">black</property>
  </producer>

  <chain id="video_top" in="0" out="299">
    <property name="mlt_service">avformat</property>
    <property name="resource">top_video.mp4</property>
  </chain>
  <chain id="video_bottom" in="0" out="299">
    <property name="mlt_service">avformat</property>
    <property name="resource">bottom_video.mp4</property>
  </chain>

  <playlist id="background">
    <entry producer="black" in="0" out="299"/>
  </playlist>
  <playlist id="track_top">
    <entry producer="video_top" in="0" out="299"/>
  </playlist>
  <playlist id="track_bottom">
    <entry producer="video_bottom" in="0" out="299"/>
  </playlist>

  <tractor id="main" in="0" out="299">
    <multitrack>
      <track producer="background"/>
      <track producer="track_top"/>
      <track producer="track_bottom" hide="audio"/>
    </multitrack>

    <transition id="comp_top" in="0" out="299">
      <property name="a_track">0</property>
      <property name="b_track">1</property>
      <property name="mlt_service">affine</property>
      <property name="rect">0%/0%:100%x50%:100%</property>
      <property name="fill">1</property>
      <property name="distort">0</property>
    </transition>

    <transition id="comp_bottom" in="0" out="299">
      <property name="a_track">0</property>
      <property name="b_track">2</property>
      <property name="mlt_service">affine</property>
      <property name="rect">0%/50%:100%x50%:100%</property>
      <property name="fill">1</property>
      <property name="distort">0</property>
    </transition>
  </tractor>
</mlt>
```

---

## Layout C: 4-way quad split (2×2 grid)

```
┌─────────────────┬─────────────────┐
│    Video 1      │    Video 2      │
│  (top-left)     │  (top-right)    │
├─────────────────┼─────────────────┤
│    Video 3      │    Video 4      │
│ (bottom-left)   │ (bottom-right)  │
└─────────────────┴─────────────────┘
```

**Rect calculations (pixels for 1920×1080):**
- Video 1: `"0 0 960 540 1"` — top-left
- Video 2: `"960 0 960 540 1"` — top-right
- Video 3: `"0 540 960 540 1"` — bottom-left
- Video 4: `"960 540 960 540 1"` — bottom-right

```xml
<?xml version="1.0" encoding="utf-8"?>
<mlt LC_NUMERIC="C" version="7.0.0" title="4-Way Quad Split">
  <profile description="HD 1080p 30fps" width="1920" height="1080" 
           progressive="1" sample_aspect_num="1" sample_aspect_den="1"
           display_aspect_num="16" display_aspect_den="9"
           frame_rate_num="30" frame_rate_den="1" colorspace="709"/>

  <producer id="black" in="0" out="299">
    <property name="mlt_service">color</property>
    <property name="resource">black</property>
  </producer>

  <chain id="vid1" in="0" out="299">
    <property name="mlt_service">avformat</property>
    <property name="resource">video1.mp4</property>
  </chain>
  <chain id="vid2" in="0" out="299">
    <property name="mlt_service">avformat</property>
    <property name="resource">video2.mp4</property>
  </chain>
  <chain id="vid3" in="0" out="299">
    <property name="mlt_service">avformat</property>
    <property name="resource">video3.mp4</property>
  </chain>
  <chain id="vid4" in="0" out="299">
    <property name="mlt_service">avformat</property>
    <property name="resource">video4.mp4</property>
  </chain>

  <playlist id="background"><entry producer="black" in="0" out="299"/></playlist>
  <playlist id="track1"><entry producer="vid1" in="0" out="299"/></playlist>
  <playlist id="track2"><entry producer="vid2" in="0" out="299"/></playlist>
  <playlist id="track3"><entry producer="vid3" in="0" out="299"/></playlist>
  <playlist id="track4"><entry producer="vid4" in="0" out="299"/></playlist>

  <tractor id="main" in="0" out="299">
    <multitrack>
      <track producer="background"/>
      <track producer="track1"/>
      <track producer="track2" hide="audio"/>
      <track producer="track3" hide="audio"/>
      <track producer="track4" hide="audio"/>
    </multitrack>

    <!-- Top-left -->
    <transition id="pos1" in="0" out="299">
      <property name="a_track">0</property>
      <property name="b_track">1</property>
      <property name="mlt_service">affine</property>
      <property name="rect">0 0 960 540 1</property>
      <property name="fill">1</property>
      <property name="distort">0</property>
    </transition>

    <!-- Top-right -->
    <transition id="pos2" in="0" out="299">
      <property name="a_track">0</property>
      <property name="b_track">2</property>
      <property name="mlt_service">affine</property>
      <property name="rect">960 0 960 540 1</property>
      <property name="fill">1</property>
      <property name="distort">0</property>
    </transition>

    <!-- Bottom-left -->
    <transition id="pos3" in="0" out="299">
      <property name="a_track">0</property>
      <property name="b_track">3</property>
      <property name="mlt_service">affine</property>
      <property name="rect">0 540 960 540 1</property>
      <property name="fill">1</property>
      <property name="distort">0</property>
    </transition>

    <!-- Bottom-right -->
    <transition id="pos4" in="0" out="299">
      <property name="a_track">0</property>
      <property name="b_track">4</property>
      <property name="mlt_service">affine</property>
      <property name="rect">960 540 960 540 1</property>
      <property name="fill">1</property>
      <property name="distort">0</property>
    </transition>
  </tractor>
</mlt>
```

---

## Layout D: 6-way split (2 rows × 3 columns)

```
┌────────────┬────────────┬────────────┐
│   Vid 1    │   Vid 2    │   Vid 3    │
│  (640px)   │  (640px)   │  (640px)   │
├────────────┼────────────┼────────────┤
│   Vid 4    │   Vid 5    │   Vid 6    │
│  (640px)   │  (640px)   │  (640px)   │
└────────────┴────────────┴────────────┘
```

**Rect calculations (1920÷3 = 640px width, 1080÷2 = 540px height):**
- Row 1: Y=0, Height=540
- Row 2: Y=540, Height=540
- Col 1: X=0, Col 2: X=640, Col 3: X=1280

```xml
<?xml version="1.0" encoding="utf-8"?>
<mlt LC_NUMERIC="C" version="7.0.0" title="6-Way Split 2x3">
  <profile description="HD 1080p 30fps" width="1920" height="1080" 
           progressive="1" sample_aspect_num="1" sample_aspect_den="1"
           display_aspect_num="16" display_aspect_den="9"
           frame_rate_num="30" frame_rate_den="1" colorspace="709"/>

  <producer id="black" in="0" out="299">
    <property name="mlt_service">color</property>
    <property name="resource">black</property>
  </producer>

  <chain id="v1"><property name="mlt_service">avformat</property><property name="resource">video1.mp4</property></chain>
  <chain id="v2"><property name="mlt_service">avformat</property><property name="resource">video2.mp4</property></chain>
  <chain id="v3"><property name="mlt_service">avformat</property><property name="resource">video3.mp4</property></chain>
  <chain id="v4"><property name="mlt_service">avformat</property><property name="resource">video4.mp4</property></chain>
  <chain id="v5"><property name="mlt_service">avformat</property><property name="resource">video5.mp4</property></chain>
  <chain id="v6"><property name="mlt_service">avformat</property><property name="resource">video6.mp4</property></chain>

  <playlist id="bg"><entry producer="black" in="0" out="299"/></playlist>
  <playlist id="t1"><entry producer="v1" in="0" out="299"/></playlist>
  <playlist id="t2"><entry producer="v2" in="0" out="299"/></playlist>
  <playlist id="t3"><entry producer="v3" in="0" out="299"/></playlist>
  <playlist id="t4"><entry producer="v4" in="0" out="299"/></playlist>
  <playlist id="t5"><entry producer="v5" in="0" out="299"/></playlist>
  <playlist id="t6"><entry producer="v6" in="0" out="299"/></playlist>

  <tractor id="main" in="0" out="299">
    <multitrack>
      <track producer="bg"/>
      <track producer="t1"/>
      <track producer="t2" hide="audio"/>
      <track producer="t3" hide="audio"/>
      <track producer="t4" hide="audio"/>
      <track producer="t5" hide="audio"/>
      <track producer="t6" hide="audio"/>
    </multitrack>

    <!-- Row 1 -->
    <transition in="0" out="299"><property name="a_track">0</property><property name="b_track">1</property>
      <property name="mlt_service">affine</property><property name="rect">0 0 640 540 1</property>
      <property name="fill">1</property><property name="distort">0</property></transition>
    <transition in="0" out="299"><property name="a_track">0</property><property name="b_track">2</property>
      <property name="mlt_service">affine</property><property name="rect">640 0 640 540 1</property>
      <property name="fill">1</property><property name="distort">0</property></transition>
    <transition in="0" out="299"><property name="a_track">0</property><property name="b_track">3</property>
      <property name="mlt_service">affine</property><property name="rect">1280 0 640 540 1</property>
      <property name="fill">1</property><property name="distort">0</property></transition>

    <!-- Row 2 -->
    <transition in="0" out="299"><property name="a_track">0</property><property name="b_track">4</property>
      <property name="mlt_service">affine</property><property name="rect">0 540 640 540 1</property>
      <property name="fill">1</property><property name="distort">0</property></transition>
    <transition in="0" out="299"><property name="a_track">0</property><property name="b_track">5</property>
      <property name="mlt_service">affine</property><property name="rect">640 540 640 540 1</property>
      <property name="fill">1</property><property name="distort">0</property></transition>
    <transition in="0" out="299"><property name="a_track">0</property><property name="b_track">6</property>
      <property name="mlt_service">affine</property><property name="rect">1280 540 640 540 1</property>
      <property name="fill">1</property><property name="distort">0</property></transition>
  </tractor>
</mlt>
```

---

## Layout E: Asymmetric (1 large + 3 small)

```
┌──────────────────────────┬─────────┐
│                          │  Vid 2  │
│                          │  (360)  │
│        Video 1           ├─────────┤
│       (Main 75%)         │  Vid 3  │
│                          │  (360)  │
│                          ├─────────┤
│                          │  Vid 4  │
└──────────────────────────┴─────────┘
```

**Rect calculations:**
- Main video (75% width): `"0 0 1440 1080 1"` — 1920×0.75 = 1440px
- Small videos (25% width, 33.33% height each): 480×360px
- Video 2: `"1440 0 480 360 1"`
- Video 3: `"1440 360 480 360 1"`
- Video 4: `"1440 720 480 360 1"`

```xml
<?xml version="1.0" encoding="utf-8"?>
<mlt LC_NUMERIC="C" version="7.0.0" title="Asymmetric 1+3 Layout">
  <profile description="HD 1080p 30fps" width="1920" height="1080" 
           progressive="1" sample_aspect_num="1" sample_aspect_den="1"
           display_aspect_num="16" display_aspect_den="9"
           frame_rate_num="30" frame_rate_den="1" colorspace="709"/>

  <producer id="black" in="0" out="299">
    <property name="mlt_service">color</property>
    <property name="resource">black</property>
  </producer>

  <chain id="main_vid"><property name="mlt_service">avformat</property><property name="resource">main.mp4</property></chain>
  <chain id="small1"><property name="mlt_service">avformat</property><property name="resource">small1.mp4</property></chain>
  <chain id="small2"><property name="mlt_service">avformat</property><property name="resource">small2.mp4</property></chain>
  <chain id="small3"><property name="mlt_service">avformat</property><property name="resource">small3.mp4</property></chain>

  <playlist id="bg"><entry producer="black" in="0" out="299"/></playlist>
  <playlist id="t_main"><entry producer="main_vid" in="0" out="299"/></playlist>
  <playlist id="t_s1"><entry producer="small1" in="0" out="299"/></playlist>
  <playlist id="t_s2"><entry producer="small2" in="0" out="299"/></playlist>
  <playlist id="t_s3"><entry producer="small3" in="0" out="299"/></playlist>

  <tractor id="main" in="0" out="299">
    <multitrack>
      <track producer="bg"/>
      <track producer="t_main"/>
      <track producer="t_s1" hide="audio"/>
      <track producer="t_s2" hide="audio"/>
      <track producer="t_s3" hide="audio"/>
    </multitrack>

    <!-- Main video: 75% left -->
    <transition in="0" out="299">
      <property name="a_track">0</property>
      <property name="b_track">1</property>
      <property name="mlt_service">affine</property>
      <property name="rect">0 0 1440 1080 1</property>
      <property name="fill">1</property>
      <property name="distort">0</property>
    </transition>

    <!-- Small video 1: top-right -->
    <transition in="0" out="299">
      <property name="a_track">0</property>
      <property name="b_track">2</property>
      <property name="mlt_service">affine</property>
      <property name="rect">1440 0 480 360 1</property>
      <property name="fill">1</property>
      <property name="distort">0</property>
    </transition>

    <!-- Small video 2: middle-right -->
    <transition in="0" out="299">
      <property name="a_track">0</property>
      <property name="b_track">3</property>
      <property name="mlt_service">affine</property>
      <property name="rect">1440 360 480 360 1</property>
      <property name="fill">1</property>
      <property name="distort">0</property>
    </transition>

    <!-- Small video 3: bottom-right -->
    <transition in="0" out="299">
      <property name="a_track">0</property>
      <property name="b_track">4</property>
      <property name="mlt_service">affine</property>
      <property name="rect">1440 720 480 360 1</property>
      <property name="fill">1</property>
      <property name="distort">0</property>
    </transition>
  </tractor>
</mlt>
```

---

## Adding borders and gaps between videos

Three proven methods exist for creating visible borders:

**Method 1: Adjust rect values to leave gaps** (recommended)
Reduce video dimensions and offset positions to reveal the black background:

```xml
<!-- 4-way with 4px gaps (952px videos instead of 960px) -->
<transition>
  <property name="rect">2 2 956 536 1</property>      <!-- top-left with 2px margin -->
</transition>
<transition>
  <property name="rect">962 2 956 536 1</property>    <!-- top-right -->
</transition>
<transition>
  <property name="rect">2 542 956 536 1</property>    <!-- bottom-left -->
</transition>
<transition>
  <property name="rect">962 542 956 536 1</property>  <!-- bottom-right -->
</transition>
```

**Method 2: Use colored background for border color**

```xml
<producer id="white_bg">
  <property name="mlt_service">color</property>
  <property name="resource">#FFFFFF</property>  <!-- White borders -->
</producer>
```

**Method 3: Percentage-based gaps**
For a **2-way split with 2% gap**:
```xml
<property name="rect">0%/0%:49%x100%:100%</property>   <!-- Left: 49% width -->
<property name="rect">51%/0%:49%x100%:100%</property>  <!-- Right: starts at 51% -->
```

---

## Audio handling strategies

The `hide` attribute controls audio/video visibility per track:

```xml
<track producer="main_video"/>                  <!-- Audio + Video -->
<track producer="secondary" hide="audio"/>      <!-- Video only -->
<track producer="narration" hide="video"/>      <!-- Audio only -->
<track producer="muted" hide="both"/>           <!-- Neither (disabled) -->
```

**Mixing audio from multiple sources** requires the `mix` transition:

```xml
<!-- Mix audio from tracks 1 and 2 -->
<transition id="audio_mix" in="0" out="299">
  <property name="a_track">1</property>
  <property name="b_track">2</property>
  <property name="mlt_service">mix</property>
  <property name="sum">1</property>            <!-- Sum audio (may clip) -->
  <property name="always_active">1</property>  <!-- Mix throughout -->
</transition>
```

For **volume balancing**, apply the `volume` filter to individual tracks:

```xml
<playlist id="track_loud">
  <entry producer="loud_video" in="0" out="299">
    <filter>
      <property name="mlt_service">volume</property>
      <property name="level">0.5</property>    <!-- 50% volume -->
    </filter>
  </entry>
</playlist>
```

---

## Synchronization and duration handling

All videos in a split screen should match the tractor's duration. Handle different-length sources with these approaches:

**Set explicit in/out points:**
```xml
<entry producer="short_clip" in="0" out="299"/>  <!-- Force 300 frames -->
```

**Loop short clips** using the `loop` property:
```xml
<chain id="short_loop">
  <property name="mlt_service">avformat</property>
  <property name="resource">short.mp4</property>
  <property name="eof">loop</property>
</chain>
```

**Pad with black** using `<blank>` elements in playlists:
```xml
<playlist id="track_short">
  <entry producer="short_clip" in="0" out="149"/>
  <blank length="150"/>  <!-- Pad remaining 150 frames -->
</playlist>
```

---

## Key affine transition properties reference

| Property | Default | Description |
|----------|---------|-------------|
| `rect` | `0%/0%:100%x100%:100%` | Position, size, opacity |
| `fill` | 1 | Scale to fill rect (maintains aspect) |
| `distort` | 0 | Allow aspect ratio distortion |
| `halign` | left | Horizontal align: left/center/right |
| `valign` | top | Vertical align: top/middle/bottom |
| `b_alpha` | 0 | Use B frame's alpha for Porter-Duff |

**Keyframe animation syntax** for animated positions:
```xml
<property name="rect">0=0 0 960 540 1; 30=480 270 960 540 1</property>
```
Format: `frame=X Y W H opacity` with semicolon separators.

## Conclusion

The MLT XML split screen architecture follows a consistent pattern: **black background on track 0**, video tracks above with `hide="audio"` to control sound sources, and **affine transitions linking each video track to track 0** with rect coordinates defining position. The space-separated format `"X Y W H opacity"` provides the most reliable cross-compatibility between Shotcut and direct MLT processing. For borders, subtract pixels from dimensions and offset positions proportionally. The `composite` transition is deprecated—always use `affine` or `qtblend` for new projects.