# Ficha Técnica Verificável — VAMPIRE_GIRL

> Documento técnico portável e verificável gerado pelo **Goblin Model Studio** para replicação determinística no pipeline **Blender 5.3 + MPFB2 + Godot 4.8 (`gl_compatibility`)**.

> **Validação de Target/Encaixe 3D:** 10/10 peça(s) com **Encaixe OK** no preview baricêntrico `.mhclo` · Estatística de basemesh (informativa): `0× hm09`, `10× hm08` · Malhas-fonte suspeitas: `2`.

## 1. Identidade, Gênero & Base 3D

| Campo | Valor |
| :--- | :--- |
| **Nome do Personagem / Projeto** | VAMPIRE_GIRL |
| **Código do Projeto** | `proj_1798343991161` |
| **Gênero do Modelo** | **Mulher** (`female`) · MPFB2 `Gender = 0.00` |
| **Altura Total** | 1.70 m (170 cm) |
| **Família Anatômica** | Cartoon Estilizado (Sea of Thieves) (`cartoon_stylized`) |
| **Estilo de Arte** | `eastern_anime` |
| **Pipeline Alvo** | Blender 5.3 + MPFB2 (`hm09`) + godot_4_8 (`gl_compatibility`) |
| **Malha Base 3D** | MakeHuman / MPFB2 Base Oficial (CC0 · 19.158 vértices · 53 ossos) — https://github.com/makehumancommunity/makehuman |
| **Cor da Pele** | `#E6BFAA` |
| **Roupa Base (Somente Preview)** | Sem Roupa Base (Pele Pura) (`none`) · Cor `#929292` — _sem malha externa_ |
| **Exportado em (UTC)** | `2026-12-27T05:43:46.279Z` |

## 2. Olhos — Packs MPFB2 Reais & Heterocromia Calibrada por Disco

- **Heterocromia (1 olho de cada cor/textura):** Não (mesmo material em ambos os olhos)
- **Calibração do Disco da Íris:** **`52%`** do diâmetro visível do globo ocular → **`245 px`** em textura `1024×1024` (referência validada: `52%` = `245 px` com esclera visível nos cantos e pupila preto puro `#040406`).
- **URL Oficial dos Asset Packs MPFB2:** https://www.makehumancommunity.org/content/asset_packs.html

| Olho | Malha | Pack MPFB2 | Textura / `.mhmat` | Cor Alvo (Hex) | Disco Íris (%) | Diâmetro em 1024² |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Olho Esquerdo** | `eye_l` | `system_eye_materials01` | `grey_steel_eye.png` / `grey_steel_eye.mhmat` | `#EF4444` | `52%` | `245 px` |
| **Olho Direito** | `eye_r` | `system_eye_materials01` | `grey_steel_eye.png` / `grey_steel_eye.mhmat` | `#EF4444` | `52%` | `245 px` |

### 2.0 Material Ocular Custom & Emissão (Monstros / Godot 4.8)

- **Preset / Material:** **Olho demoníaco com esclera obsidiana e íris vermelha em brasa.** (`pupil: vertical_slit` · `iris: cracked_ember` · esclera `#0D080A` · anel/detalhe `#FCA5A5` · rough `0.08`)
- **Emissão / Brilho Ocular:** **ATIVO** — intensidade `2.60` · Olho Esq. `#FF1E1E` · Olho Dir. `#FF1E1E` (exportado com `emissiveMap` + `KHR_materials_emissive_strength` no `.glb`)

### 2.1 Formato dos Olhos (Targets Oficiais MakeHuman CC0 — `eyes/*.target`)

- **Preset de Formato dos Olhos:** **Padrão MakeHuman** (`default`)
- _Usando formato padrão neutro do MakeHuman (todos os deltas `eyes/*.target` em `0.000`)._

## 3. Cabelo / Penteado

- **Origem:** Asset 3D MakeHuman Community (`.mhclo` + `.obj`)
- **Nome:** Elvs lady Hippy Hair1
- **Código (MakeHuman NID):** `1812`
- **Basemesh (selo informativo `.mhclo`):** `hm08`
- **Status do Target / Encaixe no Preview 3D:** **Encaixe OK ✓**
- **Qualidade da Malha-Fonte (`.obj`):** **regular**
- **Autor:** Elvaerwyn
- **Licença:** CC-BY
- **Estatísticas da Malha-Fonte (`.obj`):** `4001` vértices · `2510` faces · `5020` tris
  - **BBox (X/Y/Z em unidades `.obj`):** X:[-1.38, 1.17] (Δ2.55) · Y:[1.52, 8.04] (Δ6.52) · Z:[-1.36, 1.88] (Δ3.24)
  - **Arestas (`.obj`):** mediana `0.1279` · máxima `0.3797` (`2.97×` mediana) · **`1.63%` acima de 2× mediana**
- **Cor Alvo Escolhida:** `#18181B` (Tint Multiplicativo)
- **Média do Difuso Original:** `#B07946` · RGB `[0.689, 0.474, 0.274]` (fonte: `png_pixels`)
- **Multiplicador RGB (Tint p/ Blender/Godot):** `[0.137, 0.198, 0.387]` → `Color(0.137, 0.198, 0.387, 1.0)`
- **Página Oficial (NID):** https://www.makehumancommunity.org/node/1812
- **URL `.mhclo`:** http://files.makehumancommunity.org/sites/default/files/clothes/2512/254310788/elvs_ladies_hippyhair1.mhclo · SHA-256: `7b8ed1ec933582311c780319cd54889efcf7b0ccc605d4ff0e5c7a06c46ebd40`
- **URL `.obj`:** http://files.makehumancommunity.org/sites/default/files/clothes/2512/628982353/elvs_ladies_hippyhair1.obj · SHA-256: `9e1ceaa40b62e40237e758611876b90f6323f2c5893acd508910bff2d31e4b28`
- **URL `.mhmat`:** http://files.makehumancommunity.org/sites/default/files/clothes/2512/1564967817/elvs_ladies_hippyhair1.mhmat · SHA-256: `f28113b59eecbe328029d3e54362711b81ea0f3aa07d20f83987ba0ea55dd5a2`
- **URL Difuso:** http://files.makehumancommunity.org/sites/default/files/clothes/2512/309982720/hairtex1.png · SHA-256: `e6857e7bfbc5eb9f36622b5a734f1c421bf2a26b2105e5db8e2c44b1ad068478`

## 4. Roupas, Calçados & Acessórios MakeHuman (Target 3D, Estatísticas `.obj`, SHA-256 & Tint RGB)

### Tabela Resumo de Todos os Assets MakeHuman Equipados

| Slot | Nome | NID | Basemesh (info) | Status Target (Preview 3D) | Malha-Fonte (`.obj`) | Autor | Licença | Tris | Cor Alvo | Tint Multiplicativo RGB |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | ---: | :--- | :--- |
| Cabelo / Penteado | Elvs lady Hippy Hair1 | `1812` | `hm08` | **Encaixe OK ✓** | regular | Elvaerwyn | CC-BY | `5020` | `#18181B` | `[0.137, 0.198, 0.387]` |
| Sobrancelhas | Stylized Eyebrows A (espessa / reta toon — low-poly 3D) | `3459` | `hm08` | **Encaixe OK ✓** | regular | WojackOWL | CC-BY | `400` | `#1C1E24` | `[0.219, 0.234, 0.281]` |
| Calça / Saia | Short jeans (female) | `392` | `hm08` | **Encaixe OK ✓** | regular | punkduck | CC-BY | `2112` | `#1C1C1E` | `[0.412, 0.379, 0.311]` |
| Calçado / Botas | Floppy Overknee Shoes | `2803` | `hm08` | **Encaixe OK ✓** | regular | Cortu | CC0 | `3128` | `#121212` | `[0.525, 0.775, 0.854]` |
| Blusa / Camisa | heart_shirt | `2949` | `hm08` | **Encaixe OK ✓** | ⚠ malha suspeita — testar no preview | JALdMIC | CC-BY | `900` | `#121212` | `[0.11, 0.11, 0.11]` |
| Casaco / Jaqueta | Elvs Long Cardigan1 | `1958` | `hm08` | **Encaixe OK ✓** | regular | Elvaerwyn | CC-BY | `10227` | `#121212` | `[0.166, 0.677, 0.714]` |
| Acessório | Elvs Circle Chain Anklet1 | `2587` | `hm08` | **Encaixe OK ✓** | regular | Elvaerwyn | CC-BY | `13200` | `#808080` | `[0.719, 0.825, 1.281]` |
| Acessório | Leather bracelet | `2552` | `hm08` | **Encaixe OK ✓** | regular | culturalibre | CC-BY | `12884` | `#E2E8F0` | `[0.886, 0.91, 0.941]` |
| Acessório | spike collar | `971` | `hm08` | **Encaixe OK ✓** | regular | punkduck | CC-BY | `4232` | `#E5E7EB` | `[3.282, 3.317, 3.381]` |
| Acessório | male classic jeans (belt) | `1656` | `hm08` | **Encaixe OK ✓** | ⚠ malha suspeita — testar no preview | punkduck | CC-BY | `1020` | `#1A1A1A` | `[0.896, 1.168, 1.245]` |

### Manifesto Completo de Target 3D, Estatísticas `.obj`, URLs, SHA-256 & Tint por Peça

#### Sobrancelhas — Stylized Eyebrows A (espessa / reta toon — low-poly 3D) (`NID: 3459`)
- **Status do Target / Encaixe no Preview 3D:** **Encaixe OK ✓**
  - **Métricas Pós-Fit (metros):** BBox `0.12×0.02×0.03 m` · aresta med `0.34 cm` · máx `0.59 cm` · `>2×med: 0%` · penetração corpo `0%` · tris degenerados `0%`
- **Basemesh (selo informativo `.mhclo`):** `hm08`
- **Autor:** WojackOWL · **Licença:** CC-BY · **z_depth:** `50`
- **Qualidade da Malha-Fonte (`.obj`):** **regular**
- **Estatísticas da Malha-Fonte (`.obj`):** `204` vértices · `200` faces · `400` triângulos
  - **BBox (X/Y/Z em unidades `.obj`):** X:[-0.05, 0.05] (Δ0.10) · Y:[1.56, 1.57] (Δ0.01) · Z:[0.12, 0.14] (Δ0.03)
  - **Comprimento de Arestas (`.obj`):** mediana `0.0022` · máxima `0.0045` (`2.08×` mediana) · **`1.5%` de arestas acima de 2× a mediana**
- **Cor Alvo Escolhida:** `#1C1E24` (Tint Multiplicativo)
- **Material / Textura IA:** `metal` · Rugosidade `0.22` · Metálico `0.95` · PNG gerado: `textures/mh_assets/asset_3459_albedo.png`
- **Média do Difuso Original:** `#808080` · RGB `[0.502, 0.502, 0.502]` (fonte: `mhmat_diffuse_color`)
- **Multiplicador RGB (Tint):** `[0.219, 0.234, 0.281]` → Godot: `Color(0.219, 0.234, 0.281, 1.0)`
- **Página NID:** https://www.makehumancommunity.org/node/3459
- **Arquivo `.mhclo`:** http://files.makehumancommunity.org/sites/default/files/clothes/8124/985429405/Stylized_Eyebrows.mhclo
  - **SHA-256 (`.mhclo`):** `554a58c4b9b58a06afc2325f627894e3d084a25eeea9841b9c0bbf25bf32280f`
- **Arquivo `.obj`:** http://files.makehumancommunity.org/sites/default/files/clothes/8124/404607995/Stylized_Eyebrows.obj
  - **SHA-256 (`.obj`):** `32a34952f11d8749fd288e8b9774b8eea554f186c58b9f85b30bb2ddc9d599f8`
- **Arquivo `.mhmat`:** http://files.makehumancommunity.org/sites/default/files/clothes/8124/190940088/Stylized_Eyebrows.mhmat
  - **SHA-256 (`.mhmat`):** `f69b61ea9f3c06e4204becabcbea4ca2ef840e11b7692b8427dc3f622072f7ff`
- **Textura Difusa:** — (material sem textura difusa externa)

#### Calça / Saia — Short jeans (female) (`NID: 392`)
- **Status do Target / Encaixe no Preview 3D:** **Encaixe OK ✓**
  - **Métricas Pós-Fit (metros):** BBox `0.38×0.29×0.23 m` · aresta med `2.04 cm` · máx `5.44 cm` · `>2×med: 6.16%` · penetração corpo `0.09%` · tris degenerados `0%`
- **Basemesh (selo informativo `.mhclo`):** `hm08`
- **Autor:** punkduck · **Licença:** CC-BY · **z_depth:** `50`
- **Qualidade da Malha-Fonte (`.obj`):** **regular**
- **Estatísticas da Malha-Fonte (`.obj`):** `1302` vértices · `1056` faces · `2112` triângulos
  - **BBox (X/Y/Z em unidades `.obj`):** X:[-1.95, 1.95] (Δ3.90) · Y:[-1.39, 1.39] (Δ2.78) · Z:[-0.99, 1.47] (Δ2.46)
  - **Comprimento de Arestas (`.obj`):** mediana `0.1663` · máxima `0.4665` (`2.8×` mediana) · **`7.74%` de arestas acima de 2× a mediana**
- **Cor Alvo Escolhida:** `#1C1C1E` (Tint Multiplicativo)
- **Material / Textura IA:** `denim` · Rugosidade `0.85` · Metálico `0.00` · PNG gerado: `textures/mh_assets/asset_392_albedo.png`
- **Média do Difuso Original:** `#444A60` · RGB `[0.267, 0.29, 0.378]` (fonte: `png_pixels`)
- **Multiplicador RGB (Tint):** `[0.412, 0.379, 0.311]` → Godot: `Color(0.412, 0.379, 0.311, 1.0)`
- **Página NID:** https://www.makehumancommunity.org/node/392
- **Arquivo `.mhclo`:** http://files.makehumancommunity.org/sites/default/files/clothes/1665/147489842/shortjeans.mhclo
  - **SHA-256 (`.mhclo`):** `6afa0d2ebae71ebf9192f42daa3b05a0e028bdf2c8ce37374e83981375d533d2`
- **Arquivo `.obj`:** http://files.makehumancommunity.org/sites/default/files/clothes/1665/1644928139/shortjeans.obj
  - **SHA-256 (`.obj`):** `413bae6f903f921890a2f2146875fa742136755dfa34cde3568986db2c68ad63`
- **Arquivo `.mhmat`:** http://files.makehumancommunity.org/sites/default/files/clothes/1665/845041274/shortjeans.mhmat
  - **SHA-256 (`.mhmat`):** `808fda20ac69c7f68d49701ebd5b7310969ddc663021fb06e2423caf624ff508`
- **Textura Difusa:** http://files.makehumancommunity.org/sites/default/files/clothes/1665/1779800900/shortjeans.png
  - **SHA-256 (difuso):** `acc013ef052e8b89d5afbce1818f50b0a77382a926fcacc0dad680a5939f6093`

#### Calçado / Botas — Floppy Overknee Shoes (`NID: 2803`)
- **Status do Target / Encaixe no Preview 3D:** **Encaixe OK ✓**
  - **Métricas Pós-Fit (metros):** BBox `0.47×0.62×0.25 m` · aresta med `1.80 cm` · máx `6.04 cm` · `>2×med: 9.93%` · penetração corpo `0%` · tris degenerados `0%`
- **Basemesh (selo informativo `.mhclo`):** `hm08`
- **Autor:** Cortu · **Licença:** CC0 · **z_depth:** `50`
- **Qualidade da Malha-Fonte (`.obj`):** **regular**
- **Estatísticas da Malha-Fonte (`.obj`):** `1586` vértices · `1564` faces · `3128` triângulos
  - **BBox (X/Y/Z em unidades `.obj`):** X:[-2.26, 2.26] (Δ4.52) · Y:[-8.33, -2.57] (Δ5.76) · Z:[-0.46, 2.07] (Δ2.52)
  - **Comprimento de Arestas (`.obj`):** mediana `0.1555` · máxima `0.4841` (`3.11×` mediana) · **`7.31%` de arestas acima de 2× a mediana**
- **Cor Alvo Escolhida:** `#121212` (Tint Multiplicativo)
- **Material / Textura IA:** `cloth` · Rugosidade `0.85` · Metálico `0.00` · PNG gerado: `textures/mh_assets/asset_2803_albedo.png`
- **Média do Difuso Original:** `#221715` · RGB `[0.135, 0.091, 0.083]` (fonte: `png_pixels`)
- **Multiplicador RGB (Tint):** `[0.525, 0.775, 0.854]` → Godot: `Color(0.525, 0.775, 0.854, 1.0)`
- **Página NID:** https://www.makehumancommunity.org/node/2803
- **Arquivo `.mhclo`:** http://files.makehumancommunity.org/sites/default/files/clothes/4298/1852998971/floppy_overknee_shoe.mhclo
  - **SHA-256 (`.mhclo`):** `847421d4ba77173ccdda43474797d1c09a7123ae2b0cb482919e4b1c50287134`
- **Arquivo `.obj`:** http://files.makehumancommunity.org/sites/default/files/clothes/4298/189872066/floppy_overknee_shoe.obj
  - **SHA-256 (`.obj`):** `be1359b7cad1750d509d79cb33d016ed1611ef3bdd16ca5a72e630f8a285a76c`
- **Arquivo `.mhmat`:** http://files.makehumancommunity.org/sites/default/files/clothes/4298/1282506656/floppy_overknee_shoe.mhmat
  - **SHA-256 (`.mhmat`):** `3e73704772d2f57a9ccd62a01e24aa3325a4e2b4fdb25f3da54ef5ca4e2a48f3`
- **Textura Difusa:** http://files.makehumancommunity.org/sites/default/files/clothes/4298/1251977354/floppy_overknee_shoe_diff.png
  - **SHA-256 (difuso):** `97b69480fc4f9ac5b85e1983f93cfc1e293fbb5c8ba1f5c394ece0d561bf8399`

#### Blusa / Camisa — heart_shirt (`NID: 2949`)
- **Status do Target / Encaixe no Preview 3D:** **Encaixe OK ✓**
  - **Métricas Pós-Fit (metros):** BBox `0.29×0.28×0.23 m` · aresta med `2.10 cm` · máx `4.85 cm` · `>2×med: 0.89%` · penetração corpo `0%` · tris degenerados `0%`
- **Basemesh (selo informativo `.mhclo`):** `hm08`
- **Autor:** JALdMIC · **Licença:** CC-BY · **z_depth:** `69`
- **Qualidade da Malha-Fonte (`.obj`):** **⚠ malha suspeita — testar no preview** — BBox fora do espaço do corpo (X:[-1.6,1.6] Y:[11.1,14.0] Z:[-0.8,1.6])
- **Estatísticas da Malha-Fonte (`.obj`):** `512` vértices · `450` faces · `900` triângulos
  - **BBox (X/Y/Z em unidades `.obj`):** X:[-1.64, 1.64] (Δ3.28) · Y:[11.09, 13.96] (Δ2.87) · Z:[-0.80, 1.56] (Δ2.36)
  - **Comprimento de Arestas (`.obj`):** mediana `0.1938` · máxima `0.4693` (`2.42×` mediana) · **`0.83%` de arestas acima de 2× a mediana**
- **Cor Alvo Escolhida:** `#121212` (Tint Multiplicativo)
- **Material / Textura IA:** `cloth` · Rugosidade `0.85` · Metálico `0.00` · PNG gerado: `textures/mh_assets/asset_2949_albedo.png`
- **Média do Difuso Original:** `#A3A3A3` · RGB `[0.639, 0.639, 0.639]` (fonte: `mhmat_diffuse_color`)
- **Multiplicador RGB (Tint):** `[0.11, 0.11, 0.11]` → Godot: `Color(0.110, 0.110, 0.110, 1.0)`
- **Página NID:** https://www.makehumancommunity.org/node/2949
- **Arquivo `.mhclo`:** http://files.makehumancommunity.org/sites/default/files/clothes/6992/385948471/heart_shirt.mhclo
  - **SHA-256 (`.mhclo`):** `2c76399c90b0bafb41ae4199a57a78dd81190aa90bd6d4b6bee2a0bfa797b2c7`
- **Arquivo `.obj`:** http://files.makehumancommunity.org/sites/default/files/clothes/6992/1643981261/heart_shirt.obj
  - **SHA-256 (`.obj`):** `95e48148340e263b7e020d8f2d9314f613c09eae4ac3e8e4e0db877ebb3f54a7`
- **Arquivo `.mhmat`:** http://files.makehumancommunity.org/sites/default/files/clothes/6992/1835370557/heart_shirt.mhmat
  - **SHA-256 (`.mhmat`):** `c6ac23ca5b812ecaa76a45b08daba71d2699fff62989f1af9271e8c8d53dff10`
- **Textura Difusa:** — (material sem textura difusa externa)

#### Casaco / Jaqueta — Elvs Long Cardigan1 (`NID: 1958`)
- **Status do Target / Encaixe no Preview 3D:** **Encaixe OK ✓**
  - **Métricas Pós-Fit (metros):** BBox `0.94×1.12×0.36 m` · aresta med `1.58 cm` · máx `5.38 cm` · `>2×med: 0.33%` · penetração corpo `0%` · tris degenerados `0%`
- **Basemesh (selo informativo `.mhclo`):** `hm08`
- **Autor:** Elvaerwyn · **Licença:** CC-BY · **z_depth:** `55`
- **Qualidade da Malha-Fonte (`.obj`):** **regular**
- **Estatísticas da Malha-Fonte (`.obj`):** `5289` vértices · `10227` faces · `10227` triângulos
  - **BBox (X/Y/Z em unidades `.obj`):** X:[-4.68, 4.69] (Δ9.38) · Y:[-5.27, 5.39] (Δ10.65) · Z:[-1.19, 2.21] (Δ3.40)
  - **Comprimento de Arestas (`.obj`):** mediana `0.1543` · máxima `0.5579` (`3.62×` mediana) · **`0.36%` de arestas acima de 2× a mediana**
- **Cor Alvo Escolhida:** `#121212` (Tint Multiplicativo)
- **Material / Textura IA:** `cloth` · Rugosidade `0.78` · Metálico `0.00` · PNG gerado: `textures/mh_assets/asset_1958_albedo.png`
- **Média do Difuso Original:** `#6D1B19` · RGB `[0.426, 0.104, 0.099]` (fonte: `png_pixels`)
- **Multiplicador RGB (Tint):** `[0.166, 0.677, 0.714]` → Godot: `Color(0.166, 0.677, 0.714, 1.0)`
- **Página NID:** https://www.makehumancommunity.org/node/1958
- **Arquivo `.mhclo`:** http://files.makehumancommunity.org/sites/default/files/clothes/2512/1264190065/frill_openfrontshirt.mhclo
  - **SHA-256 (`.mhclo`):** `2a00cdd91b3d7df0c34826e643912244aa5945b0ddb8acd7300671e2b420a03e`
- **Arquivo `.obj`:** http://files.makehumancommunity.org/sites/default/files/clothes/2512/248667314/frill_openfrontshirt.obj
  - **SHA-256 (`.obj`):** `812806e31b4b777b39c7f709e8535fadd40d0f8ba311a55b3234cb23957794d7`
- **Arquivo `.mhmat`:** http://files.makehumancommunity.org/sites/default/files/clothes/2512/1534608217/frill_openfrontshirt.mhmat
  - **SHA-256 (`.mhmat`):** `162a75c7b4165de9d4740977eea5d565d876a1c250f42bf8464d796ff60b9e3f`
- **Textura Difusa:** http://files.makehumancommunity.org/sites/default/files/clothes/2512/1163904341/frill_openfrontshirt.png
  - **SHA-256 (difuso):** `8f2597fe8cc7c708b946b75b034b0b7ce9e15ee871673568b435c7b870dd0327`

#### Acessório — Elvs Circle Chain Anklet1 (`NID: 2587`)
- **Status do Target / Encaixe no Preview 3D:** **Encaixe OK ✓**
  - **Métricas Pós-Fit (metros):** BBox `0.06×0.02×0.09 m` · aresta med `0.12 cm` · máx `0.20 cm` · `>2×med: 0%` · penetração corpo `0%` · tris degenerados `0%`
- **Basemesh (selo informativo `.mhclo`):** `hm08`
- **Autor:** Elvaerwyn · **Licença:** CC-BY · **z_depth:** `50`
- **Qualidade da Malha-Fonte (`.obj`):** **regular**
- **Estatísticas da Malha-Fonte (`.obj`):** `6600` vértices · `6600` faces · `13200` triângulos
  - **BBox (X/Y/Z em unidades `.obj`):** X:[1.38, 2.03] (Δ0.65) · Y:[-7.42, -7.23] (Δ0.19) · Z:[-0.13, 0.76] (Δ0.90)
  - **Comprimento de Arestas (`.obj`):** mediana `0.0089` · máxima `0.011` (`1.24×` mediana) · **`0%` de arestas acima de 2× a mediana**
- **Cor Alvo Escolhida:** `#808080` (Tint Multiplicativo)
- **Média do Difuso Original:** `#B29B64` · RGB `[0.699, 0.608, 0.392]` (fonte: `png_pixels`)
- **Multiplicador RGB (Tint):** `[0.719, 0.825, 1.281]` → Godot: `Color(0.719, 0.825, 1.281, 1.0)`
- **Página NID:** https://www.makehumancommunity.org/node/2587
- **Arquivo `.mhclo`:** http://files.makehumancommunity.org/sites/default/files/clothes/2512/2096869031/elvs_circle_chain_anklet1.mhclo
  - **SHA-256 (`.mhclo`):** `a78bcc4d735a9737bf6f69270da04ff1bef9827b06a7bbfcc81cf1d2df52ac24`
- **Arquivo `.obj`:** http://files.makehumancommunity.org/sites/default/files/clothes/2512/1627879565/elvs_circle_chain_anklet1.obj
  - **SHA-256 (`.obj`):** `99ffef86bfd5ba06da4d9aea1bb98f62f2cd1f717570539af9a4e781084ae57d`
- **Arquivo `.mhmat`:** http://files.makehumancommunity.org/sites/default/files/clothes/2512/1888350787/elvs_circle_chain_anklet1.mhmat
  - **SHA-256 (`.mhmat`):** `f4dac6be3fd9b002cc99bb5caa4cb6c04dcbb29cbe909e8447f48bd952df5145`
- **Textura Difusa:** http://files.makehumancommunity.org/sites/default/files/clothes/2512/414603748/chaintex1.png
  - **SHA-256 (difuso):** `2449f87afd79e6569cca8f97926a11714ef7e5463ac5a9ae8fb5ccb1c773dc8a`

#### Acessório — Leather bracelet (`NID: 2552`)
- **Status do Target / Encaixe no Preview 3D:** **Encaixe OK ✓**
  - **Métricas Pós-Fit (metros):** BBox `0.04×0.04×0.04 m` · aresta med `0.06 cm` · máx `0.19 cm` · `>2×med: 1.01%` · penetração corpo `0%` · tris degenerados `1.64%`
- **Basemesh (selo informativo `.mhclo`):** `hm08`
- **Autor:** culturalibre · **Licença:** CC-BY · **z_depth:** `50`
- **Qualidade da Malha-Fonte (`.obj`):** **regular**
- **Estatísticas da Malha-Fonte (`.obj`):** `6442` vértices · `12884` faces · `12884` triângulos
  - **BBox (X/Y/Z em unidades `.obj`):** X:[-4.48, -4.04] (Δ0.43) · Y:[2.18, 2.63] (Δ0.45) · Z:[1.54, 1.93] (Δ0.38)
  - **Comprimento de Arestas (`.obj`):** mediana `0.005` · máxima `0.0203` (`4.05×` mediana) · **`1.61%` de arestas acima de 2× a mediana**
- **Cor Alvo Escolhida:** `#E2E8F0` (Tint Multiplicativo)
- **Material / Textura IA:** `metal` · Rugosidade `0.22` · Metálico `0.95` · PNG gerado: `textures/mh_assets/asset_2552_albedo.png`
- **Média do Difuso Original:** `#FFFFFF` · RGB `[1, 1, 1]` (fonte: `mhmat_diffuse_color`)
- **Multiplicador RGB (Tint):** `[0.886, 0.91, 0.941]` → Godot: `Color(0.886, 0.910, 0.941, 1.0)`
- **Página NID:** https://www.makehumancommunity.org/node/2552
- **Arquivo `.mhclo`:** http://files.makehumancommunity.org/sites/default/files/clothes/4881/1666825423/leather_bracelet.mhclo
  - **SHA-256 (`.mhclo`):** `d92c78ab3dd8379f6740530710f7f1ed6303835b160a06b41189b82dcb4b7272`
- **Arquivo `.obj`:** http://files.makehumancommunity.org/sites/default/files/clothes/4881/555351382/leather_bracelet.obj
  - **SHA-256 (`.obj`):** `9b580ebeee4ee954fa2af667215a1ee57319d71eb1bb3c3b298c358cbd265e07`
- **Arquivo `.mhmat`:** http://files.makehumancommunity.org/sites/default/files/clothes/4881/2125395251/leather_bracelet.mhmat
  - **SHA-256 (`.mhmat`):** `39b12702fe381070ffa47dc5a45ed954fd9fd7ed1a97ed51e233326a7cfa9981`
- **Textura Difusa:** http://files.makehumancommunity.org/sites/default/files/clothes/4881/78708877/tex_u1_v1.jpeg
  - **SHA-256 (difuso):** `eeb8d0b26dafb88ef397e750895d77915e2453a9a398284fa78f967517ec6c09`

#### Acessório — spike collar (`NID: 971`)
- **Status do Target / Encaixe no Preview 3D:** **Encaixe OK ✓**
  - **Métricas Pós-Fit (metros):** BBox `0.15×0.06×0.12 m` · aresta med `0.47 cm` · máx `2.04 cm` · `>2×med: 7.62%` · penetração corpo `0%` · tris degenerados `0%`
- **Basemesh (selo informativo `.mhclo`):** `hm08`
- **Autor:** punkduck · **Licença:** CC-BY · **z_depth:** `50`
- **Qualidade da Malha-Fonte (`.obj`):** **regular**
- **Estatísticas da Malha-Fonte (`.obj`):** `2319` vértices · `2116` faces · `4232` triângulos
  - **BBox (X/Y/Z em unidades `.obj`):** X:[-0.78, 0.76] (Δ1.55) · Y:[5.27, 5.80] (Δ0.53) · Z:[-0.35, 0.96] (Δ1.31)
  - **Comprimento de Arestas (`.obj`):** mediana `0.0403` · máxima `0.2026` (`5.03×` mediana) · **`9.72%` de arestas acima de 2× a mediana**
- **Cor Alvo Escolhida:** `#E5E7EB` (Tint Multiplicativo)
- **Material / Textura IA:** `metal` · Rugosidade `0.22` · Metálico `0.95` · PNG gerado: `textures/mh_assets/asset_971_albedo.png`
- **Média do Difuso Original:** `#464646` · RGB `[0.274, 0.273, 0.273]` (fonte: `png_pixels`)
- **Multiplicador RGB (Tint):** `[3.282, 3.317, 3.381]` → Godot: `Color(3.282, 3.317, 3.381, 1.0)`
- **Página NID:** https://www.makehumancommunity.org/node/971
- **Arquivo `.mhclo`:** http://files.makehumancommunity.org/sites/default/files/clothes/1665/523538118/spike_collar.mhclo
  - **SHA-256 (`.mhclo`):** `9b770ba804134b588304c838c65214830f21ec5ab0c68e8f77c2e032bc3e1563`
- **Arquivo `.obj`:** http://files.makehumancommunity.org/sites/default/files/clothes/1665/446253731/spike_collar.obj
  - **SHA-256 (`.obj`):** `d4b4f6515c485dd4568e2a50ff385b9a4663f5d6a092fbb4d1c882214b66802d`
- **Arquivo `.mhmat`:** http://files.makehumancommunity.org/sites/default/files/clothes/1665/359377086/spike_collar.mhmat
  - **SHA-256 (`.mhmat`):** `65b3bff1ce34321be0aa902bee147a315bbfb7f7f6154562cc661db5d18d4546`
- **Textura Difusa:** http://files.makehumancommunity.org/sites/default/files/clothes/1665/60929444/spike_collar.png
  - **SHA-256 (difuso):** `9b10ca31a9d9b272ef62ea5fbb550838517dd47107dceb5f8b476d007946dca5`

#### Acessório — male classic jeans (belt) (`NID: 1656`)
- **Status do Target / Encaixe no Preview 3D:** **Encaixe OK ✓**
  - **Métricas Pós-Fit (metros):** BBox `0.30×0.11×0.21 m` · aresta med `1.47 cm` · máx `5.04 cm` · `>2×med: 13.33%` · penetração corpo `0%` · tris degenerados `0%`
- **Basemesh (selo informativo `.mhclo`):** `hm08`
- **Autor:** punkduck · **Licença:** CC-BY · **z_depth:** `54`
- **Qualidade da Malha-Fonte (`.obj`):** **⚠ malha suspeita — testar no preview** — 36.4% das arestas > 2× a mediana (malha irregular)
- **Estatísticas da Malha-Fonte (`.obj`):** `518` vértices · `510` faces · `1020` triângulos
  - **BBox (X/Y/Z em unidades `.obj`):** X:[-1.65, 1.65] (Δ3.30) · Y:[1.65, 2.47] (Δ0.82) · Z:[-0.80, 1.59] (Δ2.39)
  - **Comprimento de Arestas (`.obj`):** mediana `0.1032` · máxima `0.4297` (`4.17×` mediana) · **`36.36%` de arestas acima de 2× a mediana**
- **Cor Alvo Escolhida:** `#1A1A1A` (Tint Multiplicativo)
- **Material / Textura IA:** `leather` · Rugosidade `0.45` · Metálico `0.04` · PNG gerado: `textures/mh_assets/asset_1656_albedo.png`
- **Média do Difuso Original:** `#1D1615` · RGB `[0.114, 0.087, 0.082]` (fonte: `png_pixels`)
- **Multiplicador RGB (Tint):** `[0.896, 1.168, 1.245]` → Godot: `Color(0.896, 1.168, 1.245, 1.0)`
- **Página NID:** https://www.makehumancommunity.org/node/1656
- **Arquivo `.mhclo`:** http://files.makehumancommunity.org/sites/default/files/clothes/1665/128518754/belt4-male-cjeans.mhclo
  - **SHA-256 (`.mhclo`):** `ec60d037c75e2a357f0718c0e33d2039566f3d2db5d0e66f57523a2672799044`
- **Arquivo `.obj`:** http://files.makehumancommunity.org/sites/default/files/clothes/1665/1213608841/belt4-male-cjeans.obj
  - **SHA-256 (`.obj`):** `cab11861dfe4255516b2832ba8b07427dde64a9c59ad10f17e6ac50a9d6ee748`
- **Arquivo `.mhmat`:** http://files.makehumancommunity.org/sites/default/files/clothes/1665/1079791359/belt4-male-cjeans.mhmat
  - **SHA-256 (`.mhmat`):** `d47caecdd4902aad262889410910e2df9f539c68c47f666ae0ad5b67a314ba57`
- **Textura Difusa:** http://files.makehumancommunity.org/sites/default/files/clothes/1665/1085658777/belt4-male-cjeans.png
  - **SHA-256 (difuso):** `603ed5f950ce2a5bfb618008063bbec05ea3d783a74141cb6d21d1e135d99898`

## 5. Orçamento de Polígonos (Teto Godot 4.8: 10.000 tris)

- **Total de Triângulos (Peças MakeHuman Equipadas):** **`53.123 tris`** (`28.773` vértices)
- **Status do Orçamento:** **⚠ ACIMA DO TETO (+43.123 tris)** — aplicar modificador `Decimate (Collapse)` no Blender 5.3 antes de exportar o `.glb`.

| Peça | NID | Vértices | Faces | Triângulos | % do Teto (10k) | Decimate Sugerido (Blender) |
| :--- | :--- | ---: | ---: | ---: | ---: | :--- |
| Elvs lady Hippy Hair1 | `1812` | 4001 | 2510 | **5020** | 50.2% | `ratio = 0.17` (→ ~853 tris) |
| Stylized Eyebrows A (espessa / reta toon — low-poly 3D) | `3459` | 204 | 200 | **400** | 4.0% | Manter `1.00` (sem decimate) |
| Short jeans (female) | `392` | 1302 | 1056 | **2112** | 21.1% | `ratio = 0.17` (→ ~359 tris) |
| Floppy Overknee Shoes | `2803` | 1586 | 1564 | **3128** | 31.3% | `ratio = 0.17` (→ ~532 tris) |
| heart_shirt | `2949` | 512 | 450 | **900** | 9.0% | Manter `1.00` (sem decimate) |
| Elvs Long Cardigan1 | `1958` | 5289 | 10227 | **10227** | 102.3% | `ratio = 0.17` (→ ~1739 tris) |
| Elvs Circle Chain Anklet1 | `2587` | 6600 | 6600 | **13200** | 132.0% | `ratio = 0.17` (→ ~2244 tris) |
| Leather bracelet | `2552` | 6442 | 12884 | **12884** | 128.8% | `ratio = 0.17` (→ ~2190 tris) |
| spike collar | `971` | 2319 | 2116 | **4232** | 42.3% | `ratio = 0.17` (→ ~719 tris) |
| male classic jeans (belt) | `1656` | 518 | 510 | **1020** | 10.2% | Manter `1.00` (sem decimate) |

## 6. Kits de Roupa & Acessórios do Projeto (Status de Malha)

> Regra de transparência do pipeline: todo item procedural do estúdio sem arquivo `.obj`/`.glb`/`.mhclo` externo é explicitamente marcado como **`sem malha — apenas nome/cor`** para evitar peças fantasmas no gerador.

_Nenhum acessório extra cadastrado neste projeto._

## 7. Morfologia Mapeada para o MPFB2 (Correspondência Real vs Decorativo)

### 7.1 Parâmetros Replicáveis no MPFB2 (`macrodetails` + Targets Anatômicos/Faciais)

| Parâmetro | Chave no Estúdio | Valor Estúdio | Tipo MPFB2 | Parâmetro / Target Real no MPFB2 | Valor MPFB2 Sugerido | Observação |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Gênero Anatômico | `gender` | `female` | Macro Slider | `macrodetails/Gender (0=female, 1=male)` | `0.00` | Slider macro principal do MPFB2 (hm09) |
| Altura Total (m) | `height_m` | `1.7` | Macro Slider | `macrodetails-height/Height` | `0.439 (170 cm)` | Mapeamento linear 1.45m..2.02m -> 0.0..1.0 no MPFB2 |
| Musculatura / Definição | `muscle_definition` | `0.38` | Macro Slider | `macrodetails-universal/Muscle` | `0.380` | Correspondência direta 1:1 com slider Muscle do MPFB2 |
| Peso / Gordura Corporal | `body_fat` | `0.16` | Macro Slider | `macrodetails-universal/Weight` | `0.320` | 0.50 = peso neutro MPFB2; ajustado com base em body_fat |
| Peito / Busto | `bust_volume` | `0.46` | Macro Slider | `breast/BreastSize (somente feminino)` | `0.460` | Aplicado quando gender=female; mantido em 0.0 para male |
| Comprimento das Pernas | `leg_length` | `1.04` | Macro Slider | `macrodetails-proportions/BodyProportions + legs/legs-scale-vert` | `0.544 (delta 0.14)` | Controla proporção torso/pernas no MPFB2 |
| Largura dos Ombros | `shoulder_width` | `0.88` | Target (.target) | `shoulders/shoulders-dist-decr|incr` | `-0.429` | Negativo aplica decr, positivo aplica incr |
| Volume do Tórax | `chest_volume` | `0.8` | Target (.target) | `torso/torso-scale-horiz + torso/torso-scale-depth` | `-0.667` | Expande/contrai caixa torácica |
| Largura da Cintura | `waist_width` | `0.73` | Target (.target) | `stomach/stomach-waist-decr|incr` | `-0.771` | Afina ou alarga a linha da cintura |
| Largura do Quadril | `hip_width` | `0.93` | Target (.target) | `hip/hip-scale-horiz-decr|incr` | `-0.250` | Ajuste horizontal da bacia |
| Volume dos Glúteos | `glute_volume` | `0.9` | Target (.target) | `buttocks/buttocks-volume-decr|incr` | `-0.286` | Projeção posterior dos glúteos |
| Comprimento dos Braços | `arm_length` | `1` | Target (.target) | `armslegs/upperarm-length + lowerarm-length` | `0.000` | Dividir igualmente entre upperarm e lowerarm |
| Espessura dos Braços | `arm_thickness` | `0.89` | Target (.target) | `armslegs/upperarm-scale-depth + lowerarm-scale-depth` | `-0.367` | Volume muscular/gordura dos braços |
| Espessura das Pernas | `leg_thickness` | `0.93` | Target (.target) | `armslegs/upperleg-scale-depth + lowerleg-scale-depth` | `-0.233` | Volume de coxas e panturrilhas |
| Tamanho das Mãos | `hand_scale` | `0.95` | Target (.target) | `armslegs/l-hand-scale + r-hand-scale` | `-0.200` | Aplicar simetricamente em esquerda e direita |
| Tamanho dos Pés | `foot_scale` | `0.95` | Target (.target) | `armslegs/l-foot-scale + r-foot-scale` | `-0.200` | Aplicar simetricamente em esquerda e direita |
| Comprimento do Pescoço | `neck_length` | `1` | Target (.target) | `neck/neck-scale-vert-decr|incr` | `0.000` | Altura cervical |
| Espessura do Pescoço | `neck_thickness` | `0.9` | Target (.target) | `neck/neck-scale-horiz + neck-scale-depth` | `-0.357` | Diâmetro do pescoço |
| Escala da Cabeça | `head_scale` | `1.05` | Target (.target) | `head/head-scale-decr|incr` | `0.119` | Escala global do crânio |
| Largura do Rosto | `face_width` | `0.96` | Target (.target) | `head/head-scale-horiz-decr|incr` | `-0.160` | Largura facial total |
| Largura do Maxilar | `jaw_width` | `0.8` | Target (.target) | `chin/chin-jaw-width-decr|incr` | `-0.571` | Largura da mandíbula inferior |
| Angulosidade do Maxilar | `jaw_sharpness` | `0.75` | Target (.target) | `head/head-angular-in|out` | `0.500` | 0.5 = neutro; >0.5 rosto mais angular/quadrado |
| Comprimento do Queixo | `chin_length` | `0.93` | Target (.target) | `chin/chin-height-decr|incr` | `-0.200` | Altura vertical do queixo |
| Maçã do Rosto | `cheekbone_prominence` | `0.86` | Target (.target) | `cheek/l-cheek-bones-decr|incr + r-cheek-bones` | `0.738` | Proeminência zigomática |
| Bochecha Funda (Noir) | `cheek_hollow` | `0.2` | Target (.target) | `cheek/l-cheek-inner-decr + r-cheek-inner-decr` | `-0.200` | Escava a região sub-zigomática |
| Arcada Superciliar | `brow_ridge` | `0.17` | Target (.target) | `forehead/forehead-trans-forward` | `-0.345` | Projeção da testa/arcada |
| Tamanho dos Olhos | `eye_size` | `1.17` | Target (.target) | `eyes/l-eye-scale + r-eye-scale` | `0.309` | Escala da órbita e globo ocular |
| Espaçamento dos Olhos | `eye_spacing` | `1` | Target (.target) | `eyes/l-eye-trans-in|out + r-eye-trans-in|out` | `0.000` | Distância interpupilar |
| Inclinação dos Olhos | `eye_tilt` | `0.03` | Target (.target) | `eyes/l-eye-corner1-up|down + r-eye-corner1-up|down` | `0.030` | Inclinação geral dos olhos |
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
| Comprimento do Nariz | `nose_length` | `0.87` | Target (.target) | `nose/nose-scale-vert-decr|incr` | `-0.371` | Altura vertical do nariz |
| Largura do Nariz | `nose_width` | `0.83` | Target (.target) | `nose/nose-scale-horiz-decr|incr` | `-0.486` | Largura das narinas |
| Ponte Nasal | `nose_bridge` | `0.9` | Target (.target) | `nose/nose-hump-decr|incr` | `0.800` | Curvatura/projeção do dorso nasal |
| Largura da Boca | `mouth_width` | `0.92` | Target (.target) | `mouth/mouth-scale-horiz-decr|incr` | `-0.267` | Comprimento horizontal dos lábios |
| Volume dos Lábios | `lip_fullness` | `0.97` | Target (.target) | `mouth/mouth-upperlip-volume + mouth-lowerlip-volume` | `-0.040` | Espessura dos lábios superior e inferior |
| Tamanho das Orelhas | `ear_size` | `1` | Target (.target) | `ears/l-ear-scale + r-ear-scale` | `0.000` | Escala simétrica das orelhas |
| Orelha Pontuda | `ear_pointiness` | `0` | Target (.target) | `ears/l-ear-shape-pointed + r-ear-shape-pointed` | `0.000` | Deformação élfica/pontuda no topo da hélice |

### 7.2 Chaves Apenas Decorativas no Preview (Sem Correspondente Direto no MPFB2)

| Parâmetro | Chave no Estúdio | Valor | Status no Pipeline | Como Tratar no Blender/Godot |
| :--- | :--- | :--- | :--- | :--- |
| Postura / Curvatura | `posture_slouch` | `0` | **Decorativo (sem target MPFB2)** | Decorativo no preview; no Blender/Godot replicar via pose de Spine/Chest no Rig |
| Nanquim / Cavidades Noir | `noir_ink_crevice` | `0.03` | **Decorativo (sem target MPFB2)** | Somente preview/shader (bake de AO ou textura de pele no Blender) |
| Sombreamento de Barba (2D) | `facial_hair` | `0` | **Decorativo (sem target MPFB2)** | Somente preview; não gera malha no MPFB2 |
| Delineado Noir dos Olhos | `eyeliner_intensity` | `0.2` | **Decorativo (sem target MPFB2)** | Somente preview; replicar na textura difusa facial ou pack de maquiagem |
| Cicatriz Facial (Garras) | `facial_scar` | `0` | **Decorativo (sem target MPFB2)** | Somente preview; pintar no albedo/normal da cabeça no Blender |
| Roupa Íntima Base (Preview) | `underwear_style` | `none` | **Decorativo (sem target MPFB2)** | No MPFB2 usar peças reais .mhclo hm09 |
| Cabelo Procedural do Estúdio | `hair_style` | `bald` | **Decorativo (sem target MPFB2)** | Para replicar no MPFB2, equipar asset .mhclo hm09 de cabelo na aba Roupas |

## 8. Expressões Faciais, Iluminação & Animações

- **Expressões Faciais:** Piscar `0.00` · Tensão Sobrancelhas `0.35` · Raiva/Testa Franzida `0.00` · Boca Aberta `0.00` · Sorriso Irônico `0.00` · Sorriso `0.10` · Surpresa `0.00`
- **Iluminação da Cena (Preview):** Azimute `74°` · Elevação `32°` · Intensidade `1.15` · Cor `#FFF6EA` · Ambiente `0.42`
- **Animação Ativa no Viewport:** `Idle_Breathing`
- **Clipes Selecionados para Exportação (21):** `Idle_Breathing`, `Walk_Cycle`, `Run_Cycle`, `Sprint_Panic_Flee`, `Crouch_Idle`, `Crouch_Walk`, `Jump_Action`, `Combat_Roll`, `Climb_Ladder`, `Climb_Wall_Ledge`, `Swim_Surface_Freestyle`, `Dive_Underwater_Swim`, `Combat_Ready`, `Melee_Punch_Combo`, `Pistol_Aim_Shoot`, `Rifle_Aim_Shoot`, `Blade_Slash_Combo`, `Drive_Car_Steer`, `Photo_Camera_Shoot`, `Smartphone_Inspect`, `Flashlight_Search`

## 8.5 Animações Reativas Criadas por Esferas (Exportadas no `.glb` e `.zip`)

| Nome do Clipe | Duração | FPS | Loop | Ossos Gravados | Estímulos (Esferas) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Lobisomem Farejando e Caminhando Curvado** | `14.96s` | `24` | Sim | `49` | `approach`, `look_at`, `dodge`, `attention` |

## 9. Dados Estruturados (JSON Schema 2.1 para Importação Automática)

```json
{
  "schema_version": "2.1",
  "pipeline_target": "Blender 5.3 + MPFB2 + Godot 4.8 (gl_compatibility)",
  "exported_at": "2026-12-27T05:43:46.279Z",
  "fit_validation_summary": {
    "total_equipped": 10,
    "fit_ok_count": 10,
    "distorted_count": 0,
    "suspicious_source_mesh_count": 2,
    "basemesh_stats_informational": {
      "hm09": 0,
      "hm08": 10
    },
    "distorted_assets": []
  },
  "polygon_budget": {
    "ceiling_tris": 10000,
    "total_asset_tris": 53123,
    "total_asset_verts": 28773,
    "within_budget": false,
    "suggested_decimate_ratio": 0.17
  },
  "character": {
    "project_id": "proj_1798343991161",
    "name": "VAMPIRE_GIRL",
    "gender": "female",
    "gender_label_pt": "Mulher",
    "art_style": "eastern_anime",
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
    "skin_hex": "#E6BFAA",
    "skin_material": null,
    "underwear_style": "none",
    "underwear_hex": "#929292",
    "eyes": {
      "heterochromia": false,
      "iris_disc_pct": 52,
      "iris_disc_px_1024": 245,
      "packs_url": "https://www.makehumancommunity.org/content/asset_packs.html",
      "custom_material": {
        "presetId": "demon_crimson",
        "pupilShape": "vertical_slit",
        "irisPattern": "cracked_ember",
        "scleraHex": "#0D080A",
        "secondaryHex": "#FCA5A5",
        "emissiveEnabled": true,
        "emissiveHex": "#FF1E1E",
        "emissiveIntensity": 2.6,
        "roughness": 0.08,
        "summaryPt": "Olho demoníaco com esclera obsidiana e íris vermelha em brasa."
      },
      "left": {
        "mesh": "eye_l",
        "pack": "system_eye_materials01",
        "texture": "grey_steel_eye.png",
        "mhmat": "grey_steel_eye.mhmat",
        "hex": "#EF4444"
      },
      "right": {
        "mesh": "eye_r",
        "pack": "system_eye_materials01",
        "texture": "grey_steel_eye.png",
        "mhmat": "grey_steel_eye.mhmat",
        "hex": "#EF4444"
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
      "nid": 1812,
      "name": "Elvs lady Hippy Hair1",
      "basemesh": "hm08",
      "raw_basemesh": "hm08",
      "target_fit_status": "encaixe_ok",
      "target_fit_reasons": [],
      "source_mesh_stats": {
        "vertexCount": 4001,
        "faceCount": 2510,
        "triCount": 5020,
        "edgeCount": 6453,
        "bbox": {
          "min": [
            -1.379,
            1.516,
            -1.361
          ],
          "max": [
            1.173,
            8.039,
            1.877
          ],
          "size": [
            2.552,
            6.523,
            3.237
          ]
        },
        "medianEdgeLength": 0.1279,
        "maxEdgeLength": 0.3797,
        "longEdgeRatioPct": 1.63,
        "maxToMedianRatio": 2.97,
        "isSuspiciousSourceMesh": false,
        "suspiciousReasons": []
      },
      "author": "Elvaerwyn",
      "license": "CC-BY",
      "chosen_color_hex": "#18181B",
      "multiplicative_tint_rgb": [
        0.137,
        0.198,
        0.387
      ],
      "material_spec": {
        "materialClass": "metal",
        "summaryPt": "Cabelo metálico preto com acabamento cromo escovado polido, forte brilho especular e mechas vermelhas metálicas de destaque.",
        "baseColorHex": "#18181B",
        "secondaryColorHex": "#3F3F46",
        "accentColorHex": "#DC2626",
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
        "emblemArtBrief": "Nenhum emblema customizado aplicado a este material capilar metálico.",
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
        "prompt": "canbelo negro  cromado escovado polido com brilho especular com reflexos e mechas vermelhos"
      },
      "exported_texture_path": "textures/mh_assets/asset_1812_albedo.png",
      "file_hashes_sha256": {
        "mhclo": "7b8ed1ec933582311c780319cd54889efcf7b0ccc605d4ff0e5c7a06c46ebd40",
        "obj": "9e1ceaa40b62e40237e758611876b90f6323f2c5893acd508910bff2d31e4b28",
        "mhmat": "f28113b59eecbe328029d3e54362711b81ea0f3aa07d20f83987ba0ea55dd5a2",
        "diffuse": "e6857e7bfbc5eb9f36622b5a734f1c421bf2a26b2105e5db8e2c44b1ad068478"
      },
      "urls": {
        "pageUrl": "https://www.makehumancommunity.org/node/1812",
        "mhcloUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/2512/254310788/elvs_ladies_hippyhair1.mhclo",
        "objUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/2512/628982353/elvs_ladies_hippyhair1.obj",
        "mhmatUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/2512/1564967817/elvs_ladies_hippyhair1.mhmat",
        "diffuseUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/2512/309982720/hairtex1.png",
        "thumbUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/2512/251082258/elvs_ladies_hippyhair1.thumb",
        "renderUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/2512/201621099/opill.png"
      }
    }
  },
  "makehuman_assets": [
    {
      "nid": 1812,
      "name": "Elvs lady Hippy Hair1",
      "slot": "hair",
      "slot_label_pt": "Cabelo / Penteado",
      "raw_category": "Hair",
      "basemesh": "hm08",
      "raw_basemesh": "hm08",
      "author": "Elvaerwyn",
      "license": "CC-BY",
      "z_depth": 53,
      "target_fit_preview": {
        "status": "encaixe_ok",
        "label_pt": "Encaixe OK ✓",
        "severity": "ok",
        "reasons": [],
        "fitted_bbox_m": {
          "min": [
            -0.139,
            1.037,
            -0.132
          ],
          "max": [
            0.117,
            1.724,
            0.187
          ],
          "size": [
            0.256,
            0.687,
            0.318
          ]
        },
        "fitted_median_edge_m": 0.0152,
        "fitted_max_edge_m": 0.0545,
        "fitted_long_edge_pct": 4.06,
        "penetration_pct": 0,
        "degenerate_tri_pct": 0,
        "out_of_bounds_m": 0
      },
      "source_mesh_stats": {
        "vertices": 4001,
        "faces": 2510,
        "triangles": 5020,
        "edges": 6453,
        "bbox_obj_units": {
          "min": [
            -1.379,
            1.516,
            -1.361
          ],
          "max": [
            1.173,
            8.039,
            1.877
          ],
          "size": [
            2.552,
            6.523,
            3.237
          ]
        },
        "median_edge_length": 0.1279,
        "max_edge_length": 0.3797,
        "long_edge_ratio_pct_over_2x_median": 1.63,
        "max_to_median_ratio": 2.97,
        "is_suspicious_source_mesh": false,
        "suspicious_badge": null,
        "suspicious_reasons": []
      },
      "chosen_color_hex": "#18181B",
      "diffuse_avg_hex": "#B07946",
      "diffuse_avg_rgb": [
        0.689,
        0.474,
        0.274
      ],
      "diffuse_avg_source": "png_pixels",
      "multiplicative_tint_rgb": [
        0.137,
        0.198,
        0.387
      ],
      "use_original_texture": false,
      "material_spec": {
        "materialClass": "metal",
        "summaryPt": "Cabelo metálico preto com acabamento cromo escovado polido, forte brilho especular e mechas vermelhas metálicas de destaque.",
        "baseColorHex": "#18181B",
        "secondaryColorHex": "#3F3F46",
        "accentColorHex": "#DC2626",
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
        "emblemArtBrief": "Nenhum emblema customizado aplicado a este material capilar metálico.",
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
        "prompt": "canbelo negro  cromado escovado polido com brilho especular com reflexos e mechas vermelhos"
      },
      "exported_texture_path": "textures/mh_assets/asset_1812_albedo.png",
      "file_hashes_sha256": {
        "mhclo": "7b8ed1ec933582311c780319cd54889efcf7b0ccc605d4ff0e5c7a06c46ebd40",
        "obj": "9e1ceaa40b62e40237e758611876b90f6323f2c5893acd508910bff2d31e4b28",
        "mhmat": "f28113b59eecbe328029d3e54362711b81ea0f3aa07d20f83987ba0ea55dd5a2",
        "diffuse": "e6857e7bfbc5eb9f36622b5a734f1c421bf2a26b2105e5db8e2c44b1ad068478"
      },
      "urls": {
        "pageUrl": "https://www.makehumancommunity.org/node/1812",
        "mhcloUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/2512/254310788/elvs_ladies_hippyhair1.mhclo",
        "objUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/2512/628982353/elvs_ladies_hippyhair1.obj",
        "mhmatUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/2512/1564967817/elvs_ladies_hippyhair1.mhmat",
        "diffuseUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/2512/309982720/hairtex1.png",
        "thumbUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/2512/251082258/elvs_ladies_hippyhair1.thumb",
        "renderUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/2512/201621099/opill.png"
      }
    },
    {
      "nid": 3459,
      "name": "Stylized Eyebrows A (espessa / reta toon — low-poly 3D)",
      "slot": "eyebrows",
      "slot_label_pt": "Sobrancelhas",
      "raw_category": "Eyebrows",
      "basemesh": "hm08",
      "raw_basemesh": "hm08",
      "author": "WojackOWL",
      "license": "CC-BY",
      "z_depth": 50,
      "target_fit_preview": {
        "status": "encaixe_ok",
        "label_pt": "Encaixe OK ✓",
        "severity": "ok",
        "reasons": [],
        "fitted_bbox_m": {
          "min": [
            -0.058,
            1.585,
            0.119
          ],
          "max": [
            0.059,
            1.606,
            0.152
          ],
          "size": [
            0.117,
            0.021,
            0.032
          ]
        },
        "fitted_median_edge_m": 0.0034,
        "fitted_max_edge_m": 0.0059,
        "fitted_long_edge_pct": 0,
        "penetration_pct": 0,
        "degenerate_tri_pct": 0,
        "out_of_bounds_m": 0
      },
      "source_mesh_stats": {
        "vertices": 204,
        "faces": 200,
        "triangles": 400,
        "edges": 400,
        "bbox_obj_units": {
          "min": [
            -0.052,
            1.557,
            0.12
          ],
          "max": [
            0.053,
            1.571,
            0.145
          ],
          "size": [
            0.105,
            0.014,
            0.025
          ]
        },
        "median_edge_length": 0.0022,
        "max_edge_length": 0.0045,
        "long_edge_ratio_pct_over_2x_median": 1.5,
        "max_to_median_ratio": 2.08,
        "is_suspicious_source_mesh": false,
        "suspicious_badge": null,
        "suspicious_reasons": []
      },
      "chosen_color_hex": "#1C1E24",
      "diffuse_avg_hex": "#808080",
      "diffuse_avg_rgb": [
        0.502,
        0.502,
        0.502
      ],
      "diffuse_avg_source": "mhmat_diffuse_color",
      "multiplicative_tint_rgb": [
        0.219,
        0.234,
        0.281
      ],
      "use_original_texture": false,
      "material_spec": {
        "materialClass": "metal",
        "summaryPt": "Material de metal negro cromado escovado e polido com brilho especular intenso aplicado às sobrancelhas estilizadas.",
        "baseColorHex": "#1C1E24",
        "secondaryColorHex": "#2D3139",
        "accentColorHex": "#8B95A5",
        "roughness": 0.22,
        "metalness": 0.95,
        "transmission": 0,
        "ior": 1.5,
        "opacity": 1,
        "clearcoat": 0.8,
        "sheen": 0,
        "doubleSide": true,
        "weavePattern": "brushed_metal",
        "patternScale": 16,
        "wearAmount": 0.15,
        "hasCustomEmblem": false,
        "emblemArtStyle": "streetwear_cyberpunk",
        "emblemArtBrief": "metal negro  cromado escovado polido com brilho especular",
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
        "prompt": "metal negro  cromado escovado polido com brilho especular"
      },
      "exported_texture_path": "textures/mh_assets/asset_3459_albedo.png",
      "file_hashes_sha256": {
        "mhclo": "554a58c4b9b58a06afc2325f627894e3d084a25eeea9841b9c0bbf25bf32280f",
        "obj": "32a34952f11d8749fd288e8b9774b8eea554f186c58b9f85b30bb2ddc9d599f8",
        "mhmat": "f69b61ea9f3c06e4204becabcbea4ca2ef840e11b7692b8427dc3f622072f7ff",
        "diffuse": null
      },
      "urls": {
        "pageUrl": "https://www.makehumancommunity.org/node/3459",
        "mhcloUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/8124/985429405/Stylized_Eyebrows.mhclo",
        "objUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/8124/404607995/Stylized_Eyebrows.obj",
        "mhmatUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/8124/190940088/Stylized_Eyebrows.mhmat",
        "diffuseUrl": "",
        "thumbUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/8124/288556434/Stylized_Eyebrows.thumb",
        "renderUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/8124/1887154726/Screenshot_20231115_103106.png"
      }
    },
    {
      "nid": 392,
      "name": "Short jeans (female)",
      "slot": "bottom",
      "slot_label_pt": "Calça / Saia",
      "raw_category": "Pants",
      "basemesh": "hm08",
      "raw_basemesh": "hm08",
      "author": "punkduck",
      "license": "CC-BY",
      "z_depth": 50,
      "target_fit_preview": {
        "status": "encaixe_ok",
        "label_pt": "Encaixe OK ✓",
        "severity": "ok",
        "reasons": [],
        "fitted_bbox_m": {
          "min": [
            -0.188,
            0.734,
            -0.094
          ],
          "max": [
            0.189,
            1.024,
            0.136
          ],
          "size": [
            0.377,
            0.29,
            0.23
          ]
        },
        "fitted_median_edge_m": 0.0204,
        "fitted_max_edge_m": 0.0544,
        "fitted_long_edge_pct": 6.16,
        "penetration_pct": 0.09,
        "degenerate_tri_pct": 0,
        "out_of_bounds_m": 0
      },
      "source_mesh_stats": {
        "vertices": 1302,
        "faces": 1056,
        "triangles": 2112,
        "edges": 2352,
        "bbox_obj_units": {
          "min": [
            -1.952,
            -1.392,
            -0.991
          ],
          "max": [
            1.952,
            1.389,
            1.469
          ],
          "size": [
            3.905,
            2.781,
            2.46
          ]
        },
        "median_edge_length": 0.1663,
        "max_edge_length": 0.4665,
        "long_edge_ratio_pct_over_2x_median": 7.74,
        "max_to_median_ratio": 2.8,
        "is_suspicious_source_mesh": false,
        "suspicious_badge": null,
        "suspicious_reasons": []
      },
      "chosen_color_hex": "#1C1C1E",
      "diffuse_avg_hex": "#444A60",
      "diffuse_avg_rgb": [
        0.267,
        0.29,
        0.378
      ],
      "diffuse_avg_source": "png_pixels",
      "multiplicative_tint_rgb": [
        0.412,
        0.379,
        0.311
      ],
      "use_original_texture": false,
      "material_spec": {
        "materialClass": "denim",
        "summaryPt": "Short jeans feminino em tecido denim preto escuro com trama de sarja bem definida, lavagem desgastada e acabamento PBR fosco com costuras contrastantes.",
        "baseColorHex": "#1C1C1E",
        "secondaryColorHex": "#121214",
        "accentColorHex": "#3A3A3C",
        "roughness": 0.85,
        "metalness": 0,
        "transmission": 0,
        "ior": 1.5,
        "opacity": 1,
        "clearcoat": 0,
        "sheen": 0.1,
        "doubleSide": true,
        "weavePattern": "denim_twill",
        "patternScale": 18,
        "wearAmount": 0.45,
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
      "exported_texture_path": "textures/mh_assets/asset_392_albedo.png",
      "file_hashes_sha256": {
        "mhclo": "6afa0d2ebae71ebf9192f42daa3b05a0e028bdf2c8ce37374e83981375d533d2",
        "obj": "413bae6f903f921890a2f2146875fa742136755dfa34cde3568986db2c68ad63",
        "mhmat": "808fda20ac69c7f68d49701ebd5b7310969ddc663021fb06e2423caf624ff508",
        "diffuse": "acc013ef052e8b89d5afbce1818f50b0a77382a926fcacc0dad680a5939f6093"
      },
      "urls": {
        "pageUrl": "https://www.makehumancommunity.org/node/392",
        "mhcloUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/1665/147489842/shortjeans.mhclo",
        "objUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/1665/1644928139/shortjeans.obj",
        "mhmatUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/1665/845041274/shortjeans.mhmat",
        "diffuseUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/1665/1779800900/shortjeans.png",
        "thumbUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/1665/1609247955/shortjeans.thumb",
        "renderUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/1665/1828038930/shortjeans_example.jpg"
      }
    },
    {
      "nid": 2803,
      "name": "Floppy Overknee Shoes",
      "slot": "footwear",
      "slot_label_pt": "Calçado / Botas",
      "raw_category": "Shoes/Boots/Socks",
      "basemesh": "hm08",
      "raw_basemesh": "hm08",
      "author": "Cortu",
      "license": "CC0",
      "z_depth": 50,
      "target_fit_preview": {
        "status": "encaixe_ok",
        "label_pt": "Encaixe OK ✓",
        "severity": "ok",
        "reasons": [],
        "fitted_bbox_m": {
          "min": [
            -0.234,
            -0.017,
            -0.043
          ],
          "max": [
            0.234,
            0.601,
            0.206
          ],
          "size": [
            0.467,
            0.617,
            0.249
          ]
        },
        "fitted_median_edge_m": 0.018,
        "fitted_max_edge_m": 0.0604,
        "fitted_long_edge_pct": 9.93,
        "penetration_pct": 0,
        "degenerate_tri_pct": 0,
        "out_of_bounds_m": 0
      },
      "source_mesh_stats": {
        "vertices": 1586,
        "faces": 1564,
        "triangles": 3128,
        "edges": 3148,
        "bbox_obj_units": {
          "min": [
            -2.259,
            -8.326,
            -0.459
          ],
          "max": [
            2.259,
            -2.57,
            2.067
          ],
          "size": [
            4.519,
            5.756,
            2.525
          ]
        },
        "median_edge_length": 0.1555,
        "max_edge_length": 0.4841,
        "long_edge_ratio_pct_over_2x_median": 7.31,
        "max_to_median_ratio": 3.11,
        "is_suspicious_source_mesh": false,
        "suspicious_badge": null,
        "suspicious_reasons": []
      },
      "chosen_color_hex": "#121212",
      "diffuse_avg_hex": "#221715",
      "diffuse_avg_rgb": [
        0.135,
        0.091,
        0.083
      ],
      "diffuse_avg_source": "png_pixels",
      "multiplicative_tint_rgb": [
        0.525,
        0.775,
        0.854
      ],
      "use_original_texture": false,
      "material_spec": {
        "materialClass": "cloth",
        "summaryPt": "Calçado overknee maleável feito com tecido de renda preta detalhada com padrão de tramas vazadas e acabamento fosco.",
        "baseColorHex": "#121212",
        "secondaryColorHex": "#0A0A0A",
        "accentColorHex": "#2D2D2D",
        "roughness": 0.85,
        "metalness": 0,
        "transmission": 0,
        "ior": 1.5,
        "opacity": 1,
        "clearcoat": 0,
        "sheen": 0.35,
        "doubleSide": true,
        "weavePattern": "cotton_weave",
        "patternScale": 18,
        "wearAmount": 0.1,
        "hasCustomEmblem": false,
        "emblemArtStyle": "typography_slogan",
        "emblemArtBrief": "renda preta",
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
        "prompt": "renda preta"
      },
      "exported_texture_path": "textures/mh_assets/asset_2803_albedo.png",
      "file_hashes_sha256": {
        "mhclo": "847421d4ba77173ccdda43474797d1c09a7123ae2b0cb482919e4b1c50287134",
        "obj": "be1359b7cad1750d509d79cb33d016ed1611ef3bdd16ca5a72e630f8a285a76c",
        "mhmat": "3e73704772d2f57a9ccd62a01e24aa3325a4e2b4fdb25f3da54ef5ca4e2a48f3",
        "diffuse": "97b69480fc4f9ac5b85e1983f93cfc1e293fbb5c8ba1f5c394ece0d561bf8399"
      },
      "urls": {
        "pageUrl": "https://www.makehumancommunity.org/node/2803",
        "mhcloUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/4298/1852998971/floppy_overknee_shoe.mhclo",
        "objUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/4298/189872066/floppy_overknee_shoe.obj",
        "mhmatUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/4298/1282506656/floppy_overknee_shoe.mhmat",
        "diffuseUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/4298/1251977354/floppy_overknee_shoe_diff.png",
        "thumbUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/4298/99511405/floppy_overknee_shoe.thumb",
        "renderUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/4298/99511405/floppy_overknee_shoe.thumb"
      }
    },
    {
      "nid": 2949,
      "name": "heart_shirt",
      "slot": "top",
      "slot_label_pt": "Blusa / Camisa",
      "raw_category": "Shirt/T-shirt/Sweater",
      "basemesh": "hm08",
      "raw_basemesh": "hm08",
      "author": "JALdMIC",
      "license": "CC-BY",
      "z_depth": 69,
      "target_fit_preview": {
        "status": "encaixe_ok",
        "label_pt": "Encaixe OK ✓",
        "severity": "ok",
        "reasons": [],
        "fitted_bbox_m": {
          "min": [
            -0.146,
            1.155,
            -0.064
          ],
          "max": [
            0.146,
            1.433,
            0.161
          ],
          "size": [
            0.292,
            0.278,
            0.225
          ]
        },
        "fitted_median_edge_m": 0.021,
        "fitted_max_edge_m": 0.0485,
        "fitted_long_edge_pct": 0.89,
        "penetration_pct": 0,
        "degenerate_tri_pct": 0,
        "out_of_bounds_m": 0
      },
      "source_mesh_stats": {
        "vertices": 512,
        "faces": 450,
        "triangles": 900,
        "edges": 965,
        "bbox_obj_units": {
          "min": [
            -1.642,
            11.088,
            -0.8
          ],
          "max": [
            1.642,
            13.962,
            1.558
          ],
          "size": [
            3.284,
            2.874,
            2.358
          ]
        },
        "median_edge_length": 0.1938,
        "max_edge_length": 0.4693,
        "long_edge_ratio_pct_over_2x_median": 0.83,
        "max_to_median_ratio": 2.42,
        "is_suspicious_source_mesh": true,
        "suspicious_badge": "malha suspeita — testar no preview",
        "suspicious_reasons": [
          "BBox fora do espaço do corpo (X:[-1.6,1.6] Y:[11.1,14.0] Z:[-0.8,1.6])"
        ]
      },
      "chosen_color_hex": "#121212",
      "diffuse_avg_hex": "#A3A3A3",
      "diffuse_avg_rgb": [
        0.639,
        0.639,
        0.639
      ],
      "diffuse_avg_source": "mhmat_diffuse_color",
      "multiplicative_tint_rgb": [
        0.11,
        0.11,
        0.11
      ],
      "use_original_texture": false,
      "material_spec": {
        "materialClass": "cloth",
        "summaryPt": "Top estilo regata em renda preta trabalhada com textura de malha delicada e elegante.",
        "baseColorHex": "#121212",
        "secondaryColorHex": "#0A0A0A",
        "accentColorHex": "#242424",
        "roughness": 0.85,
        "metalness": 0,
        "transmission": 0,
        "ior": 1.5,
        "opacity": 1,
        "clearcoat": 0,
        "sheen": 0.4,
        "doubleSide": true,
        "weavePattern": "cotton_weave",
        "patternScale": 18,
        "wearAmount": 0.1,
        "hasCustomEmblem": false,
        "emblemArtStyle": "emblem_patch",
        "emblemArtBrief": "Nenhuma estampa aplicada, o foco é a textura sofisticada de renda preta em todo o tecido.",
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
        "prompt": "renda preta"
      },
      "exported_texture_path": "textures/mh_assets/asset_2949_albedo.png",
      "file_hashes_sha256": {
        "mhclo": "2c76399c90b0bafb41ae4199a57a78dd81190aa90bd6d4b6bee2a0bfa797b2c7",
        "obj": "95e48148340e263b7e020d8f2d9314f613c09eae4ac3e8e4e0db877ebb3f54a7",
        "mhmat": "c6ac23ca5b812ecaa76a45b08daba71d2699fff62989f1af9271e8c8d53dff10",
        "diffuse": null
      },
      "urls": {
        "pageUrl": "https://www.makehumancommunity.org/node/2949",
        "mhcloUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/6992/385948471/heart_shirt.mhclo",
        "objUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/6992/1643981261/heart_shirt.obj",
        "mhmatUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/6992/1835370557/heart_shirt.mhmat",
        "diffuseUrl": "",
        "thumbUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/6992/1247386656/heart_shirt.thumb",
        "renderUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/6992/791950182/heart_shirtpreview.png"
      }
    },
    {
      "nid": 1958,
      "name": "Elvs Long Cardigan1",
      "slot": "outerwear",
      "slot_label_pt": "Casaco / Jaqueta",
      "raw_category": "Uniform/Armor",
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
            -0.473,
            0.315,
            -0.129
          ],
          "max": [
            0.473,
            1.439,
            0.231
          ],
          "size": [
            0.945,
            1.124,
            0.36
          ]
        },
        "fitted_median_edge_m": 0.0158,
        "fitted_max_edge_m": 0.0538,
        "fitted_long_edge_pct": 0.33,
        "penetration_pct": 0,
        "degenerate_tri_pct": 0,
        "out_of_bounds_m": 0
      },
      "source_mesh_stats": {
        "vertices": 5289,
        "faces": 10227,
        "triangles": 10227,
        "edges": 15517,
        "bbox_obj_units": {
          "min": [
            -4.685,
            -5.268,
            -1.185
          ],
          "max": [
            4.693,
            5.386,
            2.215
          ],
          "size": [
            9.378,
            10.654,
            3.4
          ]
        },
        "median_edge_length": 0.1543,
        "max_edge_length": 0.5579,
        "long_edge_ratio_pct_over_2x_median": 0.36,
        "max_to_median_ratio": 3.62,
        "is_suspicious_source_mesh": false,
        "suspicious_badge": null,
        "suspicious_reasons": []
      },
      "chosen_color_hex": "#121212",
      "diffuse_avg_hex": "#6D1B19",
      "diffuse_avg_rgb": [
        0.426,
        0.104,
        0.099
      ],
      "diffuse_avg_source": "png_pixels",
      "multiplicative_tint_rgb": [
        0.166,
        0.677,
        0.714
      ],
      "use_original_texture": false,
      "material_spec": {
        "materialClass": "cloth",
        "summaryPt": "Cardigã longo em renda preta semi-transparente com trama delicada de algodão e efeito translúcido.",
        "baseColorHex": "#121212",
        "secondaryColorHex": "#0A0A0A",
        "accentColorHex": "#242424",
        "roughness": 0.78,
        "metalness": 0,
        "transmission": 0.35,
        "ior": 1.5,
        "opacity": 0.65,
        "clearcoat": 0.1,
        "sheen": 0.3,
        "doubleSide": true,
        "weavePattern": "cotton_weave",
        "patternScale": 22,
        "wearAmount": 0.05,
        "hasCustomEmblem": false,
        "emblemArtStyle": "typography_slogan",
        "emblemArtBrief": "renda preta semi transparente",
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
        "prompt": "renda preta semi transparente"
      },
      "exported_texture_path": "textures/mh_assets/asset_1958_albedo.png",
      "file_hashes_sha256": {
        "mhclo": "2a00cdd91b3d7df0c34826e643912244aa5945b0ddb8acd7300671e2b420a03e",
        "obj": "812806e31b4b777b39c7f709e8535fadd40d0f8ba311a55b3234cb23957794d7",
        "mhmat": "162a75c7b4165de9d4740977eea5d565d876a1c250f42bf8464d796ff60b9e3f",
        "diffuse": "8f2597fe8cc7c708b946b75b034b0b7ce9e15ee871673568b435c7b870dd0327"
      },
      "urls": {
        "pageUrl": "https://www.makehumancommunity.org/node/1958",
        "mhcloUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/2512/1264190065/frill_openfrontshirt.mhclo",
        "objUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/2512/248667314/frill_openfrontshirt.obj",
        "mhmatUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/2512/1534608217/frill_openfrontshirt.mhmat",
        "diffuseUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/2512/1163904341/frill_openfrontshirt.png",
        "thumbUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/2512/327288358/frill_openfrontshirt.thumb",
        "renderUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/2512/991628617/sweater1_opill.png"
      }
    },
    {
      "nid": 2587,
      "name": "Elvs Circle Chain Anklet1",
      "slot": "accessory",
      "slot_label_pt": "Acessório",
      "raw_category": "Jewelry",
      "basemesh": "hm08",
      "raw_basemesh": "hm08",
      "author": "Elvaerwyn",
      "license": "CC-BY",
      "z_depth": 50,
      "target_fit_preview": {
        "status": "encaixe_ok",
        "label_pt": "Encaixe OK ✓",
        "severity": "ok",
        "reasons": [],
        "fitted_bbox_m": {
          "min": [
            0.15,
            0.075,
            -0.012
          ],
          "max": [
            0.213,
            0.096,
            0.076
          ],
          "size": [
            0.063,
            0.021,
            0.089
          ]
        },
        "fitted_median_edge_m": 0.0012,
        "fitted_max_edge_m": 0.002,
        "fitted_long_edge_pct": 0,
        "penetration_pct": 0,
        "degenerate_tri_pct": 0,
        "out_of_bounds_m": 0
      },
      "source_mesh_stats": {
        "vertices": 6600,
        "faces": 6600,
        "triangles": 13200,
        "edges": 13200,
        "bbox_obj_units": {
          "min": [
            1.379,
            -7.42,
            -0.134
          ],
          "max": [
            2.028,
            -7.228,
            0.761
          ],
          "size": [
            0.649,
            0.191,
            0.895
          ]
        },
        "median_edge_length": 0.0089,
        "max_edge_length": 0.011,
        "long_edge_ratio_pct_over_2x_median": 0,
        "max_to_median_ratio": 1.24,
        "is_suspicious_source_mesh": false,
        "suspicious_badge": null,
        "suspicious_reasons": []
      },
      "chosen_color_hex": "#808080",
      "diffuse_avg_hex": "#B29B64",
      "diffuse_avg_rgb": [
        0.699,
        0.608,
        0.392
      ],
      "diffuse_avg_source": "png_pixels",
      "multiplicative_tint_rgb": [
        0.719,
        0.825,
        1.281
      ],
      "use_original_texture": false,
      "material_spec": null,
      "exported_texture_path": null,
      "file_hashes_sha256": {
        "mhclo": "a78bcc4d735a9737bf6f69270da04ff1bef9827b06a7bbfcc81cf1d2df52ac24",
        "obj": "99ffef86bfd5ba06da4d9aea1bb98f62f2cd1f717570539af9a4e781084ae57d",
        "mhmat": "f4dac6be3fd9b002cc99bb5caa4cb6c04dcbb29cbe909e8447f48bd952df5145",
        "diffuse": "2449f87afd79e6569cca8f97926a11714ef7e5463ac5a9ae8fb5ccb1c773dc8a"
      },
      "urls": {
        "pageUrl": "https://www.makehumancommunity.org/node/2587",
        "mhcloUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/2512/2096869031/elvs_circle_chain_anklet1.mhclo",
        "objUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/2512/1627879565/elvs_circle_chain_anklet1.obj",
        "mhmatUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/2512/1888350787/elvs_circle_chain_anklet1.mhmat",
        "diffuseUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/2512/414603748/chaintex1.png",
        "thumbUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/2512/1410917851/elvs_circle_chain_anklet1.thumb",
        "renderUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/2512/234244819/ankopill.png"
      }
    },
    {
      "nid": 2552,
      "name": "Leather bracelet",
      "slot": "accessory",
      "slot_label_pt": "Acessório",
      "raw_category": "Accessory",
      "basemesh": "hm08",
      "raw_basemesh": "hm08",
      "author": "culturalibre",
      "license": "CC-BY",
      "z_depth": 50,
      "target_fit_preview": {
        "status": "encaixe_ok",
        "label_pt": "Encaixe OK ✓",
        "severity": "ok",
        "reasons": [],
        "fitted_bbox_m": {
          "min": [
            -0.443,
            1.027,
            0.147
          ],
          "max": [
            -0.4,
            1.069,
            0.186
          ],
          "size": [
            0.043,
            0.042,
            0.039
          ]
        },
        "fitted_median_edge_m": 0.0006,
        "fitted_max_edge_m": 0.0019,
        "fitted_long_edge_pct": 1.01,
        "penetration_pct": 0,
        "degenerate_tri_pct": 1.64,
        "out_of_bounds_m": 0
      },
      "source_mesh_stats": {
        "vertices": 6442,
        "faces": 12884,
        "triangles": 12884,
        "edges": 19326,
        "bbox_obj_units": {
          "min": [
            -4.478,
            2.177,
            1.545
          ],
          "max": [
            -4.043,
            2.627,
            1.929
          ],
          "size": [
            0.435,
            0.449,
            0.384
          ]
        },
        "median_edge_length": 0.005,
        "max_edge_length": 0.0203,
        "long_edge_ratio_pct_over_2x_median": 1.61,
        "max_to_median_ratio": 4.05,
        "is_suspicious_source_mesh": false,
        "suspicious_badge": null,
        "suspicious_reasons": []
      },
      "chosen_color_hex": "#E2E8F0",
      "diffuse_avg_hex": "#FFFFFF",
      "diffuse_avg_rgb": [
        1,
        1,
        1
      ],
      "diffuse_avg_source": "mhmat_diffuse_color",
      "multiplicative_tint_rgb": [
        0.886,
        0.91,
        0.941
      ],
      "use_original_texture": false,
      "material_spec": {
        "materialClass": "metal",
        "summaryPt": "Metal prateado cromado escovado e polido com brilho especular intenso, aplicado no bracelete de metal.",
        "baseColorHex": "#E2E8F0",
        "secondaryColorHex": "#94A3B8",
        "accentColorHex": "#F8FAFC",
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
        "emblemArtStyle": "rock_metal",
        "emblemArtBrief": "metal prateado cromado escovado polido com brilho especular",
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
        "prompt": "metal prateado cromado escovado polido com brilho especular"
      },
      "exported_texture_path": "textures/mh_assets/asset_2552_albedo.png",
      "file_hashes_sha256": {
        "mhclo": "d92c78ab3dd8379f6740530710f7f1ed6303835b160a06b41189b82dcb4b7272",
        "obj": "9b580ebeee4ee954fa2af667215a1ee57319d71eb1bb3c3b298c358cbd265e07",
        "mhmat": "39b12702fe381070ffa47dc5a45ed954fd9fd7ed1a97ed51e233326a7cfa9981",
        "diffuse": "eeb8d0b26dafb88ef397e750895d77915e2453a9a398284fa78f967517ec6c09"
      },
      "urls": {
        "pageUrl": "https://www.makehumancommunity.org/node/2552",
        "mhcloUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/4881/1666825423/leather_bracelet.mhclo",
        "objUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/4881/555351382/leather_bracelet.obj",
        "mhmatUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/4881/2125395251/leather_bracelet.mhmat",
        "diffuseUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/4881/78708877/tex_u1_v1.jpeg",
        "thumbUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/4881/640717617/leather_bracelet.thumb",
        "renderUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/4881/1870280482/bracelet.png"
      }
    },
    {
      "nid": 971,
      "name": "spike collar",
      "slot": "accessory",
      "slot_label_pt": "Acessório",
      "raw_category": "Jewelry",
      "basemesh": "hm08",
      "raw_basemesh": "hm08",
      "author": "punkduck",
      "license": "CC-BY",
      "z_depth": 50,
      "target_fit_preview": {
        "status": "encaixe_ok",
        "label_pt": "Encaixe OK ✓",
        "severity": "ok",
        "reasons": [],
        "fitted_bbox_m": {
          "min": [
            -0.078,
            1.422,
            -0.031
          ],
          "max": [
            0.076,
            1.479,
            0.093
          ],
          "size": [
            0.155,
            0.057,
            0.124
          ]
        },
        "fitted_median_edge_m": 0.0047,
        "fitted_max_edge_m": 0.0204,
        "fitted_long_edge_pct": 7.62,
        "penetration_pct": 0,
        "degenerate_tri_pct": 0,
        "out_of_bounds_m": 0
      },
      "source_mesh_stats": {
        "vertices": 2319,
        "faces": 2116,
        "triangles": 4232,
        "edges": 4403,
        "bbox_obj_units": {
          "min": [
            -0.784,
            5.27,
            -0.348
          ],
          "max": [
            0.764,
            5.802,
            0.96
          ],
          "size": [
            1.548,
            0.532,
            1.308
          ]
        },
        "median_edge_length": 0.0403,
        "max_edge_length": 0.2026,
        "long_edge_ratio_pct_over_2x_median": 9.72,
        "max_to_median_ratio": 5.03,
        "is_suspicious_source_mesh": false,
        "suspicious_badge": null,
        "suspicious_reasons": []
      },
      "chosen_color_hex": "#E5E7EB",
      "diffuse_avg_hex": "#464646",
      "diffuse_avg_rgb": [
        0.274,
        0.273,
        0.273
      ],
      "diffuse_avg_source": "png_pixels",
      "multiplicative_tint_rgb": [
        3.282,
        3.317,
        3.381
      ],
      "use_original_texture": false,
      "material_spec": {
        "materialClass": "metal",
        "summaryPt": "Colar de tachas com acabamento em metal prateado cromado escovado e polido com alto brilho especular, seguindo o estilo punk/gótico.",
        "baseColorHex": "#E5E7EB",
        "secondaryColorHex": "#9CA3AF",
        "accentColorHex": "#FFFFFF",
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
        "emblemArtStyle": "rock_metal",
        "emblemArtBrief": "Nenhum emblema customizado aplicado.",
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
        "prompt": "metal prateado cromado escovado polido com brilho especular"
      },
      "exported_texture_path": "textures/mh_assets/asset_971_albedo.png",
      "file_hashes_sha256": {
        "mhclo": "9b770ba804134b588304c838c65214830f21ec5ab0c68e8f77c2e032bc3e1563",
        "obj": "d4b4f6515c485dd4568e2a50ff385b9a4663f5d6a092fbb4d1c882214b66802d",
        "mhmat": "65b3bff1ce34321be0aa902bee147a315bbfb7f7f6154562cc661db5d18d4546",
        "diffuse": "9b10ca31a9d9b272ef62ea5fbb550838517dd47107dceb5f8b476d007946dca5"
      },
      "urls": {
        "pageUrl": "https://www.makehumancommunity.org/node/971",
        "mhcloUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/1665/523538118/spike_collar.mhclo",
        "objUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/1665/446253731/spike_collar.obj",
        "mhmatUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/1665/359377086/spike_collar.mhmat",
        "diffuseUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/1665/60929444/spike_collar.png",
        "thumbUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/1665/129344182/spike_collar.thumb",
        "renderUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/1665/1683816832/spike_collar_example.jpg"
      }
    },
    {
      "nid": 1656,
      "name": "male classic jeans (belt)",
      "slot": "accessory",
      "slot_label_pt": "Acessório",
      "raw_category": "Accessory",
      "basemesh": "hm08",
      "raw_basemesh": "hm08",
      "author": "punkduck",
      "license": "CC-BY",
      "z_depth": 54,
      "target_fit_preview": {
        "status": "encaixe_ok",
        "label_pt": "Encaixe OK ✓",
        "severity": "ok",
        "reasons": [],
        "fitted_bbox_m": {
          "min": [
            -0.149,
            0.942,
            -0.063
          ],
          "max": [
            0.148,
            1.05,
            0.146
          ],
          "size": [
            0.297,
            0.108,
            0.209
          ]
        },
        "fitted_median_edge_m": 0.0147,
        "fitted_max_edge_m": 0.0504,
        "fitted_long_edge_pct": 13.33,
        "penetration_pct": 0,
        "degenerate_tri_pct": 0,
        "out_of_bounds_m": 0
      },
      "source_mesh_stats": {
        "vertices": 518,
        "faces": 510,
        "triangles": 1020,
        "edges": 1023,
        "bbox_obj_units": {
          "min": [
            -1.648,
            1.653,
            -0.795
          ],
          "max": [
            1.648,
            2.471,
            1.593
          ],
          "size": [
            3.296,
            0.818,
            2.388
          ]
        },
        "median_edge_length": 0.1032,
        "max_edge_length": 0.4297,
        "long_edge_ratio_pct_over_2x_median": 36.36,
        "max_to_median_ratio": 4.17,
        "is_suspicious_source_mesh": true,
        "suspicious_badge": "malha suspeita — testar no preview",
        "suspicious_reasons": [
          "36.4% das arestas > 2× a mediana (malha irregular)"
        ]
      },
      "chosen_color_hex": "#1A1A1A",
      "diffuse_avg_hex": "#1D1615",
      "diffuse_avg_rgb": [
        0.114,
        0.087,
        0.082
      ],
      "diffuse_avg_source": "png_pixels",
      "multiplicative_tint_rgb": [
        0.896,
        1.168,
        1.245
      ],
      "use_original_texture": false,
      "material_spec": {
        "materialClass": "leather",
        "summaryPt": "Cinto de couro preto fosco com textura de grão clássica e detalhes PBR de desgaste realista.",
        "baseColorHex": "#1A1A1A",
        "secondaryColorHex": "#0D0D0D",
        "accentColorHex": "#C0C0C0",
        "roughness": 0.45,
        "metalness": 0.04,
        "transmission": 0,
        "ior": 1.5,
        "opacity": 1,
        "clearcoat": 0.2,
        "sheen": 0,
        "doubleSide": true,
        "weavePattern": "leather_grain",
        "patternScale": 16,
        "wearAmount": 0.15,
        "hasCustomEmblem": false,
        "emblemArtStyle": "emblem_patch",
        "emblemArtBrief": "couro preto com fivela de prata",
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
        "prompt": "couro preto com fivela de prata"
      },
      "exported_texture_path": "textures/mh_assets/asset_1656_albedo.png",
      "file_hashes_sha256": {
        "mhclo": "ec60d037c75e2a357f0718c0e33d2039566f3d2db5d0e66f57523a2672799044",
        "obj": "cab11861dfe4255516b2832ba8b07427dde64a9c59ad10f17e6ac50a9d6ee748",
        "mhmat": "d47caecdd4902aad262889410910e2df9f539c68c47f666ae0ad5b67a314ba57",
        "diffuse": "603ed5f950ce2a5bfb618008063bbec05ea3d783a74141cb6d21d1e135d99898"
      },
      "urls": {
        "pageUrl": "https://www.makehumancommunity.org/node/1656",
        "mhcloUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/1665/128518754/belt4-male-cjeans.mhclo",
        "objUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/1665/1213608841/belt4-male-cjeans.obj",
        "mhmatUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/1665/1079791359/belt4-male-cjeans.mhmat",
        "diffuseUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/1665/1085658777/belt4-male-cjeans.png",
        "thumbUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/1665/1430462064/belt4-male-cjeans.thumb",
        "renderUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/1665/1808453952/belt4-male-cjeans-example.jpg"
      }
    }
  ],
  "project_accessories": [],
  "morphology_studio": {
    "gender": "female",
    "height_m": 1.7,
    "head_scale": 1.05,
    "neck_length": 1,
    "neck_thickness": 0.9,
    "shoulder_width": 0.88,
    "chest_volume": 0.8,
    "bust_volume": 0.46,
    "waist_width": 0.73,
    "hip_width": 0.93,
    "glute_volume": 0.9,
    "arm_length": 1,
    "arm_thickness": 0.89,
    "leg_length": 1.04,
    "leg_thickness": 0.93,
    "hand_scale": 0.95,
    "foot_scale": 0.95,
    "muscle_definition": 0.38,
    "body_fat": 0.16,
    "posture_slouch": 0,
    "face_width": 0.96,
    "jaw_width": 0.8,
    "jaw_sharpness": 0.75,
    "chin_length": 0.93,
    "cheekbone_prominence": 0.86,
    "cheek_hollow": 0.2,
    "brow_ridge": 0.17,
    "eye_size": 1.17,
    "eye_spacing": 1,
    "eye_tilt": 0.03,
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
    "nose_length": 0.87,
    "nose_width": 0.83,
    "nose_bridge": 0.9,
    "mouth_width": 0.92,
    "lip_fullness": 0.97,
    "ear_size": 1,
    "ear_pointiness": 0,
    "snout_projection": 0,
    "underbite_jaw": 0,
    "torso_hunch": 0,
    "beast_legs": 0,
    "claw_length": 0,
    "cartoon_taper": 0.13,
    "skin_hex": "#e6bfaa",
    "hair_hex": "#2b2626",
    "hair_accent_hex": "#3e332d",
    "hair_highlight_pattern": "mechas",
    "hair_highlight_intensity": 0.75,
    "hair_style": "bald",
    "hair_volume": 1,
    "eye_left_hex": "#EF4444",
    "eye_right_hex": "#EF4444",
    "eye_left_pack": "system_eye_materials01",
    "eye_left_texture": "grey_steel_eye.png",
    "eye_right_pack": "system_eye_materials01",
    "eye_right_texture": "grey_steel_eye.png",
    "eye_iris_disc_pct": 52,
    "underwear_hex": "#929292",
    "underwear_style": "none",
    "facial_scar": 0,
    "facial_hair": 0,
    "eyeliner_intensity": 0.2,
    "noir_ink_crevice": 0.03,
    "eye_material": {
      "presetId": "demon_crimson",
      "pupilShape": "vertical_slit",
      "irisPattern": "cracked_ember",
      "scleraHex": "#0D080A",
      "secondaryHex": "#FCA5A5",
      "emissiveEnabled": true,
      "emissiveHex": "#FF1E1E",
      "emissiveIntensity": 2.6,
      "roughness": 0.08,
      "summaryPt": "Olho demoníaco com esclera obsidiana e íris vermelha em brasa."
    }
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
      "studio_value": 1.7,
      "status": "mpfb_macro",
      "mpfb_parameter": "macrodetails-height/Height",
      "mpfb_value": "0.439 (170 cm)"
    },
    {
      "studio_key": "muscle_definition",
      "studio_value": 0.38,
      "status": "mpfb_macro",
      "mpfb_parameter": "macrodetails-universal/Muscle",
      "mpfb_value": "0.380"
    },
    {
      "studio_key": "body_fat",
      "studio_value": 0.16,
      "status": "mpfb_macro",
      "mpfb_parameter": "macrodetails-universal/Weight",
      "mpfb_value": "0.320"
    },
    {
      "studio_key": "bust_volume",
      "studio_value": 0.46,
      "status": "mpfb_macro",
      "mpfb_parameter": "breast/BreastSize (somente feminino)",
      "mpfb_value": "0.460"
    },
    {
      "studio_key": "leg_length",
      "studio_value": 1.04,
      "status": "mpfb_macro",
      "mpfb_parameter": "macrodetails-proportions/BodyProportions + legs/legs-scale-vert",
      "mpfb_value": "0.544 (delta 0.14)"
    },
    {
      "studio_key": "shoulder_width",
      "studio_value": 0.88,
      "status": "mpfb_target",
      "mpfb_parameter": "shoulders/shoulders-dist-decr|incr",
      "mpfb_value": "-0.429"
    },
    {
      "studio_key": "chest_volume",
      "studio_value": 0.8,
      "status": "mpfb_target",
      "mpfb_parameter": "torso/torso-scale-horiz + torso/torso-scale-depth",
      "mpfb_value": "-0.667"
    },
    {
      "studio_key": "waist_width",
      "studio_value": 0.73,
      "status": "mpfb_target",
      "mpfb_parameter": "stomach/stomach-waist-decr|incr",
      "mpfb_value": "-0.771"
    },
    {
      "studio_key": "hip_width",
      "studio_value": 0.93,
      "status": "mpfb_target",
      "mpfb_parameter": "hip/hip-scale-horiz-decr|incr",
      "mpfb_value": "-0.250"
    },
    {
      "studio_key": "glute_volume",
      "studio_value": 0.9,
      "status": "mpfb_target",
      "mpfb_parameter": "buttocks/buttocks-volume-decr|incr",
      "mpfb_value": "-0.286"
    },
    {
      "studio_key": "arm_length",
      "studio_value": 1,
      "status": "mpfb_target",
      "mpfb_parameter": "armslegs/upperarm-length + lowerarm-length",
      "mpfb_value": "0.000"
    },
    {
      "studio_key": "arm_thickness",
      "studio_value": 0.89,
      "status": "mpfb_target",
      "mpfb_parameter": "armslegs/upperarm-scale-depth + lowerarm-scale-depth",
      "mpfb_value": "-0.367"
    },
    {
      "studio_key": "leg_thickness",
      "studio_value": 0.93,
      "status": "mpfb_target",
      "mpfb_parameter": "armslegs/upperleg-scale-depth + lowerleg-scale-depth",
      "mpfb_value": "-0.233"
    },
    {
      "studio_key": "hand_scale",
      "studio_value": 0.95,
      "status": "mpfb_target",
      "mpfb_parameter": "armslegs/l-hand-scale + r-hand-scale",
      "mpfb_value": "-0.200"
    },
    {
      "studio_key": "foot_scale",
      "studio_value": 0.95,
      "status": "mpfb_target",
      "mpfb_parameter": "armslegs/l-foot-scale + r-foot-scale",
      "mpfb_value": "-0.200"
    },
    {
      "studio_key": "neck_length",
      "studio_value": 1,
      "status": "mpfb_target",
      "mpfb_parameter": "neck/neck-scale-vert-decr|incr",
      "mpfb_value": "0.000"
    },
    {
      "studio_key": "neck_thickness",
      "studio_value": 0.9,
      "status": "mpfb_target",
      "mpfb_parameter": "neck/neck-scale-horiz + neck-scale-depth",
      "mpfb_value": "-0.357"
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
      "studio_value": 0.96,
      "status": "mpfb_target",
      "mpfb_parameter": "head/head-scale-horiz-decr|incr",
      "mpfb_value": "-0.160"
    },
    {
      "studio_key": "jaw_width",
      "studio_value": 0.8,
      "status": "mpfb_target",
      "mpfb_parameter": "chin/chin-jaw-width-decr|incr",
      "mpfb_value": "-0.571"
    },
    {
      "studio_key": "jaw_sharpness",
      "studio_value": 0.75,
      "status": "mpfb_target",
      "mpfb_parameter": "head/head-angular-in|out",
      "mpfb_value": "0.500"
    },
    {
      "studio_key": "chin_length",
      "studio_value": 0.93,
      "status": "mpfb_target",
      "mpfb_parameter": "chin/chin-height-decr|incr",
      "mpfb_value": "-0.200"
    },
    {
      "studio_key": "cheekbone_prominence",
      "studio_value": 0.86,
      "status": "mpfb_target",
      "mpfb_parameter": "cheek/l-cheek-bones-decr|incr + r-cheek-bones",
      "mpfb_value": "0.738"
    },
    {
      "studio_key": "cheek_hollow",
      "studio_value": 0.2,
      "status": "mpfb_target",
      "mpfb_parameter": "cheek/l-cheek-inner-decr + r-cheek-inner-decr",
      "mpfb_value": "-0.200"
    },
    {
      "studio_key": "brow_ridge",
      "studio_value": 0.17,
      "status": "mpfb_target",
      "mpfb_parameter": "forehead/forehead-trans-forward",
      "mpfb_value": "-0.345"
    },
    {
      "studio_key": "eye_size",
      "studio_value": 1.17,
      "status": "mpfb_target",
      "mpfb_parameter": "eyes/l-eye-scale + r-eye-scale",
      "mpfb_value": "0.309"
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
      "studio_value": 0.03,
      "status": "mpfb_target",
      "mpfb_parameter": "eyes/l-eye-corner1-up|down + r-eye-corner1-up|down",
      "mpfb_value": "0.030"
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
      "studio_value": 0.87,
      "status": "mpfb_target",
      "mpfb_parameter": "nose/nose-scale-vert-decr|incr",
      "mpfb_value": "-0.371"
    },
    {
      "studio_key": "nose_width",
      "studio_value": 0.83,
      "status": "mpfb_target",
      "mpfb_parameter": "nose/nose-scale-horiz-decr|incr",
      "mpfb_value": "-0.486"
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
      "studio_value": 0.92,
      "status": "mpfb_target",
      "mpfb_parameter": "mouth/mouth-scale-horiz-decr|incr",
      "mpfb_value": "-0.267"
    },
    {
      "studio_key": "lip_fullness",
      "studio_value": 0.97,
      "status": "mpfb_target",
      "mpfb_parameter": "mouth/mouth-upperlip-volume + mouth-lowerlip-volume",
      "mpfb_value": "-0.040"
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
      "studio_value": 0.03,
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
      "studio_value": 0.2,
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
    "smile": 0.1,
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
    "lighting_mood": "noir_night",
    "viewport_brightness": 1.12,
    "sculpt_deltas": {}
  },
  "scene_light": {
    "azimuthDeg": 74,
    "elevationDeg": 32,
    "intensity": 1.15,
    "color": "#FFF6EA",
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
      "Flashlight_Search"
    ],
    "reactive_studio_clips": [
      {
        "id": "react_1798349529165_pq91",
        "name": "Lobisomem Farejando e Caminhando Curvado",
        "duration_sec": 14.96,
        "fps": 24,
        "frame_count": 360,
        "loop": true,
        "bones_count": 49,
        "spheres_summary": [
          "Rastro no Chão:approach(manual)",
          "Farejar Lados:look_at(pendulum)",
          "Ameaça Baixa Cabeça:dodge(manual)",
          "Giro Predador Tronco:attention(zigzag)"
        ],
        "created_at": "2026-12-27T05:32:09.165Z"
      }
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
# Exemplo Godot 4.8 (GDScript) — Aplicar uuh_noir_toon.gdshader + contorno em vampire_girl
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
