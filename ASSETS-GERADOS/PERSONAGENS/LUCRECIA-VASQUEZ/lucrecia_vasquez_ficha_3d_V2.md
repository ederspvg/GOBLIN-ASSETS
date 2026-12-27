# Ficha Técnica Verificável — LUCRÉCIA-V2

> Documento técnico portável e verificável gerado pelo **Goblin Model Studio** para replicação determinística no pipeline **Blender 5.3 + MPFB2 + Godot 4.8 (`gl_compatibility`)**.

> **Validação de Target/Encaixe 3D:** 6/6 peça(s) com **Encaixe OK** no preview baricêntrico `.mhclo` · Estatística de basemesh (informativa): `0× hm09`, `6× hm08` · Malhas-fonte suspeitas: `1`.

## 1. Identidade, Gênero & Base 3D

| Campo | Valor |
| :--- | :--- |
| **Nome do Personagem / Projeto** | LUCRÉCIA-V2 |
| **Código do Projeto** | `proj_1797618369902` |
| **Gênero do Modelo** | **Mulher** (`female`) · MPFB2 `Gender = 0.00` |
| **Altura Total** | 1.77 m (177 cm) |
| **Família Anatômica** | Cartoon Estilizado (Sea of Thieves) (`cartoon_stylized`) |
| **Estilo de Arte** | `noir_comic` |
| **Pipeline Alvo** | Blender 5.3 + MPFB2 (`hm09`) + godot_4_8 (`gl_compatibility`) |
| **Malha Base 3D** | MakeHuman / MPFB2 Base Oficial (CC0 · 19.158 vértices · 53 ossos) — https://github.com/makehumancommunity/makehuman |
| **Cor da Pele** | `#E8C2A6` |
| **Roupa Base (Somente Preview)** | Sem Roupa Base (Pele Pura) (`none`) · Cor `#CCCCCC` — _sem malha externa_ |
| **Exportado em (UTC)** | `2026-12-27T01:12:52.317Z` |

## 2. Olhos — Packs MPFB2 Reais & Heterocromia Calibrada por Disco

- **Heterocromia (1 olho de cada cor/textura):** Não (mesmo material em ambos os olhos)
- **Calibração do Disco da Íris:** **`52%`** do diâmetro visível do globo ocular → **`245 px`** em textura `1024×1024` (referência validada: `52%` = `245 px` com esclera visível nos cantos e pupila preto puro `#040406`).
- **URL Oficial dos Asset Packs MPFB2:** https://www.makehumancommunity.org/content/asset_packs.html

| Olho | Malha | Pack MPFB2 | Textura / `.mhmat` | Cor Alvo (Hex) | Disco Íris (%) | Diâmetro em 1024² |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Olho Esquerdo** | `eye_l` | `system_eye_materials01` | `grey_steel_eye.png` / `grey_steel_eye.mhmat` | `#FF00F7` | `52%` | `245 px` |
| **Olho Direito** | `eye_r` | `system_eye_materials01` | `grey_steel_eye.png` / `grey_steel_eye.mhmat` | `#FF00F7` | `52%` | `245 px` |

### 2.1 Formato dos Olhos (Targets Oficiais MakeHuman CC0 — `eyes/*.target`)

- **Preset de Formato dos Olhos:** **Padrão MakeHuman** (`default`)
- _Usando formato padrão neutro do MakeHuman (todos os deltas `eyes/*.target` em `0.000`)._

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
- **Cor Alvo Escolhida:** `#4A154B` (Tint Multiplicativo)
- **Média do Difuso Original:** `#97675A` · RGB `[0.593, 0.402, 0.352]` (fonte: `png_pixels`)
- **Multiplicador RGB (Tint p/ Blender/Godot):** `[0.489, 0.205, 0.835]` → `Color(0.489, 0.205, 0.835, 1.0)`
- **Página Oficial (NID):** https://www.makehumancommunity.org/node/2816
- **URL `.mhclo`:** http://files.makehumancommunity.org/sites/default/files/clothes/2512/1546320859/elvs_hazel_hair.mhclo · SHA-256: `c15deca1de28d611c4df52f207a760da525377975f360d6d5aa47f003b2462af`
- **URL `.obj`:** http://files.makehumancommunity.org/sites/default/files/clothes/2512/1763696697/elvs_hazel_hair.obj · SHA-256: `1b93d28a7e901638bf83eb765ac61993495ab42669cae37c09ae3c8ffe8eff12`
- **URL `.mhmat`:** http://files.makehumancommunity.org/sites/default/files/clothes/2512/252315620/elvs_hazel_hair.mhmat · SHA-256: `061b9436db7fd256f676f5de25590876f09719fd53dfa3156ff054a28fd26aca`
- **URL Difuso:** http://files.makehumancommunity.org/sites/default/files/clothes/2512/1798154536/elvs_hazel_hair_diffuse.png · SHA-256: `ce59988a3f6590ae04badffd45bc51cb853fadfbfdaeddb6c04bff95242e21cc`

## 4. Roupas, Calçados & Acessórios MakeHuman (Target 3D, Estatísticas `.obj`, SHA-256 & Tint RGB)

### Tabela Resumo de Todos os Assets MakeHuman Equipados

| Slot | Nome | NID | Basemesh (info) | Status Target (Preview 3D) | Malha-Fonte (`.obj`) | Autor | Licença | Tris | Cor Alvo | Tint Multiplicativo RGB |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | ---: | :--- | :--- |
| Sobrancelhas | Mind Eyebrows 02 (arqueada / fina clássica — 3D) | `1965` | `hm08` | **Encaixe OK ✓** | ⚠ malha suspeita — testar no preview | Mindfront | CC0 | `17622` | `#C026D3` | `[1.073, 0.212, 1.179]` |
| Calça / Saia | Jogging_Pants_2 | `3116` | `hm08` | **Encaixe OK ✓** | regular | joachip | CC0 | `3448` | `#1A1A1A` | `[0.188, 0.176, 0.157]` |
| Calçado / Botas | Male boots | `2548` | `hm08` | **Encaixe OK ✓** | regular | culturalibre | CC0 | `30768` | `#4B0082` | `[1.24, 0, 4]` |
| Casaco / Jaqueta | Bolero Jacket | `1658` | `hm08` | **Encaixe OK ✓** | regular | MargaretToigo | CC0 | `10328` | `#1C1E22` | `[0.764, 0.896, 1.111]` |
| Cabelo / Penteado | Elvs Hazel Hair | `2816` | `hm08` | **Encaixe OK ✓** | regular | Elvaerwyn | CC-BY | `4181` | `#4A154B` | `[0.489, 0.205, 0.835]` |
| Blusa / Camisa | Top 01 | `202` | `hm08` | **Encaixe OK ✓** | regular | frankyaye | CC0 | `4506` | `#E8A2B8` | `[1.018, 0.723, 0.801]` |

### Manifesto Completo de Target 3D, Estatísticas `.obj`, URLs, SHA-256 & Tint por Peça

#### Sobrancelhas — Mind Eyebrows 02 (arqueada / fina clássica — 3D) (`NID: 1965`)
- **Status do Target / Encaixe no Preview 3D:** **Encaixe OK ✓**
  - **Métricas Pós-Fit (metros):** BBox `0.11×0.01×0.03 m` · aresta med `0.17 cm` · máx `0.72 cm` · `>2×med: 6.62%` · penetração corpo `0%` · tris degenerados `0.02%`
- **Basemesh (selo informativo `.mhclo`):** `hm08`
- **Autor:** Mindfront · **Licença:** CC0 · **z_depth:** `31`
- **Qualidade da Malha-Fonte (`.obj`):** **⚠ malha suspeita — testar no preview** — Arestas gigantes no .obj (máx 0.049 · 61.1× mediana) · 41.8% das arestas > 2× a mediana (malha irregular)
- **Estatísticas da Malha-Fonte (`.obj`):** `12243` vértices · `8811` faces · `17622` triângulos
  - **BBox (X/Y/Z em unidades `.obj`):** X:[-0.53, 0.52] (Δ1.05) · Y:[7.37, 7.46] (Δ0.10) · Z:[1.30, 1.48] (Δ0.19)
  - **Comprimento de Arestas (`.obj`):** mediana `0.0008` · máxima `0.0493` (`61.09×` mediana) · **`41.85%` de arestas acima de 2× a mediana**
- **Cor Alvo Escolhida:** `#C026D3` (Tint Multiplicativo)
- **Média do Difuso Original:** `#B3B3B3` · RGB `[0.702, 0.702, 0.702]` (fonte: `mhmat_diffuse_color`)
- **Multiplicador RGB (Tint):** `[1.073, 0.212, 1.179]` → Godot: `Color(1.073, 0.212, 1.179, 1.0)`
- **Página NID:** https://www.makehumancommunity.org/node/1965
- **Arquivo `.mhclo`:** http://files.makehumancommunity.org/sites/default/files/clothes/1422/1896577005/mind_eyebrows_02.mhclo
  - **SHA-256 (`.mhclo`):** `fd26e434804215e5893d7799b7ad1600c9165fc31262e0ca24bcb5f9626ec3a8`
- **Arquivo `.obj`:** http://files.makehumancommunity.org/sites/default/files/clothes/1422/1650818692/mind_eyebrows_02.obj
  - **SHA-256 (`.obj`):** `5752bf45070676945706870c8430f5ed48a20959ec3508ef1bb51b21c91def0e`
- **Arquivo `.mhmat`:** http://files.makehumancommunity.org/sites/default/files/clothes/1422/13673558/mind_eyebrows_02.mhmat
  - **SHA-256 (`.mhmat`):** `2774b98df6d343d37dd7452eb0485f8d98ae88a13221547839a7a88251790e9d`
- **Textura Difusa:** — (material sem textura difusa externa)

#### Calça / Saia — Jogging_Pants_2 (`NID: 3116`)
- **Status do Target / Encaixe no Preview 3D:** **Encaixe OK ✓**
  - **Métricas Pós-Fit (metros):** BBox `0.45×1.01×0.22 m` · aresta med `2.27 cm` · máx `6.47 cm` · `>2×med: 6.9%` · penetração corpo `0%` · tris degenerados `0%`
- **Basemesh (selo informativo `.mhclo`):** `hm08`
- **Autor:** joachip · **Licença:** CC0 · **z_depth:** `25`
- **Qualidade da Malha-Fonte (`.obj`):** **regular**
- **Estatísticas da Malha-Fonte (`.obj`):** `1764` vértices · `1724` faces · `3448` triângulos
  - **BBox (X/Y/Z em unidades `.obj`):** X:[-0.66, 0.66] (Δ1.32) · Y:[-0.33, 0.17] (Δ0.50) · Z:[-0.13, 0.35] (Δ0.48)
  - **Comprimento de Arestas (`.obj`):** mediana `0.0201` · máxima `0.0557` (`2.77×` mediana) · **`2.49%` de arestas acima de 2× a mediana**
- **Cor Alvo Escolhida:** `#1A1A1A` (Tint Multiplicativo)
- **Material / Textura IA:** `metal` · Rugosidade `0.22` · Metálico `0.95` · PNG gerado: `textures/mh_assets/asset_3116_albedo.png`
- **Média do Difuso Original:** `#8A94A6` · RGB `[0.541, 0.58, 0.651]` (fonte: `fallback`)
- **Multiplicador RGB (Tint):** `[0.188, 0.176, 0.157]` → Godot: `Color(0.188, 0.176, 0.157, 1.0)`
- **Página NID:** https://www.makehumancommunity.org/node/3116
- **Arquivo `.mhclo`:** http://files.makehumancommunity.org/sites/default/files/clothes/7237/1152725483/Jogging_Pants_2.mhclo
  - **SHA-256 (`.mhclo`):** `74cf4a7f402f923d8481a0ebd322f3c3b709f6f741ad4b17b504bdbea57dd171`
- **Arquivo `.obj`:** http://files.makehumancommunity.org/sites/default/files/clothes/7237/136058435/Jogging_Pants_2.obj
  - **SHA-256 (`.obj`):** `1b5530d340ff205390d87c80d26e40af58ae355118d899ec8105b23e25e049dd`
- **Arquivo `.mhmat`:** http://files.makehumancommunity.org/sites/default/files/clothes/7237/1775546287/Jogging_Pants_2.mhmat
  - **SHA-256 (`.mhmat`):** `não disponível`
- **Textura Difusa:** http://files.makehumancommunity.org/sites/default/files/clothes/7237/351569933/Jogging_Pants_2_diffuse.jpg
  - **SHA-256 (difuso):** `não disponível`

#### Calçado / Botas — Male boots (`NID: 2548`)
- **Status do Target / Encaixe no Preview 3D:** **Encaixe OK ✓**
  - **Métricas Pós-Fit (metros):** BBox `0.50×0.41×0.28 m` · aresta med `0.78 cm` · máx `4.38 cm` · `>2×med: 7.24%` · penetração corpo `0%` · tris degenerados `0%`
- **Basemesh (selo informativo `.mhclo`):** `hm08`
- **Autor:** culturalibre · **Licença:** CC0 · **z_depth:** `70`
- **Qualidade da Malha-Fonte (`.obj`):** **regular**
- **Estatísticas da Malha-Fonte (`.obj`):** `15308` vértices · `15384` faces · `30768` triângulos
  - **BBox (X/Y/Z em unidades `.obj`):** X:[-2.61, 2.61] (Δ5.22) · Y:[-8.29, -4.25] (Δ4.03) · Z:[-0.81, 2.37] (Δ3.18)
  - **Comprimento de Arestas (`.obj`):** mediana `0.069` · máxima `0.3733` (`5.41×` mediana) · **`9.91%` de arestas acima de 2× a mediana**
- **Cor Alvo Escolhida:** `#4B0082` (Tint Multiplicativo)
- **Material / Textura IA:** `metal` · Rugosidade `0.22` · Metálico `0.95` · PNG gerado: `textures/mh_assets/asset_2548_albedo.png`
- **Média do Difuso Original:** `#3C2A12` · RGB `[0.237, 0.166, 0.072]` (fonte: `png_pixels`)
- **Multiplicador RGB (Tint):** `[1.24, 0, 4]` → Godot: `Color(1.240, 0.000, 4.000, 1.0)`
- **Página NID:** https://www.makehumancommunity.org/node/2548
- **Arquivo `.mhclo`:** http://files.makehumancommunity.org/sites/default/files/clothes/4881/408543495/male_boots.mhclo
  - **SHA-256 (`.mhclo`):** `a22e7c3725a69ef5fc1267cad8622082e445b7d194d4cd0b253be6bc809d925f`
- **Arquivo `.obj`:** http://files.makehumancommunity.org/sites/default/files/clothes/4881/680624921/male_boots.obj
  - **SHA-256 (`.obj`):** `6901f0cef7c0ae8eeeaf476b1a77e2b93fa3fe66d111627911cc914c3633711a`
- **Arquivo `.mhmat`:** http://files.makehumancommunity.org/sites/default/files/clothes/4881/1022006880/male_boots.mhmat
  - **SHA-256 (`.mhmat`):** `5190e2e5aeb3ec3ac2139f13279f02eeda8d20fcd294d616b67ccb16b9eeff26`
- **Textura Difusa:** http://files.makehumancommunity.org/sites/default/files/clothes/4881/527320341/boot.png
  - **SHA-256 (difuso):** `43846dcf912b3f72bfff3e26aec04013f4bfcfb4238f5187f46358c262849116`

#### Casaco / Jaqueta — Bolero Jacket (`NID: 1658`)
- **Status do Target / Encaixe no Preview 3D:** **Encaixe OK ✓**
  - **Métricas Pós-Fit (metros):** BBox `0.94×0.42×0.24 m` · aresta med `1.08 cm` · máx `2.50 cm` · `>2×med: 2.12%` · penetração corpo `0%` · tris degenerados `0%`
- **Basemesh (selo informativo `.mhclo`):** `hm08`
- **Autor:** MargaretToigo · **Licença:** CC0 · **z_depth:** `50`
- **Qualidade da Malha-Fonte (`.obj`):** **regular**
- **Estatísticas da Malha-Fonte (`.obj`):** `5285` vértices · `5164` faces · `10328` triângulos
  - **BBox (X/Y/Z em unidades `.obj`):** X:[-4.38, 4.38] (Δ8.77) · Y:[1.52, 5.35] (Δ3.82) · Z:[-0.68, 1.83] (Δ2.51)
  - **Comprimento de Arestas (`.obj`):** mediana `0.0924` · máxima `0.1964` (`2.12×` mediana) · **`0.92%` de arestas acima de 2× a mediana**
- **Cor Alvo Escolhida:** `#1C1E22` (Tint Multiplicativo)
- **Material / Textura IA:** `denim` · Rugosidade `0.82` · Metálico `0.05` · Emblema `BLACK SABATH` (sleeve_right) · PNG gerado: `textures/mh_assets/asset_1658_albedo.png`
- **Média do Difuso Original:** `#25211F` · RGB `[0.144, 0.131, 0.12]` (fonte: `png_pixels`)
- **Multiplicador RGB (Tint):** `[0.764, 0.896, 1.111]` → Godot: `Color(0.764, 0.896, 1.111, 1.0)`
- **Página NID:** https://www.makehumancommunity.org/node/1658
- **Arquivo `.mhclo`:** http://files.makehumancommunity.org/sites/default/files/clothes/1968/257123954/bolerojacket.mhclo
  - **SHA-256 (`.mhclo`):** `4e54b034ef93b4f246770c76f64b6d1e26093ba46b78b46048ec8118928ca6d7`
- **Arquivo `.obj`:** http://files.makehumancommunity.org/sites/default/files/clothes/1968/1662521927/bolerojacket.obj
  - **SHA-256 (`.obj`):** `e8ff07add6cec3b0bddd445fc2965f0a600c4c79ab8cf3af6ad8fb2692f9412d`
- **Arquivo `.mhmat`:** http://files.makehumancommunity.org/sites/default/files/clothes/1968/726376479/bolerojacket.mhmat
  - **SHA-256 (`.mhmat`):** `7d7f40f34d0fedfb2a935369305811cfc5fe2e8f90332f15bb0041ef602ea6ca`
- **Textura Difusa:** http://files.makehumancommunity.org/sites/default/files/clothes/1968/496144908/BoleroJacket.png
  - **SHA-256 (difuso):** `7bea187620f27155c1c02f1e45d9b8d765c7f7aed90c0395db96d64b985a8c35`

#### Blusa / Camisa — Top 01 (`NID: 202`)
- **Status do Target / Encaixe no Preview 3D:** **Encaixe OK ✓**
  - **Métricas Pós-Fit (metros):** BBox `0.70×0.35×0.18 m` · aresta med `1.47 cm` · máx `3.78 cm` · `>2×med: 1.7%` · penetração corpo `0%` · tris degenerados `0%`
- **Basemesh (selo informativo `.mhclo`):** `hm08`
- **Autor:** frankyaye · **Licença:** CC0 · **z_depth:** `55`
- **Qualidade da Malha-Fonte (`.obj`):** **regular**
- **Estatísticas da Malha-Fonte (`.obj`):** `2378` vértices · `2253` faces · `4506` triângulos
  - **BBox (X/Y/Z em unidades `.obj`):** X:[-3.35, 3.35] (Δ6.69) · Y:[2.44, 5.79] (Δ3.35) · Z:[-0.67, 1.68] (Δ2.35)
  - **Comprimento de Arestas (`.obj`):** mediana `0.1336` · máxima `0.3592` (`2.69×` mediana) · **`1.51%` de arestas acima de 2× a mediana**
- **Cor Alvo Escolhida:** `#E8A2B8` (Tint Multiplicativo)
- **Material / Textura IA:** `cloth` · Rugosidade `0.85` · Metálico `0.05` · Emblema `Iron Vultures` (all_over) · PNG gerado: `textures/mh_assets/asset_202_albedo.png`
- **Média do Difuso Original:** `#E4E0E6` · RGB `[0.893, 0.878, 0.901]` (fonte: `png_pixels`)
- **Multiplicador RGB (Tint):** `[1.018, 0.723, 0.801]` → Godot: `Color(1.018, 0.723, 0.801, 1.0)`
- **Página NID:** https://www.makehumancommunity.org/node/202
- **Arquivo `.mhclo`:** http://files.makehumancommunity.org/sites/default/files/clothes/114/1399910435/top_01.mhclo
  - **SHA-256 (`.mhclo`):** `7e4a2a16645cf6480b37ed5f5917732358ccafc0c519aa19eae6a507262df689`
- **Arquivo `.obj`:** http://files.makehumancommunity.org/sites/default/files/clothes/114/52852764/top_01.obj
  - **SHA-256 (`.obj`):** `90919c9a2f5fbc5e4ab217d6ec5a39d488f3f3dcc42e7b847384e34a583f781e`
- **Arquivo `.mhmat`:** http://files.makehumancommunity.org/sites/default/files/clothes/114/974636255/top_01.mhmat
  - **SHA-256 (`.mhmat`):** `54818e7aa5e71479d62c8ec5b41295f9d32f1e2152dd16ef3a84af7e5f434f7a`
- **Textura Difusa:** http://files.makehumancommunity.org/sites/default/files/clothes/114/1777205120/wHITE02.PNG
  - **SHA-256 (difuso):** `b05796d5a393b03bbffc25fe03feb834d86ac53b984d69a6d23110cebbe427bd`

## 5. Orçamento de Polígonos (Teto Godot 4.8: 10.000 tris)

- **Total de Triângulos (Peças MakeHuman Equipadas):** **`70.853 tris`** (`40.472` vértices)
- **Status do Orçamento:** **⚠ ACIMA DO TETO (+60.853 tris)** — aplicar modificador `Decimate (Collapse)` no Blender 5.3 antes de exportar o `.glb`.

| Peça | NID | Vértices | Faces | Triângulos | % do Teto (10k) | Decimate Sugerido (Blender) |
| :--- | :--- | ---: | ---: | ---: | ---: | :--- |
| Mind Eyebrows 02 (arqueada / fina clássica — 3D) | `1965` | 12243 | 8811 | **17622** | 176.2% | `ratio = 0.15` (→ ~2643 tris) |
| Jogging_Pants_2 | `3116` | 1764 | 1724 | **3448** | 34.5% | `ratio = 0.15` (→ ~517 tris) |
| Male boots | `2548` | 15308 | 15384 | **30768** | 307.7% | `ratio = 0.15` (→ ~4615 tris) |
| Bolero Jacket | `1658` | 5285 | 5164 | **10328** | 103.3% | `ratio = 0.15` (→ ~1549 tris) |
| Elvs Hazel Hair | `2816` | 3494 | 4181 | **4181** | 41.8% | `ratio = 0.15` (→ ~627 tris) |
| Top 01 | `202` | 2378 | 2253 | **4506** | 45.1% | `ratio = 0.15` (→ ~676 tris) |

## 6. Kits de Roupa & Acessórios do Projeto (Status de Malha)

> Regra de transparência do pipeline: todo item procedural do estúdio sem arquivo `.obj`/`.glb`/`.mhclo` externo é explicitamente marcado como **`sem malha — apenas nome/cor`** para evitar peças fantasmas no gerador.

_Nenhum acessório extra cadastrado neste projeto._

## 7. Morfologia Mapeada para o MPFB2 (Correspondência Real vs Decorativo)

### 7.1 Parâmetros Replicáveis no MPFB2 (`macrodetails` + Targets Anatômicos/Faciais)

| Parâmetro | Chave no Estúdio | Valor Estúdio | Tipo MPFB2 | Parâmetro / Target Real no MPFB2 | Valor MPFB2 Sugerido | Observação |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Gênero Anatômico | `gender` | `female` | Macro Slider | `macrodetails/Gender (0=female, 1=male)` | `0.00` | Slider macro principal do MPFB2 (hm09) |
| Altura Total (m) | `height_m` | `1.77` | Macro Slider | `macrodetails-height/Height` | `0.561 (177 cm)` | Mapeamento linear 1.45m..2.02m -> 0.0..1.0 no MPFB2 |
| Musculatura / Definição | `muscle_definition` | `0.45` | Macro Slider | `macrodetails-universal/Muscle` | `0.450` | Correspondência direta 1:1 com slider Muscle do MPFB2 |
| Peso / Gordura Corporal | `body_fat` | `0.15` | Macro Slider | `macrodetails-universal/Weight` | `0.313` | 0.50 = peso neutro MPFB2; ajustado com base em body_fat |
| Peito / Busto | `bust_volume` | `0.38` | Macro Slider | `breast/BreastSize (somente feminino)` | `0.380` | Aplicado quando gender=female; mantido em 0.0 para male |
| Comprimento das Pernas | `leg_length` | `1.12` | Macro Slider | `macrodetails-proportions/BodyProportions + legs/legs-scale-vert` | `0.632 (delta 0.43)` | Controla proporção torso/pernas no MPFB2 |
| Largura dos Ombros | `shoulder_width` | `0.95` | Target (.target) | `shoulders/shoulders-dist-decr|incr` | `-0.179` | Negativo aplica decr, positivo aplica incr |
| Volume do Tórax | `chest_volume` | `0.45` | Target (.target) | `torso/torso-scale-horiz + torso/torso-scale-depth` | `-1.000` | Expande/contrai caixa torácica |
| Largura da Cintura | `waist_width` | `0.7` | Target (.target) | `stomach/stomach-waist-decr|incr` | `-0.857` | Afina ou alarga a linha da cintura |
| Largura do Quadril | `hip_width` | `1.07` | Target (.target) | `hip/hip-scale-horiz-decr|incr` | `0.167` | Ajuste horizontal da bacia |
| Volume dos Glúteos | `glute_volume` | `0.96` | Target (.target) | `buttocks/buttocks-volume-decr|incr` | `-0.114` | Projeção posterior dos glúteos |
| Comprimento dos Braços | `arm_length` | `1.05` | Target (.target) | `armslegs/upperarm-length + lowerarm-length` | `0.200` | Dividir igualmente entre upperarm e lowerarm |
| Espessura dos Braços | `arm_thickness` | `0.85` | Target (.target) | `armslegs/upperarm-scale-depth + lowerarm-scale-depth` | `-0.500` | Volume muscular/gordura dos braços |
| Espessura das Pernas | `leg_thickness` | `0.9` | Target (.target) | `armslegs/upperleg-scale-depth + lowerleg-scale-depth` | `-0.333` | Volume de coxas e panturrilhas |
| Tamanho das Mãos | `hand_scale` | `1` | Target (.target) | `armslegs/l-hand-scale + r-hand-scale` | `0.000` | Aplicar simetricamente em esquerda e direita |
| Tamanho dos Pés | `foot_scale` | `1` | Target (.target) | `armslegs/l-foot-scale + r-foot-scale` | `0.000` | Aplicar simetricamente em esquerda e direita |
| Comprimento do Pescoço | `neck_length` | `1.02` | Target (.target) | `neck/neck-scale-vert-decr|incr` | `0.057` | Altura cervical |
| Espessura do Pescoço | `neck_thickness` | `0.88` | Target (.target) | `neck/neck-scale-horiz + neck-scale-depth` | `-0.429` | Diâmetro do pescoço |
| Escala da Cabeça | `head_scale` | `1.05` | Target (.target) | `head/head-scale-decr|incr` | `0.119` | Escala global do crânio |
| Largura do Rosto | `face_width` | `0.92` | Target (.target) | `head/head-scale-horiz-decr|incr` | `-0.320` | Largura facial total |
| Largura do Maxilar | `jaw_width` | `0.82` | Target (.target) | `chin/chin-jaw-width-decr|incr` | `-0.514` | Largura da mandíbula inferior |
| Angulosidade do Maxilar | `jaw_sharpness` | `0.85` | Target (.target) | `head/head-angular-in|out` | `0.700` | 0.5 = neutro; >0.5 rosto mais angular/quadrado |
| Comprimento do Queixo | `chin_length` | `0.95` | Target (.target) | `chin/chin-height-decr|incr` | `-0.143` | Altura vertical do queixo |
| Maçã do Rosto | `cheekbone_prominence` | `0.9` | Target (.target) | `cheek/l-cheek-bones-decr|incr + r-cheek-bones` | `0.810` | Proeminência zigomática |
| Bochecha Funda (Noir) | `cheek_hollow` | `0.1` | Target (.target) | `cheek/l-cheek-inner-decr + r-cheek-inner-decr` | `-0.100` | Escava a região sub-zigomática |
| Arcada Superciliar | `brow_ridge` | `0.2` | Target (.target) | `forehead/forehead-trans-forward` | `-0.300` | Projeção da testa/arcada |
| Tamanho dos Olhos | `eye_size` | `1.25` | Target (.target) | `eyes/l-eye-scale + r-eye-scale` | `0.455` | Escala da órbita e globo ocular |
| Espaçamento dos Olhos | `eye_spacing` | `1` | Target (.target) | `eyes/l-eye-trans-in|out + r-eye-trans-in|out` | `0.000` | Distância interpupilar |
| Inclinação dos Olhos | `eye_tilt` | `0` | Target (.target) | `eyes/l-eye-corner1-up|down + r-eye-corner1-up|down` | `0.000` | Inclinação geral dos olhos |
| Abertura dos Olhos (MakeHuman) | `eye_opening` | `0` | Target (.target) | `eyes/l-eye-height1-decr|incr + r-eye-height1-decr|incr` | `0.000` | Negativo = olhos cerrados/estreitos; positivo = olhos abertos/arredondados |
| Arco Pálpebra Superior | `eye_upper_lid` | `0` | Target (.target) | `eyes/l-eye-height2-decr|incr + r-eye-height2-decr|incr` | `0.000` | Curvatura superior da pálpebra |
| Curva Pálpebra Inferior | `eye_lower_lid` | `0` | Target (.target) | `eyes/l-eye-height3-decr|incr + r-eye-height3-decr|incr` | `0.000` | Linha da pálpebra inferior |
| Canto Externo dos Olhos | `eye_outer_corner` | `0` | Target (.target) | `eyes/l-eye-corner1-down|up + r-eye-corner1-down|up` | `0.000` | Negativo = canto caído; positivo = olho puxado/felino |
| Canto Interno dos Olhos | `eye_inner_corner` | `0` | Target (.target) | `eyes/l-eye-corner2-down|up + r-eye-corner2-down|up` | `0.000` | Inclinação do canto nasal/lacrimal |
| Prega Epicântica (Oriental) | `eye_epicanthus` | `0` | Target (.target) | `eyes/l-eye-epicanthus-out|in + r-eye-epicanthus-out|in` | `0.000` | Positivo aplica prega epicântica autêntica MakeHuman |
| Altura da Prega Palpebral | `eye_fold_height` | `0` | Target (.target) | `eyes/l-eye-eyefold-down|up + r-eye-eyefold-down|up` | `0.000` | Negativo = pálpebra encapuzada (hooded noir); positivo = prega alta |
| Volume da Prega Palpebral | `eye_fold_shape` | `0` | Target (.target) | `eyes/l-eye-eyefold-concave|convex + r-eye-eyefold-concave|convex` | `0.000` | Negativo = côncava; positivo = convexa/pesada |
| Profundidade / Encovamento | `eye_depth` | `0` | Target (.target) | `eyes/l-eye-push1-in|out + r-eye-push1-in|out` | `0.000` | Negativo = olhos fundos/encovados; positivo = saltados |
| Bolsas / Olheiras | `eye_bags` | `0` | Target (.target) | `eyes/l-eye-bag-incr + eye-bag-out (L/R)` | `0.000` | Marcação sub-ocular e olheiras noir |
| Altura Vertical dos Olhos | `eye_vertical_pos` | `0` | Target (.target) | `eyes/l-eye-trans-down|up + r-eye-trans-down|up` | `0.000` | Deslocamento vertical da órbita ocular |
| Comprimento do Nariz | `nose_length` | `0.88` | Target (.target) | `nose/nose-scale-vert-decr|incr` | `-0.343` | Altura vertical do nariz |
| Largura do Nariz | `nose_width` | `0.85` | Target (.target) | `nose/nose-scale-horiz-decr|incr` | `-0.429` | Largura das narinas |
| Ponte Nasal | `nose_bridge` | `0.9` | Target (.target) | `nose/nose-hump-decr|incr` | `0.800` | Curvatura/projeção do dorso nasal |
| Largura da Boca | `mouth_width` | `0.9` | Target (.target) | `mouth/mouth-scale-horiz-decr|incr` | `-0.333` | Comprimento horizontal dos lábios |
| Volume dos Lábios | `lip_fullness` | `1` | Target (.target) | `mouth/mouth-upperlip-volume + mouth-lowerlip-volume` | `0.000` | Espessura dos lábios superior e inferior |
| Tamanho das Orelhas | `ear_size` | `1` | Target (.target) | `ears/l-ear-scale + r-ear-scale` | `0.000` | Escala simétrica das orelhas |
| Orelha Pontuda | `ear_pointiness` | `0` | Target (.target) | `ears/l-ear-shape-pointed + r-ear-shape-pointed` | `0.000` | Deformação élfica/pontuda no topo da hélice |

### 7.2 Chaves Apenas Decorativas no Preview (Sem Correspondente Direto no MPFB2)

| Parâmetro | Chave no Estúdio | Valor | Status no Pipeline | Como Tratar no Blender/Godot |
| :--- | :--- | :--- | :--- | :--- |
| Postura / Curvatura | `posture_slouch` | `0` | **Decorativo (sem target MPFB2)** | Decorativo no preview; no Blender/Godot replicar via pose de Spine/Chest no Rig |
| Nanquim / Cavidades Noir | `noir_ink_crevice` | `0.5` | **Decorativo (sem target MPFB2)** | Somente preview/shader (bake de AO ou textura de pele no Blender) |
| Sombreamento de Barba (2D) | `facial_hair` | `0` | **Decorativo (sem target MPFB2)** | Somente preview; não gera malha no MPFB2 |
| Delineado Noir dos Olhos | `eyeliner_intensity` | `0` | **Decorativo (sem target MPFB2)** | Somente preview; replicar na textura difusa facial ou pack de maquiagem |
| Cicatriz Facial (Garras) | `facial_scar` | `0` | **Decorativo (sem target MPFB2)** | Somente preview; pintar no albedo/normal da cabeça no Blender |
| Roupa Íntima Base (Preview) | `underwear_style` | `none` | **Decorativo (sem target MPFB2)** | No MPFB2 usar peças reais .mhclo hm09 |
| Cabelo Procedural do Estúdio | `hair_style` | `bald` | **Decorativo (sem target MPFB2)** | Para replicar no MPFB2, equipar asset .mhclo hm09 de cabelo na aba Roupas |

## 8. Expressões Faciais, Iluminação & Animações

- **Expressões Faciais:** Piscar `0.00` · Tensão Sobrancelhas `0.35` · Raiva/Testa Franzida `0.00` · Boca Aberta `0.00` · Sorriso Irônico `0.00` · Sorriso `0.00` · Surpresa `0.00`
- **Iluminação da Cena (Preview):** Azimute `-108°` · Elevação `32°` · Intensidade `1.15` · Cor `#FFA42E` · Ambiente `0.42`
- **Animação Ativa no Viewport:** `Idle_Breathing`
- **Clipes Selecionados para Exportação (50):** `Idle_Breathing`, `Walk_Cycle`, `Run_Cycle`, `Sprint_Panic_Flee`, `Crouch_Idle`, `Crouch_Walk`, `Jump_Action`, `Combat_Roll`, `Climb_Ladder`, `Climb_Wall_Ledge`, `Swim_Surface_Freestyle`, `Dive_Underwater_Swim`, `Combat_Ready`, `Melee_Punch_Combo`, `Pistol_Aim_Shoot`, `Rifle_Aim_Shoot`, `Blade_Slash_Combo`, `Drive_Car_Steer`, `Photo_Camera_Shoot`, `Smartphone_Inspect`, `Flashlight_Search`, `Walk_Feminine_Catwalk`, `Exhausted_Injured_Walk`, `Turn_Look_Behind`, `Running_Vault`, `Prone_Crawl`, `Ledge_Hang_Shimmy`, `Ledge_Pull_Up`, `Swim_Tread_Water`, `Hard_Landing`, `Melee_Roundhouse_Kick`, `Melee_Uppercut_Finisher`, `Melee_Spinning_Back_Kick`, `Combat_Block_Guard`, `Combat_Dodge_Step`, `Combat_Taunt_Challenge`, `Pose_JoJo_Menacing`, `Pose_JoJo_Hand_Face`, `Pose_JoJo_Back_Arch`, `Pose_Fashion_Runway_Hip`, `Pose_Fighting_Victory`, `Pose_Fashion_Vogue_Frame`, `Weapon_Reload`, `Cover_Peek_Shoot`, `Heavy_Axe_Swing`, `Stealth_Takedown`, `Ride_Motorcycle`, `Pilot_Boat_Helm`, `Interact_Pickup_Door`, `Talk_Gesture`

## 9. Dados Estruturados (JSON Schema 2.1 para Importação Automática)

```json
{
  "schema_version": "2.1",
  "pipeline_target": "Blender 5.3 + MPFB2 + Godot 4.8 (gl_compatibility)",
  "exported_at": "2026-12-27T01:12:52.317Z",
  "fit_validation_summary": {
    "total_equipped": 6,
    "fit_ok_count": 6,
    "distorted_count": 0,
    "suspicious_source_mesh_count": 1,
    "basemesh_stats_informational": {
      "hm09": 0,
      "hm08": 6
    },
    "distorted_assets": []
  },
  "polygon_budget": {
    "ceiling_tris": 10000,
    "total_asset_tris": 70853,
    "total_asset_verts": 40472,
    "within_budget": false,
    "suggested_decimate_ratio": 0.15
  },
  "character": {
    "project_id": "proj_1797618369902",
    "name": "LUCRÉCIA-V2",
    "gender": "female",
    "gender_label_pt": "Mulher",
    "art_style": "noir_comic",
    "style_family": "cartoon_stylized",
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
    "skin_hex": "#E8C2A6",
    "underwear_style": "none",
    "underwear_hex": "#CCCCCC",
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
        "hex": "#FF00F7"
      },
      "right": {
        "mesh": "eye_r",
        "pack": "system_eye_materials01",
        "texture": "grey_steel_eye.png",
        "mhmat": "grey_steel_eye.mhmat",
        "hex": "#FF00F7"
      },
      "shape": {
        "preset": "default",
        "eye_opening": 0,
        "eye_upper_lid": 0,
        "eye_lower_lid": 0,
        "eye_outer_corner": 0,
        "eye_inner_corner": 0,
        "eye_epicanthus": 0,
        "eye_fold_height": 0,
        "eye_fold_shape": 0,
        "eye_depth": 0,
        "eye_bags": 0,
        "eye_vertical_pos": 0,
        "mpfb2_targets": []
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
      "chosen_color_hex": "#4A154B",
      "multiplicative_tint_rgb": [
        0.489,
        0.205,
        0.835
      ],
      "material_spec": {
        "materialClass": "hair",
        "summaryPt": "Cabelo longo liso com acabamento metálico roxo, mechas violetas e reflexos em rosa vibrante.",
        "baseColorHex": "#4A154B",
        "secondaryColorHex": "#2E0830",
        "accentColorHex": "#FF69B4",
        "roughness": 0.28,
        "metalness": 0.85,
        "transmission": 0,
        "ior": 1.5,
        "opacity": 1,
        "clearcoat": 0.5,
        "sheen": 0.8,
        "doubleSide": true,
        "weavePattern": "hair_strands",
        "patternScale": 16,
        "wearAmount": 0.05,
        "hasCustomEmblem": false,
        "emblemArtStyle": "anime_manga",
        "emblemArtBrief": "cabelo roxo metalizado com mechas violetas e brilho rosa",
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
        "prompt": "cabelo roxo metalizado com mechas violetas e brilho rosa"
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
      "nid": 1965,
      "name": "Mind Eyebrows 02 (arqueada / fina clássica — 3D)",
      "slot": "eyebrows",
      "slot_label_pt": "Sobrancelhas",
      "raw_category": "Eyebrows",
      "basemesh": "hm08",
      "raw_basemesh": "hm08",
      "author": "Mindfront",
      "license": "CC0",
      "z_depth": 31,
      "target_fit_preview": {
        "status": "encaixe_ok",
        "label_pt": "Encaixe OK ✓",
        "severity": "ok",
        "reasons": [],
        "fitted_bbox_m": {
          "min": [
            -0.055,
            1.661,
            0.126
          ],
          "max": [
            0.054,
            1.676,
            0.15
          ],
          "size": [
            0.108,
            0.015,
            0.025
          ]
        },
        "fitted_median_edge_m": 0.0017,
        "fitted_max_edge_m": 0.0072,
        "fitted_long_edge_pct": 6.62,
        "penetration_pct": 0,
        "degenerate_tri_pct": 0.02,
        "out_of_bounds_m": 0
      },
      "source_mesh_stats": {
        "vertices": 12243,
        "faces": 8811,
        "triangles": 17622,
        "edges": 21054,
        "bbox_obj_units": {
          "min": [
            -0.528,
            7.365,
            1.298
          ],
          "max": [
            0.519,
            7.462,
            1.484
          ],
          "size": [
            1.047,
            0.097,
            0.186
          ]
        },
        "median_edge_length": 0.0008,
        "max_edge_length": 0.0493,
        "long_edge_ratio_pct_over_2x_median": 41.85,
        "max_to_median_ratio": 61.09,
        "is_suspicious_source_mesh": true,
        "suspicious_badge": "malha suspeita — testar no preview",
        "suspicious_reasons": [
          "Arestas gigantes no .obj (máx 0.049 · 61.1× mediana)",
          "41.8% das arestas > 2× a mediana (malha irregular)"
        ]
      },
      "chosen_color_hex": "#C026D3",
      "diffuse_avg_hex": "#B3B3B3",
      "diffuse_avg_rgb": [
        0.702,
        0.702,
        0.702
      ],
      "diffuse_avg_source": "mhmat_diffuse_color",
      "multiplicative_tint_rgb": [
        1.073,
        0.212,
        1.179
      ],
      "use_original_texture": false,
      "material_spec": null,
      "exported_texture_path": null,
      "file_hashes_sha256": {
        "mhclo": "fd26e434804215e5893d7799b7ad1600c9165fc31262e0ca24bcb5f9626ec3a8",
        "obj": "5752bf45070676945706870c8430f5ed48a20959ec3508ef1bb51b21c91def0e",
        "mhmat": "2774b98df6d343d37dd7452eb0485f8d98ae88a13221547839a7a88251790e9d",
        "diffuse": null
      },
      "urls": {
        "pageUrl": "https://www.makehumancommunity.org/node/1965",
        "mhcloUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/1422/1896577005/mind_eyebrows_02.mhclo",
        "objUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/1422/1650818692/mind_eyebrows_02.obj",
        "mhmatUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/1422/13673558/mind_eyebrows_02.mhmat",
        "diffuseUrl": "",
        "thumbUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/1422/935868303/mind_eyebrows_02.thumb",
        "renderUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/1422/1331860115/Mind_Eyebrows_02_preview.jpg"
      }
    },
    {
      "nid": 3116,
      "name": "Jogging_Pants_2",
      "slot": "bottom",
      "slot_label_pt": "Calça / Saia",
      "raw_category": "Pants",
      "basemesh": "hm08",
      "raw_basemesh": "hm08",
      "author": "joachip",
      "license": "CC0",
      "z_depth": 25,
      "target_fit_preview": {
        "status": "encaixe_ok",
        "label_pt": "Encaixe OK ✓",
        "severity": "ok",
        "reasons": [],
        "fitted_bbox_m": {
          "min": [
            -0.222,
            0.093,
            -0.092
          ],
          "max": [
            0.222,
            1.101,
            0.126
          ],
          "size": [
            0.445,
            1.008,
            0.218
          ]
        },
        "fitted_median_edge_m": 0.0227,
        "fitted_max_edge_m": 0.0647,
        "fitted_long_edge_pct": 6.9,
        "penetration_pct": 0,
        "degenerate_tri_pct": 0,
        "out_of_bounds_m": 0
      },
      "source_mesh_stats": {
        "vertices": 1764,
        "faces": 1724,
        "triangles": 3448,
        "edges": 3489,
        "bbox_obj_units": {
          "min": [
            -0.659,
            -0.328,
            -0.129
          ],
          "max": [
            0.659,
            0.175,
            0.351
          ],
          "size": [
            1.319,
            0.503,
            0.48
          ]
        },
        "median_edge_length": 0.0201,
        "max_edge_length": 0.0557,
        "long_edge_ratio_pct_over_2x_median": 2.49,
        "max_to_median_ratio": 2.77,
        "is_suspicious_source_mesh": false,
        "suspicious_badge": null,
        "suspicious_reasons": []
      },
      "chosen_color_hex": "#1A1A1A",
      "diffuse_avg_hex": "#8A94A6",
      "diffuse_avg_rgb": [
        0.541,
        0.58,
        0.651
      ],
      "diffuse_avg_source": "fallback",
      "multiplicative_tint_rgb": [
        0.188,
        0.176,
        0.157
      ],
      "use_original_texture": false,
      "material_spec": {
        "materialClass": "metal",
        "summaryPt": "Calça esportiva em metal preto cromado escovado polido, apresentando alto brilho especular e textura metálica escovada.",
        "baseColorHex": "#1A1A1A",
        "secondaryColorHex": "#0A0A0A",
        "accentColorHex": "#4A4A4A",
        "roughness": 0.22,
        "metalness": 0.95,
        "transmission": 0,
        "ior": 1.5,
        "opacity": 1,
        "clearcoat": 0.5,
        "sheen": 0,
        "doubleSide": true,
        "weavePattern": "brushed_metal",
        "patternScale": 16,
        "wearAmount": 0.05,
        "hasCustomEmblem": false,
        "emblemArtStyle": "streetwear_cyberpunk",
        "emblemArtBrief": "metal preto cromado escovado polido com brilho especular",
        "emblemTitle": "",
        "emblemSubtitle": "",
        "emblemPlacement": "none",
        "emblemScale": 1,
        "emblemRotationDeg": 0,
        "emblemAutoAlignUv": true,
        "emblemFlipX": false,
        "emblemBlendMode": "normal",
        "emblemDistress": 0,
        "emblemSvgMarkup": "",
        "mode": "ai_generated",
        "prompt": "metal preto cromado escovado polido com brilho especular"
      },
      "exported_texture_path": "textures/mh_assets/asset_3116_albedo.png",
      "file_hashes_sha256": {
        "mhclo": "74cf4a7f402f923d8481a0ebd322f3c3b709f6f741ad4b17b504bdbea57dd171",
        "obj": "1b5530d340ff205390d87c80d26e40af58ae355118d899ec8105b23e25e049dd",
        "mhmat": null,
        "diffuse": null
      },
      "urls": {
        "pageUrl": "https://www.makehumancommunity.org/node/3116",
        "mhcloUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/7237/1152725483/Jogging_Pants_2.mhclo",
        "objUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/7237/136058435/Jogging_Pants_2.obj",
        "mhmatUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/7237/1775546287/Jogging_Pants_2.mhmat",
        "diffuseUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/7237/351569933/Jogging_Pants_2_diffuse.jpg",
        "thumbUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/7237/936225888/Jogging_Pants_2.thumb",
        "renderUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/7237/1398331518/Jogging_Pants_2_preview_black.jpg"
      }
    },
    {
      "nid": 2548,
      "name": "Male boots",
      "slot": "footwear",
      "slot_label_pt": "Calçado / Botas",
      "raw_category": "Shoes/Boots/Socks",
      "basemesh": "hm08",
      "raw_basemesh": "hm08",
      "author": "culturalibre",
      "license": "CC0",
      "z_depth": 70,
      "target_fit_preview": {
        "status": "encaixe_ok",
        "label_pt": "Encaixe OK ✓",
        "severity": "ok",
        "reasons": [],
        "fitted_bbox_m": {
          "min": [
            -0.251,
            -0.018,
            -0.049
          ],
          "max": [
            0.251,
            0.394,
            0.228
          ],
          "size": [
            0.503,
            0.412,
            0.278
          ]
        },
        "fitted_median_edge_m": 0.0078,
        "fitted_max_edge_m": 0.0438,
        "fitted_long_edge_pct": 7.24,
        "penetration_pct": 0,
        "degenerate_tri_pct": 0,
        "out_of_bounds_m": 0
      },
      "source_mesh_stats": {
        "vertices": 15308,
        "faces": 15384,
        "triangles": 30768,
        "edges": 30688,
        "bbox_obj_units": {
          "min": [
            -2.608,
            -8.286,
            -0.809
          ],
          "max": [
            2.608,
            -4.255,
            2.369
          ],
          "size": [
            5.216,
            4.03,
            3.178
          ]
        },
        "median_edge_length": 0.069,
        "max_edge_length": 0.3733,
        "long_edge_ratio_pct_over_2x_median": 9.91,
        "max_to_median_ratio": 5.41,
        "is_suspicious_source_mesh": false,
        "suspicious_badge": null,
        "suspicious_reasons": []
      },
      "chosen_color_hex": "#4B0082",
      "diffuse_avg_hex": "#3C2A12",
      "diffuse_avg_rgb": [
        0.237,
        0.166,
        0.072
      ],
      "diffuse_avg_source": "png_pixels",
      "multiplicative_tint_rgb": [
        1.24,
        0,
        4
      ],
      "use_original_texture": false,
      "material_spec": {
        "materialClass": "metal",
        "summaryPt": "Botas masculinas de cano alto com acabamento em metal roxo cromado escovado e polido.",
        "baseColorHex": "#4B0082",
        "secondaryColorHex": "#2D004F",
        "accentColorHex": "#9370DB",
        "roughness": 0.22,
        "metalness": 0.95,
        "transmission": 0,
        "ior": 1.5,
        "opacity": 1,
        "clearcoat": 0.5,
        "sheen": 0,
        "doubleSide": true,
        "weavePattern": "brushed_metal",
        "patternScale": 16,
        "wearAmount": 0.1,
        "hasCustomEmblem": false,
        "emblemArtStyle": "emblem_patch",
        "emblemArtBrief": "Nenhum emblema aplicado, apenas acabamento metálico liso e escovado.",
        "emblemTitle": "",
        "emblemSubtitle": "",
        "emblemPlacement": "none",
        "emblemScale": 1,
        "emblemRotationDeg": 0,
        "emblemAutoAlignUv": true,
        "emblemFlipX": false,
        "emblemBlendMode": "normal",
        "emblemDistress": 0,
        "emblemSvgMarkup": "",
        "mode": "ai_generated",
        "prompt": "metal roxo cromado escovado polido com brilho especular"
      },
      "exported_texture_path": "textures/mh_assets/asset_2548_albedo.png",
      "file_hashes_sha256": {
        "mhclo": "a22e7c3725a69ef5fc1267cad8622082e445b7d194d4cd0b253be6bc809d925f",
        "obj": "6901f0cef7c0ae8eeeaf476b1a77e2b93fa3fe66d111627911cc914c3633711a",
        "mhmat": "5190e2e5aeb3ec3ac2139f13279f02eeda8d20fcd294d616b67ccb16b9eeff26",
        "diffuse": "43846dcf912b3f72bfff3e26aec04013f4bfcfb4238f5187f46358c262849116"
      },
      "urls": {
        "pageUrl": "https://www.makehumancommunity.org/node/2548",
        "mhcloUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/4881/408543495/male_boots.mhclo",
        "objUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/4881/680624921/male_boots.obj",
        "mhmatUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/4881/1022006880/male_boots.mhmat",
        "diffuseUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/4881/527320341/boot.png",
        "thumbUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/4881/1175953551/male_boots.thumb",
        "renderUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/4881/2023737338/male boots image.png"
      }
    },
    {
      "nid": 1658,
      "name": "Bolero Jacket",
      "slot": "outerwear",
      "slot_label_pt": "Casaco / Jaqueta",
      "raw_category": "Unsorted/other",
      "basemesh": "hm08",
      "raw_basemesh": "hm08",
      "author": "MargaretToigo",
      "license": "CC0",
      "z_depth": 50,
      "target_fit_preview": {
        "status": "encaixe_ok",
        "label_pt": "Encaixe OK ✓",
        "severity": "ok",
        "reasons": [],
        "fitted_bbox_m": {
          "min": [
            -0.469,
            1.087,
            -0.053
          ],
          "max": [
            0.469,
            1.507,
            0.19
          ],
          "size": [
            0.938,
            0.42,
            0.243
          ]
        },
        "fitted_median_edge_m": 0.0108,
        "fitted_max_edge_m": 0.025,
        "fitted_long_edge_pct": 2.12,
        "penetration_pct": 0,
        "degenerate_tri_pct": 0,
        "out_of_bounds_m": 0
      },
      "source_mesh_stats": {
        "vertices": 5285,
        "faces": 5164,
        "triangles": 10328,
        "edges": 10450,
        "bbox_obj_units": {
          "min": [
            -4.384,
            1.524,
            -0.683
          ],
          "max": [
            4.384,
            5.348,
            1.828
          ],
          "size": [
            8.768,
            3.824,
            2.511
          ]
        },
        "median_edge_length": 0.0924,
        "max_edge_length": 0.1964,
        "long_edge_ratio_pct_over_2x_median": 0.92,
        "max_to_median_ratio": 2.12,
        "is_suspicious_source_mesh": false,
        "suspicious_badge": null,
        "suspicious_reasons": []
      },
      "chosen_color_hex": "#1C1E22",
      "diffuse_avg_hex": "#25211F",
      "diffuse_avg_rgb": [
        0.144,
        0.131,
        0.12
      ],
      "diffuse_avg_source": "png_pixels",
      "multiplicative_tint_rgb": [
        0.764,
        0.896,
        1.111
      ],
      "use_original_texture": false,
      "material_spec": {
        "materialClass": "denim",
        "summaryPt": "Jaqueta bolero confeccionada em tecido denim preto de alta densidade com trama de sarja bem marcada, lavagem desgastada estilo grunge e estampa frontal de banda de rock em estilo silkscreen envelhecido.",
        "baseColorHex": "#1C1E22",
        "secondaryColorHex": "#32363D",
        "accentColorHex": "#D43828",
        "roughness": 0.82,
        "metalness": 0.05,
        "transmission": 0,
        "ior": 1.5,
        "opacity": 1,
        "clearcoat": 0.05,
        "sheen": 0.15,
        "doubleSide": true,
        "weavePattern": "denim_twill",
        "patternScale": 18,
        "wearAmount": 0.65,
        "hasCustomEmblem": true,
        "emblemArtStyle": "rock_metal",
        "emblemArtBrief": "An aggressive heavy metal band graphic featuring a distressed skull framed by thorny vines and occult symbols, rendered in faded crimson and bone white inks with heavy cracked halftone textures for an authentic vintage concert merchandise look.",
        "emblemTitle": "BLACK SABATH",
        "emblemSubtitle": "WORLD TOUR 1984",
        "emblemPlacement": "sleeve_right",
        "emblemScale": 1.05,
        "emblemRotationDeg": 0,
        "emblemAutoAlignUv": true,
        "emblemFlipX": false,
        "emblemBlendMode": "screenprint",
        "emblemDistress": 0.4,
        "emblemSvgMarkup": "<defs>\n    <!-- Gradients -->\n    <linearGradient id=\"boneGrad\" x1=\"0%\" y1=\"0%\" x2=\"100%\" y2=\"100%\">\n      <stop offset=\"0%\" stop-color=\"#F8FAFC\" />\n      <stop offset=\"50%\" stop-color=\"#CBD5E1\" />\n      <stop offset=\"100%\" stop-color=\"#64748B\" />\n    </linearGradient>\n\n    <linearGradient id=\"crimsonGrad\" x1=\"0%\" y1=\"0%\" x2=\"0%\" y2=\"100%\">\n      <stop offset=\"0%\" stop-color=\"#EF4444\" />\n      <stop offset=\"50%\" stop-color=\"#D43828\" />\n      <stop offset=\"100%\" stop-color=\"#7F1D1D\" />\n    </linearGradient>\n\n    <linearGradient id=\"metalGrad\" x1=\"0%\" y1=\"0%\" x2=\"100%\" y2=\"0%\">\n      <stop offset=\"0%\" stop-color=\"#94A3B8\" />\n      <stop offset=\"50%\" stop-color=\"#F1F5F9\" />\n      <stop offset=\"100%\" stop-color=\"#475569\" />\n    </linearGradient>\n\n    <radialGradient id=\"redGlow\" cx=\"50%\" cy=\"50%\" r=\"50%\">\n      <stop offset=\"0%\" stop-color=\"#EF4444\" stop-opacity=\"0.8\" />\n      <stop offset=\"60%\" stop-color=\"#991B1B\" stop-opacity=\"0.3\" />\n      <stop offset=\"100%\" stop-color=\"#1C1E22\" stop-opacity=\"0\" />\n    </radialGradient>\n\n    <!-- Halftone Pattern for Vintage Distressed Print -->\n    <pattern id=\"halftone\" x=\"0\" y=\"0\" width=\"6\" height=\"6\" patternUnits=\"userSpaceOnUse\">\n      <circle cx=\"2\" cy=\"2\" r=\"1\" fill=\"#32363D\" opacity=\"0.4\" />\n    </pattern>\n\n    <pattern id=\"grungeScratches\" x=\"0\" y=\"0\" width=\"100\" height=\"100\" patternUnits=\"userSpaceOnUse\">\n      <line x1=\"10\" y1=\"20\" x2=\"40\" y2=\"15\" stroke=\"#000\" stroke-width=\"0.5\" opacity=\"0.3\"/>\n      <line x1=\"70\" y1=\"80\" x2=\"90\" y2=\"85\" stroke=\"#000\" stroke-width=\"0.8\" opacity=\"0.4\"/>\n      <circle cx=\"50\" cy=\"50\" r=\"1.5\" fill=\"#000\" opacity=\"0.5\"/>\n    </pattern>\n\n    <!-- Filter for Distress / Grunge Edge -->\n    <filter id=\"distress\">\n      <feTurbulence type=\"fractalNoise\" baseFrequency=\"0.8\" numOctaves=\"3\" result=\"noise\" />\n      <feColorMatrix type=\"matrix\" values=\"1 0 0 0 0  0 1 0 0 0  0 0 1 0 0  0 0 0 3 -1\" result=\"contrastNoise\" />\n      <feComposite in=\"SourceGraphic\" in2=\"contrastNoise\" operator=\"in\" />\n    </filter>\n  </defs>\n\n  <!-- BACKGROUND GLOW BEHIND ARTWORK -->\n  <circle cx=\"256\" cy=\"256\" r=\"180\" fill=\"url(#redGlow)\" />\n\n  <g filter=\"url(#distress)\">\n    \n    <!-- OCCULT BACKGROUND SYMBOLS (Pentagram &amp; Rays) -->\n    <g stroke=\"url(#crimsonGrad)\" stroke-width=\"3\" fill=\"none\" opacity=\"0.8\">\n      <circle cx=\"256\" cy=\"240\" r=\"130\" stroke-dasharray=\"8 4\" stroke-width=\"2\" />\n      <polygon points=\"256,100 295,215 405,215 316,280 350,395 256,325 162,395 196,280 107,215 217,215\" fill=\"#1C1E22\" fill-opacity=\"0.6\" />\n    </g>\n\n    <!-- THORNY VINES &amp; BRANCHES FRAMING -->\n    <g fill=\"url(#metalGrad)\" stroke=\"#111\" stroke-width=\"1.5\">\n      <!-- Left Thorn Vine -->\n      <path d=\"M 140 380 Q 90 280 130 180 T 180 80 Q 150 150 170 240 T 210 370 Z\" />\n      <path d=\"M 120 250 L 95 240 L 115 230 Z\" />\n      <path d=\"M 145 180 L 120 165 L 140 160 Z\" />\n      <path d=\"M 160 110 L 135 95 L 155 95 Z\" />\n\n      <!-- Right Thorn Vine -->\n      <path d=\"M 372 380 Q 422 280 382 180 T 332 80 Q 362 150 342 240 T 302 370 Z\" />\n      <path d=\"M 392 250 L 417 240 L 397 230 Z\" />\n      <path d=\"M 367 180 L 392 165 L 372 160 Z\" />\n      <path d=\"M 352 110 L 377 95 L 357 95 Z\" />\n    </g>\n\n    <!-- CROSSED BONE / SWORDS BEHIND SKULL -->\n    <g fill=\"url(#boneGrad)\">\n      <!-- Left Bone -->\n      <path d=\"M 150 330 L 362 150 L 372 162 L 162 342 Z\" />\n      <circle cx=\"145\" cy=\"325\" r=\"12\" />\n      <circle cx=\"158\" cy=\"340\" r=\"12\" />\n      <circle cx=\"360\" cy=\"148\" r=\"12\" />\n      <circle cx=\"372\" cy=\"162\" r=\"12\" />\n      \n      <!-- Right Bone -->\n      <path d=\"M 362 330 L 150 150 L 162 138 L 374 318 Z\" />\n      <circle cx=\"370\" cy=\"325\" r=\"12\" />\n      <circle cx=\"358\" cy=\"340\" r=\"12\" />\n      <circle cx=\"152\" cy=\"148\" r=\"12\" />\n      <circle cx=\"140\" cy=\"162\" r=\"12\" />\n    </g>\n\n    <!-- CENTRAL SKULL ILLUSTRATION -->\n    <g id=\"main-skull\">\n      <!-- Skull Base Shadow -->\n      <path d=\"M 206 150 C 200 120, 312 120, 306 150 C 330 170, 340 220, 320 270 C 310 300, 290 330, 290 360 L 222 360 C 222 330, 202 300, 192 270 C 172 220, 182 170, 206 150 Z\" fill=\"#0B0C0E\" />\n\n      <!-- Skull Cranium (Bone Gradient) -->\n      <path d=\"M 210 160 C 205 130, 307 130, 302 160 C 322 180, 330 220, 315 260 C 300 290, 285 310, 285 340 L 227 340 C 227 310, 212 290, 197 260 C 182 220, 190 180, 210 160 Z\" fill=\"url(#boneGrad)\" />\n\n      <!-- Skull Cracks &amp; Details -->\n      <path d=\"M 256 135 L 250 170 L 265 190 L 258 220\" stroke=\"#1C1E22\" stroke-width=\"2.5\" fill=\"none\" />\n      <path d=\"M 210 200 L 225 210 L 220 230\" stroke=\"#1C1E22\" stroke-width=\"1.5\" fill=\"none\" />\n      <path d=\"M 302 200 L 287 210 L 292 230\" stroke=\"#1C1E22\" stroke-width=\"1.5\" fill=\"none\" />\n\n      <!-- Eye Sockets (Deep Crimson/Black with Glow) -->\n      <path d=\"M 220 215 C 210 215, 200 230, 210 250 C 220 260, 235 250, 240 235 C 240 220, 230 215, 220 215 Z\" fill=\"#0B0C0E\" />\n      <path d=\"M 292 215 C 302 215, 312 230, 302 250 C 292 260, 277 250, 272 235 C 272 220, 282 215, 292 215 Z\" fill=\"#0B0C0E\" />\n      \n      <!-- Glowing Eyes -->\n      <circle cx=\"225\" cy=\"238\" r=\"6\" fill=\"#EF4444\" />\n      <circle cx=\"287\" cy=\"238\" r=\"6\" fill=\"#EF4444\" />\n\n      <!-- Nasal Cavity -->\n      <path d=\"M 256 250 L 246 285 C 250 290, 262 290, 266 285 Z\" fill=\"#0B0C0E\" />\n\n      <!-- Jaw &amp; Teeth -->\n      <path d=\"M 227 305 L 285 305 L 280 355 L 232 355 Z\" fill=\"url(#boneGrad)\" />\n      <!-- Teeth Separation Lines -->\n      <line x1=\"256\" y1=\"305\" x2=\"256\" y2=\"345\" stroke=\"#1C1E22\" stroke-width=\"3\" />\n      <line x1=\"242\" y1=\"305\" x2=\"240\" y2=\"343\" stroke=\"#1C1E22\" stroke-width=\"2\" />\n      <line x1=\"270\" y1=\"305\" x2=\"272\" y2=\"343\" stroke=\"#1C1E22\" stroke-width=\"2\" />\n      <line x1=\"229\" y1=\"315\" x2=\"283\" y2=\"315\" stroke=\"#1C1E22\" stroke-width=\"2\" />\n      <line x1=\"228\" y1=\"335\" x2=\"284\" y2=\"335\" stroke=\"#1C1E22\" stroke-width=\"2\" />\n    </g>\n\n    <!-- DRIPPING CRIMSON ACCENTS / BLOOD -->\n    <path d=\"M 220 355 Q 225 380 230 380 T 235 355 Z\" fill=\"url(#crimsonGrad)\" />\n    <path d=\"M 275 355 Q 280 395 285 395 T 290 355 Z\" fill=\"url(#crimsonGrad)\" />\n    <path d=\"M 250 355 Q 253 410 256 410 T 259 355 Z\" fill=\"url(#crimsonGrad)\" />\n\n    <!-- HALFPTONED SHADING OVERLAY -->\n    <path d=\"M 180 150 Q 256 100 332 150 Q 350 250 310 350 Q 256 420 202 350 Q 162 250 180 150 Z\" fill=\"url(#halftone)\" pointer-events=\"none\" />\n\n  </g> <!-- END DISTRESS FILTER GROUP -->\n\n  <!-- TYPOGRAPHY SECTION -->\n  <!-- Main Band Title: BLACK SABATH -->\n  <g>\n    <!-- Outer Shadow / Stroke for Readability -->\n    <text x=\"256\" y=\"75\" \n          font-family=\"'Impact', 'Arial Black', sans-serif\" \n          font-size=\"58\" \n          font-weight=\"900\" \n          font-style=\"italic\"\n          text-anchor=\"middle\" \n          fill=\"#0B0C0E\" \n          stroke=\"#0B0C0E\" \n          stroke-width=\"10\" \n          stroke-linejoin=\"round\"\n          letter-spacing=\"3\">BLACK SABATH</text>\n          \n    <!-- Main Metallic / Bone Gradient Text -->\n    <text x=\"256\" y=\"75\" \n          font-family=\"'Impact', 'Arial Black', sans-serif\" \n          font-size=\"58\" \n          font-weight=\"900\" \n          font-style=\"italic\"\n          text-anchor=\"middle\" \n          fill=\"url(#boneGrad)\" \n          stroke=\"url(#crimsonGrad)\" \n          stroke-width=\"2\" \n          stroke-linejoin=\"round\"\n          letter-spacing=\"3\">BLACK SABATH</text>\n  </g>\n\n  <!-- Subtitle / Tour Text: WORLD TOUR 1984 -->\n  <g>\n    <!-- Ribbon / Banner Background -->\n    <polygon points=\"126,450 386,450 376,485 136,485\" fill=\"#0B0C0E\" stroke=\"url(#crimsonGrad)\" stroke-width=\"2\" />\n    \n    <text x=\"256\" y=\"475\" \n          font-family=\"'Arial Black', Impact, sans-serif\" \n          font-size=\"20\" \n          font-weight=\"bold\" \n          text-anchor=\"middle\" \n          fill=\"url(#boneGrad)\" \n          letter-spacing=\"6\">WORLD TOUR 1984</text>\n  </g>",
        "mode": "ai_generated",
        "prompt": "tecido jeans preto com trama de sarja e lavagem desgastada e estampa de banda de rock",
        "emblemOffsetX": 0,
        "emblemOffsetY": 0
      },
      "exported_texture_path": "textures/mh_assets/asset_1658_albedo.png",
      "file_hashes_sha256": {
        "mhclo": "4e54b034ef93b4f246770c76f64b6d1e26093ba46b78b46048ec8118928ca6d7",
        "obj": "e8ff07add6cec3b0bddd445fc2965f0a600c4c79ab8cf3af6ad8fb2692f9412d",
        "mhmat": "7d7f40f34d0fedfb2a935369305811cfc5fe2e8f90332f15bb0041ef602ea6ca",
        "diffuse": "7bea187620f27155c1c02f1e45d9b8d765c7f7aed90c0395db96d64b985a8c35"
      },
      "urls": {
        "pageUrl": "https://www.makehumancommunity.org/node/1658",
        "mhcloUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/1968/257123954/bolerojacket.mhclo",
        "objUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/1968/1662521927/bolerojacket.obj",
        "mhmatUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/1968/726376479/bolerojacket.mhmat",
        "diffuseUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/1968/496144908/BoleroJacket.png",
        "thumbUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/1968/1674401522/BoleroJacket.thumb",
        "renderUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/1968/580521237/BoleroJacketPIC-front-back.png"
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
            -0.242,
            1.163,
            -0.106
          ],
          "max": [
            0.237,
            1.787,
            0.153
          ],
          "size": [
            0.478,
            0.623,
            0.26
          ]
        },
        "fitted_median_edge_m": 0.0166,
        "fitted_max_edge_m": 0.0694,
        "fitted_long_edge_pct": 6.39,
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
      "chosen_color_hex": "#4A154B",
      "diffuse_avg_hex": "#97675A",
      "diffuse_avg_rgb": [
        0.593,
        0.402,
        0.352
      ],
      "diffuse_avg_source": "png_pixels",
      "multiplicative_tint_rgb": [
        0.489,
        0.205,
        0.835
      ],
      "use_original_texture": false,
      "material_spec": {
        "materialClass": "hair",
        "summaryPt": "Cabelo longo liso com acabamento metálico roxo, mechas violetas e reflexos em rosa vibrante.",
        "baseColorHex": "#4A154B",
        "secondaryColorHex": "#2E0830",
        "accentColorHex": "#FF69B4",
        "roughness": 0.28,
        "metalness": 0.85,
        "transmission": 0,
        "ior": 1.5,
        "opacity": 1,
        "clearcoat": 0.5,
        "sheen": 0.8,
        "doubleSide": true,
        "weavePattern": "hair_strands",
        "patternScale": 16,
        "wearAmount": 0.05,
        "hasCustomEmblem": false,
        "emblemArtStyle": "anime_manga",
        "emblemArtBrief": "cabelo roxo metalizado com mechas violetas e brilho rosa",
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
        "prompt": "cabelo roxo metalizado com mechas violetas e brilho rosa"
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
    },
    {
      "nid": 202,
      "name": "Top 01",
      "slot": "top",
      "slot_label_pt": "Blusa / Camisa",
      "raw_category": "Shirt/T-shirt/Sweater",
      "basemesh": "hm08",
      "raw_basemesh": "hm08",
      "author": "frankyaye",
      "license": "CC0",
      "z_depth": 55,
      "target_fit_preview": {
        "status": "encaixe_ok",
        "label_pt": "Encaixe OK ✓",
        "severity": "ok",
        "reasons": [],
        "fitted_bbox_m": {
          "min": [
            -0.35,
            1.202,
            -0.048
          ],
          "max": [
            0.35,
            1.55,
            0.134
          ],
          "size": [
            0.7,
            0.348,
            0.183
          ]
        },
        "fitted_median_edge_m": 0.0147,
        "fitted_max_edge_m": 0.0378,
        "fitted_long_edge_pct": 1.7,
        "penetration_pct": 0,
        "degenerate_tri_pct": 0,
        "out_of_bounds_m": 0
      },
      "source_mesh_stats": {
        "vertices": 2378,
        "faces": 2253,
        "triangles": 4506,
        "edges": 4629,
        "bbox_obj_units": {
          "min": [
            -3.346,
            2.445,
            -0.673
          ],
          "max": [
            3.345,
            5.795,
            1.681
          ],
          "size": [
            6.69,
            3.35,
            2.353
          ]
        },
        "median_edge_length": 0.1336,
        "max_edge_length": 0.3592,
        "long_edge_ratio_pct_over_2x_median": 1.51,
        "max_to_median_ratio": 2.69,
        "is_suspicious_source_mesh": false,
        "suspicious_badge": null,
        "suspicious_reasons": []
      },
      "chosen_color_hex": "#E8A2B8",
      "diffuse_avg_hex": "#E4E0E6",
      "diffuse_avg_rgb": [
        0.893,
        0.878,
        0.901
      ],
      "diffuse_avg_source": "png_pixels",
      "multiplicative_tint_rgb": [
        1.018,
        0.723,
        0.801
      ],
      "use_original_texture": false,
      "material_spec": {
        "materialClass": "cloth",
        "summaryPt": "Camiseta rosa estonada com acabamento PBR em tecido de algodão lavado, apresentando estampa frontal de heavy metal da banda Iron Vultures com caveira flamejante, asas metálicas e tipografia agressiva.",
        "baseColorHex": "#E8A2B8",
        "secondaryColorHex": "#C87B94",
        "accentColorHex": "#2D2A2E",
        "roughness": 0.85,
        "metalness": 0.05,
        "transmission": 0,
        "ior": 1.5,
        "opacity": 1,
        "clearcoat": 0,
        "sheen": 0.35,
        "doubleSide": true,
        "weavePattern": "cotton_weave",
        "patternScale": 16,
        "wearAmount": 0.35,
        "hasCustomEmblem": true,
        "emblemArtStyle": "rock_metal",
        "emblemArtBrief": "Heavy metal concert tee graphic featuring a blazing skull with fiery orange and magenta flames, flanked by intricate weathered metallic steel wings. Aggressive thrash metal typography spelling Iron Vultures arches over the central emblem with a distressed vintage cracked screenprint texture.",
        "emblemTitle": "Iron Vultures",
        "emblemSubtitle": "Thrash Metal",
        "emblemPlacement": "all_over",
        "emblemScale": 1.05,
        "emblemRotationDeg": 0,
        "emblemAutoAlignUv": true,
        "emblemFlipX": false,
        "emblemBlendMode": "screenprint",
        "emblemDistress": 0.38,
        "emblemSvgMarkup": "<defs>\n    <!-- Metallic Chrome Gradients -->\n    <linearGradient id=\"chrome\" x1=\"0%\" y1=\"0%\" x2=\"100%\" y2=\"100%\">\n      <stop offset=\"0%\" stop-color=\"#ffffff\"/>\n      <stop offset=\"30%\" stop-color=\"#b0c4de\"/>\n      <stop offset=\"50%\" stop-color=\"#475056\"/>\n      <stop offset=\"70%\" stop-color=\"#1c1f24\"/>\n      <stop offset=\"100%\" stop-color=\"#e0eeee\"/>\n    </linearGradient>\n    <linearGradient id=\"darkChrome\" x1=\"0%\" y1=\"100%\" x2=\"100%\" y2=\"0%\">\n      <stop offset=\"0%\" stop-color=\"#090b10\"/>\n      <stop offset=\"50%\" stop-color=\"#3a4454\"/>\n      <stop offset=\"100%\" stop-color=\"#1c1f24\"/>\n    </linearGradient>\n\n    <!-- Fiery Gradients -->\n    <linearGradient id=\"fireGrad\" x1=\"0%\" y1=\"100%\" x2=\"0%\" y2=\"0%\">\n      <stop offset=\"0%\" stop-color=\"#8b0000\"/>\n      <stop offset=\"35%\" stop-color=\"#ff4500\"/>\n      <stop offset=\"70%\" stop-color=\"#ff8c00\"/>\n      <stop offset=\"100%\" stop-color=\"#ffd700\"/>\n    </linearGradient>\n    <radialGradient id=\"eyeGlow\" cx=\"50%\" cy=\"50%\" r=\"50%\">\n      <stop offset=\"0%\" stop-color=\"#ffffff\"/>\n      <stop offset=\"40%\" stop-color=\"#ff4500\"/>\n      <stop offset=\"100%\" stop-color=\"#8b0000\" stop-opacity=\"0\"/>\n    </radialGradient>\n\n    <!-- Magenta / Crimson Accent Gradient -->\n    <linearGradient id=\"magentaGrad\" x1=\"0%\" y1=\"0%\" x2=\"0%\" y2=\"100%\">\n      <stop offset=\"0%\" stop-color=\"#ff1493\"/>\n      <stop offset=\"50%\" stop-color=\"#c71585\"/>\n      <stop offset=\"100%\" stop-color=\"#4a0033\"/>\n    </linearGradient>\n\n    <!-- Halftone / Distressed Texture Pattern -->\n    <pattern id=\"grungeDots\" x=\"0\" y=\"0\" width=\"8\" height=\"8\" patternUnits=\"userSpaceOnUse\">\n      <circle cx=\"2\" cy=\"2\" r=\"1\" fill=\"#090B10\" opacity=\"0.3\"/>\n      <circle cx=\"6\" cy=\"6\" r=\"1.5\" fill=\"#090B10\" opacity=\"0.2\"/>\n    </pattern>\n  </defs>\n\n  <!-- BACKGROUND: TRANSPARENT (Garment #E8A2B8 shows through) -->\n\n  <!-- GRUNGE SPLATTERS &amp; SCRATCHES -->\n  <g id=\"grunge-layer\" fill=\"#090B10\">\n    <path d=\"M90,120 Q110,100 130,130 T160,110 Z\" opacity=\"0.7\"/>\n    <path d=\"M380,100 Q410,110 400,140 T430,120 Z\" opacity=\"0.6\"/>\n    <path d=\"M110,400 Q140,420 120,440 T90,410 Z\" opacity=\"0.8\"/>\n    <path d=\"M390,390 Q420,410 430,430 T370,440 Z\" opacity=\"0.7\"/>\n    <line x1=\"150\" y1=\"80\" x2=\"190\" y2=\"110\" stroke=\"#090B10\" stroke-width=\"3\" stroke-linecap=\"round\"/>\n    <line x1=\"330\" y1=\"90\" x2=\"370\" y2=\"70\" stroke=\"#090B10\" stroke-width=\"2\" stroke-linecap=\"round\"/>\n    <line x1=\"120\" y1=\"350\" x2=\"150\" y2=\"330\" stroke=\"#090B10\" stroke-width=\"4\" stroke-linecap=\"round\"/>\n    <line x1=\"370\" y1=\"350\" x2=\"350\" y2=\"380\" stroke=\"#090B10\" stroke-width=\"3\" stroke-linecap=\"round\"/>\n  </g>\n\n  <!-- BACKGROUND FLAMES &amp; AURA -->\n  <g id=\"back-flames\">\n    <path d=\"M256,420 C220,380 180,300 190,240 C200,190 230,160 256,120 C282,160 312,190 322,240 C332,300 292,380 256,420 Z\" fill=\"url(#fireGrad)\" opacity=\"0.9\"/>\n    <path d=\"M256,390 C230,350 200,280 215,220 C225,180 245,150 256,100 C267,150 287,180 297,220 C312,280 282,350 256,390 Z\" fill=\"url(#magentaGrad)\" opacity=\"0.8\"/>\n  </g>\n\n  <!-- METALLIC WINGS (Left &amp; Right) -->\n  <g id=\"wings\" stroke=\"#090B10\" stroke-width=\"4\" stroke-linejoin=\"bevel\">\n    <!-- Left Wing -->\n    <path d=\"M210,220 L130,160 L70,180 L40,140 L90,120 L50,80 L110,90 L80,40 L150,80 L140,130 L220,190 Z\" fill=\"url(#chrome)\"/>\n    <path d=\"M210,270 L120,240 L60,270 L30,230 L90,200 L60,160 L130,170 L110,120 L170,150 L160,200 L230,240 Z\" fill=\"url(#darkChrome)\"/>\n    <path d=\"M220,330 L140,320 L80,360 L50,320 L110,280 L90,240 L150,250 L140,200 L190,230 L180,280 L240,300 Z\" fill=\"url(#chrome)\"/>\n    <!-- Right Wing -->\n    <path d=\"M302,220 L382,160 L442,180 L472,140 L422,120 L462,80 L402,90 L432,40 L362,80 L372,130 L292,190 Z\" fill=\"url(#chrome)\"/>\n    <path d=\"M302,270 L392,240 L452,270 L482,230 L422,200 L452,160 L382,170 L402,120 L342,150 L352,200 L282,240 Z\" fill=\"url(#darkChrome)\"/>\n    <path d=\"M292,330 L372,320 L432,360 L462,320 L402,280 L422,240 L362,250 L372,200 L322,230 L332,280 L272,300 Z\" fill=\"url(#chrome)\"/>\n  </g>\n\n  <!-- CENTRAL SKULL / VULTURE HYBRID -->\n  <g id=\"skull-group\">\n    <!-- Jaw / Spine Base -->\n    <path d=\"M220,350 L256,390 L292,350 L280,310 L232,310 Z\" fill=\"#1c1f24\" stroke=\"#090B10\" stroke-width=\"4\"/>\n    <!-- Teeth -->\n    <path d=\"M236,310 L242,325 L248,310 L254,325 L260,310 L266,325 L272,310 L276,310 L256,290 L236,310 Z\" fill=\"#ffffff\" stroke=\"#090B10\" stroke-width=\"3\"/>\n    \n    <!-- Main Cranium -->\n    <path d=\"M200,240 C190,190 210,130 256,120 C302,130 322,190 312,240 C310,280 290,310 256,310 C222,310 202,280 200,240 Z\" fill=\"url(#chrome)\" stroke=\"#090B10\" stroke-width=\"5\" stroke-linejoin=\"round\"/>\n    \n    <!-- Cracks on Skull -->\n    <path d=\"M256,120 L250,170 L260,190 L245,220\" fill=\"none\" stroke=\"#090B10\" stroke-width=\"3\"/>\n    <path d=\"M290,160 L275,190 L285,210\" fill=\"none\" stroke=\"#090B10\" stroke-width=\"2.5\"/>\n\n    <!-- Eye Sockets (Fiery) -->\n    <path d=\"M230,190 C220,190 210,200 215,215 C220,230 240,230 245,215 C250,200 240,190 230,190 Z\" fill=\"#090B10\"/>\n    <ellipse cx=\"230\" cy=\"210\" rx=\"10\" ry=\"14\" fill=\"url(#eyeGlow)\"/>\n    <path d=\"M282,190 C292,190 302,200 297,215 C292,230 272,230 267,215 C262,200 272,190 282,190 Z\" fill=\"#090B10\"/>\n    <ellipse cx=\"282\" cy=\"210\" rx=\"10\" ry=\"14\" fill=\"url(#eyeGlow)\"/>\n\n    <!-- Vulture Beak Nose -->\n    <path d=\"M246,215 L266,215 L261,270 L256,290 L251,270 Z\" fill=\"#090B10\" stroke=\"#b0c4de\" stroke-width=\"2\"/>\n    <path d=\"M256,290 L268,260 L256,240 L244,260 Z\" fill=\"url(#darkChrome)\" stroke=\"#090B10\" stroke-width=\"2\"/>\n  </g>\n\n  <!-- FOREGROUND FORE-FLAMES &amp; EMBERS -->\n  <g id=\"fore-flames\">\n    <path d=\"M256,440 C210,390 170,330 185,270 C195,230 220,210 235,185 C235,230 210,260 225,310 C240,360 250,380 256,440 Z\" fill=\"url(#fireGrad)\" opacity=\"0.95\" stroke=\"#090B10\" stroke-width=\"2\"/>\n    <path d=\"M256,440 C302,390 342,330 327,270 C317,230 292,210 277,185 C277,230 302,260 287,310 C272,360 262,380 256,440 Z\" fill=\"url(#fireGrad)\" opacity=\"0.95\" stroke=\"#090B10\" stroke-width=\"2\"/>\n    <!-- Floating Embers -->\n    <circle cx=\"170\" cy=\"200\" r=\"5\" fill=\"#ffd700\"/>\n    <circle cx=\"342\" cy=\"180\" r=\"4\" fill=\"#ff4500\"/>\n    <circle cx=\"195\" cy=\"130\" r=\"3\" fill=\"#ff8c00\"/>\n    <circle cx=\"315\" cy=\"125\" r=\"6\" fill=\"#ffd700\"/>\n    <circle cx=\"256\" cy=\"90\" r=\"4\" fill=\"#ff1493\"/>\n  </g>\n\n  <!-- AGGRESSIVE THRASH METAL TYPOGRAPHY -->\n  <g id=\"typography\">\n    <!-- Top Arc Text: \"IRON VULTURES\" -->\n    <!-- Curved path definition for text -->\n    <path id=\"textPathTop\" d=\"M 70,110 C 130,30 382,30 442,110\" fill=\"none\"/>\n    <text font-family=\"'Impact', 'Arial Black', sans-serif\" font-size=\"52\" font-weight=\"900\" font-style=\"italic\" letter-spacing=\"3\" text-anchor=\"middle\">\n      <textPath href=\"#textPathTop\" startOffset=\"50%\" fill=\"url(#chrome)\" stroke=\"#090B10\" stroke-width=\"7\" paint-order=\"stroke fill\">\n        IRON VULTURES\n      </textPath>\n    </text>\n    <!-- Secondary inner shadow/glow text overlay -->\n    <text font-family=\"'Impact', 'Arial Black', sans-serif\" font-size=\"52\" font-weight=\"900\" font-style=\"italic\" letter-spacing=\"3\" text-anchor=\"middle\">\n      <textPath href=\"#textPathTop\" startOffset=\"50%\" fill=\"none\" stroke=\"#ff4500\" stroke-width=\"2\" stroke-dasharray=\"8 4\">\n        IRON VULTURES\n      </textPath>\n    </text>\n\n    <!-- Bottom Banner / Subtitle: \"THRASH METAL\" -->\n    <g transform=\"translate(256, 475)\">\n      <!-- Banner ribbon background -->\n      <polygon points=\"-160,-25 160,-25 185,0 160,25 -160,25 -185,0\" fill=\"#090B10\" stroke=\"url(#chrome)\" stroke-width=\"4\" stroke-linejoin=\"bevel\"/>\n      <polygon points=\"-150,-18 150,-18 165,0 150,18 -150,18 -165,0\" fill=\"#1c1f24\"/>\n      <!-- Subtitle Text -->\n      <text x=\"0\" y=\"8\" font-family=\"'Impact', 'Arial Black', sans-serif\" font-size=\"28\" font-weight=\"bold\" font-style=\"italic\" letter-spacing=\"6\" text-anchor=\"middle\" fill=\"url(#fireGrad)\" stroke=\"#090B10\" stroke-width=\"2\" paint-order=\"stroke fill\">\n        THRASH METAL\n      </text>\n    </g>\n  </g>\n\n  <!-- VINTAGE SCREENPRINT DISTRESS OVERLAY (Simulated Grunge/Scratch) -->\n  <g id=\"screenprint-distress\" fill=\"none\" stroke=\"#090B10\" stroke-width=\"1.5\" opacity=\"0.4\">\n    <path d=\"M100,150 L120,140 M140,250 L130,270 M200,80 L210,75 M310,90 L300,100 M400,200 L415,190 M380,310 L370,325 M150,380 L165,370 M220,410 L205,420\" />\n    <path d=\"M250,140 L260,135 M270,220 L265,230 M180,180 L190,175 M330,240 L340,230\" stroke-width=\"2.5\"/>\n  </g>",
        "mode": "ai_generated",
        "prompt": "camiseta rosa estonada com arte pesada de banda de heavy metal Iron Vultures com caveira flamejante, asas metálicas e tipografia thrash agressiva na frente",
        "emblemOffsetX": 0,
        "emblemOffsetY": 0
      },
      "exported_texture_path": "textures/mh_assets/asset_202_albedo.png",
      "file_hashes_sha256": {
        "mhclo": "7e4a2a16645cf6480b37ed5f5917732358ccafc0c519aa19eae6a507262df689",
        "obj": "90919c9a2f5fbc5e4ab217d6ec5a39d488f3f3dcc42e7b847384e34a583f781e",
        "mhmat": "54818e7aa5e71479d62c8ec5b41295f9d32f1e2152dd16ef3a84af7e5f434f7a",
        "diffuse": "b05796d5a393b03bbffc25fe03feb834d86ac53b984d69a6d23110cebbe427bd"
      },
      "urls": {
        "pageUrl": "https://www.makehumancommunity.org/node/202",
        "mhcloUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/114/1399910435/top_01.mhclo",
        "objUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/114/52852764/top_01.obj",
        "mhmatUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/114/974636255/top_01.mhmat",
        "diffuseUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/114/1777205120/wHITE02.PNG",
        "thumbUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/114/782751945/Top_01.thumb",
        "renderUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/114/721205823/Top_01_preview.JPG"
      }
    }
  ],
  "project_accessories": [],
  "morphology_studio": {
    "gender": "female",
    "height_m": 1.77,
    "head_scale": 1.05,
    "neck_length": 1.02,
    "neck_thickness": 0.88,
    "shoulder_width": 0.95,
    "chest_volume": 0.45,
    "bust_volume": 0.38,
    "waist_width": 0.7,
    "hip_width": 1.07,
    "glute_volume": 0.96,
    "arm_length": 1.05,
    "arm_thickness": 0.85,
    "leg_length": 1.12,
    "leg_thickness": 0.9,
    "hand_scale": 1,
    "foot_scale": 1,
    "muscle_definition": 0.45,
    "body_fat": 0.15,
    "posture_slouch": 0,
    "face_width": 0.92,
    "jaw_width": 0.82,
    "jaw_sharpness": 0.85,
    "chin_length": 0.95,
    "cheekbone_prominence": 0.9,
    "cheek_hollow": 0.1,
    "brow_ridge": 0.2,
    "eye_size": 1.25,
    "eye_spacing": 1,
    "eye_tilt": 0,
    "eye_shape_preset": "default",
    "eye_opening": 0,
    "eye_upper_lid": 0,
    "eye_lower_lid": 0,
    "eye_outer_corner": 0,
    "eye_inner_corner": 0,
    "eye_epicanthus": 0,
    "eye_fold_height": 0,
    "eye_fold_shape": 0,
    "eye_depth": 0,
    "eye_bags": 0,
    "eye_vertical_pos": 0,
    "nose_length": 0.88,
    "nose_width": 0.85,
    "nose_bridge": 0.9,
    "mouth_width": 0.9,
    "lip_fullness": 1,
    "ear_size": 1,
    "ear_pointiness": 0,
    "snout_projection": 0,
    "underbite_jaw": 0,
    "torso_hunch": 0,
    "beast_legs": 0,
    "claw_length": 0,
    "cartoon_taper": 0.4,
    "skin_hex": "#E8C2A6",
    "hair_hex": "#2B2623",
    "hair_accent_hex": "#3E332D",
    "hair_highlight_pattern": "mechas",
    "hair_highlight_intensity": 0.75,
    "hair_style": "bald",
    "hair_volume": 1,
    "eye_left_hex": "#ff00f7",
    "eye_right_hex": "#ff00f7",
    "eye_left_pack": "system_eye_materials01",
    "eye_left_texture": "grey_steel_eye.png",
    "eye_right_pack": "system_eye_materials01",
    "eye_right_texture": "grey_steel_eye.png",
    "eye_iris_disc_pct": 52,
    "underwear_hex": "#CCCCCC",
    "underwear_style": "none",
    "facial_scar": 0,
    "facial_hair": 0,
    "eyeliner_intensity": 0,
    "noir_ink_crevice": 0.5
  },
  "morphology_mpfb2_map": [
    {
      "studio_key": "gender",
      "studio_value": "female",
      "status": "mpfb_macro",
      "mpfb_parameter": "macrodetails/Gender (0=female, 1=male)",
      "mpfb_value": "0.00"
    },
    {
      "studio_key": "height_m",
      "studio_value": 1.77,
      "status": "mpfb_macro",
      "mpfb_parameter": "macrodetails-height/Height",
      "mpfb_value": "0.561 (177 cm)"
    },
    {
      "studio_key": "muscle_definition",
      "studio_value": 0.45,
      "status": "mpfb_macro",
      "mpfb_parameter": "macrodetails-universal/Muscle",
      "mpfb_value": "0.450"
    },
    {
      "studio_key": "body_fat",
      "studio_value": 0.15,
      "status": "mpfb_macro",
      "mpfb_parameter": "macrodetails-universal/Weight",
      "mpfb_value": "0.313"
    },
    {
      "studio_key": "bust_volume",
      "studio_value": 0.38,
      "status": "mpfb_macro",
      "mpfb_parameter": "breast/BreastSize (somente feminino)",
      "mpfb_value": "0.380"
    },
    {
      "studio_key": "leg_length",
      "studio_value": 1.12,
      "status": "mpfb_macro",
      "mpfb_parameter": "macrodetails-proportions/BodyProportions + legs/legs-scale-vert",
      "mpfb_value": "0.632 (delta 0.43)"
    },
    {
      "studio_key": "shoulder_width",
      "studio_value": 0.95,
      "status": "mpfb_target",
      "mpfb_parameter": "shoulders/shoulders-dist-decr|incr",
      "mpfb_value": "-0.179"
    },
    {
      "studio_key": "chest_volume",
      "studio_value": 0.45,
      "status": "mpfb_target",
      "mpfb_parameter": "torso/torso-scale-horiz + torso/torso-scale-depth",
      "mpfb_value": "-1.000"
    },
    {
      "studio_key": "waist_width",
      "studio_value": 0.7,
      "status": "mpfb_target",
      "mpfb_parameter": "stomach/stomach-waist-decr|incr",
      "mpfb_value": "-0.857"
    },
    {
      "studio_key": "hip_width",
      "studio_value": 1.07,
      "status": "mpfb_target",
      "mpfb_parameter": "hip/hip-scale-horiz-decr|incr",
      "mpfb_value": "0.167"
    },
    {
      "studio_key": "glute_volume",
      "studio_value": 0.96,
      "status": "mpfb_target",
      "mpfb_parameter": "buttocks/buttocks-volume-decr|incr",
      "mpfb_value": "-0.114"
    },
    {
      "studio_key": "arm_length",
      "studio_value": 1.05,
      "status": "mpfb_target",
      "mpfb_parameter": "armslegs/upperarm-length + lowerarm-length",
      "mpfb_value": "0.200"
    },
    {
      "studio_key": "arm_thickness",
      "studio_value": 0.85,
      "status": "mpfb_target",
      "mpfb_parameter": "armslegs/upperarm-scale-depth + lowerarm-scale-depth",
      "mpfb_value": "-0.500"
    },
    {
      "studio_key": "leg_thickness",
      "studio_value": 0.9,
      "status": "mpfb_target",
      "mpfb_parameter": "armslegs/upperleg-scale-depth + lowerleg-scale-depth",
      "mpfb_value": "-0.333"
    },
    {
      "studio_key": "hand_scale",
      "studio_value": 1,
      "status": "mpfb_target",
      "mpfb_parameter": "armslegs/l-hand-scale + r-hand-scale",
      "mpfb_value": "0.000"
    },
    {
      "studio_key": "foot_scale",
      "studio_value": 1,
      "status": "mpfb_target",
      "mpfb_parameter": "armslegs/l-foot-scale + r-foot-scale",
      "mpfb_value": "0.000"
    },
    {
      "studio_key": "neck_length",
      "studio_value": 1.02,
      "status": "mpfb_target",
      "mpfb_parameter": "neck/neck-scale-vert-decr|incr",
      "mpfb_value": "0.057"
    },
    {
      "studio_key": "neck_thickness",
      "studio_value": 0.88,
      "status": "mpfb_target",
      "mpfb_parameter": "neck/neck-scale-horiz + neck-scale-depth",
      "mpfb_value": "-0.429"
    },
    {
      "studio_key": "head_scale",
      "studio_value": 1.05,
      "status": "mpfb_target",
      "mpfb_parameter": "head/head-scale-decr|incr",
      "mpfb_value": "0.119"
    },
    {
      "studio_key": "face_width",
      "studio_value": 0.92,
      "status": "mpfb_target",
      "mpfb_parameter": "head/head-scale-horiz-decr|incr",
      "mpfb_value": "-0.320"
    },
    {
      "studio_key": "jaw_width",
      "studio_value": 0.82,
      "status": "mpfb_target",
      "mpfb_parameter": "chin/chin-jaw-width-decr|incr",
      "mpfb_value": "-0.514"
    },
    {
      "studio_key": "jaw_sharpness",
      "studio_value": 0.85,
      "status": "mpfb_target",
      "mpfb_parameter": "head/head-angular-in|out",
      "mpfb_value": "0.700"
    },
    {
      "studio_key": "chin_length",
      "studio_value": 0.95,
      "status": "mpfb_target",
      "mpfb_parameter": "chin/chin-height-decr|incr",
      "mpfb_value": "-0.143"
    },
    {
      "studio_key": "cheekbone_prominence",
      "studio_value": 0.9,
      "status": "mpfb_target",
      "mpfb_parameter": "cheek/l-cheek-bones-decr|incr + r-cheek-bones",
      "mpfb_value": "0.810"
    },
    {
      "studio_key": "cheek_hollow",
      "studio_value": 0.1,
      "status": "mpfb_target",
      "mpfb_parameter": "cheek/l-cheek-inner-decr + r-cheek-inner-decr",
      "mpfb_value": "-0.100"
    },
    {
      "studio_key": "brow_ridge",
      "studio_value": 0.2,
      "status": "mpfb_target",
      "mpfb_parameter": "forehead/forehead-trans-forward",
      "mpfb_value": "-0.300"
    },
    {
      "studio_key": "eye_size",
      "studio_value": 1.25,
      "status": "mpfb_target",
      "mpfb_parameter": "eyes/l-eye-scale + r-eye-scale",
      "mpfb_value": "0.455"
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
      "studio_value": 0,
      "status": "mpfb_target",
      "mpfb_parameter": "eyes/l-eye-corner1-up|down + r-eye-corner1-up|down",
      "mpfb_value": "0.000"
    },
    {
      "studio_key": "eye_opening",
      "studio_value": 0,
      "status": "mpfb_target",
      "mpfb_parameter": "eyes/l-eye-height1-decr|incr + r-eye-height1-decr|incr",
      "mpfb_value": "0.000"
    },
    {
      "studio_key": "eye_upper_lid",
      "studio_value": 0,
      "status": "mpfb_target",
      "mpfb_parameter": "eyes/l-eye-height2-decr|incr + r-eye-height2-decr|incr",
      "mpfb_value": "0.000"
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
      "studio_value": 0,
      "status": "mpfb_target",
      "mpfb_parameter": "eyes/l-eye-corner1-down|up + r-eye-corner1-down|up",
      "mpfb_value": "0.000"
    },
    {
      "studio_key": "eye_inner_corner",
      "studio_value": 0,
      "status": "mpfb_target",
      "mpfb_parameter": "eyes/l-eye-corner2-down|up + r-eye-corner2-down|up",
      "mpfb_value": "0.000"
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
      "studio_value": 0,
      "status": "mpfb_target",
      "mpfb_parameter": "eyes/l-eye-push1-in|out + r-eye-push1-in|out",
      "mpfb_value": "0.000"
    },
    {
      "studio_key": "eye_bags",
      "studio_value": 0,
      "status": "mpfb_target",
      "mpfb_parameter": "eyes/l-eye-bag-incr + eye-bag-out (L/R)",
      "mpfb_value": "0.000"
    },
    {
      "studio_key": "eye_vertical_pos",
      "studio_value": 0,
      "status": "mpfb_target",
      "mpfb_parameter": "eyes/l-eye-trans-down|up + r-eye-trans-down|up",
      "mpfb_value": "0.000"
    },
    {
      "studio_key": "nose_length",
      "studio_value": 0.88,
      "status": "mpfb_target",
      "mpfb_parameter": "nose/nose-scale-vert-decr|incr",
      "mpfb_value": "-0.343"
    },
    {
      "studio_key": "nose_width",
      "studio_value": 0.85,
      "status": "mpfb_target",
      "mpfb_parameter": "nose/nose-scale-horiz-decr|incr",
      "mpfb_value": "-0.429"
    },
    {
      "studio_key": "nose_bridge",
      "studio_value": 0.9,
      "status": "mpfb_target",
      "mpfb_parameter": "nose/nose-hump-decr|incr",
      "mpfb_value": "0.800"
    },
    {
      "studio_key": "mouth_width",
      "studio_value": 0.9,
      "status": "mpfb_target",
      "mpfb_parameter": "mouth/mouth-scale-horiz-decr|incr",
      "mpfb_value": "-0.333"
    },
    {
      "studio_key": "lip_fullness",
      "studio_value": 1,
      "status": "mpfb_target",
      "mpfb_parameter": "mouth/mouth-upperlip-volume + mouth-lowerlip-volume",
      "mpfb_value": "0.000"
    },
    {
      "studio_key": "ear_size",
      "studio_value": 1,
      "status": "mpfb_target",
      "mpfb_parameter": "ears/l-ear-scale + r-ear-scale",
      "mpfb_value": "0.000"
    },
    {
      "studio_key": "ear_pointiness",
      "studio_value": 0,
      "status": "mpfb_target",
      "mpfb_parameter": "ears/l-ear-shape-pointed + r-ear-shape-pointed",
      "mpfb_value": "0.000"
    },
    {
      "studio_key": "posture_slouch",
      "studio_value": 0,
      "status": "studio_only",
      "mpfb_parameter": "— (sem target MPFB2)",
      "mpfb_value": "N/A"
    },
    {
      "studio_key": "noir_ink_crevice",
      "studio_value": 0.5,
      "status": "studio_only",
      "mpfb_parameter": "— (sem target MPFB2)",
      "mpfb_value": "N/A"
    },
    {
      "studio_key": "facial_hair",
      "studio_value": 0,
      "status": "studio_only",
      "mpfb_parameter": "— (usar asset .mhclo hm09 ou textura de pele)",
      "mpfb_value": "N/A"
    },
    {
      "studio_key": "eyeliner_intensity",
      "studio_value": 0,
      "status": "studio_only",
      "mpfb_parameter": "— (overlay de textura facial)",
      "mpfb_value": "N/A"
    },
    {
      "studio_key": "facial_scar",
      "studio_value": 0,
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
    "frown_anger": 0,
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
    "azimuthDeg": -108,
    "elevationDeg": 32,
    "intensity": 1.15,
    "color": "#ffa42e",
    "ambientIntensity": 0.42,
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
      "Flashlight_Search",
      "Walk_Feminine_Catwalk",
      "Exhausted_Injured_Walk",
      "Turn_Look_Behind",
      "Running_Vault",
      "Prone_Crawl",
      "Ledge_Hang_Shimmy",
      "Ledge_Pull_Up",
      "Swim_Tread_Water",
      "Hard_Landing",
      "Melee_Roundhouse_Kick",
      "Melee_Uppercut_Finisher",
      "Melee_Spinning_Back_Kick",
      "Combat_Block_Guard",
      "Combat_Dodge_Step",
      "Combat_Taunt_Challenge",
      "Pose_JoJo_Menacing",
      "Pose_JoJo_Hand_Face",
      "Pose_JoJo_Back_Arch",
      "Pose_Fashion_Runway_Hip",
      "Pose_Fighting_Victory",
      "Pose_Fashion_Vogue_Frame",
      "Weapon_Reload",
      "Cover_Peek_Shoot",
      "Heavy_Axe_Swing",
      "Stealth_Takedown",
      "Ride_Motorcycle",
      "Pilot_Boat_Helm",
      "Interact_Pickup_Door",
      "Talk_Gesture"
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
# Exemplo Godot 4.8 (GDScript) — Aplicar uuh_noir_toon.gdshader + contorno em lucrecia_v2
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
