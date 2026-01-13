# Filtros Chroma Key no MLT Framework e Shotcut

O MLT Framework oferece múltiplos filtros para remoção de fundo verde/azul (chroma key), sendo **frei0r.select0r** o mais poderoso para casos complexos e **frei0r.bluescreen0r** a opção simples para cenários bem iluminados. Ambos funcionam nas versões Shotcut 2024-2026 e suportam animação de parâmetros via keyframes. A composição entre camadas requer obrigatoriamente uma **transition** como `frei0r.cairoblend` para mesclar o foreground (com alpha) sobre o background.

---

## Filtros disponíveis e seus mlt_service

O Shotcut expõe estes filtros na interface gráfica, mas o XML utiliza os nomes técnicos do MLT:

| Nome no Shotcut | mlt_service | Uso Recomendado |
|-----------------|-------------|-----------------|
| Chroma Key: Simple | `frei0r.bluescreen0r` | Green screen bem iluminado |
| Chroma Key: Advanced | `frei0r.select0r` | Cabelos, bordas complexas, iluminação irregular |
| Key Spill: Simple | `frei0r.spillsupress` | Remoção rápida de reflexo verde/azul |
| Key Spill: Advanced | `frei0r.keyspillm0pup` | Controle preciso de spill em pele |
| Chroma Hold | `chroma_hold` | Dessaturar tudo exceto uma cor |

---

## frei0r.select0r: Chroma Key Avançado

Este é o filtro principal para situações desafiadoras. Trabalha em três espaços de cor: **RGB**, **ABI** e **HCI** (Hue-Chroma-Intensity).

### Tabela de parâmetros

| Property | Faixa | Padrão | Descrição | Valor Recomendado |
|----------|-------|--------|-----------|-------------------|
| `0` | cor hex | #00cc00 | Cor a ser removida | #00cc00 (verde) ou #0000ff (azul) |
| `1` | 0-1 | 0 | Inverter seleção (0=não, 1=sim) | **1** (obrigatório para remover a cor) |
| `2` | 0-1 | 0.2 | Delta R/A/Hue - tolerância vermelho/matiz | 0.15-0.25 |
| `3` | 0-1 | 0.2 | Delta G/B/Chroma - tolerância verde/croma | 0.20-0.30 |
| `4` | 0-1 | 0.2 | Delta B/I/I - tolerância azul/intensidade | 0.15-0.25 |
| `5` | 0-1 | 0 | Slope - suavidade das bordas | 0.10-0.20 |
| `6` | 0-1 | 0 | Subespaço: 0=RGB, 0.5=ABI, 1.0=HCI | **1.0** (HCI para iluminação irregular) |
| `7` | 0-1 | 0 | Forma do subespaço | 0.5 (box) |
| `8` | 0-1 | 0 | Modo de borda: 0=hard, 0.33=normal, 0.66=fat | 0.33 |
| `9` | 0-1 | 0 | Operação: 0=write, 0.33=max, 0.66=min, 1=add | 0 |

### Sintaxe XML

```xml
<filter mlt_service="frei0r.select0r">
  <property name="0">#00cc00</property>
  <property name="1">1</property>
  <property name="2">0.20</property>
  <property name="3">0.25</property>
  <property name="4">0.20</property>
  <property name="5">0.15</property>
  <property name="6">1.0</property>
  <property name="7">0.5</property>
  <property name="8">0.33</property>
  <property name="9">0</property>
</filter>
```

---

## frei0r.bluescreen0r: Chroma Key Simples

Filtro mais leve e rápido, ideal para green screens profissionais com iluminação uniforme.

### Tabela de parâmetros

| Property | Faixa | Padrão | Descrição | Valor Recomendado |
|----------|-------|--------|-----------|-------------------|
| `0` | cor hex | #00ef00 | Cor chave (verde ou azul) | #00ff00 |
| `1` | 0-1 | 0.288 | Distância/tolerância | 0.25-0.35 |
| `2` | 0-1 | 0 | Inverter resultado | 0 |

### Sintaxe XML

```xml
<filter mlt_service="frei0r.bluescreen0r">
  <property name="0">#00ff00</property>
  <property name="1">0.30</property>
  <property name="2">0</property>
</filter>
```

---

## frei0r.keyspillm0pup: Remoção de Spill Avançada

Remove reflexos verdes/azuis que contaminam pele e cabelos do sujeito.

### Tabela de parâmetros

| Property | Faixa | Padrão | Descrição | Valor Recomendado |
|----------|-------|--------|-----------|-------------------|
| `Key color` | cor hex | #00ff00 | Cor do spill a remover | Mesma cor do chroma key |
| `Target color` | cor hex | - | Cor de substituição | #000000 (preto) |
| `Mask type` | 0-1 | 0 | 0=verde, 1=azul | 0 para green screen |
| `Tolerance` | 0-1 | 0.24 | Quantidade afetada | 0.20-0.30 |
| `Slope` | 0-1 | 0.4 | Suavidade da transição | 0.15-0.25 |
| `Hue gate` | 0-1 | 0.25 | Restrição de matiz | 0.20-0.30 |
| `Saturation threshold` | 0-1 | 0.15 | Limite de saturação | 0.10-0.20 |
| `Amount` | 0-1 | 0.5 | Intensidade da correção | 0.40-0.60 |

### Sintaxe XML

```xml
<filter mlt_service="frei0r.keyspillm0pup">
  <property name="Key color">#00cc00</property>
  <property name="Target color">#000000</property>
  <property name="Mask type">0</property>
  <property name="Tolerance">0.26</property>
  <property name="Slope">0.20</property>
  <property name="Hue gate">0.25</property>
  <property name="Saturation threshold">0.15</property>
  <property name="Amount">0.52</property>
</filter>
```

---

## frei0r.spillsupress: Remoção de Spill Simples

Versão simplificada com apenas um parâmetro.

```xml
<filter mlt_service="frei0r.spillsupress">
  <property name="0">0</property>  <!-- 0=verde, 1=azul -->
</filter>
```

---

## Transições para composição de camadas

A composição entre tracks requer uma **transition**. O filtro `composite` está **deprecado** e causa problemas de luma bleeding.

| mlt_service | Descrição | Recomendação |
|-------------|-----------|--------------|
| `frei0r.cairoblend` | Composição com suporte a blend modes | **Recomendado** |
| `qtblend` | Alternativa Qt, melhor performance | Vídeos opacos |
| `affine` | Composição + transformação afim | Quando precisa escalar/rotacionar |
| `composite` | **DEPRECADO** | Não usar |

### Sintaxe da transition

```xml
<transition in="0" out="299" a_track="0" b_track="1" mlt_service="frei0r.cairoblend">
  <property name="blend mode">normal</property>
  <property name="opacity">1</property>
</transition>
```

**Importante:** `a_track` é o background (destino), `b_track` é o foreground com chroma key (fonte).

---

## Exemplo XML completo e funcional

Este exemplo cria uma composição de **2 camadas** em resolução **1920x1080 a 30fps**, pronta para testar diretamente no Shotcut ou melt.

```xml
<?xml version="1.0" encoding="utf-8"?>
<mlt LC_NUMERIC="C" version="7.0.0" producer="main_bin">

  <!-- Perfil de vídeo: Full HD 30fps -->
  <profile 
    description="HD 1080p 30fps" 
    width="1920" 
    height="1080" 
    progressive="1" 
    sample_aspect_num="1" 
    sample_aspect_den="1"
    display_aspect_num="16" 
    display_aspect_den="9"
    frame_rate_num="30" 
    frame_rate_den="1" 
    colorspace="709"/>

  <!-- Producer: Vídeo de fundo (paisagem, cenário virtual, etc) -->
  <producer id="background_video" in="00:00:00.000" out="00:00:09.967">
    <property name="resource">background.mp4</property>
    <property name="mlt_service">avformat</property>
  </producer>

  <!-- Producer: Vídeo com green screen (pessoa, objeto) -->
  <producer id="greenscreen_video" in="00:00:00.000" out="00:00:09.967">
    <property name="resource">pessoa_greenscreen.mp4</property>
    <property name="mlt_service">avformat</property>
  </producer>

  <!-- Playlist do background (Track V1) -->
  <playlist id="playlist_background">
    <entry producer="background_video" in="00:00:00.000" out="00:00:09.967"/>
  </playlist>

  <!-- Playlist do foreground com chroma (Track V2) -->
  <playlist id="playlist_foreground">
    <entry producer="greenscreen_video" in="00:00:00.000" out="00:00:09.967"/>
  </playlist>

  <!-- Tractor principal: composição multitrack -->
  <tractor id="tractor_main" in="00:00:00.000" out="00:00:09.967">
    <multitrack id="multitrack0">
      <!-- Track 0: Background (camada inferior) -->
      <track producer="playlist_background"/>
      <!-- Track 1: Foreground com green screen (camada superior) -->
      <track producer="playlist_foreground"/>
    </multitrack>

    <!-- FILTRO 1: Chroma Key Avançado no track 1 -->
    <filter id="filter_chromakey" mlt_service="frei0r.select0r" track="1">
      <property name="0">#00cc00</property>   <!-- Cor verde -->
      <property name="1">1</property>          <!-- Inverter: SIM -->
      <property name="2">0.22</property>       <!-- Delta Hue -->
      <property name="3">0.28</property>       <!-- Delta Chroma -->
      <property name="4">0.22</property>       <!-- Delta Intensity -->
      <property name="5">0.15</property>       <!-- Slope (suavidade) -->
      <property name="6">1.0</property>        <!-- HCI color space -->
      <property name="7">0.5</property>        <!-- Shape: box -->
      <property name="8">0.33</property>       <!-- Edge: normal -->
      <property name="9">0</property>          <!-- Operation: write -->
    </filter>

    <!-- FILTRO 2: Remoção de Spill Verde no track 1 -->
    <filter id="filter_spillremoval" mlt_service="frei0r.keyspillm0pup" track="1">
      <property name="Key color">#00cc00</property>
      <property name="Target color">#000000</property>
      <property name="Mask type">0</property>
      <property name="Tolerance">0.26</property>
      <property name="Slope">0.20</property>
      <property name="Hue gate">0.25</property>
      <property name="Saturation threshold">0.15</property>
      <property name="Amount">0.52</property>
    </filter>

    <!-- TRANSITION: Composição alpha entre tracks -->
    <transition id="transition_composite" 
                mlt_service="frei0r.cairoblend"
                in="00:00:00.000" 
                out="00:00:09.967"
                a_track="0" 
                b_track="1">
      <property name="blend mode">normal</property>
      <property name="opacity">1</property>
    </transition>

  </tractor>

</mlt>
```

---

## Exemplo alternativo com filtro simples

Para green screens bem iluminados, esta versão mais simples funciona bem:

```xml
<?xml version="1.0" encoding="utf-8"?>
<mlt LC_NUMERIC="C" version="7.0.0">

  <profile width="1920" height="1080" progressive="1" 
           frame_rate_num="30" frame_rate_den="1" colorspace="709"/>

  <producer id="bg" in="0" out="299">
    <property name="resource">fundo.mp4</property>
  </producer>

  <producer id="fg" in="0" out="299">
    <property name="resource">greenscreen.mp4</property>
  </producer>

  <playlist id="track_bg">
    <entry producer="bg" in="0" out="299"/>
  </playlist>

  <playlist id="track_fg">
    <entry producer="fg" in="0" out="299"/>
  </playlist>

  <tractor id="main">
    <multitrack>
      <track producer="track_bg"/>
      <track producer="track_fg"/>
    </multitrack>

    <!-- Chroma Key Simples -->
    <filter mlt_service="frei0r.bluescreen0r" track="1">
      <property name="0">#00ff00</property>
      <property name="1">0.32</property>
      <property name="2">0</property>
    </filter>

    <!-- Spill Simples -->
    <filter mlt_service="frei0r.spillsupress" track="1">
      <property name="0">0</property>
    </filter>

    <!-- Composição -->
    <transition in="0" out="299" a_track="0" b_track="1" mlt_service="frei0r.cairoblend">
      <property name="blend mode">normal</property>
    </transition>
  </tractor>

</mlt>
```

---

## Solução de problemas comuns

### Bordas verdes/azuis ao redor do sujeito (edge bleeding)

O problema ocorre quando a tolerância é insuficiente para capturar todas as variações de cor nas bordas.

**Solução no XML:**
```xml
<!-- Aumentar Slope para suavizar bordas -->
<property name="5">0.20</property>

<!-- Usar modo de borda "fat" para bordas mais limpas -->
<property name="8">0.66</property>

<!-- Alternar para espaço de cor HCI -->
<property name="6">1.0</property>
```

### Reflexo verde/azul na pele (color spill)

O spill é a contaminação de cor refletida pelo fundo no sujeito.

**Solução:** Adicionar `frei0r.keyspillm0pup` **após** o filtro de chroma key:
```xml
<filter mlt_service="frei0r.keyspillm0pup" track="1">
  <property name="Key color">#00cc00</property>
  <property name="Mask type">0</property>
  <property name="Tolerance">0.30</property>
  <property name="Amount">0.60</property>
</filter>
```

### Sombras no green screen

Sombras criam variações de luminosidade que o filtro pode não capturar.

**Solução:**
```xml
<!-- Usar espaço HCI que separa luminosidade de matiz -->
<property name="6">1.0</property>

<!-- Aumentar tolerâncias proporcionalmente -->
<property name="2">0.28</property>
<property name="3">0.35</property>
<property name="4">0.28</property>
```

### Iluminação irregular no fundo

Quando o fundo tem gradientes de iluminação ou cores inconsistentes.

**Solução com múltiplos filtros:**
```xml
<!-- Primeiro filtro: captura tons mais claros -->
<filter mlt_service="frei0r.select0r" track="1">
  <property name="0">#00ff00</property>
  <property name="1">1</property>
  <property name="2">0.25</property>
  <property name="3">0.30</property>
  <property name="4">0.25</property>
  <property name="6">1.0</property>
  <property name="9">0</property>  <!-- Operation: write -->
</filter>

<!-- Segundo filtro: captura tons mais escuros -->
<filter mlt_service="frei0r.select0r" track="1">
  <property name="0">#008800</property>
  <property name="1">1</property>
  <property name="2">0.20</property>
  <property name="3">0.25</property>
  <property name="4">0.20</property>
  <property name="6">1.0</property>
  <property name="9">0.33</property>  <!-- Operation: max (combina com anterior) -->
</filter>
```

### Cabelos loiros com bordas difíceis

Cabelos finos são especialmente problemáticos por terem semi-transparência.

**Configuração otimizada:**
```xml
<filter mlt_service="frei0r.select0r" track="1">
  <property name="0">#0aa35e</property>  <!-- Amostrar cor do fundo real -->
  <property name="1">1</property>
  <property name="2">0.115</property>     <!-- Hue Delta baixo -->
  <property name="3">0.514</property>     <!-- Chroma Delta alto -->
  <property name="4">0.266</property>     <!-- Intensity Delta médio -->
  <property name="5">0.25</property>      <!-- Slope alto para transição suave -->
  <property name="6">1.0</property>       <!-- HCI obrigatório -->
  <property name="7">0.5</property>       <!-- Box shape -->
  <property name="8">0.33</property>      <!-- Normal edge -->
</filter>
```

---

## Quando usar green screen vs blue screen

### Green screen (#00ff00 ou #00cc00)

**Vantagens técnicas:**
- Maior luminosidade no sensor da câmera
- Menos ruído de vídeo capturado
- Requer menos iluminação

**Usar quando:**
- Cenas diurnas ou bem iluminadas
- Sujeitos com tons de pele mais escuros
- Fundos virtuais claros

**Parâmetros XML otimizados:**
```xml
<property name="0">#00cc00</property>
<property name="2">0.18</property>  <!-- Delta R baixo -->
<property name="3">0.28</property>  <!-- Delta G alto -->
<property name="4">0.20</property>  <!-- Delta B médio -->
```

### Blue screen (#0000ff ou #0000cc)

**Vantagens técnicas:**
- Menos spill em pele caucasiana
- Melhor separação com cabelos loiros
- Mais adequado para cenas noturnas

**Usar quando:**
- Sujeitos com cabelo loiro ou claro
- Objetos que contêm verde (plantas, roupas)
- Fundos virtuais escuros ou noturnos

**Parâmetros XML otimizados:**
```xml
<property name="0">#0000ff</property>
<property name="2">0.20</property>  <!-- Delta R médio -->
<property name="3">0.15</property>  <!-- Delta G baixo -->
<property name="4">0.30</property>  <!-- Delta B alto -->
```

Para `frei0r.keyspillm0pup`, alterar:
```xml
<property name="Mask type">1</property>  <!-- 1 = blue screen -->
```

---

## Ordem correta dos filtros

A sequência de aplicação dos filtros é crítica para resultados corretos:

1. **Chroma Key** (frei0r.select0r ou frei0r.bluescreen0r)
2. **Key Spill Removal** (frei0r.keyspillm0pup ou frei0r.spillsupress)
3. **Correção de cor** (frei0r.coloradj_RGB, etc) - se necessário
4. **Transformações** (affine, qtblend com posição) - sempre por último

**Erro comum:** Aplicar Size/Position/Rotate **antes** do chroma key causa áreas pretas nas bordas transformadas.

---

## Notas técnicas importantes

**Formato de cores:** Todos os filtros frei0r aceitam cores em formato hexadecimal `#RRGGBB`. Alguns filtros MLT nativos usam `0xRRGGBBAA`.

**Faixa de valores:** Parâmetros float são normalizados entre **0.0 e 1.0**. Valores fora desta faixa são ignorados.

**Animação:** Todos os parâmetros suportam keyframes no formato `frame=valor`:
```xml
<property name="1">0=0.2;150=0.35;299=0.2</property>
```

**Versões testadas:** Esta documentação é válida para MLT 7.12.0+ e Shotcut 24.01+. A versão MLT 7.36.0 (dezembro 2025) adicionou suporte a vídeo 10-bit nos filtros de chroma key.

**Threads:** Filtros frei0r suportam processamento paralelo via propriedade `threads`:
```xml
<property name="threads">0</property>  <!-- 0 = auto-detect -->
```