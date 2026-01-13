# Documentação completa do frei0r.cairoblend para MLT XML

O plugin **frei0r.cairoblend** utiliza **strings** para especificar os blend modes, não valores numéricos. Esta é uma descoberta crítica que contradiz suposições comuns sobre este plugin. São **18 blend modes** disponíveis, mapeados diretamente para os operadores da biblioteca Cairo Graphics.

## Parâmetros do plugin

O cairoblend aceita apenas dois parâmetros:

| Parâmetro | Nome | Tipo | Range | Default | Descrição |
|-----------|------|------|-------|---------|-----------|
| **0** | opacity | float | 0.0 a 1.0 | 1 | Opacidade da imagem composta |
| **1** | blend mode | string | — | normal | Modo de mesclagem (veja tabela abaixo) |

**Nota importante**: O parâmetro "1" recebe uma **string** (como `multiply` ou `screen`), não um número. Aplicações como Shotcut e Kdenlive podem exibir menus dropdown, mas internamente enviam strings para o plugin.

## Tabela completa de blend modes

| Índice | Mode Name | Efeito Visual | Uso Comum |
|--------|-----------|---------------|-----------|
| 1 | `normal` | Composição alfa padrão; a camada superior aparece sobre a inferior baseada na transparência | Sobreposição básica de elementos com transparência |
| 2 | `add` | Soma os valores de cor, criando efeito luminoso; áreas claras ficam mais brilhantes | Efeitos de luz, brilhos, explosões, flashes |
| 3 | `saturate` | Composição assumindo geometrias disjuntas; similar ao normal | Uso específico quando camadas não se sobrepõem |
| 4 | `multiply` | Multiplica as cores; resultado sempre mais escuro ou igual; branco não tem efeito, preto resulta em preto | Sombras, texturas de papel/tecido, escurecimento |
| 5 | `screen` | Inverso do multiply; resultado sempre mais claro; preto não tem efeito, branco resulta em branco | Efeitos de luz, lens flares, light leaks, brilhos |
| 6 | `overlay` | Combina multiply e screen baseado na cor de destino; escurece escuros, clareia claros | Aumento de contraste, aplicação de texturas |
| 7 | `darken` | Seleciona o valor mais escuro entre origem e destino para cada canal | Remover fundos brancos, combinar sombras |
| 8 | `lighten` | Seleciona o valor mais claro entre origem e destino para cada canal | Remover fundos pretos, combinar highlights |
| 9 | `colordodge` | Clareia o destino baseado na origem; pode estourar para branco | Efeitos de superexposição, realces dramáticos |
| 10 | `colorburn` | Escurece o destino baseado na origem; pode esmagar para preto | Efeitos de subexposição, sombras profundas |
| 11 | `hardlight` | Multiply ou screen baseado na cor de **origem**; simula luz forte | Luz dura, efeitos de flash, contraste intenso |
| 12 | `softlight` | Clareamento ou escurecimento sutil; mais suave que hardlight | Ajustes sutis de iluminação, dodge/burn suave |
| 13 | `difference` | Diferença absoluta entre cores; cores iguais = preto; opostas = brilhante | Efeitos glitch, inversão de cores, psicodélico |
| 14 | `exclusion` | Similar ao difference mas com contraste menor, resultado mais suave | Efeito de diferença mais ameno, estilização |
| 15 | `hslhue` | Aplica o hue da origem mantendo saturation e luminosity do destino | Recolorir imagens preservando tons |
| 16 | `hslsaturation` | Aplica a saturation da origem mantendo hue e luminosity do destino | Ajustar vivacidade sem alterar cores |
| 17 | `hslcolor` | Aplica hue e saturation da origem, mantendo luminosity do destino | Colorização de imagens P&B, tinting |
| 18 | `hslluminosity` | Aplica luminosity da origem, mantendo hue e saturation do destino | Ajustar brilho preservando cores originais |

**Atenção**: O Cairo não possui operador **subtract**. Para efeitos de subtração, utilize `difference` como alternativa.

## Sintaxe básica em MLT XML

O frei0r.cairoblend é uma **transition** no MLT, não um filter. Ele combina duas tracks de vídeo.

```xml
<transition id="blend0" in="0" out="100">
  <property name="a_track">0</property>
  <property name="b_track">1</property>
  <property name="mlt_service">frei0r.cairoblend</property>
  <property name="0">1</property>              <!-- opacity: 0.0-1.0 -->
  <property name="1">normal</property>         <!-- blend mode string -->
</transition>
```

**Convenção de tracks**: `a_track` (índice 0) é a camada de fundo; `b_track` (índice 1) é a camada superior que será mesclada sobre a inferior.

## Exemplos práticos de XML

### Multiply para overlay de textura e sombras

Ideal para aplicar texturas de papel, grunge, ou criar sombras naturais sobre o vídeo base.

```xml
<?xml version="1.0" encoding="utf-8"?>
<mlt>
  <producer id="video_base">
    <property name="resource">video_principal.mp4</property>
  </producer>
  <producer id="textura">
    <property name="resource">textura_papel.png</property>
  </producer>
  
  <playlist id="track0">
    <entry producer="video_base" in="0" out="150"/>
  </playlist>
  <playlist id="track1">
    <entry producer="textura" in="0" out="150"/>
  </playlist>
  
  <tractor id="output" in="0" out="150">
    <multitrack>
      <track producer="track0"/>
      <track producer="track1"/>
    </multitrack>
    
    <transition id="tex_blend" in="0" out="150">
      <property name="a_track">0</property>
      <property name="b_track">1</property>
      <property name="mlt_service">frei0r.cairoblend</property>
      <property name="0">0.7</property>
      <property name="1">multiply</property>
    </transition>
  </tractor>
</mlt>
```

### Screen para efeitos de luz e light leaks

Perfeito para adicionar lens flares, vazamentos de luz, ou criar efeitos de brilho cinematográfico.

```xml
<?xml version="1.0" encoding="utf-8"?>
<mlt>
  <producer id="footage">
    <property name="resource">cena_noturna.mp4</property>
  </producer>
  <producer id="light_leak">
    <property name="resource">light_leak_orange.mp4</property>
  </producer>
  
  <playlist id="base">
    <entry producer="footage" in="0" out="200"/>
  </playlist>
  <playlist id="efeito">
    <entry producer="light_leak" in="0" out="200"/>
  </playlist>
  
  <tractor id="final" in="0" out="200">
    <multitrack>
      <track producer="base"/>
      <track producer="efeito"/>
    </multitrack>
    
    <transition id="light_blend" in="0" out="200">
      <property name="a_track">0</property>
      <property name="b_track">1</property>
      <property name="mlt_service">frei0r.cairoblend</property>
      <property name="0">0.85</property>
      <property name="1">screen</property>
    </transition>
  </tractor>
</mlt>
```

### Overlay para texturas com contraste

Combina multiply e screen automaticamente, intensificando contraste enquanto aplica a textura.

```xml
<?xml version="1.0" encoding="utf-8"?>
<mlt>
  <producer id="entrevista">
    <property name="resource">entrevista_studio.mp4</property>
  </producer>
  <producer id="grain">
    <property name="resource">film_grain_overlay.mp4</property>
  </producer>
  
  <playlist id="video">
    <entry producer="entrevista" in="0" out="300"/>
  </playlist>
  <playlist id="textura">
    <entry producer="grain" in="0" out="300"/>
  </playlist>
  
  <tractor id="resultado" in="0" out="300">
    <multitrack>
      <track producer="video"/>
      <track producer="textura"/>
    </multitrack>
    
    <transition id="grain_blend" in="0" out="300">
      <property name="a_track">0</property>
      <property name="b_track">1</property>
      <property name="mlt_service">frei0r.cairoblend</property>
      <property name="0">0.5</property>
      <property name="1">overlay</property>
    </transition>
  </tractor>
</mlt>
```

### HSL Color para color wash mantendo luminância

Aplica cor de uma camada preservando os detalhes de luz/sombra do vídeo original.

```xml
<?xml version="1.0" encoding="utf-8"?>
<mlt>
  <producer id="video_pb">
    <property name="resource">video_preto_branco.mp4</property>
  </producer>
  <producer id="cor">
    <property name="resource">gradient_sepia.png</property>
  </producer>
  
  <playlist id="base">
    <entry producer="video_pb" in="0" out="250"/>
  </playlist>
  <playlist id="colorize">
    <entry producer="cor" in="0" out="250"/>
  </playlist>
  
  <tractor id="colorizado" in="0" out="250">
    <multitrack>
      <track producer="base"/>
      <track producer="colorize"/>
    </multitrack>
    
    <transition id="sepia_blend" in="0" out="250">
      <property name="a_track">0</property>
      <property name="b_track">1</property>
      <property name="mlt_service">frei0r.cairoblend</property>
      <property name="0">1</property>
      <property name="1">hslcolor</property>
    </transition>
  </tractor>
</mlt>
```

### Difference para efeitos glitch e especiais

Cria efeitos de inversão cromática e visuais psicodélicos.

```xml
<?xml version="1.0" encoding="utf-8"?>
<mlt>
  <producer id="clip_a">
    <property name="resource">video_original.mp4</property>
  </producer>
  <producer id="clip_b">
    <property name="resource">video_original.mp4</property>
    <property name="time_offset">0.5</property>
  </producer>
  
  <playlist id="layer0">
    <entry producer="clip_a" in="0" out="100"/>
  </playlist>
  <playlist id="layer1">
    <entry producer="clip_b" in="0" out="100"/>
  </playlist>
  
  <tractor id="glitch_output" in="0" out="100">
    <multitrack>
      <track producer="layer0"/>
      <track producer="layer1"/>
    </multitrack>
    
    <transition id="glitch_blend" in="0" out="100">
      <property name="a_track">0</property>
      <property name="b_track">1</property>
      <property name="mlt_service">frei0r.cairoblend</property>
      <property name="0">0.9</property>
      <property name="1">difference</property>
    </transition>
  </tractor>
</mlt>
```

## Compatibilidade com Photoshop e GIMP

Os blend modes do cairoblend são **altamente compatíveis** com a nomenclatura do Photoshop e GIMP, com pequenas variações de nomenclatura:

| cairoblend | Photoshop | GIMP |
|------------|-----------|------|
| `normal` | Normal | Normal |
| `multiply` | Multiply | Multiply |
| `screen` | Screen | Screen |
| `overlay` | Overlay | Overlay |
| `darken` | Darken | Darken only |
| `lighten` | Lighten | Lighten only |
| `colordodge` | Color Dodge | Dodge |
| `colorburn` | Color Burn | Burn |
| `hardlight` | Hard Light | Hard light |
| `softlight` | Soft Light | Soft light |
| `difference` | Difference | Difference |
| `exclusion` | Exclusion | Exclusion |
| `hslhue` | Hue | LCh Hue |
| `hslsaturation` | Saturation | LCh Saturation |
| `hslcolor` | Color | LCh Color |
| `hslluminosity` | Luminosity | LCh Lightness |
| `add` | Linear Dodge (Add) | Addition |

A maioria dos modos produz resultados visualmente idênticos, pois todos seguem a especificação PDF/SVG para blend modes. Os modos HSL podem apresentar pequenas diferenças devido a variações na implementação do color space.

## Notas técnicas adicionais

O **frei0r.cairoblend** é classificado como `mixer2` no frei0r, indicando que aceita duas entradas de vídeo. No contexto MLT, isso significa que funciona exclusivamente como transition entre tracks, não como filter aplicado a uma única track.

Para evitar crashes em algumas versões do MLT/Shotcut, é recomendado adicionar a propriedade `threads`:

```xml
<transition id="safe_blend" in="0" out="100">
  <property name="a_track">0</property>
  <property name="b_track">1</property>
  <property name="mlt_service">frei0r.cairoblend</property>
  <property name="threads">0</property>
  <property name="0">1</property>
  <property name="1">screen</property>
</transition>
```

O Kdenlive oferece `qtblend` como alternativa mais rápida ao cairoblend para situações onde a track superior contém vídeo completamente opaco, já que cairoblend verifica cada pixel para valores alfa.