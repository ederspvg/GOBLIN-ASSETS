# Manual do Pack de Texturas Urbanas — Tapera (Cartoon Noir)

Série de **15 texturas *seamless tileable* (1024×1024)** na estética **Cartoon Noir (*The Wolf Among Us* + Cyberpunk Urbano)** para o cenário urbano de *Tapera*, cruzando a arquitetura histórica das referências (tijolos, reboco creme, pedra calcária, esquadrias escuras, pátina verde e calçadas em placas) com o distrito contemporâneo/cyberpunk (concreto frio, fachadas envidraçadas, portas de aço e painéis metálicos).

Todas as texturas possuem **iluminação difusa neutra**, sem sombras projetadas ou brilho neon embutido, para reagir dinamicamente às luzes e shaders da **Godot 4.8**.

---

## Índice de Texturas

 1. **Madeira Escura de Comércio / Fachada Histórica** (`madeira_fachada_comercio_urbano_ref01.png`)
 2. **Metal Preto Rebitado (Painel Industrial com Grade)** (`metal_preto_painel_industrial_urbano_ref01.png`)
 3. **Janelas de Prédio Histórico (Esquadria Bronze/Preto)** (`vidro_janelas_predio_historico_ref01.png`)
 4. **Fachada Envidraçada Cyberpunk / Comercial (Curtain Wall)** (`vidro_fachada_cyberpunk_comercio_ref01.png`)
 5. **Concreto Arquitetônico / Brutalista (Fachadas e Viadutos)** (`cimento_concreto_predio_urbano_ref01.png`)
 6. **Calçada Urbana em Placas de Cimento** (`cimento_calcada_placas_urbano_ref01.png`)
 7. **Asfalto Urbano (Sem Faixas, Repetição Livre)** (`asfalto_rua_urbano_tapera_ref01.png`)
 8. **Tijolo Histórico Envelhecido (Terracota / Ocre)** (`tijolo_fachada_historico_urbano_ref01.png`)
 9. **Pintura / Reboco Descascado (Creme / Calcário Envelhecido)** (`pintura_reboco_predio_urbano_ref01.png`)
10. **Azulejos / Pastilhas de Fachada (Verde-Pátina / Ardósia)** (`azulejo_fachada_urbano_tapera_ref01.png`)
11. **Tijolo Amarelo-Palha / Calcário (Fachada Histórica)** (`tijolo_palha_fachada_historico_ref01.png`)
12. **Alvenaria de Pedra Calcária Neoclássica (Base de Prédios)** (`pedra_calcario_base_predio_ref01.png`)
13. **Porta de Aço Corrugado (Comércio Fechado)** (`porta_aco_corrugado_comercio_ref01.png`)
14. **Vitrine de Comércio de Térreo (Vidro e Esquadria Metálica)** (`vitrine_comercio_terreo_urbano_ref01.png`)
15. **Painéis Metálicos Arquitetônicos (Fachada Cyberpunk / Corporativa)** (`paineis_metal_fachada_cyberpunk_ref01.png`)

---

## 1. Madeira e Metal Preto

### 1.1 Madeira Escura de Comércio / Fachada Histórica

* **Arquivo sugerido:** `REFERENCIAS-CONCEPT-ART/texturas/madeira_fachada_comercio_urbano_ref01.png`
* **Prompt Mestre (EN):**

```text
Truly seamless tileable texture of weathered dark-stained vertical wooden planks for historic urban storefronts, flat orthographic front-facing view filling the entire frame edge to edge, edges wrap perfectly for seamless tiling, The Wolf Among Us cartoon noir graphic novel art style, simplified flat color blocks in desaturated dark walnut and muted umber brown, matte painterly brushwork with subtle paper grain, crisp hand-drawn black ink wood grain lines, hairline cracks, and sparse cross-hatching wear, even neutral diffuse lighting, no cast shadows, no perspective, no borders, no focal points, no neon glow, no photorealism, no objects, no people, no text, no watermark.
```

* **Pipeline Godot 4.8:** `Roughness` alto (`0.80–0.90`), `Metallic: 0.0`, `Normal` suave apenas nos sulcos entre tábuas.

### 1.2 Metal Preto Rebitado (Painel Industrial com Grade)

* **Arquivo sugerido:** `REFERENCIAS-CONCEPT-ART/texturas/metal_preto_painel_industrial_urbano_ref01.png`
* **Prompt Mestre (EN):**

```text
Truly seamless tileable texture of matte black architectural iron and dark charcoal painted steel cladding for urban buildings and industrial window frames, flat orthographic front-facing view filling the entire frame edge to edge, edges wrap perfectly for seamless tiling, The Wolf Among Us cartoon noir graphic novel art style, simplified flat color blocks in deep charcoal, graphite, and muted gunmetal gray, matte painterly brushwork with subtle paper grain, crisp hand-drawn black ink scuff marks, faint brushed scratches, and sparse cross-hatching wear, even neutral diffuse lighting, no cast shadows, no perspective, no borders, no focal points, no neon glow, no photorealism, no objects, no people, no text, no watermark.
```

* **Pipeline Godot 4.8:** `Metallic: 0.65–0.80`, `Roughness: 0.45–0.60` (mais fosco nas áreas oxidadas e mais especular nos rebites para pegar reflexo de neon).
* **Dica de variação:** Como esta geração incluiu janelas industriais integradas aos painéis metálicos, caso precise de **metal preto liso para esquadrias/vigas sem janelas**, remova `and industrial window frames` do prompt e substitua por `solid matte black brushed architectural steel sheet, no windows, no openings`.

---

## 2. Vidros Urbanos (Prédios Históricos e Comércio Cyberpunk)

### 2.1 Janelas de Prédio Histórico (Esquadria Bronze/Preto)

* **Arquivo sugerido:** `REFERENCIAS-CONCEPT-ART/texturas/vidro_janelas_predio_historico_ref01.png`
* **Prompt Mestre (EN):**

```text
Truly seamless tileable texture of historic early 20th-century urban building facade windows in a uniform repeating grid with dark bronze-black metal mullions and dusty desaturated slate-blue and dark charcoal glass panes, flat orthographic front-facing view filling the entire frame edge to edge, edges wrap perfectly for seamless tiling, The Wolf Among Us cartoon noir graphic novel art style, simplified flat color blocks, matte painterly brushwork with subtle paper grain, subtle flat diagonal specular streaks and crisp hand-drawn black ink grime drips along panes, even neutral diffuse lighting, no cast shadows, no perspective, no borders, no focal points, no neon glow, no photorealism, no people, no text, no watermark.
```

* **Pipeline Godot 4.8:** Use máscara de `Roughness` invertida (`0.15` nos vidros, `0.65` nas esquadrias) e uma máscara de `Emission` aleatória em amarelo-âmbar (`#FFD166`) ou ciano fraco para acender apartamentos isolados à noite.

### 2.2 Fachada Envidraçada Cyberpunk / Comercial (Curtain Wall)

* **Arquivo sugerido:** `REFERENCIAS-CONCEPT-ART/texturas/vidro_fachada_cyberpunk_comercio_ref01.png`
* **Prompt Mestre (EN):**

```text
Truly seamless tileable texture of modern cyberpunk commercial building glass curtain wall in a repeating architectural grid of dark teal-gray and cold steel-blue tinted glass panels with thin matte black metal dividers, flat orthographic front-facing view filling the entire frame edge to edge, edges wrap perfectly for seamless tiling, The Wolf Among Us cartoon noir graphic novel art style, simplified flat color blocks, matte painterly brushwork with subtle paper grain, crisp hand-drawn black ink vertical rain streaks and subtle geometric reflection shapes, even neutral diffuse lighting, no cast shadows, no perspective, no borders, no focal points, no neon glow, no photorealism, no people, no text, no watermark.
```

* **Pipeline Godot 4.8:** `Roughness: 0.10–0.20` nos painéis (para refletir os letreiros neon da rua via `ReflectionProbe`/SSR) e `Metallic: 0.25–0.40` nos divisores pretos.

---

## 3. Cimentos e Asfalto

### 3.1 Concreto Arquitetônico / Brutalista (Fachadas e Viadutos)

* **Arquivo sugerido:** `REFERENCIAS-CONCEPT-ART/texturas/cimento_concreto_predio_urbano_ref01.png`
* **Prompt Mestre (EN):**

```text
Truly seamless tileable texture of weathered architectural poured concrete wall with subtle horizontal formwork seams for urban buildings, flat orthographic front-facing view filling the entire frame edge to edge, edges wrap perfectly for seamless tiling, The Wolf Among Us cartoon noir graphic novel art style, simplified flat color blocks in cool desaturated slate-gray and muted ash-beige, matte painterly brushwork with subtle paper grain, crisp hand-drawn black ink hairline cracks, thin vertical black ink rain drips, and sparse cross-hatching wear, even neutral diffuse lighting, no cast shadows, no perspective, no borders, no focal points, no neon glow, no photorealism, no objects, no people, no text, no watermark.
```

* **Pipeline Godot 4.8:** `Roughness: 0.85–0.92`, `Metallic: 0.0`, `Normal` leve nas juntas horizontais e nos furos de fôrma.

### 3.2 Calçada Urbana em Placas de Cimento

* **Arquivo sugerido:** `REFERENCIAS-CONCEPT-ART/texturas/cimento_calcada_placas_urbano_ref01.png`
* **Prompt Mestre (EN):**

```text
Truly seamless tileable texture of weathered urban concrete sidewalk pavement divided into uniform square concrete slabs with dark expansion joints, flat orthographic top-down view filling the entire frame edge to edge, edges wrap perfectly for seamless tiling, The Wolf Among Us cartoon noir graphic novel art style, simplified flat color blocks in desaturated cool gray and dusty stone gray, matte painterly brushwork with subtle paper grain, crisp hand-drawn black ink hairline cracks near slab joints and sparse cross-hatching scuff wear, even neutral diffuse lighting, no cast shadows, no perspective, no borders, no focal points, no neon glow, no photorealism, no objects, no people, no text, no watermark.
```

* **Pipeline Godot 4.8:** `Roughness` base `0.85` com mapa de poças dinâmico no shader de chuva (`Roughness -> 0.08` nas áreas molhadas).

### 3.3 Asfalto Urbano (Sem Faixas, Repetição Livre)

* **Arquivo sugerido:** `REFERENCIAS-CONCEPT-ART/texturas/asfalto_rua_urbano_tapera_ref01.png`
* **Prompt Mestre (EN):**

```text
Truly seamless tileable texture of dark urban asphalt street surface, flat orthographic top-down view filling the entire frame edge to edge, edges wrap perfectly for seamless tiling, The Wolf Among Us cartoon noir graphic novel art style, simplified flat color blocks in deep charcoal gray and muted slate black with subtle matte aggregate texture and faint tar patches, matte painterly brushwork with subtle paper grain, crisp hand-drawn black ink hairline cracks and sparse cross-hatching road wear, even neutral diffuse lighting, no road markings, no stripes, no cast shadows, no perspective, no borders, no focal points, no neon glow, no photorealism, no objects, no people, no text, no watermark.
```

* **Pipeline Godot 4.8:** Aplique faixas de trânsito como *Decals* separados por cima; use `Roughness: 0.78` seco e `0.12–0.25` no modo chuva para refletir o magenta/ciano do distrito.

---

## 4. Pinturas, Tijolos e Acabamentos de Fachada

### 4.1 Tijolo Histórico Envelhecido (Terracota / Ocre)

* **Arquivo sugerido:** `REFERENCIAS-CONCEPT-ART/texturas/tijolo_fachada_historico_urbano_ref01.png`
* **Prompt Mestre (EN):**

```text
Truly seamless tileable texture of aged urban historic red-ochre brick wall in classic running bond pattern with dark recessed mortar lines, flat orthographic front-facing view filling the entire frame edge to edge, edges wrap perfectly for seamless tiling, The Wolf Among Us cartoon noir graphic novel art style, simplified flat color blocks in desaturated brick red, muted terracotta, and soot-stained ochre, matte painterly brushwork with subtle paper grain, crisp hand-drawn black ink hairline cracks, thin vertical black ink rain drips, and sparse cross-hatching wear, even neutral diffuse lighting, no cast shadows, no perspective, no borders, no focal points, no neon glow, no photorealism, no objects, no people, no text, no watermark.
```

* **Pipeline Godot 4.8:** `Roughness: 0.88–0.95`, `Normal` moderado nos rejuntes para não gerar ruído de micro-relevo sob o shader *Toon/Cartoon Noir*.

### 4.2 Pintura / Reboco Descascado (Creme / Calcário Envelhecido)

* **Arquivo sugerido:** `REFERENCIAS-CONCEPT-ART/texturas/pintura_reboco_predio_urbano_ref01.png`
* **Prompt Mestre (EN):**

```text
Truly seamless tileable texture of aged painted urban building plaster and weathered stucco wall, flat orthographic front-facing view filling the entire frame edge to edge, edges wrap perfectly for seamless tiling, The Wolf Among Us cartoon noir graphic novel art style, simplified flat color blocks in desaturated warm cream, dusty limestone beige, and subtle muted gray peeling patches, matte painterly brushwork with subtle paper grain, crisp hand-drawn black ink hairline cracks, thin vertical black ink water stains, and sparse cross-hatching wear, even neutral diffuse lighting, no cast shadows, no perspective, no borders, no focal points, no neon glow, no photorealism, no objects, no people, no text, no watermark.
```

* **Pipeline Godot 4.8:** `Roughness: 0.90`, `Normal` suave apenas nas bordas do reboco descascado; ideal para combinar via *Vertex Color* com o tijolo histórico em ruínas urbanas.

### 4.3 Azulejos / Pastilhas de Fachada (Verde-Pátina / Ardósia)

* **Arquivo sugerido:** `REFERENCIAS-CONCEPT-ART/texturas/azulejo_fachada_urbano_tapera_ref01.png`
* **Prompt Mestre (EN):**

```text
Truly seamless tileable texture of urban building facade ceramic square tiles in muted patinated verdigris teal and desaturated slate-green with dark mortar grout lines, flat orthographic front-facing view filling the entire frame edge to edge, edges wrap perfectly for seamless tiling, The Wolf Among Us cartoon noir graphic novel art style, simplified flat color blocks with subtle tonal variation across tiles, matte painterly brushwork with subtle paper grain, crisp hand-drawn black ink hairline cracks, occasional tiny chipped tile corners, and thin vertical black ink rain drips, even neutral diffuse lighting, no cast shadows, no perspective, no borders, no focal points, no neon glow, no photorealism, no objects, no people, no text, no watermark.
```

* **Pipeline Godot 4.8:** `Roughness: 0.35–0.45` nos azulejos e `0.90` no rejunte/cantos lascados para dar leitura cerâmica sob luzes urbanas sem parecer plástico.

---

## 5. Fachadas de Prédios e Comércios (Expansão)

### 5.1 Tijolo Amarelo-Palha / Calcário (Fachada Histórica)

* **Arquivo sugerido:** `REFERENCIAS-CONCEPT-ART/texturas/tijolo_palha_fachada_historico_ref01.png`
* **Prompt Mestre (EN):**

```text
Truly seamless tileable texture of historic urban cream-buff and pale ochre brick building facade in classic running bond pattern with muted gray-brown mortar lines, flat orthographic front-facing view filling the entire frame edge to edge, edges wrap perfectly for seamless tiling, The Wolf Among Us cartoon noir graphic novel art style, simplified flat color blocks in desaturated straw-yellow, dusty beige, and soot-stained sand, matte painterly brushwork with subtle paper grain, crisp hand-drawn black ink hairline cracks, thin vertical black ink rain drips, and sparse cross-hatching wear, even neutral diffuse lighting, no cast shadows, no perspective, no borders, no focal points, no neon glow, no photorealism, no objects, no people, no text, no watermark.
```

* **Pipeline Godot 4.8:** `Roughness: 0.88–0.94`, `Metallic: 0.0`, `Normal` suave apenas na argamassa; ideal para os andares superiores dos prédios de esquina clássicos.

### 5.2 Alvenaria de Pedra Calcária Neoclássica (Base de Prédios)

* **Arquivo sugerido:** `REFERENCIAS-CONCEPT-ART/texturas/pedra_calcario_base_predio_ref01.png`
* **Prompt Mestre (EN):**

```text
Truly seamless tileable texture of classic neoclassical carved limestone ashlar stone blocks for historic urban building ground-floor facades, horizontal rusticated stone courses with recessed dark mortar channels, flat orthographic front-facing view filling the entire frame edge to edge, edges wrap perfectly for seamless tiling, The Wolf Among Us cartoon noir graphic novel art style, simplified flat color blocks in desaturated cool limestone gray, muted putty-beige, and weathered slate, matte painterly brushwork with subtle paper grain, crisp hand-drawn black ink hairline cracks, thin vertical black ink rain drips, and sparse cross-hatching wear, even neutral diffuse lighting, no cast shadows, no perspective, no borders, no focal points, no neon glow, no photorealism, no objects, no people, no text, no watermark.
```

* **Pipeline Godot 4.8:** `Roughness: 0.85–0.92`, `Normal` mais marcado nos chanfros horizontais dos blocos para destacar o volume sob luzes rasantes de poste.

### 5.3 Porta de Aço Corrugado (Comércio Fechado)

* **Arquivo sugerido:** `REFERENCIAS-CONCEPT-ART/texturas/porta_aco_corrugado_comercio_ref01.png`
* **Prompt Mestre (EN):**

```text
Truly seamless tileable texture of closed urban commercial storefront corrugated metal roll-up shutter door, uniform horizontal ribbed steel slats, flat orthographic front-facing view filling the entire frame edge to edge, edges wrap perfectly for seamless tiling, The Wolf Among Us cartoon noir graphic novel art style, simplified flat color blocks in desaturated dark slate-blue, muted gunmetal gray, and subtle worn steel scuffs with faint abstract spray paint smudges without any letters, matte painterly brushwork with subtle paper grain, crisp hand-drawn black ink scratches, grime drips, and sparse cross-hatching wear, even neutral diffuse lighting, no cast shadows, no perspective, no borders, no focal points, no neon glow, no photorealism, no objects, no people, no text, no letters, no watermark.
```

* **Pipeline Godot 4.8:** `Metallic: 0.70`, `Roughness: 0.45–0.65` (mais áspero nas manchas de ferrugem/sujeira); aplique pichações e cartazes como *Decals* separados para variar entre lojas sem quebrar o tiling.

### 5.4 Vitrine de Comércio de Térreo (Vidro e Esquadria Metálica)

* **Arquivo sugerido:** `REFERENCIAS-CONCEPT-ART/texturas/vitrine_comercio_terreo_urbano_ref01.png`
* **Prompt Mestre (EN):**

```text
Truly seamless tileable texture of urban ground-floor commercial shopfront large display glass windows divided by dark charcoal iron mullions and lower dark kickplate trim in a uniform repeating storefront bay grid, flat orthographic front-facing view filling the entire frame edge to edge, edges wrap perfectly for seamless tiling, The Wolf Among Us cartoon noir graphic novel art style, simplified flat color blocks in dusty dark teal-charcoal glass and matte black-brown metal framing with subtle flat diagonal reflection streaks and faint dark unlit interior depth, matte painterly brushwork with subtle paper grain, crisp hand-drawn black ink grime drips and hairline corner wear, even neutral diffuse lighting, no cast shadows, no perspective, no borders, no focal points, no neon glow, no photorealism, no objects, no people, no text, no signage, no watermark.
```

* **Pipeline Godot 4.8:** Use máscara de `Roughness` (`0.12` no vidro, `0.70` na esquadria/rodapé) e `Emission` controlada em âmbar ou ciano apenas nos painéis de vidro para alternar lojas abertas e fechadas.

### 5.5 Painéis Metálicos Arquitetônicos (Fachada Cyberpunk / Corporativa)

* **Arquivo sugerido:** `REFERENCIAS-CONCEPT-ART/texturas/paineis_metal_fachada_cyberpunk_ref01.png`
* **Prompt Mestre (EN):**

```text
Truly seamless tileable texture of modern cyberpunk urban building facade architectural composite metal cladding panels in a clean repeating staggered grid with narrow recessed seam lines, flat orthographic front-facing view filling the entire frame edge to edge, edges wrap perfectly for seamless tiling, The Wolf Among Us cartoon noir graphic novel art style, simplified flat color blocks in desaturated cold teal-gray, muted steel blue, and dark graphite-gray, matte painterly brushwork with subtle paper grain, crisp hand-drawn black ink panel seams, tiny rivet dots, thin vertical black ink rain streaks, and sparse cross-hatching wear, even neutral diffuse lighting, no cast shadows, no perspective, no borders, no focal points, no neon glow, no photorealism, no objects, no people, no text, no watermark.
```

* **Pipeline Godot 4.8:** `Metallic: 0.55–0.75`, `Roughness: 0.35–0.50` com variação por placa para refletir os neons magenta/ciano do distrito de forma desigual entre painéis.

---

## Prompt Negativo Opcional (ComfyUI / A1111)

Caso precise regenerar ou expandir o pack em ferramentas locais mantendo a consistência do estilo:

```text
photorealistic, 3d render, perspective, oblique angle, cast shadows, dramatic lighting, neon glow, bloom, borders, frame, vignette, focal object, people, vehicles, readable text, watermark, blurry, noisy pores
```