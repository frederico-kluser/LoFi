# Referência Técnica Completa de MLT XML para Edição de Vídeo com Shotcut

O **MLT (Media Lovin' Toolkit)** é um framework multimídia open-source que serve como motor central do Shotcut, transformando arquivos XML em projetos de vídeo completos. Este documento fornece tudo que você precisa para criar XML válido e funcional, desde estruturas mínimas até composições complexas com múltiplas faixas, filtros e transições. A versão atual do MLT é **7.36.1**, e o Shotcut utiliza arquivos `.mlt` como formato nativo de projeto, permitindo controle programático total sobre cada aspecto da edição.

---

## 1. Fundamentos do Framework MLT

### Arquitetura e relacionamento com Shotcut

O MLT processa streams de vídeo e áudio através de uma arquitetura modular baseada em **producers** (fontes de mídia), **filters** (efeitos), **transitions** (transições) e **consumers** (saídas). O Shotcut adiciona propriedades customizadas prefixadas com `shotcut:` para armazenar estado da interface, mas o core XML segue a especificação MLT padrão.

A estrutura hierárquica fundamental segue este fluxo: arquivos de mídia são carregados por **producers**, organizados sequencialmente em **playlists**, combinados em paralelo através de **tractors** com **tracks**, e processados por **filters** e **transitions** para produzir a saída final.

### Declaração XML e elemento raiz

Todo arquivo MLT deve iniciar com declaração XML padrão e o elemento `<mlt>` como raiz:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<mlt LC_NUMERIC="C" version="7.22.0" title="Meu Projeto" producer="main_bin">
  <!-- conteúdo do projeto -->
</mlt>
```

**Atributos do elemento `<mlt>`:**

| Atributo | Obrigatório | Descrição |
|----------|-------------|-----------|
| `LC_NUMERIC` | Recomendado | Define locale numérico (`"C"` garante parsing consistente de decimais) |
| `version` | Opcional | Versão do MLT (ex: `"7.22.0"`) |
| `root` | Opcional | Caminho base para recursos relativos |
| `title` | Opcional | Título do projeto |
| `producer` | Opcional | ID do producer padrão para playback |
| `profile` | Opcional | Nome do profile (alternativa ao elemento `<profile>`) |

---

## 2. Elemento Profile: configurações de vídeo

O `<profile>` define resolução, frame rate e colorspace do projeto. **Deve ser o primeiro elemento** após `<mlt>`:

```xml
<profile description="Full HD 1080p 30fps"
         width="1920" height="1080"
         progressive="1"
         sample_aspect_num="1" sample_aspect_den="1"
         display_aspect_num="16" display_aspect_den="9"
         frame_rate_num="30" frame_rate_den="1"
         colorspace="709"/>
```

**Atributos obrigatórios do profile:**

| Atributo | Descrição | Exemplos |
|----------|-----------|----------|
| `width` | Largura em pixels | 1920, 3840, 1280 |
| `height` | Altura em pixels | 1080, 2160, 720 |
| `progressive` | 1=progressivo, 0=entrelaçado | 1 |
| `frame_rate_num` | Numerador do frame rate | 30, 25, 24000 |
| `frame_rate_den` | Denominador do frame rate | 1, 1001 |
| `sample_aspect_num` | Numerador do pixel aspect ratio | 1 |
| `sample_aspect_den` | Denominador do pixel aspect ratio | 1 |

**Valores de frame rate comuns:**

- **23.976 fps**: `frame_rate_num="24000" frame_rate_den="1001"`
- **24 fps**: `frame_rate_num="24" frame_rate_den="1"`
- **25 fps (PAL)**: `frame_rate_num="25" frame_rate_den="1"`
- **29.97 fps (NTSC)**: `frame_rate_num="30000" frame_rate_den="1001"`
- **30 fps**: `frame_rate_num="30" frame_rate_den="1"`
- **60 fps**: `frame_rate_num="60" frame_rate_den="1"`

**Valores de colorspace:** `601` (SD), `709` (HD - padrão), `2020` (UHD/4K)

---

## 3. Producer e Chain: fontes de mídia

### Elemento Producer tradicional

```xml
<producer id="video1" in="0" out="299">
  <property name="resource">/caminho/para/video.mp4</property>
  <property name="mlt_service">avformat</property>
  <property name="audio_index">0</property>
  <property name="video_index">0</property>
</producer>
```

**Atributos do producer:**

| Atributo | Descrição |
|----------|-----------|
| `id` | Identificador único (obrigatório para referência) |
| `in` | Frame inicial (0-based) |
| `out` | Frame final (inclusivo) |
| `mlt_service` | Tipo de serviço (`avformat`, `qimage`, `colour`, `pango`) |

### Elemento Chain (MLT 7+ / Shotcut 21.05+)

O `<chain>` substitui `<producer>` para mídia avformat no Shotcut moderno, permitindo **links** para processamento de frames:

```xml
<chain id="chain0" out="599">
  <property name="resource">/caminho/video.mp4</property>
  <property name="mlt_service">avformat-novalidate</property>
  <property name="shotcut:caption">video.mp4</property>
  <link id="link0">
    <property name="mlt_service">timeremap</property>
    <property name="speed_map">0=1;100=0.5</property>
  </link>
</chain>
```

### Propriedades importantes de mídia

| Property | Descrição | Valores |
|----------|-----------|---------|
| `resource` | Caminho do arquivo | Absoluto ou relativo |
| `mlt_service` | Serviço de carregamento | `avformat`, `avformat-novalidate`, `qimage`, `colour` |
| `audio_index` | Stream de áudio | 0, 1, -1 (desabilita), "all" |
| `video_index` | Stream de vídeo | 0, 1, -1 (desabilita) |
| `length` | Duração total em frames | Inteiro |
| `eof` | Comportamento no fim | `pause`, `loop`, `continue` |

### Producer de cor sólida

```xml
<producer id="black" out="18000">
  <property name="mlt_service">colour</property>
  <property name="resource">black</property>
</producer>
```

Cores disponíveis: `black`, `white`, `red`, `green`, `blue` ou hex `0xRRGGBBAA`

### Producer de imagem/sequência

```xml
<producer id="imagem" out="299">
  <property name="mlt_service">qimage</property>
  <property name="resource">imagem.png</property>
  <property name="length">300</property>
</producer>

<!-- Sequência de imagens -->
<producer id="sequencia">
  <property name="mlt_service">qimage</property>
  <property name="resource">frame-%04d.png</property>
  <property name="begin">1</property>
  <property name="ttl">1</property>
</producer>
```

---

## 4. Playlist: organizando clips sequencialmente

O `<playlist>` agrupa entries em sequência linear, formando uma "faixa" de conteúdo:

```xml
<playlist id="playlist0">
  <property name="shotcut:video">1</property>
  <property name="shotcut:name">V1</property>
  
  <entry producer="video1" in="0" out="149"/>
  <blank length="30"/>
  <entry producer="video2" in="50" out="199"/>
</playlist>
```

### Elemento Entry

```xml
<entry producer="producer_id" in="frame_inicial" out="frame_final"/>
```

- `producer`: referência ao ID do producer/chain
- `in`/`out`: pontos de entrada/saída **no source** (não na timeline)
- Duração na timeline = `out - in + 1` frames

### Elemento Blank (lacunas)

```xml
<blank length="60"/>  <!-- 60 frames de silêncio/preto -->
```

Blanks criam espaços onde tracks inferiores ficam visíveis.

---

## 5. Tractor e Multitrack: composição multi-faixa

O `<tractor>` combina múltiplas tracks e aplica transitions/filters:

```xml
<tractor id="tractor0" in="0" out="599">
  <property name="shotcut">1</property>
  
  <multitrack>
    <track producer="background"/>      <!-- Track 0: base -->
    <track producer="playlist_audio" hide="video"/>  <!-- Track 1: só áudio -->
    <track producer="playlist_v1"/>     <!-- Track 2: vídeo principal -->
    <track producer="playlist_v2"/>     <!-- Track 3: overlay -->
  </multitrack>
  
  <!-- Transitions aqui -->
  <transition>...</transition>
  
  <!-- Filters aqui -->
  <filter>...</filter>
</tractor>
```

### Elemento Track

```xml
<track producer="playlist_id" hide="video|audio|both"/>
```

- `producer`: referência ao playlist/producer
- `hide`: oculta vídeo, áudio ou ambos

**Ordem das tracks:** Track 0 é a base (fundo); números maiores ficam por cima.

---

## 6. Transitions: transições entre faixas

Transitions são colocadas **após** `</multitrack>` e **antes** de `</tractor>`:

```xml
<transition id="trans1" in="100" out="124">
  <property name="mlt_service">luma</property>
  <property name="a_track">0</property>
  <property name="b_track">1</property>
  <property name="softness">0.1</property>
</transition>
```

### Dissolve (crossfade de vídeo)

```xml
<transition in="100" out="124">
  <property name="mlt_service">luma</property>
  <property name="a_track">0</property>
  <property name="b_track">1</property>
</transition>
```

Sem `resource`, o luma faz dissolve simples.

### Wipe com mapa luma

```xml
<transition in="100" out="124">
  <property name="mlt_service">luma</property>
  <property name="a_track">0</property>
  <property name="b_track">1</property>
  <property name="resource">wipe_clock.pgm</property>
  <property name="softness">0.1</property>
  <property name="reverse">0</property>
</transition>
```

### Mix (crossfade de áudio)

```xml
<transition in="100" out="124">
  <property name="mlt_service">mix</property>
  <property name="a_track">0</property>
  <property name="b_track">1</property>
  <property name="start">0.0</property>
  <property name="end">1.0</property>
</transition>
```

### Affine (Picture-in-Picture e transformações)

```xml
<transition in="0" out="599">
  <property name="mlt_service">affine</property>
  <property name="a_track">0</property>
  <property name="b_track">1</property>
  <property name="rect">70%/5%:25%x25%:100%</property>
  <property name="fill">1</property>
  <property name="distort">0</property>
</transition>
```

### Blend modes com frei0r.cairoblend

```xml
<transition in="0" out="599">
  <property name="mlt_service">frei0r.cairoblend</property>
  <property name="a_track">0</property>
  <property name="b_track">1</property>
  <property name="0">1.0</property>      <!-- opacidade 0-1 -->
  <property name="1">overlay</property>  <!-- modo de blend -->
</transition>
```

**Modos de blend disponíveis:** `normal`, `add`, `multiply`, `screen`, `overlay`, `darken`, `lighten`, `colordodge`, `colorburn`, `hardlight`, `softlight`, `difference`, `exclusion`, `hslhue`, `hslsaturation`, `hslcolor`, `hslluminosity`

### qtblend (composição Qt)

```xml
<transition in="0" out="599">
  <property name="mlt_service">qtblend</property>
  <property name="a_track">0</property>
  <property name="b_track">1</property>
  <property name="rect">0/0:100%x100%</property>
  <property name="rotation">0</property>
  <property name="compositing">0</property>
</transition>
```

---

## 7. Filters: efeitos de vídeo e áudio

Filters podem ser aplicados em producers, playlists ou tractors:

```xml
<producer id="video1">
  <property name="resource">video.mp4</property>
  <filter mlt_service="brightness">
    <property name="level">1.2</property>
  </filter>
</producer>
```

### Sintaxe de keyframes para animação

```
frame|=valor     Linear interpolation
frame~=valor     Smooth (Catmull-Rom spline)
frame=valor      Discreto (sem interpolação)
```

**Exemplo de animação:**
```xml
<property name="level">0=0;30=1;270=1;299=0</property>
```

### Filtros de vídeo principais

#### Brightness (brilho)
```xml
<filter mlt_service="brightness">
  <property name="level">1.0</property>  <!-- 0=preto, 1=normal, >1=claro -->
</filter>
```

#### frei0r.brightness / contrast0r / saturat0r
```xml
<filter mlt_service="frei0r.brightness">
  <property name="0">0.5</property>  <!-- 0-1, 0.5=normal -->
</filter>

<filter mlt_service="frei0r.contrast0r">
  <property name="0">0.5</property>
</filter>

<filter mlt_service="frei0r.saturat0r">
  <property name="0">0.5</property>  <!-- 0=P&B, 0.5=normal -->
</filter>
```

#### Affine (posição, escala, rotação)
```xml
<filter mlt_service="affine">
  <property name="transition.rect">0%/0%:100%x100%:100</property>
  <property name="transition.fix_rotate_z">45</property>
  <property name="transition.scale_x">1.0</property>
  <property name="transition.scale_y">1.0</property>
</filter>
```

**Formato do rect:** `X/Y:WxH:opacidade` ou `X Y W H opacidade`

#### Box blur
```xml
<filter mlt_service="box_blur">
  <property name="hori">5</property>   <!-- raio horizontal % -->
  <property name="vert">5</property>   <!-- raio vertical % -->
</filter>
```

#### Crop (recorte)
```xml
<filter mlt_service="crop">
  <property name="left">100</property>
  <property name="right">100</property>
  <property name="top">50</property>
  <property name="bottom">50</property>
</filter>
```

### Filtros de áudio

#### Volume
```xml
<filter mlt_service="volume">
  <property name="level">0dB</property>
  <!-- ou animado: -->
  <property name="level">0=-60dB;30=0dB</property>
</filter>
```

#### Fade de áudio animado
```xml
<!-- Fade in -->
<filter mlt_service="volume">
  <property name="level">0=0;30=1</property>
</filter>

<!-- Fade out -->
<filter mlt_service="volume">
  <property name="level">270=1;299=0</property>
</filter>
```

#### Panner (panorâmica estéreo)
```xml
<filter mlt_service="panner">
  <property name="start">0.5</property>  <!-- 0=esq, 0.5=centro, 1=dir -->
</filter>
```

#### SoX filters
```xml
<filter mlt_service="sox.equalizer">
  <property name="0">1000 1q 6</property>  <!-- freq width gain -->
</filter>

<filter mlt_service="sox.compand">
  <property name="0">0.3,1 -90,-90,-70,-70,-60,-20,0,0 -5 0 0.2</property>
</filter>

<filter mlt_service="sox.norm">
  <property name="0">-3</property>  <!-- target dB -->
</filter>
```

### Filtros de texto

#### Pango (producer de texto)
```xml
<producer id="titulo" mlt_service="pango">
  <property name="text">Meu Título</property>
  <property name="font">Sans Bold 72</property>
  <property name="fgcolour">0xffffffff</property>
  <property name="bgcolour">0x00000000</property>
  <property name="olcolour">0x000000ff</property>
  <property name="outline">2</property>
  <property name="align">center</property>
  <property name="valign">middle</property>
</producer>
```

#### qtext (overlay de texto)
```xml
<filter mlt_service="qtext">
  <property name="argument">Texto Overlay</property>
  <property name="geometry">0%/80%:100%x20%:100</property>
  <property name="family">Sans</property>
  <property name="size">48</property>
  <property name="fgcolour">0xffffffff</property>
  <property name="halign">center</property>
  <property name="valign">middle</property>
</filter>
```

#### dynamictext (texto dinâmico)
```xml
<filter mlt_service="dynamictext">
  <property name="argument">#timecode# - #localtime %H:%M:%S#</property>
  <property name="geometry">0%/90%:100%x10%:100</property>
  <property name="family">DejaVu Sans Mono</property>
  <property name="size">36</property>
  <property name="fgcolour">0xffffffff</property>
</filter>
```

**Keywords disponíveis:** `#timecode#`, `#frame#`, `#filedate#`, `#localtime#`, `#resource#`, `#createdate#`

---

## 8. Exemplos Completos Funcionais

### Exemplo 1: Arquivo MLT mínimo válido

```xml
<?xml version="1.0" encoding="utf-8"?>
<mlt LC_NUMERIC="C" version="7.22.0">
  <profile description="HD 1080p 30fps" 
           width="1920" height="1080" progressive="1"
           sample_aspect_num="1" sample_aspect_den="1"
           display_aspect_num="16" display_aspect_den="9"
           frame_rate_num="30" frame_rate_den="1" colorspace="709"/>
  
  <producer id="producer0">
    <property name="resource">video.mp4</property>
  </producer>
</mlt>
```

### Exemplo 2: Clip único com in/out points

```xml
<?xml version="1.0" encoding="utf-8"?>
<mlt LC_NUMERIC="C" version="7.22.0">
  <profile description="HD 1080p 30fps" 
           width="1920" height="1080" progressive="1"
           sample_aspect_num="1" sample_aspect_den="1"
           display_aspect_num="16" display_aspect_den="9"
           frame_rate_num="30" frame_rate_den="1" colorspace="709"/>

  <!-- Fonte de mídia -->
  <chain id="chain0" out="599">
    <property name="resource">/caminho/video.mp4</property>
    <property name="mlt_service">avformat-novalidate</property>
  </chain>

  <!-- Background preto (requerido pelo Shotcut) -->
  <producer id="black" out="18000">
    <property name="mlt_service">colour</property>
    <property name="resource">black</property>
  </producer>

  <playlist id="main_bin"/>

  <!-- Track de vídeo usando frames 90-389 do source -->
  <playlist id="playlist0">
    <property name="shotcut:video">1</property>
    <property name="shotcut:name">V1</property>
    <entry producer="chain0" in="90" out="389"/>
  </playlist>

  <playlist id="background">
    <entry producer="black" in="0" out="299"/>
  </playlist>

  <tractor id="tractor0" in="0" out="299">
    <property name="shotcut">1</property>
    <track producer="background"/>
    <track producer="playlist0"/>
    <transition>
      <property name="a_track">0</property>
      <property name="b_track">1</property>
      <property name="mlt_service">mix</property>
      <property name="sum">1</property>
    </transition>
    <transition>
      <property name="a_track">0</property>
      <property name="b_track">1</property>
      <property name="mlt_service">frei0r.cairoblend</property>
    </transition>
  </tractor>
</mlt>
```

### Exemplo 3: Dois clips sequenciais

```xml
<?xml version="1.0" encoding="utf-8"?>
<mlt LC_NUMERIC="C" version="7.22.0">
  <profile description="HD 1080p 30fps" 
           width="1920" height="1080" progressive="1"
           sample_aspect_num="1" sample_aspect_den="1"
           display_aspect_num="16" display_aspect_den="9"
           frame_rate_num="30" frame_rate_den="1" colorspace="709"/>

  <chain id="clip1" out="299">
    <property name="resource">clip1.mp4</property>
    <property name="mlt_service">avformat-novalidate</property>
  </chain>

  <chain id="clip2" out="299">
    <property name="resource">clip2.mp4</property>
    <property name="mlt_service">avformat-novalidate</property>
  </chain>

  <producer id="black" out="18000">
    <property name="mlt_service">colour</property>
    <property name="resource">black</property>
  </producer>

  <playlist id="main_bin"/>

  <!-- Clips em sequência: 0-299, 300-599 -->
  <playlist id="playlist0">
    <property name="shotcut:video">1</property>
    <property name="shotcut:name">V1</property>
    <entry producer="clip1" in="0" out="299"/>
    <entry producer="clip2" in="0" out="299"/>
  </playlist>

  <playlist id="background">
    <entry producer="black" in="0" out="599"/>
  </playlist>

  <tractor id="tractor0" in="0" out="599">
    <property name="shotcut">1</property>
    <track producer="background"/>
    <track producer="playlist0"/>
    <transition>
      <property name="a_track">0</property>
      <property name="b_track">1</property>
      <property name="mlt_service">frei0r.cairoblend</property>
    </transition>
  </tractor>
</mlt>
```

### Exemplo 4: Cross-dissolve entre clips

```xml
<?xml version="1.0" encoding="utf-8"?>
<mlt LC_NUMERIC="C" version="7.22.0">
  <profile description="HD 1080p 30fps" 
           width="1920" height="1080" progressive="1"
           sample_aspect_num="1" sample_aspect_den="1"
           display_aspect_num="16" display_aspect_den="9"
           frame_rate_num="30" frame_rate_den="1" colorspace="709"/>

  <chain id="clip1" out="149">
    <property name="resource">clip1.mp4</property>
    <property name="mlt_service">avformat-novalidate</property>
  </chain>

  <chain id="clip2" out="149">
    <property name="resource">clip2.mp4</property>
    <property name="mlt_service">avformat-novalidate</property>
  </chain>

  <producer id="black" out="18000">
    <property name="mlt_service">colour</property>
    <property name="resource">black</property>
  </producer>

  <playlist id="main_bin"/>

  <!-- Track 0: primeiro clip termina no frame 124 -->
  <playlist id="track0">
    <entry producer="clip1" in="0" out="124"/>
  </playlist>

  <!-- Track 1: segundo clip começa no frame 100 (overlap de 25 frames) -->
  <playlist id="track1">
    <blank length="100"/>
    <entry producer="clip2" in="0" out="149"/>
  </playlist>

  <playlist id="background">
    <entry producer="black" in="0" out="249"/>
  </playlist>

  <tractor id="tractor0" in="0" out="249">
    <property name="shotcut">1</property>
    <track producer="background"/>
    <track producer="track0"/>
    <track producer="track1"/>
    
    <!-- Video dissolve nos frames 100-124 -->
    <transition in="100" out="124">
      <property name="mlt_service">luma</property>
      <property name="a_track">1</property>
      <property name="b_track">2</property>
    </transition>
    
    <!-- Audio crossfade nos mesmos frames -->
    <transition in="100" out="124">
      <property name="mlt_service">mix</property>
      <property name="a_track">1</property>
      <property name="b_track">2</property>
      <property name="start">0.0</property>
      <property name="end">1.0</property>
    </transition>
    
    <!-- Composição padrão -->
    <transition>
      <property name="a_track">0</property>
      <property name="b_track">1</property>
      <property name="mlt_service">frei0r.cairoblend</property>
    </transition>
    <transition>
      <property name="a_track">0</property>
      <property name="b_track">2</property>
      <property name="mlt_service">frei0r.cairoblend</property>
    </transition>
  </tractor>
</mlt>
```

### Exemplo 5: Text overlay sobre vídeo

```xml
<?xml version="1.0" encoding="utf-8"?>
<mlt LC_NUMERIC="C" version="7.22.0">
  <profile description="HD 1080p 30fps" 
           width="1920" height="1080" progressive="1"
           sample_aspect_num="1" sample_aspect_den="1"
           display_aspect_num="16" display_aspect_den="9"
           frame_rate_num="30" frame_rate_den="1" colorspace="709"/>

  <chain id="video" out="299">
    <property name="resource">video.mp4</property>
    <property name="mlt_service">avformat-novalidate</property>
  </chain>

  <producer id="titulo" out="299">
    <property name="mlt_service">pango</property>
    <property name="text">Meu Título Incrível</property>
    <property name="font">Sans Bold 72</property>
    <property name="fgcolour">0xffffffff</property>
    <property name="bgcolour">0x00000000</property>
    <property name="olcolour">0x000000aa</property>
    <property name="outline">3</property>
    <property name="align">center</property>
    <property name="length">300</property>
  </producer>

  <producer id="black" out="18000">
    <property name="mlt_service">colour</property>
    <property name="resource">black</property>
  </producer>

  <playlist id="main_bin"/>

  <playlist id="video_track">
    <entry producer="video" in="0" out="299"/>
  </playlist>

  <playlist id="titulo_track">
    <entry producer="titulo" in="0" out="299"/>
  </playlist>

  <playlist id="background">
    <entry producer="black" in="0" out="299"/>
  </playlist>

  <tractor id="tractor0" in="0" out="299">
    <property name="shotcut">1</property>
    <track producer="background"/>
    <track producer="video_track"/>
    <track producer="titulo_track"/>
    
    <!-- Compõe vídeo sobre background -->
    <transition>
      <property name="a_track">0</property>
      <property name="b_track">1</property>
      <property name="mlt_service">frei0r.cairoblend</property>
    </transition>
    
    <!-- Compõe título sobre vídeo, posicionado na parte inferior -->
    <transition in="0" out="299">
      <property name="mlt_service">affine</property>
      <property name="a_track">1</property>
      <property name="b_track">2</property>
      <property name="rect">0%/80%:100%x20%:100%</property>
      <property name="fill">1</property>
    </transition>
  </tractor>
</mlt>
```

### Exemplo 6: Picture-in-Picture

```xml
<?xml version="1.0" encoding="utf-8"?>
<mlt LC_NUMERIC="C" version="7.22.0">
  <profile description="HD 1080p 30fps" 
           width="1920" height="1080" progressive="1"
           sample_aspect_num="1" sample_aspect_den="1"
           display_aspect_num="16" display_aspect_den="9"
           frame_rate_num="30" frame_rate_den="1" colorspace="709"/>

  <chain id="main_video" out="599">
    <property name="resource">main.mp4</property>
    <property name="mlt_service">avformat-novalidate</property>
  </chain>

  <chain id="pip_video" out="599">
    <property name="resource">pip.mp4</property>
    <property name="mlt_service">avformat-novalidate</property>
  </chain>

  <producer id="black" out="18000">
    <property name="mlt_service">colour</property>
    <property name="resource">black</property>
  </producer>

  <playlist id="main_bin"/>

  <playlist id="main_track">
    <entry producer="main_video" in="0" out="599"/>
  </playlist>

  <playlist id="pip_track">
    <entry producer="pip_video" in="0" out="599"/>
  </playlist>

  <playlist id="background">
    <entry producer="black" in="0" out="599"/>
  </playlist>

  <tractor id="tractor0" in="0" out="599">
    <property name="shotcut">1</property>
    <track producer="background"/>
    <track producer="main_track"/>
    <track producer="pip_track"/>
    
    <!-- Vídeo principal em tela cheia -->
    <transition>
      <property name="a_track">0</property>
      <property name="b_track">1</property>
      <property name="mlt_service">frei0r.cairoblend</property>
    </transition>
    
    <!-- PIP no canto superior direito, 25% do tamanho -->
    <transition in="0" out="599">
      <property name="mlt_service">affine</property>
      <property name="a_track">1</property>
      <property name="b_track">2</property>
      <property name="rect">70%/5%:25%x25%:100%</property>
      <property name="fill">1</property>
      <property name="distort">0</property>
    </transition>
    
    <!-- Mix de áudio -->
    <transition>
      <property name="a_track">0</property>
      <property name="b_track">1</property>
      <property name="mlt_service">mix</property>
      <property name="sum">1</property>
    </transition>
  </tractor>
</mlt>
```

### Exemplo 7: Audio fade in/out

```xml
<?xml version="1.0" encoding="utf-8"?>
<mlt LC_NUMERIC="C" version="7.22.0">
  <profile description="HD 1080p 30fps" 
           width="1920" height="1080" progressive="1"
           sample_aspect_num="1" sample_aspect_den="1"
           display_aspect_num="16" display_aspect_den="9"
           frame_rate_num="30" frame_rate_den="1" colorspace="709"/>

  <chain id="video" out="299">
    <property name="resource">video.mp4</property>
    <property name="mlt_service">avformat-novalidate</property>
    
    <!-- Fade in de áudio nos primeiros 30 frames -->
    <filter id="fadeIn">
      <property name="mlt_service">volume</property>
      <property name="shotcut:filter">fadeInVolume</property>
      <property name="level">0=0;30=1</property>
    </filter>
    
    <!-- Fade out de áudio nos últimos 30 frames -->
    <filter id="fadeOut">
      <property name="mlt_service">volume</property>
      <property name="shotcut:filter">fadeOutVolume</property>
      <property name="level">269=1;299=0</property>
    </filter>
  </chain>

  <producer id="black" out="18000">
    <property name="mlt_service">colour</property>
    <property name="resource">black</property>
  </producer>

  <playlist id="main_bin"/>

  <playlist id="playlist0">
    <property name="shotcut:video">1</property>
    <entry producer="video" in="0" out="299"/>
  </playlist>

  <playlist id="background">
    <entry producer="black" in="0" out="299"/>
  </playlist>

  <tractor id="tractor0" in="0" out="299">
    <property name="shotcut">1</property>
    <track producer="background"/>
    <track producer="playlist0"/>
    <transition>
      <property name="a_track">0</property>
      <property name="b_track">1</property>
      <property name="mlt_service">frei0r.cairoblend</property>
    </transition>
  </tractor>
</mlt>
```

### Exemplo 8: Correção de cor

```xml
<?xml version="1.0" encoding="utf-8"?>
<mlt LC_NUMERIC="C" version="7.22.0">
  <profile description="HD 1080p 30fps" 
           width="1920" height="1080" progressive="1"
           sample_aspect_num="1" sample_aspect_den="1"
           display_aspect_num="16" display_aspect_den="9"
           frame_rate_num="30" frame_rate_den="1" colorspace="709"/>

  <chain id="video" out="299">
    <property name="resource">video.mp4</property>
    <property name="mlt_service">avformat-novalidate</property>
    
    <!-- Aumentar brilho -->
    <filter>
      <property name="mlt_service">brightness</property>
      <property name="level">1.15</property>
    </filter>
    
    <!-- Aumentar contraste -->
    <filter>
      <property name="mlt_service">frei0r.contrast0r</property>
      <property name="0">0.55</property>
    </filter>
    
    <!-- Aumentar saturação -->
    <filter>
      <property name="mlt_service">frei0r.saturat0r</property>
      <property name="0">0.6</property>
    </filter>
    
    <!-- Lift/Gamma/Gain para color grading -->
    <filter>
      <property name="mlt_service">lift_gamma_gain</property>
      <property name="lift_r">0.95</property>
      <property name="lift_g">0.95</property>
      <property name="lift_b">1.0</property>
      <property name="gamma_r">1.0</property>
      <property name="gamma_g">1.0</property>
      <property name="gamma_b">0.95</property>
      <property name="gain_r">1.05</property>
      <property name="gain_g">1.0</property>
      <property name="gain_b">0.95</property>
    </filter>
  </chain>

  <producer id="black" out="18000">
    <property name="mlt_service">colour</property>
    <property name="resource">black</property>
  </producer>

  <playlist id="main_bin"/>

  <playlist id="playlist0">
    <entry producer="video" in="0" out="299"/>
  </playlist>

  <playlist id="background">
    <entry producer="black" in="0" out="299"/>
  </playlist>

  <tractor id="tractor0" in="0" out="299">
    <property name="shotcut">1</property>
    <track producer="background"/>
    <track producer="playlist0"/>
    <transition>
      <property name="a_track">0</property>
      <property name="b_track">1</property>
      <property name="mlt_service">frei0r.cairoblend</property>
    </transition>
  </tractor>
</mlt>
```

### Exemplo 9: Animação keyframed (zoom e movimento)

```xml
<?xml version="1.0" encoding="utf-8"?>
<mlt LC_NUMERIC="C" version="7.22.0">
  <profile description="HD 1080p 30fps" 
           width="1920" height="1080" progressive="1"
           sample_aspect_num="1" sample_aspect_den="1"
           display_aspect_num="16" display_aspect_den="9"
           frame_rate_num="30" frame_rate_den="1" colorspace="709"/>

  <chain id="video" out="299">
    <property name="resource">video.mp4</property>
    <property name="mlt_service">avformat-novalidate</property>
    
    <!-- Animação de zoom e posição -->
    <filter>
      <property name="mlt_service">affine</property>
      <property name="shotcut:filter">affineSizePosition</property>
      <!-- Formato: frame=X Y W H opacity -->
      <!-- Começa em tela cheia, termina com zoom 150% centralizado -->
      <property name="rect">0~=0 0 1920 1080 1;150~=320 180 2880 1620 1;299~=0 0 1920 1080 1</property>
    </filter>
    
    <!-- Rotação animada -->
    <filter>
      <property name="mlt_service">affine</property>
      <property name="transition.fix_rotate_z">0=0;150=15;299=0</property>
      <property name="transition.rect">0%/0%:100%x100%</property>
    </filter>
  </chain>

  <producer id="black" out="18000">
    <property name="mlt_service">colour</property>
    <property name="resource">black</property>
  </producer>

  <playlist id="main_bin"/>

  <playlist id="playlist0">
    <entry producer="video" in="0" out="299"/>
  </playlist>

  <playlist id="background">
    <entry producer="black" in="0" out="299"/>
  </playlist>

  <tractor id="tractor0" in="0" out="299">
    <property name="shotcut">1</property>
    <track producer="background"/>
    <track producer="playlist0"/>
    <transition>
      <property name="a_track">0</property>
      <property name="b_track">1</property>
      <property name="mlt_service">frei0r.cairoblend</property>
    </transition>
  </tractor>
</mlt>
```

### Exemplo 10: Projeto multi-track completo

```xml
<?xml version="1.0" encoding="utf-8"?>
<mlt LC_NUMERIC="C" version="7.22.0" title="Projeto Completo">
  <profile description="HD 1080p 30fps" 
           width="1920" height="1080" progressive="1"
           sample_aspect_num="1" sample_aspect_den="1"
           display_aspect_num="16" display_aspect_den="9"
           frame_rate_num="30" frame_rate_den="1" colorspace="709"/>

  <!-- Fontes de mídia -->
  <chain id="main_video" out="599">
    <property name="resource">main_video.mp4</property>
    <property name="mlt_service">avformat-novalidate</property>
    <property name="shotcut:caption">main_video.mp4</property>
  </chain>

  <chain id="broll" out="299">
    <property name="resource">broll.mp4</property>
    <property name="mlt_service">avformat-novalidate</property>
  </chain>

  <chain id="music" out="599">
    <property name="resource">background_music.mp3</property>
    <property name="mlt_service">avformat-novalidate</property>
  </chain>

  <producer id="lower_third" out="149">
    <property name="mlt_service">pango</property>
    <property name="text">João Silva - Especialista</property>
    <property name="font">Sans Bold 48</property>
    <property name="fgcolour">0xffffffff</property>
    <property name="bgcolour">0x000000aa</property>
    <property name="pad">20</property>
    <property name="length">150</property>
  </producer>

  <producer id="black" out="18000">
    <property name="mlt_service">colour</property>
    <property name="resource">black</property>
  </producer>

  <playlist id="main_bin">
    <property name="shotcut:name">main bin</property>
  </playlist>

  <!-- Track de áudio (A1) -->
  <playlist id="audio_track">
    <property name="shotcut:audio">1</property>
    <property name="shotcut:name">A1</property>
    <entry producer="music" in="0" out="599">
      <!-- Volume reduzido da música -->
      <filter>
        <property name="mlt_service">volume</property>
        <property name="level">-12dB</property>
      </filter>
      <!-- Fade in/out da música -->
      <filter>
        <property name="mlt_service">volume</property>
        <property name="level">0=0;60=1;539=1;599=0</property>
      </filter>
    </entry>
  </playlist>

  <!-- Track de vídeo principal (V1) -->
  <playlist id="video_track">
    <property name="shotcut:video">1</property>
    <property name="shotcut:name">V1</property>
    <entry producer="main_video" in="0" out="599"/>
  </playlist>

  <!-- Track de B-roll (V2) -->
  <playlist id="broll_track">
    <property name="shotcut:video">1</property>
    <property name="shotcut:name">V2</property>
    <blank length="200"/>
    <entry producer="broll" in="0" out="199"/>
    <blank length="200"/>
  </playlist>

  <!-- Track de títulos (V3) -->
  <playlist id="titles_track">
    <property name="shotcut:video">1</property>
    <property name="shotcut:name">V3</property>
    <blank length="100"/>
    <entry producer="lower_third" in="0" out="149"/>
    <blank length="350"/>
  </playlist>

  <playlist id="background">
    <entry producer="black" in="0" out="599"/>
  </playlist>

  <tractor id="tractor0" in="0" out="599">
    <property name="shotcut">1</property>
    <property name="shotcut:trackHeight">50</property>
    <property name="shotcut:scaleFactor">1.0</property>
    
    <track producer="background"/>
    <track producer="audio_track" hide="video"/>
    <track producer="video_track"/>
    <track producer="broll_track"/>
    <track producer="titles_track"/>
    
    <!-- Mixagem de áudio -->
    <transition>
      <property name="a_track">0</property>
      <property name="b_track">1</property>
      <property name="mlt_service">mix</property>
      <property name="sum">1</property>
    </transition>
    <transition>
      <property name="a_track">0</property>
      <property name="b_track">2</property>
      <property name="mlt_service">mix</property>
      <property name="sum">1</property>
    </transition>
    
    <!-- Composição de vídeo -->
    <transition>
      <property name="a_track">0</property>
      <property name="b_track">2</property>
      <property name="mlt_service">frei0r.cairoblend</property>
    </transition>
    
    <!-- B-roll sobre vídeo principal -->
    <transition>
      <property name="a_track">2</property>
      <property name="b_track">3</property>
      <property name="mlt_service">frei0r.cairoblend</property>
    </transition>
    
    <!-- Lower third posicionado -->
    <transition in="100" out="249">
      <property name="mlt_service">affine</property>
      <property name="a_track">2</property>
      <property name="b_track">4</property>
      <property name="rect">5%/75%:40%x15%:100%</property>
      <property name="fill">1</property>
    </transition>
  </tractor>
</mlt>
```

---

## 9. Referência Rápida de Filtros

### Filtros de Vídeo

| Service Name | Descrição | Parâmetros Principais |
|--------------|-----------|----------------------|
| `brightness` | Brilho | `level`: 0-2 (1=normal) |
| `frei0r.brightness` | Brilho frei0r | `0`: 0-1 (0.5=normal) |
| `frei0r.contrast0r` | Contraste | `0`: 0-1 (0.5=normal) |
| `frei0r.saturat0r` | Saturação | `0`: 0-1 (0.5=normal) |
| `frei0r.hueshift0r` | Rotação de matiz | `0`: 0-1 |
| `lift_gamma_gain` | Color grading | `lift_r/g/b`, `gamma_r/g/b`, `gain_r/g/b` |
| `affine` | Transformação | `rect`, `rotation`, `scale_x/y` |
| `box_blur` | Blur | `hori`, `vert`: 0-100 |
| `crop` | Recorte | `left`, `right`, `top`, `bottom` |
| `frei0r.vignette` | Vinheta | `0`: aspect, `1`: clear center, `2`: softness |
| `frei0r.glow` | Glow | `0`: blur amount |
| `greyscale` | Preto e branco | (sem parâmetros) |

### Filtros de Áudio

| Service Name | Descrição | Parâmetros |
|--------------|-----------|------------|
| `volume` | Volume | `level`: dB ou linear, animável |
| `panner` | Panorâmica | `start`, `end`: 0-1 |
| `mono` | Mixdown mono | `channels`: 1 |
| `sox.equalizer` | EQ paramétrico | `freq width gain` |
| `sox.compand` | Compressor | attack,decay levels |
| `sox.norm` | Normalização | target dB |
| `sox.reverb` | Reverb | múltiplos params |
| `sox.highpass` | Highpass filter | frequência |
| `sox.lowpass` | Lowpass filter | frequência |

### Filtros de Texto

| Service Name | Tipo | Parâmetros |
|--------------|------|------------|
| `pango` | Producer | `text`, `font`, `fgcolour`, `bgcolour`, `align` |
| `qtext` | Filter | `argument`, `geometry`, `family`, `size` |
| `dynamictext` | Filter | `argument` (com keywords), `geometry` |

---

## 10. Referência Rápida de Transitions

| Service Name | Tipo | Uso | Parâmetros Principais |
|--------------|------|-----|----------------------|
| `luma` | Dissolve/Wipe | Crossfade de vídeo | `resource`, `softness`, `reverse` |
| `mix` | Audio crossfade | Mixagem de áudio | `start`, `end`, `sum` |
| `affine` | Transform | PIP, posição | `rect`, `rotation`, `fill` |
| `qtblend` | Composite | Composição Qt | `rect`, `compositing`, `rotation` |
| `frei0r.cairoblend` | Blend modes | Modos de mesclagem | `0`: opacity, `1`: blend mode |
| `frei0r.cairoaffineblend` | Transform + Blend | Combo | position, scale, rotation, blend |

---

## 11. Propriedades Shotcut-Específicas

| Elemento | Property | Valor | Descrição |
|----------|----------|-------|-----------|
| tractor | `shotcut` | `1` | Indica projeto editável no Shotcut |
| playlist | `shotcut:video` | `1` | Track de vídeo |
| playlist | `shotcut:audio` | `1` | Track somente áudio |
| playlist | `shotcut:name` | string | Nome da track na UI |
| filter | `shotcut:filter` | string | ID do filtro para UI |
| producer | `shotcut:caption` | string | Nome de exibição |
| producer | `shotcut:hash` | MD5 | Hash para identificação |
| tractor | `shotcut:trackHeight` | int | Altura das tracks |
| tractor | `shotcut:scaleFactor` | float | Zoom da timeline |

---

## 12. Troubleshooting e Edge Cases

### Erros comuns de parsing

**Ordem dos elementos:** Producers devem ser definidos antes de serem referenciados. O parser do MLT (libxml2) é sensível à ordem.

**IDs duplicados:** Cada elemento deve ter ID único. IDs duplicados causam comportamento indefinido.

**Locale numérico:** Sempre use `LC_NUMERIC="C"` para garantir parsing consistente de decimais em qualquer sistema.

**In/out inválidos:** Se `out` exceder a duração do source, o comportamento depende da propriedade `eof` (default: pause).

### Arquivos faltantes

Quando um arquivo de mídia não é encontrado:
- Shotcut exibe warning "Your project is missing some files"
- Clips aparecem com ícone vermelho
- MLT renderiza frames pretos no lugar do conteúdo faltante
- Usuário pode relocar arquivos ou continuar sem eles

### Checklist de validação

```
✓ Declaração XML presente (<?xml version="1.0"?>)
✓ LC_NUMERIC="C" no elemento <mlt>
✓ Profile com todos atributos obrigatórios
✓ Producer "black" definido
✓ Playlist "main_bin" presente
✓ Playlist "background" como primeira track
✓ Propriedade shotcut="1" no tractor principal
✓ Todos IDs únicos
✓ Referências apontam para IDs existentes
✓ Índices de track nas transitions são válidos
```

### Limites conhecidos

- Resoluções muito altas (>8K) podem causar problemas de memória
- Projetos com centenas de clips podem ter lentidão no carregamento
- Alguns filtros frei0r podem não estar disponíveis em todas instalações
- Keyframes muito próximos podem causar artefatos de interpolação

---

## 13. Problemas Comuns e Soluções

### Erro "INVALIDE" ou "INVALID" em Producers de Texto

**Sintoma:** Ao criar producers Pango separados e referenciá-los em playlists, o Shotcut mostra "+INVALIDE.txt" na timeline e a track fica preta, bloqueando o vídeo abaixo.

**Causa:** Producers Pango separados (especialmente com markup complexo) podem falhar ao carregar quando referenciados em playlists de tracks separadas. Isso é um problema conhecido no Shotcut/MLT com producers de texto standalone.

**❌ Abordagem INCORRETA (causa erro):**
```xml
<!-- NÃO FAÇA ISSO -->
<producer id="text_0" out="299">
  <property name="mlt_service">pango</property>
  <property name="markup">&lt;span font='Sans Bold 72'&gt;Texto&lt;/span&gt;</property>
  <property name="text">Meu Texto</property>
</producer>

<playlist id="text_playlist">
  <entry producer="text_0" in="0" out="299"/>
</playlist>

<multitrack>
  <track producer="video_playlist"/>
  <track producer="text_playlist"/>  <!-- CAUSA INVALIDE -->
</multitrack>
```

**✅ Abordagem CORRETA (funciona):**
```xml
<!-- FAÇA ASSIM: aplique filtro de texto diretamente nos entries -->
<playlist id="video_playlist">
  <entry producer="video_clip" in="0" out="299">
    <filter>
      <property name="mlt_service">qtext</property>
      <property name="argument">Meu Texto Aqui</property>
      <property name="family">Sans</property>
      <property name="size">64</property>
      <property name="weight">700</property>
      <property name="fgcolour">0xffffffff</property>
      <property name="bgcolour">0xcc000000</property>
      <property name="olcolour">0x000000ff</property>
      <property name="outline">2</property>
      <property name="pad">20</property>
      <property name="halign">left</property>
      <property name="valign">bottom</property>
      <property name="geometry">0=100/900:800x80;299=-700/900:800x80</property>
    </filter>
  </entry>
</playlist>

<multitrack>
  <track producer="video_playlist"/>  <!-- Texto embutido, funciona! -->
</multitrack>
```

### Texto Animado (Scrolling Text)

Para criar texto que desliza pela tela (como um ticker de notícias), use o filtro `qtext` com propriedade `geometry` animada:

```xml
<entry producer="video" in="0" out="599">
  <filter>
    <property name="mlt_service">qtext</property>
    <property name="argument">FASSounds - Nome da Música</property>
    <property name="family">Sans</property>
    <property name="size">64</property>
    <property name="weight">700</property>
    <property name="fgcolour">0xffffffff</property>
    <property name="bgcolour">0xcc000000</property>
    <property name="outline">2</property>
    <property name="pad">20</property>
    <property name="halign">left</property>
    <property name="valign">bottom</property>
    <!-- Scroll da direita para esquerda em 12 segundos (360 frames @ 30fps) -->
    <property name="geometry">0=2020/972:800x80;360=-800/972:800x80</property>
  </filter>
</entry>
```

**Formato do geometry para animação:**
- `frame=X/Y:WxH` - posição e tamanho em cada keyframe
- Use valores X negativos para posicionar fora da tela à esquerda
- Use valores X maiores que a largura para posicionar fora à direita
- Y em pixels ou porcentagem da altura (ex: 90% da altura = 972 pixels em 1080p)

### Problema de Posicionamento: Texto Saindo da Tela

**Sintoma:** Textos longos aparecem cortados ou completamente fora da tela (especialmente pela esquerda), mesmo quando configurados para alinhar à direita.

**Causa:** Quando você calcula a posição X baseada no comprimento estimado do texto, textos muito longos resultam em valores X negativos, fazendo o texto começar fora da área visível.

**❌ Abordagem INCORRETA:**
```python
# Calcular X baseado no comprimento do texto
estimated_text_width = len(text) * (font_size * 0.6)
x_pos = screen_width - margin_right - estimated_text_width  # Pode ficar negativo!
geometry = f"0={int(x_pos)}/{y_pos}:800x120"
```

**Exemplo do problema:**
```
Texto: "FASSounds - Midnight Works (Chill Cozy Lofi)" (44 caracteres)
Largura estimada: 44 * (96 * 0.6) = 2534px
X calculado: 1920 - 50 - 2534 = -664px ❌ (NEGATIVO!)
Resultado: Texto começa fora da tela pela esquerda
```

**✅ Abordagem CORRETA:**
```xml
<!-- Use uma caixa que cobre toda (ou quase toda) a largura da tela -->
<!-- O alinhamento (halign) posiciona o texto DENTRO da caixa -->
<entry producer="video" in="0" out="599">
  <filter>
    <property name="mlt_service">qtext</property>
    <property name="argument">FASSounds - Midnight Works (Chill Cozy Lofi)</property>
    <property name="family">Sans</property>
    <property name="size">96</property>
    <property name="weight">700</property>
    <property name="halign">right</property>  <!-- Alinha à DIREITA dentro da caixa -->
    <property name="valign">bottom</property>
    <!-- X=0, Largura=1870 (tela toda menos 50px de margem direita) -->
    <property name="geometry">0=0/910:1870x120</property>
  </filter>
</entry>
```

**Implementação em Python (corrigida):**
```python
# Posição fixa que funciona para QUALQUER tamanho de texto
x_pos = 0  # Começar no início da tela
box_width = WIDTH - TEXT_MARGIN_RIGHT  # 1920 - 50 = 1870px
box_height = 120
y_pos = HEIGHT - TEXT_MARGIN_BOTTOM - box_height  # 1080 - 50 - 120 = 910

geometry = f"0={x_pos}/{y_pos}:{box_width}x{box_height}"
# Resultado: "0=0/910:1870x120"
# A propriedade halign="right" garante que o texto fica à direita DENTRO da caixa
```

**Princípio chave:**
- A propriedade `geometry` define a **caixa de renderização** (X/Y/Width/Height)
- As propriedades `halign` e `valign` controlam o **alinhamento do texto DENTRO dessa caixa**
- Para texto alinhado à direita: use caixa grande + `halign="right"` ao invés de calcular X baseado no tamanho do texto

**Animação com texto flutuante (movimento vertical):**
```python
# Para animação vertical, apenas varie o Y mantendo X e Width fixos
def get_y_position(frame_number):
    cycle_position = (frame_number % cycle_frames) / cycle_frames
    sine_value = math.sin(cycle_position * 2 * math.pi)
    y_offset = sine_value * amplitude  # Ex: amplitude = 30px
    return y_base - y_offset

# Gerar keyframes
keyframes = []
for frame in [0, 15, 30, 45, 60]:  # Keyframes a cada 0.5s @ 30fps
    y = get_y_position(frame)
    keyframes.append(f"{frame}~=0/{int(y)}:1870x120")

geometry = ";".join(keyframes)
# Resultado: "0~=0/910:1870x120;15~=0/880:1870x120;30~=0/910:1870x120;..."
```

### Layers de Cor Transparente Bloqueando Vídeo

**Problema:** Ao criar producers `colour` transparentes ou semi-transparentes em tracks separadas, o vídeo abaixo não renderiza.

**Solução:** Evite usar producers colour transparentes em tracks separadas. Se precisar de uma camada de cor semi-transparente, aplique como filtro no próprio vídeo:

```xml
<!-- Aplicar vinheta ou overlay de cor diretamente no vídeo -->
<entry producer="video" in="0" out="299">
  <filter>
    <property name="mlt_service">frei0r.vignette</property>
    <property name="0">0.5</property>  <!-- aspect -->
    <property name="1">0.3</property>  <!-- clear center -->
    <property name="2">0.2</property>  <!-- softness -->
  </filter>
</entry>
```

### Problemas com Markup Pango

**Problema:** Caracteres especiais em markup Pango causam erro de parsing.

**Solução 1 - Usar CDATA:**
```xml
<property name="markup"><![CDATA[<span font='Sans Bold 72' foreground='white'>Texto & Símbolos < > "</span>]]></property>
```

**Solução 2 - Escapar caracteres XML:**
```xml
<property name="markup">&lt;span font='Sans Bold 72'&gt;Texto &amp; Símbolos&lt;/span&gt;</property>
```

**Solução 3 - Usar qtext sem markup (recomendado):**
```xml
<filter>
  <property name="mlt_service">qtext</property>
  <property name="argument">Texto simples sem markup</property>
  <!-- Estilização via propriedades individuais -->
</filter>
```

### Otimização para YouTube (2026)

Para projetos destinados ao YouTube, use estas configurações no profile:

```xml
<profile description="Full HD 1080p 30fps YouTube"
         width="1920" height="1080"
         progressive="1"
         sample_aspect_num="1" sample_aspect_den="1"
         display_aspect_num="16" display_aspect_den="9"
         frame_rate_num="30" frame_rate_den="1"
         colorspace="709"/>
```

**Configurações de export recomendadas:**
- **Formato:** MP4
- **Codec de vídeo:** H.264 (libx264)
- **Bitrate:** 8000k-12000k para 1080p 30fps
- **Rate control:** Quality-based VBR, qualidade 55-60%
- **Codec de áudio:** AAC
- **Bitrate de áudio:** 192k-256k

**Notas importantes:**
- 1080p 30fps é o padrão mais usado e recomendado
- 4K requer bitrate de 35-68 Mbps
- Evite 1080p 24fps (considere usar 1440p ou 4K se possível)
- 60fps não requer bitrate adicional comparado a 30fps no YouTube

### Problemas com Transitions entre Tracks

**Sintoma:** Vídeo não aparece ou fica preto mesmo com transitions configuradas.

**Causa:** Ordem incorreta das transitions ou falta de transition de composição.

**Solução:** Sempre inclua estas transitions para composição multi-track:

```xml
<tractor id="tractor0">
  <multitrack>
    <track producer="background"/>     <!-- Track 0 -->
    <track producer="audio" hide="video"/>  <!-- Track 1 -->
    <track producer="video"/>          <!-- Track 2 -->
  </multitrack>

  <!-- Mix de áudio -->
  <transition>
    <property name="a_track">0</property>
    <property name="b_track">1</property>
    <property name="mlt_service">mix</property>
    <property name="sum">1</property>
  </transition>

  <!-- Composição de vídeo (OBRIGATÓRIA) -->
  <transition>
    <property name="a_track">0</property>
    <property name="b_track">2</property>
    <property name="mlt_service">frei0r.cairoblend</property>
  </transition>

  <!-- Mix de áudio do vídeo -->
  <transition>
    <property name="a_track">0</property>
    <property name="b_track">2</property>
    <property name="mlt_service">mix</property>
    <property name="sum">1</property>
  </transition>
</tractor>
```

### Emojis e Caracteres Unicode

**Problema:** Emojis podem causar problemas de encoding e renderização em filtros de texto.

**Solução:** Evite usar emojis em propriedades `argument` ou `text`. Se necessário usar símbolos:
- Use caracteres Unicode básicos em vez de emojis
- Teste sempre a renderização antes de exportar
- Prefira símbolos de fonte padrão (♪ ♫ ♬ ▶ ◼ ●)

---

## 14. Recursos e Referências Online

### Documentação Oficial

- **MLT Framework Documentation**: https://mltframework.org/docs/mltxml/
- **MLT Plugins Reference**: https://www.mltframework.org/plugins/
- **Shotcut MLT XML Annotations**: https://www.shotcut.org/notes/mltxml-annotations/

### Referências Específicas de Filtros

- **Producer Pango**: https://www.mltframework.org/plugins/ProducerPango/
- **Filter qtext**: https://www.mltframework.org/plugins/FilterQtext/
- **Filter dynamictext**: https://www.mltframework.org/plugins/FilterDynamictext/
- **Filter affine**: https://www.mltframework.org/plugins/FilterAffine/

### Fórum e Comunidade Shotcut

- **Shotcut Forum**: https://forum.shotcut.org/
- **Text: Simple Video Filter Documentation**: https://forum.shotcut.org/t/text-simple-video-filter/12888
- **Animated Text Templates**: https://forum.shotcut.org/t/new-animated-text-template/25842
- **Scrolling Text Discussion**: https://forum.shotcut.org/t/scrolling-text-ticker/987

### GitHub e Repositórios

- **Shotcut GitHub Issues**: https://github.com/mltframework/shotcut/issues
- **MLT Framework GitHub**: https://github.com/mltframework/mlt
- **Scrolling Credits Example (Gist)**: https://gist.github.com/qubodup/28dc92b1609a9901abde9bbda9f0239f

### Recursos de Otimização para YouTube (2026)

- **YouTube Upload Encoding Settings**: https://support.google.com/youtube/answer/1722171
- **Best Upload Settings 2026**: https://www.zebgardner.com/photo-and-video-editing/2026-update-best-upload-settings-for-youtube
- **YouTube Bitrate Recommendations**: https://support.google.com/youtube/answer/2853702

### Problemas Conhecidos e Soluções

- **INVALID Producer Error**: https://github.com/mltframework/shotcut/issues/198
- **Transparency Issues**: https://github.com/mltframework/shotcut/issues/904
- **Open MLT XML as Clip Problems**: https://forum.shotcut.org/t/open-xml-mlt-as-a-clip-fail-to-open/50760

---

## 15. Conclusão

Este documento fornece a base técnica completa para criar projetos MLT XML válidos que funcionam no Shotcut. Os pontos-chave são: **sempre incluir o profile com todos atributos obrigatórios**, **definir producers antes de referenciá-los**, **usar a estrutura playlist→tractor→multitrack→track para multi-faixas**, e **adicionar transitions tanto para composição de vídeo (frei0r.cairoblend) quanto para mixagem de áudio (mix)**. Para projetos Shotcut-compatíveis, inclua as propriedades `shotcut:*` documentadas e mantenha a estrutura com `main_bin` e `background` playlists.

A sintaxe de keyframes (`frame=valor` ou `frame~=valor` para smooth) permite animações complexas em qualquer parâmetro numérico dos filtros. O formato de geometria `X/Y:WxH:opacity` ou `X Y W H opacity` é usado consistentemente em transformações e composições.

**Importante:** Evite criar producers Pango separados para texto - sempre aplique filtros de texto (`qtext`) diretamente nos entries de vídeo para evitar o erro "INVALIDE". Esta é uma das descobertas mais importantes documentadas neste guia baseada em testes extensivos e pesquisa na comunidade Shotcut/MLT.