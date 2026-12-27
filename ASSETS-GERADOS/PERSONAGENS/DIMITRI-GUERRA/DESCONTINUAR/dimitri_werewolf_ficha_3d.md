# Ficha Técnica Verificável — DIMITRI-WEREWOLF

> Documento técnico portável e verificável gerado pelo **Goblin Model Studio** para replicação determinística no pipeline **Blender 5.3 + MPFB2 + Godot 4.8 (`gl_compatibility`)**.

> **Validação de Target/Encaixe 3D:** 2/2 peça(s) com **Encaixe OK** no preview baricêntrico `.mhclo` · Estatística de basemesh (informativa): `0× hm09`, `2× hm08` · Malhas-fonte suspeitas: `0`.

## 1. Identidade, Gênero & Base 3D

| Campo | Valor |
| :--- | :--- |
| **Nome do Personagem / Projeto** | DIMITRI-WEREWOLF |
| **Código do Projeto** | `proj_1798334710823` |
| **Gênero do Modelo** | **Homem** (`male`) · MPFB2 `Gender = 1.00` |
| **Altura Total** | 2.16 m (216 cm) |
| **Família Anatômica** | Monstruoso (Lobisomem / Orc / Troll / Entidade) (`monstrous`) |
| **Estilo de Arte** | `noir_comic` |
| **Pipeline Alvo** | Blender 5.3 + MPFB2 (`hm09`) + godot_4_8 (`gl_compatibility`) |
| **Malha Base 3D** | MakeHuman / MPFB2 Base Oficial (CC0 · 19.158 vértices · 53 ossos) — https://github.com/makehumancommunity/makehuman |
| **Cor da Pele** | `#080807` |
| **Roupa Base (Somente Preview)** | Sem Roupa Base (Pele Pura) (`none`) · Cor `#191718` — _sem malha externa_ |
| **Exportado em (UTC)** | `2026-12-27T01:57:08.364Z` |

## 2. Olhos — Packs MPFB2 Reais & Heterocromia Calibrada por Disco

- **Heterocromia (1 olho de cada cor/textura):** Não (mesmo material em ambos os olhos)
- **Calibração do Disco da Íris:** **`52%`** do diâmetro visível do globo ocular → **`245 px`** em textura `1024×1024` (referência validada: `52%` = `245 px` com esclera visível nos cantos e pupila preto puro `#040406`).
- **URL Oficial dos Asset Packs MPFB2:** https://www.makehumancommunity.org/content/asset_packs.html

| Olho | Malha | Pack MPFB2 | Textura / `.mhmat` | Cor Alvo (Hex) | Disco Íris (%) | Diâmetro em 1024² |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Olho Esquerdo** | `eye_l` | `system_eye_materials01` | `grey_steel_eye.png` / `grey_steel_eye.mhmat` | `#FFFF00` | `52%` | `245 px` |
| **Olho Direito** | `eye_r` | `system_eye_materials01` | `grey_steel_eye.png` / `grey_steel_eye.mhmat` | `#FFFF00` | `52%` | `245 px` |

### 2.1 Formato dos Olhos (Targets Oficiais MakeHuman CC0 — `eyes/*.target`)

- **Preset de Formato dos Olhos:** **Personalizado (MakeHuman)** (`custom`)

| Controle | Targets MakeHuman / MPFB2 (L/R) | Peso |
| :--- | :--- | :--- |
| Abertura dos Olhos (`eye_opening`) | `eyes/l-eye-height1-incr.target`, `eyes/r-eye-height1-incr.target` | `1.000` |
| Arco Pálpebra Superior (`eye_upper_lid`) | `eyes/l-eye-height2-incr.target`, `eyes/r-eye-height2-incr.target` | `1.000` |
| Canto Externo (`eye_outer_corner`) | `eyes/l-eye-corner1-up.target`, `eyes/r-eye-corner1-up.target` | `1.000` |
| Canto Interno (`eye_inner_corner`) | `eyes/l-eye-corner2-up.target`, `eyes/r-eye-corner2-up.target` | `1.000` |
| Profundidade / Encovamento (`eye_depth`) | `eyes/l-eye-push1-out.target`, `eyes/r-eye-push1-out.target` | `1.000` |
| Posição Vertical dos Olhos (`eye_vertical_pos`) | `eyes/l-eye-trans-down.target`, `eyes/r-eye-trans-down.target` | `0.700` |
| Bolsas / Olheiras (`eye_bags`) | `eyes/l-eye-bag-incr.target`, `eyes/r-eye-bag-incr.target` | `1.000` |
| Projeção de Olheiras (`eye_bags`) | `eyes/l-eye-bag-out.target`, `eyes/r-eye-bag-out.target` | `0.650` |

## 3. Cabelo / Penteado

- **Origem:** Asset 3D MakeHuman Community (`.mhclo` + `.obj`)
- **Nome:** Elvs Hazel Hair
- **Código (MakeHuman NID):** `2816`
- **Basemesh (selo informativo `.mhclo`):** `hm08`
- **Status do Target / Encaixe no Preview 3D:** **Encaixe OK ✓**
- **Qualidade da Malha-Fonte (`.obj`):** **regular**
- **Autor:** Elvaerwyn
- **Licença:** CC-BY
- **Estatísticas da Malha-Fonte (`.obj`):** `3494` vértices · `4181` faces · `4181` tris
  - **BBox (X/Y/Z em unidades `.obj`):** X:[-2.36, 2.31] (Δ4.67) · Y:[2.04, 7.99] (Δ5.95) · Z:[-1.49, 1.84] (Δ3.33)
  - **Arestas (`.obj`):** mediana `0.1528` · máxima `0.6868` (`4.49×` mediana) · **`7.64%` acima de 2× mediana**
- **Cor Alvo Escolhida:** `#1A1A1E` (Tint Multiplicativo)
- **Média do Difuso Original:** `#97675A` · RGB `[0.593, 0.402, 0.352]` (fonte: `png_pixels`)
- **Multiplicador RGB (Tint p/ Blender/Godot):** `[0.172, 0.254, 0.334]` → `Color(0.172, 0.254, 0.334, 1.0)`
- **Página Oficial (NID):** https://www.makehumancommunity.org/node/2816
- **URL `.mhclo`:** http://files.makehumancommunity.org/sites/default/files/clothes/2512/1546320859/elvs_hazel_hair.mhclo · SHA-256: `c15deca1de28d611c4df52f207a760da525377975f360d6d5aa47f003b2462af`
- **URL `.obj`:** http://files.makehumancommunity.org/sites/default/files/clothes/2512/1763696697/elvs_hazel_hair.obj · SHA-256: `1b93d28a7e901638bf83eb765ac61993495ab42669cae37c09ae3c8ffe8eff12`
- **URL `.mhmat`:** http://files.makehumancommunity.org/sites/default/files/clothes/2512/252315620/elvs_hazel_hair.mhmat · SHA-256: `061b9436db7fd256f676f5de25590876f09719fd53dfa3156ff054a28fd26aca`
- **URL Difuso:** http://files.makehumancommunity.org/sites/default/files/clothes/2512/1798154536/elvs_hazel_hair_diffuse.png · SHA-256: `ce59988a3f6590ae04badffd45bc51cb853fadfbfdaeddb6c04bff95242e21cc`

## 4. Roupas, Calçados & Acessórios MakeHuman (Target 3D, Estatísticas `.obj`, SHA-256 & Tint RGB)

### Tabela Resumo de Todos os Assets MakeHuman Equipados

| Slot | Nome | NID | Basemesh (info) | Status Target (Preview 3D) | Malha-Fonte (`.obj`) | Autor | Licença | Tris | Cor Alvo | Tint Multiplicativo RGB |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | ---: | :--- | :--- |
| Calça / Saia | Broken trousers | `2441` | `hm08` | **Encaixe OK ✓** | regular | culturalibre | CC0 | `12816` | `#121212` | `[0.107, 0.546, 0.117]` |
| Cabelo / Penteado | Elvs Hazel Hair | `2816` | `hm08` | **Encaixe OK ✓** | regular | Elvaerwyn | CC-BY | `4181` | `#1A1A1E` | `[0.172, 0.254, 0.334]` |

### Manifesto Completo de Target 3D, Estatísticas `.obj`, URLs, SHA-256 & Tint por Peça

#### Calça / Saia — Broken trousers (`NID: 2441`)
- **Status do Target / Encaixe no Preview 3D:** **Encaixe OK ✓**
  - **Métricas Pós-Fit (metros):** BBox `0.63×1.14×0.33 m` · aresta med `1.95 cm` · máx `7.89 cm` · `>2×med: 10.66%` · penetração corpo `0%` · tris degenerados `0%`
- **Basemesh (selo informativo `.mhclo`):** `hm08`
- **Autor:** culturalibre · **Licença:** CC0 · **z_depth:** `50`
- **Qualidade da Malha-Fonte (`.obj`):** **regular**
- **Estatísticas da Malha-Fonte (`.obj`):** `6402` vértices · `6408` faces · `12816` triângulos
  - **BBox (X/Y/Z em unidades `.obj`):** X:[-2.45, 2.41] (Δ4.86) · Y:[-5.88, 2.67] (Δ8.55) · Z:[-1.04, 1.76] (Δ2.80)
  - **Comprimento de Arestas (`.obj`):** mediana `0.1491` · máxima `0.4114` (`2.76×` mediana) · **`0.5%` de arestas acima de 2× a mediana**
- **Cor Alvo Escolhida:** `#121212` (Tint Multiplicativo)
- **Material / Textura IA:** `denim` · Rugosidade `0.82` · Metálico `0.05` · PNG gerado: `textures/mh_assets/asset_2441_albedo.png`
- **Média do Difuso Original:** `#A8219A` · RGB `[0.661, 0.129, 0.606]` (fonte: `png_pixels`)
- **Multiplicador RGB (Tint):** `[0.107, 0.546, 0.117]` → Godot: `Color(0.107, 0.546, 0.117, 1.0)`
- **Página NID:** https://www.makehumancommunity.org/node/2441
- **Arquivo `.mhclo`:** http://files.makehumancommunity.org/sites/default/files/clothes/4881/1278571750/broken_trousers.mhclo
  - **SHA-256 (`.mhclo`):** `3a67875092b809a6b858156684b9b45d69b75cddbeeafe2f6354c888634810e0`
- **Arquivo `.obj`:** http://files.makehumancommunity.org/sites/default/files/clothes/4881/805694543/broken_trousers.obj
  - **SHA-256 (`.obj`):** `f783a9839640b699846e97a64ae62f16eac7d8c68ee26bbe4f472bb341efa513`
- **Arquivo `.mhmat`:** http://files.makehumancommunity.org/sites/default/files/clothes/4881/96803452/broken_trousers.mhmat
  - **SHA-256 (`.mhmat`):** `0db77581a9f4c7a6d2943e97e29a8a849b2216c14630871dff5a36a590a1574b`
- **Textura Difusa:** http://files.makehumancommunity.org/sites/default/files/clothes/4881/1178532940/broken_trousers.png
  - **SHA-256 (difuso):** `8f6a20cfc498a6e14d360dd6d8190145a53e7251bed1f019d2d01302ac9561b3`

## 5. Orçamento de Polígonos (Teto Godot 4.8: 10.000 tris)

- **Total de Triângulos (Peças MakeHuman Equipadas):** **`16.997 tris`** (`9.896` vértices)
- **Status do Orçamento:** **⚠ ACIMA DO TETO (+6.997 tris)** — aplicar modificador `Decimate (Collapse)` no Blender 5.3 antes de exportar o `.glb`.

| Peça | NID | Vértices | Faces | Triângulos | % do Teto (10k) | Decimate Sugerido (Blender) |
| :--- | :--- | ---: | ---: | ---: | ---: | :--- |
| Broken trousers | `2441` | 6402 | 6408 | **12816** | 128.2% | `ratio = 0.54` (→ ~6921 tris) |
| Elvs Hazel Hair | `2816` | 3494 | 4181 | **4181** | 41.8% | `ratio = 0.54` (→ ~2258 tris) |

## 6. Kits de Roupa & Acessórios do Projeto (Status de Malha)

> Regra de transparência do pipeline: todo item procedural do estúdio sem arquivo `.obj`/`.glb`/`.mhclo` externo é explicitamente marcado como **`sem malha — apenas nome/cor`** para evitar peças fantasmas no gerador.

_Nenhum acessório extra cadastrado neste projeto._

## 7. Morfologia Mapeada para o MPFB2 (Correspondência Real vs Decorativo)

### 7.1 Parâmetros Replicáveis no MPFB2 (`macrodetails` + Targets Anatômicos/Faciais)

| Parâmetro | Chave no Estúdio | Valor Estúdio | Tipo MPFB2 | Parâmetro / Target Real no MPFB2 | Valor MPFB2 Sugerido | Observação |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Gênero Anatômico | `gender` | `male` | Macro Slider | `macrodetails/Gender (0=female, 1=male)` | `1.00` | Slider macro principal do MPFB2 (hm09) |
| Altura Total (m) | `height_m` | `2.16` | Macro Slider | `macrodetails-height/Height` | `1.000 (216 cm)` | Mapeamento linear 1.45m..2.02m -> 0.0..1.0 no MPFB2 |
| Musculatura / Definição | `muscle_definition` | `2.2` | Macro Slider | `macrodetails-universal/Muscle` | `1.000` | Correspondência direta 1:1 com slider Muscle do MPFB2 |
| Peso / Gordura Corporal | `body_fat` | `0` | Macro Slider | `macrodetails-universal/Weight` | `0.200` | 0.50 = peso neutro MPFB2; ajustado com base em body_fat |
| Peito / Busto | `bust_volume` | `0` | Macro Slider | `breast/BreastSize (somente feminino)` | `0.000` | Aplicado quando gender=female; mantido em 0.0 para male |
| Comprimento das Pernas | `leg_length` | `1.42` | Macro Slider | `macrodetails-proportions/BodyProportions + legs/legs-scale-vert` | `0.962 (delta 1.00)` | Controla proporção torso/pernas no MPFB2 |
| Largura dos Ombros | `shoulder_width` | `1.47` | Target (.target) | `shoulders/shoulders-dist-decr|incr` | `1.000` | Negativo aplica decr, positivo aplica incr |
| Volume do Tórax | `chest_volume` | `1.01` | Target (.target) | `torso/torso-scale-horiz + torso/torso-scale-depth` | `0.022` | Expande/contrai caixa torácica |
| Largura da Cintura | `waist_width` | `0.54` | Target (.target) | `stomach/stomach-waist-decr|incr` | `-1.000` | Afina ou alarga a linha da cintura |
| Largura do Quadril | `hip_width` | `0.72` | Target (.target) | `hip/hip-scale-horiz-decr|incr` | `-1.000` | Ajuste horizontal da bacia |
| Volume dos Glúteos | `glute_volume` | `1.38` | Target (.target) | `buttocks/buttocks-volume-decr|incr` | `0.844` | Projeção posterior dos glúteos |
| Comprimento dos Braços | `arm_length` | `1.72` | Target (.target) | `armslegs/upperarm-length + lowerarm-length` | `1.000` | Dividir igualmente entre upperarm e lowerarm |
| Espessura dos Braços | `arm_thickness` | `1.21` | Target (.target) | `armslegs/upperarm-scale-depth + lowerarm-scale-depth` | `0.467` | Volume muscular/gordura dos braços |
| Espessura das Pernas | `leg_thickness` | `1.03` | Target (.target) | `armslegs/upperleg-scale-depth + lowerleg-scale-depth` | `0.067` | Volume de coxas e panturrilhas |
| Tamanho das Mãos | `hand_scale` | `1.32` | Target (.target) | `armslegs/l-hand-scale + r-hand-scale` | `0.582` | Aplicar simetricamente em esquerda e direita |
| Tamanho dos Pés | `foot_scale` | `1.3` | Target (.target) | `armslegs/l-foot-scale + r-foot-scale` | `0.600` | Aplicar simetricamente em esquerda e direita |
| Comprimento do Pescoço | `neck_length` | `1.45` | Target (.target) | `neck/neck-scale-vert-decr|incr` | `1.000` | Altura cervical |
| Espessura do Pescoço | `neck_thickness` | `1.02` | Target (.target) | `neck/neck-scale-horiz + neck-scale-depth` | `0.050` | Diâmetro do pescoço |
| Escala da Cabeça | `head_scale` | `0.87` | Target (.target) | `head/head-scale-decr|incr` | `-0.591` | Escala global do crânio |
| Largura do Rosto | `face_width` | `1.99` | Target (.target) | `head/head-scale-horiz-decr|incr` | `1.000` | Largura facial total |
| Largura do Maxilar | `jaw_width` | `1.08` | Target (.target) | `chin/chin-jaw-width-decr|incr` | `0.178` | Largura da mandíbula inferior |
| Angulosidade do Maxilar | `jaw_sharpness` | `1.8` | Target (.target) | `head/head-angular-in|out` | `2.600` | 0.5 = neutro; >0.5 rosto mais angular/quadrado |
| Comprimento do Queixo | `chin_length` | `1.39` | Target (.target) | `chin/chin-height-decr|incr` | `0.867` | Altura vertical do queixo |
| Maçã do Rosto | `cheekbone_prominence` | `1.12` | Target (.target) | `cheek/l-cheek-bones-decr|incr + r-cheek-bones` | `1.206` | Proeminência zigomática |
| Bochecha Funda (Noir) | `cheek_hollow` | `0` | Target (.target) | `cheek/l-cheek-inner-decr + r-cheek-inner-decr` | `0.000` | Escava a região sub-zigomática |
| Arcada Superciliar | `brow_ridge` | `2` | Target (.target) | `forehead/forehead-trans-forward` | `2.400` | Projeção da testa/arcada |
| Tamanho dos Olhos | `eye_size` | `2.19` | Target (.target) | `eyes/l-eye-scale + r-eye-scale` | `1.000` | Escala da órbita e globo ocular |
| Espaçamento dos Olhos | `eye_spacing` | `1` | Target (.target) | `eyes/l-eye-trans-in|out + r-eye-trans-in|out` | `0.000` | Distância interpupilar |
| Inclinação dos Olhos | `eye_tilt` | `-0.42` | Target (.target) | `eyes/l-eye-corner1-up|down + r-eye-corner1-up|down` | `-0.420` | Inclinação geral dos olhos |
| Abertura dos Olhos (MakeHuman) | `eye_opening` | `1` | Target (.target) | `eyes/l-eye-height1-decr|incr + r-eye-height1-decr|incr` | `1.000` | Negativo = olhos cerrados/estreitos; positivo = olhos abertos/arredondados |
| Arco Pálpebra Superior | `eye_upper_lid` | `1` | Target (.target) | `eyes/l-eye-height2-decr|incr + r-eye-height2-decr|incr` | `1.000` | Curvatura superior da pálpebra |
| Curva Pálpebra Inferior | `eye_lower_lid` | `0` | Target (.target) | `eyes/l-eye-height3-decr|incr + r-eye-height3-decr|incr` | `0.000` | Linha da pálpebra inferior |
| Canto Externo dos Olhos | `eye_outer_corner` | `1` | Target (.target) | `eyes/l-eye-corner1-down|up + r-eye-corner1-down|up` | `1.000` | Negativo = canto caído; positivo = olho puxado/felino |
| Canto Interno dos Olhos | `eye_inner_corner` | `1` | Target (.target) | `eyes/l-eye-corner2-down|up + r-eye-corner2-down|up` | `1.000` | Inclinação do canto nasal/lacrimal |
| Prega Epicântica (Oriental) | `eye_epicanthus` | `0` | Target (.target) | `eyes/l-eye-epicanthus-out|in + r-eye-epicanthus-out|in` | `0.000` | Positivo aplica prega epicântica autêntica MakeHuman |
| Altura da Prega Palpebral | `eye_fold_height` | `0` | Target (.target) | `eyes/l-eye-eyefold-down|up + r-eye-eyefold-down|up` | `0.000` | Negativo = pálpebra encapuzada (hooded noir); positivo = prega alta |
| Volume da Prega Palpebral | `eye_fold_shape` | `0` | Target (.target) | `eyes/l-eye-eyefold-concave|convex + r-eye-eyefold-concave|convex` | `0.000` | Negativo = côncava; positivo = convexa/pesada |
| Profundidade / Encovamento | `eye_depth` | `1` | Target (.target) | `eyes/l-eye-push1-in|out + r-eye-push1-in|out` | `1.000` | Negativo = olhos fundos/encovados; positivo = saltados |
| Bolsas / Olheiras | `eye_bags` | `1` | Target (.target) | `eyes/l-eye-bag-incr + eye-bag-out (L/R)` | `1.000` | Marcação sub-ocular e olheiras noir |
| Altura Vertical dos Olhos | `eye_vertical_pos` | `-0.7` | Target (.target) | `eyes/l-eye-trans-down|up + r-eye-trans-down|up` | `-0.700` | Deslocamento vertical da órbita ocular |
| Comprimento do Nariz | `nose_length` | `1.41` | Target (.target) | `nose/nose-scale-vert-decr|incr` | `0.854` | Altura vertical do nariz |
| Largura do Nariz | `nose_width` | `2.19` | Target (.target) | `nose/nose-scale-horiz-decr|incr` | `1.000` | Largura das narinas |
| Ponte Nasal | `nose_bridge` | `1.8` | Target (.target) | `nose/nose-hump-decr|incr` | `2.600` | Curvatura/projeção do dorso nasal |
| Largura da Boca | `mouth_width` | `2.19` | Target (.target) | `mouth/mouth-scale-horiz-decr|incr` | `1.000` | Comprimento horizontal dos lábios |
| Volume dos Lábios | `lip_fullness` | `0.15` | Target (.target) | `mouth/mouth-upperlip-volume + mouth-lowerlip-volume` | `-1.000` | Espessura dos lábios superior e inferior |
| Tamanho das Orelhas | `ear_size` | `2.39` | Target (.target) | `ears/l-ear-scale + r-ear-scale` | `1.000` | Escala simétrica das orelhas |
| Orelha Pontuda | `ear_pointiness` | `2.18` | Target (.target) | `ears/l-ear-shape-pointed + r-ear-shape-pointed` | `1.000` | Deformação élfica/pontuda no topo da hélice |

### 7.2 Chaves Apenas Decorativas no Preview (Sem Correspondente Direto no MPFB2)

| Parâmetro | Chave no Estúdio | Valor | Status no Pipeline | Como Tratar no Blender/Godot |
| :--- | :--- | :--- | :--- | :--- |
| Postura / Curvatura | `posture_slouch` | `1.05` | **Decorativo (sem target MPFB2)** | Decorativo no preview; no Blender/Godot replicar via pose de Spine/Chest no Rig |
| Nanquim / Cavidades Noir | `noir_ink_crevice` | `1` | **Decorativo (sem target MPFB2)** | Somente preview/shader (bake de AO ou textura de pele no Blender) |
| Sombreamento de Barba (2D) | `facial_hair` | `1` | **Decorativo (sem target MPFB2)** | Somente preview; não gera malha no MPFB2 |
| Delineado Noir dos Olhos | `eyeliner_intensity` | `1` | **Decorativo (sem target MPFB2)** | Somente preview; replicar na textura difusa facial ou pack de maquiagem |
| Cicatriz Facial (Garras) | `facial_scar` | `1` | **Decorativo (sem target MPFB2)** | Somente preview; pintar no albedo/normal da cabeça no Blender |
| Roupa Íntima Base (Preview) | `underwear_style` | `none` | **Decorativo (sem target MPFB2)** | No MPFB2 usar peças reais .mhclo hm09 |
| Cabelo Procedural do Estúdio | `hair_style` | `bald` | **Decorativo (sem target MPFB2)** | Para replicar no MPFB2, equipar asset .mhclo hm09 de cabelo na aba Roupas |

## 8. Expressões Faciais, Iluminação & Animações

- **Expressões Faciais:** Piscar `0.00` · Tensão Sobrancelhas `0.35` · Raiva/Testa Franzida `0.20` · Boca Aberta `0.00` · Sorriso Irônico `0.00` · Sorriso `0.00` · Surpresa `0.00`
- **Iluminação da Cena (Preview):** Azimute `-92°` · Elevação `32°` · Intensidade `0.55` · Cor `#FFBB00` · Ambiente `0.80`
- **Animação Ativa no Viewport:** `Idle_Breathing`
- **Clipes Selecionados para Exportação (21):** `Idle_Breathing`, `Walk_Cycle`, `Run_Cycle`, `Sprint_Panic_Flee`, `Crouch_Idle`, `Crouch_Walk`, `Jump_Action`, `Combat_Roll`, `Climb_Ladder`, `Climb_Wall_Ledge`, `Swim_Surface_Freestyle`, `Dive_Underwater_Swim`, `Combat_Ready`, `Melee_Punch_Combo`, `Pistol_Aim_Shoot`, `Rifle_Aim_Shoot`, `Blade_Slash_Combo`, `Drive_Car_Steer`, `Photo_Camera_Shoot`, `Smartphone_Inspect`, `Flashlight_Search`

## 9. Dados Estruturados (JSON Schema 2.1 para Importação Automática)

```json
{
  "schema_version": "2.1",
  "pipeline_target": "Blender 5.3 + MPFB2 + Godot 4.8 (gl_compatibility)",
  "exported_at": "2026-12-27T01:57:08.364Z",
  "fit_validation_summary": {
    "total_equipped": 2,
    "fit_ok_count": 2,
    "distorted_count": 0,
    "suspicious_source_mesh_count": 0,
    "basemesh_stats_informational": {
      "hm09": 0,
      "hm08": 2
    },
    "distorted_assets": []
  },
  "polygon_budget": {
    "ceiling_tris": 10000,
    "total_asset_tris": 16997,
    "total_asset_verts": 9896,
    "within_budget": false,
    "suggested_decimate_ratio": 0.54
  },
  "character": {
    "project_id": "proj_1798334710823",
    "name": "DIMITRI-WEREWOLF",
    "gender": "male",
    "gender_label_pt": "Homem",
    "art_style": "noir_comic",
    "style_family": "monstrous",
    "target_engine": "godot_4_8",
    "base_mesh": {
      "type": "makehuman_mpfb2",
      "license": "CC0",
      "url": "https://github.com/makehumancommunity/makehuman",
      "vertices": 19158,
      "bones": 53
    }
  },
  "appearance": {
    "skin_hex": "#080807",
    "underwear_style": "none",
    "underwear_hex": "#191718",
    "eyes": {
      "heterochromia": false,
      "iris_disc_pct": 52,
      "iris_disc_px_1024": 245,
      "packs_url": "https://www.makehumancommunity.org/content/asset_packs.html",
      "left": {
        "mesh": "eye_l",
        "pack": "system_eye_materials01",
        "texture": "grey_steel_eye.png",
        "mhmat": "grey_steel_eye.mhmat",
        "hex": "#FFFF00"
      },
      "right": {
        "mesh": "eye_r",
        "pack": "system_eye_materials01",
        "texture": "grey_steel_eye.png",
        "mhmat": "grey_steel_eye.mhmat",
        "hex": "#FFFF00"
      },
      "shape": {
        "preset": "custom",
        "eye_opening": 1,
        "eye_upper_lid": 1,
        "eye_lower_lid": 0,
        "eye_outer_corner": 1,
        "eye_inner_corner": 1,
        "eye_epicanthus": 0,
        "eye_fold_height": 0,
        "eye_fold_shape": 0,
        "eye_depth": 1,
        "eye_bags": 1,
        "eye_vertical_pos": -0.7,
        "mpfb2_targets": [
          {
            "studioKey": "eye_opening",
            "labelPt": "Abertura dos Olhos",
            "targetPair": [
              "eyes/l-eye-height1-incr.target",
              "eyes/r-eye-height1-incr.target"
            ],
            "weight": 1
          },
          {
            "studioKey": "eye_upper_lid",
            "labelPt": "Arco Pálpebra Superior",
            "targetPair": [
              "eyes/l-eye-height2-incr.target",
              "eyes/r-eye-height2-incr.target"
            ],
            "weight": 1
          },
          {
            "studioKey": "eye_outer_corner",
            "labelPt": "Canto Externo",
            "targetPair": [
              "eyes/l-eye-corner1-up.target",
              "eyes/r-eye-corner1-up.target"
            ],
            "weight": 1
          },
          {
            "studioKey": "eye_inner_corner",
            "labelPt": "Canto Interno",
            "targetPair": [
              "eyes/l-eye-corner2-up.target",
              "eyes/r-eye-corner2-up.target"
            ],
            "weight": 1
          },
          {
            "studioKey": "eye_depth",
            "labelPt": "Profundidade / Encovamento",
            "targetPair": [
              "eyes/l-eye-push1-out.target",
              "eyes/r-eye-push1-out.target"
            ],
            "weight": 1
          },
          {
            "studioKey": "eye_vertical_pos",
            "labelPt": "Posição Vertical dos Olhos",
            "targetPair": [
              "eyes/l-eye-trans-down.target",
              "eyes/r-eye-trans-down.target"
            ],
            "weight": 0.7
          },
          {
            "studioKey": "eye_bags",
            "labelPt": "Bolsas / Olheiras",
            "targetPair": [
              "eyes/l-eye-bag-incr.target",
              "eyes/r-eye-bag-incr.target"
            ],
            "weight": 1
          },
          {
            "studioKey": "eye_bags",
            "labelPt": "Projeção de Olheiras",
            "targetPair": [
              "eyes/l-eye-bag-out.target",
              "eyes/r-eye-bag-out.target"
            ],
            "weight": 0.65
          }
        ]
      }
    },
    "hair": {
      "source": "makehuman_community",
      "nid": 2816,
      "name": "Elvs Hazel Hair",
      "basemesh": "hm08",
      "raw_basemesh": "hm08",
      "target_fit_status": "encaixe_ok",
      "target_fit_reasons": [],
      "source_mesh_stats": {
        "vertexCount": 3494,
        "faceCount": 4181,
        "triCount": 4181,
        "edgeCount": 7641,
        "bbox": {
          "min": [
            -2.359,
            2.039,
            -1.489
          ],
          "max": [
            2.311,
            7.993,
            1.838
          ],
          "size": [
            4.67,
            5.953,
            3.327
          ]
        },
        "medianEdgeLength": 0.1528,
        "maxEdgeLength": 0.6868,
        "longEdgeRatioPct": 7.64,
        "maxToMedianRatio": 4.49,
        "isSuspiciousSourceMesh": false,
        "suspiciousReasons": []
      },
      "author": "Elvaerwyn",
      "license": "CC-BY",
      "chosen_color_hex": "#1A1A1E",
      "multiplicative_tint_rgb": [
        0.172,
        0.254,
        0.334
      ],
      "material_spec": {
        "materialClass": "hair",
        "summaryPt": "Material de pelagem de lobo negro com reflexos prateados e mechas grisalhas, configurado com fios texturizados e brilho difuso para asset de cabelo.",
        "baseColorHex": "#1A1A1E",
        "secondaryColorHex": "#8C929A",
        "accentColorHex": "#D0D5DD",
        "roughness": 0.65,
        "metalness": 0.15,
        "transmission": 0,
        "ior": 1.5,
        "opacity": 1,
        "clearcoat": 0.2,
        "sheen": 0.75,
        "doubleSide": true,
        "weavePattern": "hair_strands",
        "patternScale": 16,
        "wearAmount": 0.1,
        "hasCustomEmblem": false,
        "emblemArtStyle": "rock_metal",
        "emblemArtBrief": "N/A",
        "emblemTitle": "",
        "emblemSubtitle": "",
        "emblemPlacement": "none",
        "emblemScale": 1,
        "emblemRotationDeg": 0,
        "emblemAutoAlignUv": true,
        "emblemFlipX": false,
        "emblemBlendMode": "screenprint",
        "emblemDistress": 0,
        "emblemSvgMarkup": "",
        "mode": "ai_generated",
        "prompt": "pelagem de lobo negro com reflexos prateados e mechas grisalhas"
      },
      "exported_texture_path": "textures/mh_assets/asset_2816_albedo.png",
      "file_hashes_sha256": {
        "mhclo": "c15deca1de28d611c4df52f207a760da525377975f360d6d5aa47f003b2462af",
        "obj": "1b93d28a7e901638bf83eb765ac61993495ab42669cae37c09ae3c8ffe8eff12",
        "mhmat": "061b9436db7fd256f676f5de25590876f09719fd53dfa3156ff054a28fd26aca",
        "diffuse": "ce59988a3f6590ae04badffd45bc51cb853fadfbfdaeddb6c04bff95242e21cc"
      },
      "urls": {
        "pageUrl": "https://www.makehumancommunity.org/node/2816",
        "mhcloUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/2512/1546320859/elvs_hazel_hair.mhclo",
        "objUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/2512/1763696697/elvs_hazel_hair.obj",
        "mhmatUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/2512/252315620/elvs_hazel_hair.mhmat",
        "diffuseUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/2512/1798154536/elvs_hazel_hair_diffuse.png",
        "thumbUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/2512/1844367815/elvs_hazel_hair.thumb",
        "renderUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/2512/1836658370/opillhazel.png"
      }
    }
  },
  "makehuman_assets": [
    {
      "nid": 2441,
      "name": "Broken trousers",
      "slot": "bottom",
      "slot_label_pt": "Calça / Saia",
      "raw_category": "Pants",
      "basemesh": "hm08",
      "raw_basemesh": "hm08",
      "author": "culturalibre",
      "license": "CC0",
      "z_depth": 50,
      "target_fit_preview": {
        "status": "encaixe_ok",
        "label_pt": "Encaixe OK ✓",
        "severity": "ok",
        "reasons": [],
        "fitted_bbox_m": {
          "min": [
            -0.312,
            0.332,
            -0.093
          ],
          "max": [
            0.313,
            1.47,
            0.234
          ],
          "size": [
            0.625,
            1.138,
            0.328
          ]
        },
        "fitted_median_edge_m": 0.0195,
        "fitted_max_edge_m": 0.0789,
        "fitted_long_edge_pct": 10.66,
        "penetration_pct": 0,
        "degenerate_tri_pct": 0,
        "out_of_bounds_m": 0
      },
      "source_mesh_stats": {
        "vertices": 6402,
        "faces": 6408,
        "triangles": 12816,
        "edges": 12816,
        "bbox_obj_units": {
          "min": [
            -2.449,
            -5.879,
            -1.04
          ],
          "max": [
            2.412,
            2.675,
            1.76
          ],
          "size": [
            4.861,
            8.554,
            2.8
          ]
        },
        "median_edge_length": 0.1491,
        "max_edge_length": 0.4114,
        "long_edge_ratio_pct_over_2x_median": 0.5,
        "max_to_median_ratio": 2.76,
        "is_suspicious_source_mesh": false,
        "suspicious_badge": null,
        "suspicious_reasons": []
      },
      "chosen_color_hex": "#121212",
      "diffuse_avg_hex": "#A8219A",
      "diffuse_avg_rgb": [
        0.661,
        0.129,
        0.606
      ],
      "diffuse_avg_source": "png_pixels",
      "multiplicative_tint_rgb": [
        0.107,
        0.546,
        0.117
      ],
      "use_original_texture": false,
      "material_spec": {
        "materialClass": "denim",
        "summaryPt": "Calça jeans preta escura com trama de sarja nítida e lavagem desgastada grunge, simulando tecido denim robusto.",
        "baseColorHex": "#121212",
        "secondaryColorHex": "#1E1E1E",
        "accentColorHex": "#2D2D2D",
        "roughness": 0.82,
        "metalness": 0.05,
        "transmission": 0,
        "ior": 1.5,
        "opacity": 1,
        "clearcoat": 0,
        "sheen": 0.1,
        "doubleSide": true,
        "weavePattern": "denim_twill",
        "patternScale": 16,
        "wearAmount": 0.65,
        "hasCustomEmblem": false,
        "emblemArtStyle": "streetwear_cyberpunk",
        "emblemArtBrief": "tecido jeans preto escuro com trama de sarja e lavagem desgastada",
        "emblemTitle": "",
        "emblemSubtitle": "",
        "emblemPlacement": "none",
        "emblemScale": 1,
        "emblemRotationDeg": 0,
        "emblemAutoAlignUv": true,
        "emblemFlipX": false,
        "emblemBlendMode": "screenprint",
        "emblemDistress": 0,
        "emblemSvgMarkup": "",
        "mode": "ai_generated",
        "prompt": "tecido jeans preto escuro com trama de sarja e lavagem desgastada"
      },
      "exported_texture_path": "textures/mh_assets/asset_2441_albedo.png",
      "file_hashes_sha256": {
        "mhclo": "3a67875092b809a6b858156684b9b45d69b75cddbeeafe2f6354c888634810e0",
        "obj": "f783a9839640b699846e97a64ae62f16eac7d8c68ee26bbe4f472bb341efa513",
        "mhmat": "0db77581a9f4c7a6d2943e97e29a8a849b2216c14630871dff5a36a590a1574b",
        "diffuse": "8f6a20cfc498a6e14d360dd6d8190145a53e7251bed1f019d2d01302ac9561b3"
      },
      "urls": {
        "pageUrl": "https://www.makehumancommunity.org/node/2441",
        "mhcloUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/4881/1278571750/broken_trousers.mhclo",
        "objUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/4881/805694543/broken_trousers.obj",
        "mhmatUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/4881/96803452/broken_trousers.mhmat",
        "diffuseUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/4881/1178532940/broken_trousers.png",
        "thumbUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/4881/118388805/broken_trousers.thumb",
        "renderUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/4881/1983240811/broken trousers.png"
      }
    },
    {
      "nid": 2816,
      "name": "Elvs Hazel Hair",
      "slot": "hair",
      "slot_label_pt": "Cabelo / Penteado",
      "raw_category": "Hair",
      "basemesh": "hm08",
      "raw_basemesh": "hm08",
      "author": "Elvaerwyn",
      "license": "CC-BY",
      "z_depth": 55,
      "target_fit_preview": {
        "status": "encaixe_ok",
        "label_pt": "Encaixe OK ✓",
        "severity": "ok",
        "reasons": [],
        "fitted_bbox_m": {
          "min": [
            -0.333,
            1.548,
            -0.197
          ],
          "max": [
            0.325,
            2.186,
            0.322
          ],
          "size": [
            0.657,
            0.637,
            0.519
          ]
        },
        "fitted_median_edge_m": 0.0215,
        "fitted_max_edge_m": 0.1059,
        "fitted_long_edge_pct": 9.42,
        "penetration_pct": 0,
        "degenerate_tri_pct": 0,
        "out_of_bounds_m": 0
      },
      "source_mesh_stats": {
        "vertices": 3494,
        "faces": 4181,
        "triangles": 4181,
        "edges": 7641,
        "bbox_obj_units": {
          "min": [
            -2.359,
            2.039,
            -1.489
          ],
          "max": [
            2.311,
            7.993,
            1.838
          ],
          "size": [
            4.67,
            5.953,
            3.327
          ]
        },
        "median_edge_length": 0.1528,
        "max_edge_length": 0.6868,
        "long_edge_ratio_pct_over_2x_median": 7.64,
        "max_to_median_ratio": 4.49,
        "is_suspicious_source_mesh": false,
        "suspicious_badge": null,
        "suspicious_reasons": []
      },
      "chosen_color_hex": "#1A1A1E",
      "diffuse_avg_hex": "#97675A",
      "diffuse_avg_rgb": [
        0.593,
        0.402,
        0.352
      ],
      "diffuse_avg_source": "png_pixels",
      "multiplicative_tint_rgb": [
        0.172,
        0.254,
        0.334
      ],
      "use_original_texture": false,
      "material_spec": {
        "materialClass": "hair",
        "summaryPt": "Material de pelagem de lobo negro com reflexos prateados e mechas grisalhas, configurado com fios texturizados e brilho difuso para asset de cabelo.",
        "baseColorHex": "#1A1A1E",
        "secondaryColorHex": "#8C929A",
        "accentColorHex": "#D0D5DD",
        "roughness": 0.65,
        "metalness": 0.15,
        "transmission": 0,
        "ior": 1.5,
        "opacity": 1,
        "clearcoat": 0.2,
        "sheen": 0.75,
        "doubleSide": true,
        "weavePattern": "hair_strands",
        "patternScale": 16,
        "wearAmount": 0.1,
        "hasCustomEmblem": false,
        "emblemArtStyle": "rock_metal",
        "emblemArtBrief": "N/A",
        "emblemTitle": "",
        "emblemSubtitle": "",
        "emblemPlacement": "none",
        "emblemScale": 1,
        "emblemRotationDeg": 0,
        "emblemAutoAlignUv": true,
        "emblemFlipX": false,
        "emblemBlendMode": "screenprint",
        "emblemDistress": 0,
        "emblemSvgMarkup": "",
        "mode": "ai_generated",
        "prompt": "pelagem de lobo negro com reflexos prateados e mechas grisalhas"
      },
      "exported_texture_path": "textures/mh_assets/asset_2816_albedo.png",
      "file_hashes_sha256": {
        "mhclo": "c15deca1de28d611c4df52f207a760da525377975f360d6d5aa47f003b2462af",
        "obj": "1b93d28a7e901638bf83eb765ac61993495ab42669cae37c09ae3c8ffe8eff12",
        "mhmat": "061b9436db7fd256f676f5de25590876f09719fd53dfa3156ff054a28fd26aca",
        "diffuse": "ce59988a3f6590ae04badffd45bc51cb853fadfbfdaeddb6c04bff95242e21cc"
      },
      "urls": {
        "pageUrl": "https://www.makehumancommunity.org/node/2816",
        "mhcloUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/2512/1546320859/elvs_hazel_hair.mhclo",
        "objUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/2512/1763696697/elvs_hazel_hair.obj",
        "mhmatUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/2512/252315620/elvs_hazel_hair.mhmat",
        "diffuseUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/2512/1798154536/elvs_hazel_hair_diffuse.png",
        "thumbUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/2512/1844367815/elvs_hazel_hair.thumb",
        "renderUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/2512/1836658370/opillhazel.png"
      }
    }
  ],
  "project_accessories": [],
  "morphology_studio": {
    "gender": "male",
    "height_m": 2.16,
    "head_scale": 0.87,
    "neck_length": 1.45,
    "neck_thickness": 1.02,
    "shoulder_width": 1.47,
    "chest_volume": 1.01,
    "bust_volume": 0,
    "waist_width": 0.54,
    "hip_width": 0.72,
    "glute_volume": 1.38,
    "arm_length": 1.72,
    "arm_thickness": 1.21,
    "leg_length": 1.42,
    "leg_thickness": 1.03,
    "hand_scale": 1.32,
    "foot_scale": 1.3,
    "muscle_definition": 2.2,
    "body_fat": 0,
    "posture_slouch": 1.05,
    "face_width": 1.99,
    "jaw_width": 1.08,
    "jaw_sharpness": 1.8,
    "chin_length": 1.39,
    "cheekbone_prominence": 1.12,
    "cheek_hollow": 0,
    "brow_ridge": 2,
    "eye_size": 2.19,
    "eye_spacing": 1,
    "eye_tilt": -0.42,
    "eye_shape_preset": "custom",
    "eye_opening": 1,
    "eye_upper_lid": 1,
    "eye_lower_lid": 0,
    "eye_outer_corner": 1,
    "eye_inner_corner": 1,
    "eye_epicanthus": 0,
    "eye_fold_height": 0,
    "eye_fold_shape": 0,
    "eye_depth": 1,
    "eye_bags": 1,
    "eye_vertical_pos": -0.7,
    "nose_length": 1.41,
    "nose_width": 2.19,
    "nose_bridge": 1.8,
    "mouth_width": 2.19,
    "lip_fullness": 0.15,
    "ear_size": 2.39,
    "ear_pointiness": 2.18,
    "snout_projection": 0.34,
    "underbite_jaw": 1.4,
    "torso_hunch": 0.44,
    "beast_legs": 1.36,
    "claw_length": 1.5,
    "cartoon_taper": 0.2,
    "skin_hex": "#080807",
    "hair_hex": "#161414",
    "hair_accent_hex": "#3F3939",
    "hair_highlight_pattern": "mechas",
    "hair_highlight_intensity": 0.75,
    "hair_style": "bald",
    "hair_volume": 1.5,
    "eye_left_hex": "#ffff00",
    "eye_right_hex": "#ffff00",
    "eye_left_pack": "system_eye_materials01",
    "eye_left_texture": "grey_steel_eye.png",
    "eye_right_pack": "system_eye_materials01",
    "eye_right_texture": "grey_steel_eye.png",
    "eye_iris_disc_pct": 52,
    "underwear_hex": "#191718",
    "underwear_style": "none",
    "facial_scar": 1,
    "facial_hair": 1,
    "eyeliner_intensity": 1,
    "noir_ink_crevice": 1
  },
  "morphology_mpfb2_map": [
    {
      "studio_key": "gender",
      "studio_value": "male",
      "status": "mpfb_macro",
      "mpfb_parameter": "macrodetails/Gender (0=female, 1=male)",
      "mpfb_value": "1.00"
    },
    {
      "studio_key": "height_m",
      "studio_value": 2.16,
      "status": "mpfb_macro",
      "mpfb_parameter": "macrodetails-height/Height",
      "mpfb_value": "1.000 (216 cm)"
    },
    {
      "studio_key": "muscle_definition",
      "studio_value": 2.2,
      "status": "mpfb_macro",
      "mpfb_parameter": "macrodetails-universal/Muscle",
      "mpfb_value": "1.000"
    },
    {
      "studio_key": "body_fat",
      "studio_value": 0,
      "status": "mpfb_macro",
      "mpfb_parameter": "macrodetails-universal/Weight",
      "mpfb_value": "0.200"
    },
    {
      "studio_key": "bust_volume",
      "studio_value": 0,
      "status": "mpfb_macro",
      "mpfb_parameter": "breast/BreastSize (somente feminino)",
      "mpfb_value": "0.000"
    },
    {
      "studio_key": "leg_length",
      "studio_value": 1.42,
      "status": "mpfb_macro",
      "mpfb_parameter": "macrodetails-proportions/BodyProportions + legs/legs-scale-vert",
      "mpfb_value": "0.962 (delta 1.00)"
    },
    {
      "studio_key": "shoulder_width",
      "studio_value": 1.47,
      "status": "mpfb_target",
      "mpfb_parameter": "shoulders/shoulders-dist-decr|incr",
      "mpfb_value": "1.000"
    },
    {
      "studio_key": "chest_volume",
      "studio_value": 1.01,
      "status": "mpfb_target",
      "mpfb_parameter": "torso/torso-scale-horiz + torso/torso-scale-depth",
      "mpfb_value": "0.022"
    },
    {
      "studio_key": "waist_width",
      "studio_value": 0.54,
      "status": "mpfb_target",
      "mpfb_parameter": "stomach/stomach-waist-decr|incr",
      "mpfb_value": "-1.000"
    },
    {
      "studio_key": "hip_width",
      "studio_value": 0.72,
      "status": "mpfb_target",
      "mpfb_parameter": "hip/hip-scale-horiz-decr|incr",
      "mpfb_value": "-1.000"
    },
    {
      "studio_key": "glute_volume",
      "studio_value": 1.38,
      "status": "mpfb_target",
      "mpfb_parameter": "buttocks/buttocks-volume-decr|incr",
      "mpfb_value": "0.844"
    },
    {
      "studio_key": "arm_length",
      "studio_value": 1.72,
      "status": "mpfb_target",
      "mpfb_parameter": "armslegs/upperarm-length + lowerarm-length",
      "mpfb_value": "1.000"
    },
    {
      "studio_key": "arm_thickness",
      "studio_value": 1.21,
      "status": "mpfb_target",
      "mpfb_parameter": "armslegs/upperarm-scale-depth + lowerarm-scale-depth",
      "mpfb_value": "0.467"
    },
    {
      "studio_key": "leg_thickness",
      "studio_value": 1.03,
      "status": "mpfb_target",
      "mpfb_parameter": "armslegs/upperleg-scale-depth + lowerleg-scale-depth",
      "mpfb_value": "0.067"
    },
    {
      "studio_key": "hand_scale",
      "studio_value": 1.32,
      "status": "mpfb_target",
      "mpfb_parameter": "armslegs/l-hand-scale + r-hand-scale",
      "mpfb_value": "0.582"
    },
    {
      "studio_key": "foot_scale",
      "studio_value": 1.3,
      "status": "mpfb_target",
      "mpfb_parameter": "armslegs/l-foot-scale + r-foot-scale",
      "mpfb_value": "0.600"
    },
    {
      "studio_key": "neck_length",
      "studio_value": 1.45,
      "status": "mpfb_target",
      "mpfb_parameter": "neck/neck-scale-vert-decr|incr",
      "mpfb_value": "1.000"
    },
    {
      "studio_key": "neck_thickness",
      "studio_value": 1.02,
      "status": "mpfb_target",
      "mpfb_parameter": "neck/neck-scale-horiz + neck-scale-depth",
      "mpfb_value": "0.050"
    },
    {
      "studio_key": "head_scale",
      "studio_value": 0.87,
      "status": "mpfb_target",
      "mpfb_parameter": "head/head-scale-decr|incr",
      "mpfb_value": "-0.591"
    },
    {
      "studio_key": "face_width",
      "studio_value": 1.99,
      "status": "mpfb_target",
      "mpfb_parameter": "head/head-scale-horiz-decr|incr",
      "mpfb_value": "1.000"
    },
    {
      "studio_key": "jaw_width",
      "studio_value": 1.08,
      "status": "mpfb_target",
      "mpfb_parameter": "chin/chin-jaw-width-decr|incr",
      "mpfb_value": "0.178"
    },
    {
      "studio_key": "jaw_sharpness",
      "studio_value": 1.8,
      "status": "mpfb_target",
      "mpfb_parameter": "head/head-angular-in|out",
      "mpfb_value": "2.600"
    },
    {
      "studio_key": "chin_length",
      "studio_value": 1.39,
      "status": "mpfb_target",
      "mpfb_parameter": "chin/chin-height-decr|incr",
      "mpfb_value": "0.867"
    },
    {
      "studio_key": "cheekbone_prominence",
      "studio_value": 1.12,
      "status": "mpfb_target",
      "mpfb_parameter": "cheek/l-cheek-bones-decr|incr + r-cheek-bones",
      "mpfb_value": "1.206"
    },
    {
      "studio_key": "cheek_hollow",
      "studio_value": 0,
      "status": "mpfb_target",
      "mpfb_parameter": "cheek/l-cheek-inner-decr + r-cheek-inner-decr",
      "mpfb_value": "0.000"
    },
    {
      "studio_key": "brow_ridge",
      "studio_value": 2,
      "status": "mpfb_target",
      "mpfb_parameter": "forehead/forehead-trans-forward",
      "mpfb_value": "2.400"
    },
    {
      "studio_key": "eye_size",
      "studio_value": 2.19,
      "status": "mpfb_target",
      "mpfb_parameter": "eyes/l-eye-scale + r-eye-scale",
      "mpfb_value": "1.000"
    },
    {
      "studio_key": "eye_spacing",
      "studio_value": 1,
      "status": "mpfb_target",
      "mpfb_parameter": "eyes/l-eye-trans-in|out + r-eye-trans-in|out",
      "mpfb_value": "0.000"
    },
    {
      "studio_key": "eye_tilt",
      "studio_value": -0.42,
      "status": "mpfb_target",
      "mpfb_parameter": "eyes/l-eye-corner1-up|down + r-eye-corner1-up|down",
      "mpfb_value": "-0.420"
    },
    {
      "studio_key": "eye_opening",
      "studio_value": 1,
      "status": "mpfb_target",
      "mpfb_parameter": "eyes/l-eye-height1-decr|incr + r-eye-height1-decr|incr",
      "mpfb_value": "1.000"
    },
    {
      "studio_key": "eye_upper_lid",
      "studio_value": 1,
      "status": "mpfb_target",
      "mpfb_parameter": "eyes/l-eye-height2-decr|incr + r-eye-height2-decr|incr",
      "mpfb_value": "1.000"
    },
    {
      "studio_key": "eye_lower_lid",
      "studio_value": 0,
      "status": "mpfb_target",
      "mpfb_parameter": "eyes/l-eye-height3-decr|incr + r-eye-height3-decr|incr",
      "mpfb_value": "0.000"
    },
    {
      "studio_key": "eye_outer_corner",
      "studio_value": 1,
      "status": "mpfb_target",
      "mpfb_parameter": "eyes/l-eye-corner1-down|up + r-eye-corner1-down|up",
      "mpfb_value": "1.000"
    },
    {
      "studio_key": "eye_inner_corner",
      "studio_value": 1,
      "status": "mpfb_target",
      "mpfb_parameter": "eyes/l-eye-corner2-down|up + r-eye-corner2-down|up",
      "mpfb_value": "1.000"
    },
    {
      "studio_key": "eye_epicanthus",
      "studio_value": 0,
      "status": "mpfb_target",
      "mpfb_parameter": "eyes/l-eye-epicanthus-out|in + r-eye-epicanthus-out|in",
      "mpfb_value": "0.000"
    },
    {
      "studio_key": "eye_fold_height",
      "studio_value": 0,
      "status": "mpfb_target",
      "mpfb_parameter": "eyes/l-eye-eyefold-down|up + r-eye-eyefold-down|up",
      "mpfb_value": "0.000"
    },
    {
      "studio_key": "eye_fold_shape",
      "studio_value": 0,
      "status": "mpfb_target",
      "mpfb_parameter": "eyes/l-eye-eyefold-concave|convex + r-eye-eyefold-concave|convex",
      "mpfb_value": "0.000"
    },
    {
      "studio_key": "eye_depth",
      "studio_value": 1,
      "status": "mpfb_target",
      "mpfb_parameter": "eyes/l-eye-push1-in|out + r-eye-push1-in|out",
      "mpfb_value": "1.000"
    },
    {
      "studio_key": "eye_bags",
      "studio_value": 1,
      "status": "mpfb_target",
      "mpfb_parameter": "eyes/l-eye-bag-incr + eye-bag-out (L/R)",
      "mpfb_value": "1.000"
    },
    {
      "studio_key": "eye_vertical_pos",
      "studio_value": -0.7,
      "status": "mpfb_target",
      "mpfb_parameter": "eyes/l-eye-trans-down|up + r-eye-trans-down|up",
      "mpfb_value": "-0.700"
    },
    {
      "studio_key": "nose_length",
      "studio_value": 1.41,
      "status": "mpfb_target",
      "mpfb_parameter": "nose/nose-scale-vert-decr|incr",
      "mpfb_value": "0.854"
    },
    {
      "studio_key": "nose_width",
      "studio_value": 2.19,
      "status": "mpfb_target",
      "mpfb_parameter": "nose/nose-scale-horiz-decr|incr",
      "mpfb_value": "1.000"
    },
    {
      "studio_key": "nose_bridge",
      "studio_value": 1.8,
      "status": "mpfb_target",
      "mpfb_parameter": "nose/nose-hump-decr|incr",
      "mpfb_value": "2.600"
    },
    {
      "studio_key": "mouth_width",
      "studio_value": 2.19,
      "status": "mpfb_target",
      "mpfb_parameter": "mouth/mouth-scale-horiz-decr|incr",
      "mpfb_value": "1.000"
    },
    {
      "studio_key": "lip_fullness",
      "studio_value": 0.15,
      "status": "mpfb_target",
      "mpfb_parameter": "mouth/mouth-upperlip-volume + mouth-lowerlip-volume",
      "mpfb_value": "-1.000"
    },
    {
      "studio_key": "ear_size",
      "studio_value": 2.39,
      "status": "mpfb_target",
      "mpfb_parameter": "ears/l-ear-scale + r-ear-scale",
      "mpfb_value": "1.000"
    },
    {
      "studio_key": "ear_pointiness",
      "studio_value": 2.18,
      "status": "mpfb_target",
      "mpfb_parameter": "ears/l-ear-shape-pointed + r-ear-shape-pointed",
      "mpfb_value": "1.000"
    },
    {
      "studio_key": "posture_slouch",
      "studio_value": 1.05,
      "status": "studio_only",
      "mpfb_parameter": "— (sem target MPFB2)",
      "mpfb_value": "N/A"
    },
    {
      "studio_key": "noir_ink_crevice",
      "studio_value": 1,
      "status": "studio_only",
      "mpfb_parameter": "— (sem target MPFB2)",
      "mpfb_value": "N/A"
    },
    {
      "studio_key": "facial_hair",
      "studio_value": 1,
      "status": "studio_only",
      "mpfb_parameter": "— (usar asset .mhclo hm09 ou textura de pele)",
      "mpfb_value": "N/A"
    },
    {
      "studio_key": "eyeliner_intensity",
      "studio_value": 1,
      "status": "studio_only",
      "mpfb_parameter": "— (overlay de textura facial)",
      "mpfb_value": "N/A"
    },
    {
      "studio_key": "facial_scar",
      "studio_value": 1,
      "status": "studio_only",
      "mpfb_parameter": "— (decal/textura de pele customizada)",
      "mpfb_value": "N/A"
    },
    {
      "studio_key": "underwear_style",
      "studio_value": "none",
      "status": "studio_only",
      "mpfb_parameter": "— (somente preview do estúdio)",
      "mpfb_value": "N/A"
    },
    {
      "studio_key": "hair_style",
      "studio_value": "bald",
      "status": "studio_only",
      "mpfb_parameter": "— (somente preview quando sem .mhclo de cabelo)",
      "mpfb_value": "N/A"
    }
  ],
  "facial_expressions": {
    "blink": 0,
    "jaw_open": 0,
    "smile": 0,
    "frown_anger": 0.2,
    "brow_tension": 0.35,
    "surprise": 0,
    "sneer": 0
  },
  "godot_noir_shader": {
    "preset_id": "noir_wolf_among_us",
    "preset_name": "2D Noir HQ (The Wolf Among Us)",
    "renderer": "gl_compatibility",
    "shader_path": "res://shaders/uuh_noir_toon.gdshader",
    "outline_shader_path": "res://shaders/uuh_noir_outline.gdshader",
    "uniforms": {
      "bands": 3,
      "shadow_threshold": 0.44,
      "shadow_smoothness": 0.06,
      "shadow_color_hex": "#2A3A54",
      "rim_color_hex": "#93C5FD",
      "rim_intensity": 0.36,
      "rim_power": 3.2,
      "hatch_density": 20,
      "hatch_strength": 0.32,
      "hatch_fade_start": 2.5,
      "hatch_fade_end": 9.5,
      "outline_thickness": 0.011,
      "outline_color_hex": "#121318",
      "specular_strength": 0.25,
      "preserve_dark_blacks": 1,
      "black_luma_ceiling": 0.085
    },
    "studio_uniforms": {
      "bands": 3,
      "outlineThickness": 0.011,
      "outlineColor": "#121318",
      "shadowTint": "#2A3A54",
      "rimIntensity": 0.36,
      "rimColor": "#93C5FD",
      "hatchDensity": 20,
      "hatchStrength": 0.32,
      "halftoneScale": 0,
      "quantizeSteps": 0,
      "specularStrength": 0.25
    }
  },
  "studio_extras": {
    "selected_kit_index": 0,
    "kit_garment_colors": {},
    "lighting_mood": "studio",
    "viewport_brightness": 1.12,
    "sculpt_deltas": {}
  },
  "scene_light": {
    "azimuthDeg": -92,
    "elevationDeg": 32,
    "intensity": 0.55,
    "color": "#ffbb00",
    "ambientIntensity": 0.8,
    "showLampGizmo": true
  },
  "animations": {
    "active_clip": "Idle_Breathing",
    "active_makehuman_bvh": null,
    "export_clips": [
      "Idle_Breathing",
      "Walk_Cycle",
      "Run_Cycle",
      "Sprint_Panic_Flee",
      "Crouch_Idle",
      "Crouch_Walk",
      "Jump_Action",
      "Combat_Roll",
      "Climb_Ladder",
      "Climb_Wall_Ledge",
      "Swim_Surface_Freestyle",
      "Dive_Underwater_Swim",
      "Combat_Ready",
      "Melee_Punch_Combo",
      "Pistol_Aim_Shoot",
      "Rifle_Aim_Shoot",
      "Blade_Slash_Combo",
      "Drive_Car_Steer",
      "Photo_Camera_Shoot",
      "Smartphone_Inspect",
      "Flashlight_Search"
    ]
  }
}
```

## 10. Shader Noir 2D-in-3D para Godot 4.8 (`gl_compatibility`)

> Preset ativo no estúdio: **2D Noir HQ (The Wolf Among Us)** (`noir_wolf_among_us`) · Compatível com **Godot 4.8 (`gl_compatibility`)**, com bandas quantizadas posterizadas, rim light colorido, hachura opcional com fade de distância, guards de textura ausente e preservação estrita de pretos/pupilas (`preserve_dark_blacks = 1.0`).

### Uniforms Atuais do Preset

| Uniform | Valor Atual | Papel no Pipeline |
| :--- | :--- | :--- |
| `bands` | `3` | Quantidade de bandas posterizadas de luz/sombra |
| `shadow_threshold` | `0.44` | Limiar de corte entre luz e sombra |
| `shadow_smoothness` | `0.06` | Suavidade da transição da borda de sombra |
| `shadow_color` | `#2A3A54` | Tint frio/noir da área sombreada |
| `rim_color` / `rim_intensity` | `#93C5FD` · `0.36` | Recorte de silhueta Fresnel colorido |
| `hatch_strength` / `hatch_density` | `0.32` · `20` | Hachura de nanquim na sombra (com fade `2.5m..9.5m`) |
| `outline_thickness` / `outline_color` | `0.011` · `#121318` | Contorno inverted-hull no `next_pass` |
| `preserve_dark_blacks` / `black_luma_ceiling` | `1` · `0.085` | Impede que pupilas (#040406) e pretos profundos lavem ou acinzentem |

### Código-Fonte Completo — `res://shaders/uuh_noir_toon.gdshader`

```gdshader
shader_type spatial;
// Godot 4.8 — Compatível com renderer gl_compatibility (OpenGL 3.3 / WebGL2)
// Estilo: Noir 2D-in-3D (The Wolf Among Us / UUH) com preservação de pretos e pupilas
render_mode blend_mix, depth_draw_opaque, cull_back, diffuse_toon, specular_toon;

// --- Texturas opcionais (com guards para ausência de mapa) ---
uniform bool use_albedo_tex = true;
uniform sampler2D albedo_tex : source_color, filter_linear_mipmap, hint_default_white;
uniform vec4 albedo_tint : source_color = vec4(1.0, 1.0, 1.0, 1.0);

uniform bool use_roughness_tex = false;
uniform sampler2D roughness_tex : filter_linear_mipmap, hint_default_white;
uniform float roughness_value : hint_range(0.05, 1.0) = 0.82;

uniform bool use_normal_tex = false;
uniform sampler2D normal_tex : hint_normal, filter_linear_mipmap;
uniform float normal_scale : hint_range(0.0, 2.0) = 0.75;

// --- Quantização Noir (posterize) & Sombra ---
uniform float bands : hint_range(2.0, 5.0, 1.0) = 3.0;
uniform float shadow_threshold : hint_range(0.05, 0.95) = 0.440;
uniform float shadow_smoothness : hint_range(0.005, 0.25) = 0.060;
uniform vec3 shadow_color : source_color = vec3(0.165, 0.227, 0.329);
uniform float shadow_mix_strength : hint_range(0.0, 1.0) = 0.72;

// --- Rim Light Colorido ---
uniform vec3 rim_color : source_color = vec3(0.576, 0.773, 0.992);
uniform float rim_intensity : hint_range(0.0, 1.5) = 0.360;
uniform float rim_power : hint_range(1.2, 6.0) = 3.20;

// --- Hachura / Linhas de Nanquim (com atenuação por distância) ---
uniform float hatch_strength : hint_range(0.0, 1.0) = 0.320;
uniform float hatch_density : hint_range(4.0, 48.0) = 20.00;
uniform float hatch_fade_start : hint_range(0.5, 15.0) = 2.50;
uniform float hatch_fade_end : hint_range(2.0, 30.0) = 9.50;
uniform vec3 ink_color : source_color = vec3(0.024, 0.027, 0.039);

// --- Especular & Preservação Estrita de Pretos (Pupilas / Traços Escuros) ---
uniform float specular_strength : hint_range(0.0, 1.5) = 0.250;
uniform float preserve_dark_blacks : hint_range(0.0, 1.0) = 1.00;
uniform float black_luma_ceiling : hint_range(0.02, 0.20) = 0.085;

varying float v_cam_dist;
varying float v_dark_mask;

void vertex() {
    vec4 mv = MODELVIEW_MATRIX * vec4(VERTEX, 1.0);
    v_cam_dist = length(mv.xyz);
}

void fragment() {
    vec3 base_rgb = albedo_tint.rgb;
    float base_alpha = albedo_tint.a;
    if (use_albedo_tex) {
        vec4 tex = texture(albedo_tex, UV);
        base_rgb *= tex.rgb;
        base_alpha *= tex.a;
    }

    // Detecta pixels muito escuros (pupilas #040406, delineado, preto absoluto)
    // para que rim light / shadow tint nunca "lavem" ou acinzentem o preto.
    float luma = dot(base_rgb, vec3(0.2126, 0.7152, 0.0722));
    v_dark_mask = 1.0 - smoothstep(black_luma_ceiling * 0.35, black_luma_ceiling, luma);

    ALBEDO = base_rgb;
    ALPHA = base_alpha;
    METALLIC = 0.0;
    ROUGHNESS = use_roughness_tex
        ? clamp(texture(roughness_tex, UV).g * roughness_value, 0.05, 1.0)
        : roughness_value;

    if (use_normal_tex) {
        NORMAL_MAP = texture(normal_tex, UV).rgb;
        NORMAL_MAP_DEPTH = normal_scale;
    }
}

void light() {
    float ndotl_raw = dot(NORMAL, LIGHT) * 0.5 + 0.5;
    float lit_signal = clamp(ndotl_raw * ATTENUATION, 0.0, 1.0);

    // Transição principal de sombra + bandas posterizadas quantizadas
    float primary_band = smoothstep(
        shadow_threshold - shadow_smoothness,
        shadow_threshold + shadow_smoothness,
        lit_signal
    );
    float posterized = floor(lit_signal * bands) / max(1.0, bands - 1.0);
    float band_factor = clamp(mix(primary_band, posterized, 0.55), 0.0, 1.0);

    // Sombra colorida preservando pretos profundos (não lava pupilas nem roupas pretas)
    float dark_guard = 1.0 - (v_dark_mask * preserve_dark_blacks);
    vec3 tinted_shadow = mix(ALBEDO * 0.38, ALBEDO * shadow_color * 1.45, shadow_mix_strength * dark_guard);
    vec3 lit_albedo = ALBEDO * LIGHT_COLOR;
    vec3 cel_col = mix(tinted_shadow, lit_albedo, band_factor);

    // Hachura / linhas de nanquim apenas na sombra e atenuadas pela distância da câmera
    if (hatch_strength > 0.001) {
        float dist_fade = 1.0 - smoothstep(hatch_fade_start, max(hatch_fade_start + 0.1, hatch_fade_end), v_cam_dist);
        float diag_a = sin((SCREEN_UV.x + SCREEN_UV.y) * hatch_density * 28.0);
        float diag_b = sin((SCREEN_UV.x - SCREEN_UV.y) * hatch_density * 28.0);
        float mid_shadow = 1.0 - smoothstep(shadow_threshold * 0.45, shadow_threshold + 0.08, lit_signal);
        float deep_shadow = 1.0 - smoothstep(0.05, shadow_threshold * 0.65, lit_signal);
        float hatch_lines =
            smoothstep(0.45, 0.78, diag_a) * mid_shadow * 0.65 +
            smoothstep(0.55, 0.85, diag_b) * deep_shadow * 0.85;
        float ink_factor = clamp(hatch_lines * hatch_strength * dist_fade, 0.0, 0.85);
        cel_col = mix(cel_col, ink_color, ink_factor);
    }

    // Rim light colorido na silhueta (suprimido em pixels de pupila/preto puro)
    float fresnel = pow(1.0 - max(0.0, dot(NORMAL, VIEW)), rim_power);
    float rim_cut = smoothstep(0.40, 0.62, fresnel) * smoothstep(0.15, 0.75, lit_signal + 0.25);
    vec3 rim_contrib = rim_color * rim_cut * rim_intensity * 0.50 * dark_guard;

    // Especular toon discreto (preserva brilho nítido no olho sem acinzentar a pupila)
    vec3 H = normalize(LIGHT + VIEW);
    float spec = pow(max(0.0, dot(NORMAL, H)), mix(48.0, 12.0, ROUGHNESS));
    float spec_cut = smoothstep(0.65, 0.76, spec) * specular_strength * ATTENUATION;

    DIFFUSE_LIGHT += cel_col + rim_contrib;
    SPECULAR_LIGHT += LIGHT_COLOR * spec_cut * 0.35;
}
```

### Contorno (`next_pass`) — `res://shaders/uuh_noir_outline.gdshader`

```gdshader
shader_type spatial;
// Godot 4.8 gl_compatibility — Pass de Contorno Noir (anexar como next_pass)
render_mode unshaded, cull_front, depth_draw_opaque;

uniform float outline_thickness : hint_range(0.0, 0.035) = 0.0110;
uniform vec3 outline_color : source_color = vec3(0.071, 0.075, 0.094);
uniform float distance_compensation : hint_range(0.0, 1.0) = 0.25;

void vertex() {
    float cam_dist = length((MODELVIEW_MATRIX * vec4(VERTEX, 1.0)).xyz);
    float scale_factor = mix(1.0, clamp(cam_dist * 0.45, 0.5, 2.2), distance_compensation);
    VERTEX += NORMAL * outline_thickness * scale_factor;
}

void fragment() {
    ALBEDO = outline_color;
}
```

### Exemplo de Instanciação no Godot 4.8 (Material + Parâmetros)

```gdscript
# Exemplo Godot 4.8 (GDScript) — Aplicar uuh_noir_toon.gdshader + contorno em dimitri_werewolf
extends Node3D

@export var toon_shader: Shader = preload("res://shaders/uuh_noir_toon.gdshader")
@export var outline_shader: Shader = preload("res://shaders/uuh_noir_outline.gdshader")

func apply_noir_material(mesh_instance: MeshInstance3D, surface_idx: int, diffuse_tex: Texture2D, tint_rgb: Color, is_eye := false) -> void:
    var mat := ShaderMaterial.new()
    mat.shader = toon_shader

    # Textura difusa opcional (com guard seguro quando null)
    mat.set_shader_parameter("use_albedo_tex", diffuse_tex != null)
    if diffuse_tex != null:
        mat.set_shader_parameter("albedo_tex", diffuse_tex)
    mat.set_shader_parameter("albedo_tint", tint_rgb)

    # Preset Noir atual exportado pelo Goblin Model Studio
    mat.set_shader_parameter("bands", 3.0)
    mat.set_shader_parameter("shadow_threshold", 0.440)
    mat.set_shader_parameter("shadow_smoothness", 0.060)
    mat.set_shader_parameter("shadow_color", Color(0.165, 0.227, 0.329, 1.0))
    mat.set_shader_parameter("rim_color", Color(0.576, 0.773, 0.992, 1.0))
    mat.set_shader_parameter("rim_intensity", 0.360)
    mat.set_shader_parameter("hatch_density", 20.00)
    mat.set_shader_parameter("hatch_strength", 0.0 if is_eye else 0.320)
    mat.set_shader_parameter("specular_strength", 0.75 if is_eye else 0.250)
    mat.set_shader_parameter("preserve_dark_blacks", 1.00)
    mat.set_shader_parameter("black_luma_ceiling", 0.085)

    # Contorno invertido (next_pass) — desativado nos olhos para não borrar a esclera
    if not is_eye and 0.0110 > 0.0:
        var outline_mat := ShaderMaterial.new()
        outline_mat.shader = outline_shader
        outline_mat.set_shader_parameter("outline_thickness", 0.0110)
        outline_mat.set_shader_parameter("outline_color", Color(0.071, 0.075, 0.094, 1.0))
        mat.next_pass = outline_mat

    mesh_instance.set_surface_override_material(surface_idx, mat)
```
