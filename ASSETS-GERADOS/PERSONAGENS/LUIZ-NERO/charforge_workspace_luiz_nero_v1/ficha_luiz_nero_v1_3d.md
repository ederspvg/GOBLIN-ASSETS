# Ficha Técnica Verificável — LUIZ-NERO-V1

> Documento técnico portável e verificável gerado pelo **Goblin Model Studio** para replicação determinística no pipeline **Blender 5.3 + MPFB2 + Godot 4.8 (`gl_compatibility`)**.

> [!WARNING]
> **⚠ DISTORÇÃO VISÍVEL NO PREVIEW 3D (2 de 8 peças):** As peças abaixo apresentaram distorção geométrica ao aplicar o fit baricêntrico `.mhclo` no viewport 3D (mantidas por escolha manual do usuário):
> - **Sagerfrog's Glasses 04** (`NID: 3334` · basemesh informativo: `hm08`): Malha esticada no encaixe (aresta máx 2.9 cm · 11.0× mediana) · 35.1% das arestas > 2× mediana após fit (malha irregular)
> - **Elvs Multi Bangle Bracelet1** (`NID: 1433` · basemesh informativo: `hm08`): 16.9% das arestas > 2× mediana após fit (malha irregular)

## 1. Identidade, Gênero & Base 3D

| Campo | Valor |
| :--- | :--- |
| **Nome do Personagem / Projeto** | LUIZ-NERO-V1 |
| **Código do Projeto** | `proj_1797966307566` |
| **Gênero do Modelo** | **Homem** (`male`) · MPFB2 `Gender = 1.00` |
| **Altura Total** | 1.95 m (195 cm) |
| **Família Anatômica** | Noir Graphic (The Wolf Among Us / Alan Wake / Arcane) (`noir_graphic`) |
| **Estilo de Arte** | `realistic` |
| **Pipeline Alvo** | Blender 5.3 + MPFB2 (`hm09`) + godot_4_8 (`gl_compatibility`) |
| **Malha Base 3D** | MakeHuman / MPFB2 Base Oficial (CC0 · 19.158 vértices · 53 ossos) — https://github.com/makehumancommunity/makehuman |
| **Cor da Pele** | `#E0B79B` |
| **Roupa Base (Somente Preview)** | Sem Roupa Base (Pele Pura) (`none`) · Cor `#222222` — _sem malha externa_ |
| **Exportado em (UTC)** | `2026-12-22T19:15:52.068Z` |

## 2. Olhos — Packs MPFB2 Reais & Heterocromia Calibrada por Disco

- **Heterocromia (1 olho de cada cor/textura):** Não (mesmo material em ambos os olhos)
- **Calibração do Disco da Íris:** **`52%`** do diâmetro visível do globo ocular → **`245 px`** em textura `1024×1024` (referência validada: `52%` = `245 px` com esclera visível nos cantos e pupila preto puro `#040406`).
- **URL Oficial dos Asset Packs MPFB2:** https://www.makehumancommunity.org/content/asset_packs.html

| Olho | Malha | Pack MPFB2 | Textura / `.mhmat` | Cor Alvo (Hex) | Disco Íris (%) | Diâmetro em 1024² |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Olho Esquerdo** | `eye_l` | `system_eye_materials01` | `grey_steel_eye.png` / `grey_steel_eye.mhmat` | `#5A7285` | `52%` | `245 px` |
| **Olho Direito** | `eye_r` | `system_eye_materials01` | `grey_steel_eye.png` / `grey_steel_eye.mhmat` | `#5A7285` | `52%` | `245 px` |

### 2.1 Formato dos Olhos (Targets Oficiais MakeHuman CC0 — `eyes/*.target`)

- **Preset de Formato dos Olhos:** **Padrão MakeHuman** (`default`)
- _Usando formato padrão neutro do MakeHuman (todos os deltas `eyes/*.target` em `0.000`)._

## 3. Cabelo / Penteado

- **Origem:** Asset 3D MakeHuman Community (`.mhclo` + `.obj`)
- **Nome:** Elvs Maxwell Hair
- **Código (MakeHuman NID):** `1639`
- **Basemesh (selo informativo `.mhclo`):** `hm08`
- **Status do Target / Encaixe no Preview 3D:** **Encaixe OK ✓**
- **Qualidade da Malha-Fonte (`.obj`):** **regular**
- **Autor:** Elvaerwyn
- **Licença:** CC-BY
- **Estatísticas da Malha-Fonte (`.obj`):** `765` vértices · `1468` faces · `1468` tris
  - **BBox (X/Y/Z em unidades `.obj`):** X:[-0.93, 0.90] (Δ1.83) · Y:[7.33, 9.55] (Δ2.22) · Z:[-0.50, 1.76] (Δ2.26)
  - **Arestas (`.obj`):** mediana `0.1204` · máxima `0.4053` (`3.37×` mediana) · **`9.86%` acima de 2× mediana**
- **Cor Alvo Escolhida:** `#C8A16B` (Tint Multiplicativo)
- **Média do Difuso Original:** `#7A0D0B` · RGB `[0.48, 0.051, 0.042]` (fonte: `png_pixels`)
- **Multiplicador RGB (Tint p/ Blender/Godot):** `[1.635, 4, 4]` → `Color(1.635, 4.000, 4.000, 1.0)`
- **Página Oficial (NID):** https://www.makehumancommunity.org/node/1639
- **URL `.mhclo`:** http://files.makehumancommunity.org/sites/default/files/clothes/2512/1954181530/maxwell_hair_mh.mhclo · SHA-256: `fff6f231faf78d8b7fe83452063433325bd62dd3b0456d3eb53b1192446cedd9`
- **URL `.obj`:** http://files.makehumancommunity.org/sites/default/files/clothes/2512/1800781947/maxwell_hair_mh.obj · SHA-256: `c62a26b1cf6001dd0d682acb379f1adcad988f13a938c5ec27da7a42b8a3c188`
- **URL `.mhmat`:** http://files.makehumancommunity.org/sites/default/files/clothes/2512/653622773/maxwell_hair_mh.mhmat · SHA-256: `dfe817b16524d809002f89b358c1ee0f819870111338bb162c6c5061df147cae`
- **URL Difuso:** http://files.makehumancommunity.org/sites/default/files/clothes/2512/1333551463/maxhairtex6.png · SHA-256: `07c371cc0e9717ff1b0c6dec3ed782e1c91d8a100160264a1a805b424673d764`

## 4. Roupas, Calçados & Acessórios MakeHuman (Target 3D, Estatísticas `.obj`, SHA-256 & Tint RGB)

### Tabela Resumo de Todos os Assets MakeHuman Equipados

| Slot | Nome | NID | Basemesh (info) | Status Target (Preview 3D) | Malha-Fonte (`.obj`) | Autor | Licença | Tris | Cor Alvo | Tint Multiplicativo RGB |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | ---: | :--- | :--- |
| Sobrancelhas | Stylized Eyebrows A (espessa / reta toon — low-poly 3D) | `3459` | `hm08` | **Encaixe OK ✓** | regular | WojackOWL | CC-BY | `400` | `#3D3027` | `[0.477, 0.375, 0.305]` |
| Cabelo / Penteado | Elvs Maxwell Hair | `1639` | `hm08` | **Encaixe OK ✓** | regular | Elvaerwyn | CC-BY | `1468` | `#C8A16B` | `[1.635, 4, 4]` |
| Blusa / Camisa | Male Polo Shirt | `2909` | `hm08` | **Encaixe OK ✓** | regular | namuhekam | CC0 | `4106` | `#121214` | `[0.088, 0.088, 0.098]` |
| Calçado / Botas | Ankle Boots Male | `1743` | `hm08` | **Encaixe OK ✓** | ⚠ malha suspeita — testar no preview | MargaretToigo | CC0 | `4120` | `#1A1A1A` | `[0.317, 0.346, 0.377]` |
| Calça / Saia | M Trousers 01 | `746` | `hm08` | **Encaixe OK ✓** | regular | Mindfront | CC-BY | `3236` | `#1A1A1A` | `[0.102, 0.102, 0.102]` |
| Acessório | Sagerfrog's Glasses 04 | `3334` | `hm08` | **⚠ Distorção visível no preview** | ⚠ malha suspeita — testar no preview | spamrakuen | CC0 | `1736` | `#A8D8B9` | `[1.386, 1.891, 1.674]` |
| Acessório | Leather bracelet | `2552` | `hm08` | **Encaixe OK ✓** | regular | culturalibre | CC-BY | `12884` | `#4A3525` | `[0.29, 0.208, 0.145]` |
| Acessório | Elvs Multi Bangle Bracelet1 | `1433` | `hm08` | **⚠ Distorção visível no preview** | regular | Elvaerwyn | CC-BY | `20160` | `#2B2D2F` | `[0.73, 0.811, 1.04]` |

### Manifesto Completo de Target 3D, Estatísticas `.obj`, URLs, SHA-256 & Tint por Peça

#### Sobrancelhas — Stylized Eyebrows A (espessa / reta toon — low-poly 3D) (`NID: 3459`)
- **Status do Target / Encaixe no Preview 3D:** **Encaixe OK ✓**
  - **Métricas Pós-Fit (metros):** BBox `0.12×0.01×0.03 m` · aresta med `0.31 cm` · máx `0.54 cm` · `>2×med: 0%` · penetração corpo `0%` · tris degenerados `0%`
- **Basemesh (selo informativo `.mhclo`):** `hm08`
- **Autor:** WojackOWL · **Licença:** CC-BY · **z_depth:** `50`
- **Qualidade da Malha-Fonte (`.obj`):** **regular**
- **Estatísticas da Malha-Fonte (`.obj`):** `204` vértices · `200` faces · `400` triângulos
  - **BBox (X/Y/Z em unidades `.obj`):** X:[-0.05, 0.05] (Δ0.10) · Y:[1.56, 1.57] (Δ0.01) · Z:[0.12, 0.14] (Δ0.03)
  - **Comprimento de Arestas (`.obj`):** mediana `0.0022` · máxima `0.0045` (`2.08×` mediana) · **`1.5%` de arestas acima de 2× a mediana**
- **Cor Alvo Escolhida:** `#3D3027` (Tint Multiplicativo)
- **Média do Difuso Original:** `#808080` · RGB `[0.502, 0.502, 0.502]` (fonte: `mhmat_diffuse_color`)
- **Multiplicador RGB (Tint):** `[0.477, 0.375, 0.305]` → Godot: `Color(0.477, 0.375, 0.305, 1.0)`
- **Página NID:** https://www.makehumancommunity.org/node/3459
- **Arquivo `.mhclo`:** http://files.makehumancommunity.org/sites/default/files/clothes/8124/985429405/Stylized_Eyebrows.mhclo
  - **SHA-256 (`.mhclo`):** `554a58c4b9b58a06afc2325f627894e3d084a25eeea9841b9c0bbf25bf32280f`
- **Arquivo `.obj`:** http://files.makehumancommunity.org/sites/default/files/clothes/8124/404607995/Stylized_Eyebrows.obj
  - **SHA-256 (`.obj`):** `32a34952f11d8749fd288e8b9774b8eea554f186c58b9f85b30bb2ddc9d599f8`
- **Arquivo `.mhmat`:** http://files.makehumancommunity.org/sites/default/files/clothes/8124/190940088/Stylized_Eyebrows.mhmat
  - **SHA-256 (`.mhmat`):** `f69b61ea9f3c06e4204becabcbea4ca2ef840e11b7692b8427dc3f622072f7ff`
- **Textura Difusa:** — (material sem textura difusa externa)

#### Blusa / Camisa — Male Polo Shirt (`NID: 2909`)
- **Status do Target / Encaixe no Preview 3D:** **Encaixe OK ✓**
  - **Métricas Pós-Fit (metros):** BBox `0.82×0.68×0.30 m` · aresta med `2.61 cm` · máx `8.47 cm` · `>2×med: 3.15%` · penetração corpo `0%` · tris degenerados `0%`
- **Basemesh (selo informativo `.mhclo`):** `hm08`
- **Autor:** namuhekam · **Licença:** CC0 · **z_depth:** `50`
- **Qualidade da Malha-Fonte (`.obj`):** **regular**
- **Estatísticas da Malha-Fonte (`.obj`):** `2189` vértices · `2053` faces · `4106` triângulos
  - **BBox (X/Y/Z em unidades `.obj`):** X:[-3.42, 3.42] (Δ6.84) · Y:[0.64, 6.77] (Δ6.14) · Z:[-1.14, 1.60] (Δ2.74)
  - **Comprimento de Arestas (`.obj`):** mediana `0.2004` · máxima `0.6242` (`3.11×` mediana) · **`3.8%` de arestas acima de 2× a mediana**
- **Cor Alvo Escolhida:** `#121214` (Tint Multiplicativo)
- **Material / Textura IA:** `cloth` · Rugosidade `0.85` · Metálico `0.00` · Emblema `FANTASMAS CORROMPIDOS` (chest_center) · PNG gerado: `textures/mh_assets/asset_2909_albedo.png`
- **Média do Difuso Original:** `#CCCCCC` · RGB `[0.8, 0.8, 0.8]` (fonte: `mhmat_diffuse_color`)
- **Multiplicador RGB (Tint):** `[0.088, 0.088, 0.098]` → Godot: `Color(0.088, 0.088, 0.098, 1.0)`
- **Página NID:** https://www.makehumancommunity.org/node/2909
- **Arquivo `.mhclo`:** http://files.makehumancommunity.org/sites/default/files/clothes/4402/706596724/Polo_t-shirt.mhclo
  - **SHA-256 (`.mhclo`):** `1639239b0d6d16ef2ca98f1f5af1af447d1e9e6950cd0fad9ecf774fa597434b`
- **Arquivo `.obj`:** http://files.makehumancommunity.org/sites/default/files/clothes/4402/1847474554/Polo_t-shirt.obj
  - **SHA-256 (`.obj`):** `aaee5f49077a8bacb8b1077910e4b9cc7946d587c75e367273f4ecaf94abd627`
- **Arquivo `.mhmat`:** http://files.makehumancommunity.org/sites/default/files/clothes/4402/487786859/Polo_t-shirt.mhmat
  - **SHA-256 (`.mhmat`):** `fb47735dab1f3aacf39b9aea7e9c8343ea47c39f8a13fab559ba505b7c28356c`
- **Textura Difusa:** http://files.makehumancommunity.org/sites/default/files/clothes/4402/585503850/Polo_Base_Color.png
  - **SHA-256 (difuso):** `não disponível`

#### Calçado / Botas — Ankle Boots Male (`NID: 1743`)
- **Status do Target / Encaixe no Preview 3D:** **Encaixe OK ✓**
  - **Métricas Pós-Fit (metros):** BBox `0.59×0.22×0.34 m` · aresta med `1.54 cm` · máx `6.83 cm` · `>2×med: 11.72%` · penetração corpo `0%` · tris degenerados `0%`
- **Basemesh (selo informativo `.mhclo`):** `hm08`
- **Autor:** MargaretToigo · **Licença:** CC0 · **z_depth:** `50`
- **Qualidade da Malha-Fonte (`.obj`):** **⚠ malha suspeita — testar no preview** — 16.9% das arestas > 2× a mediana (malha irregular)
- **Estatísticas da Malha-Fonte (`.obj`):** `2084` vértices · `2060` faces · `4120` triângulos
  - **BBox (X/Y/Z em unidades `.obj`):** X:[-2.60, 2.60] (Δ5.20) · Y:[-8.33, -6.41] (Δ1.92) · Z:[-0.53, 2.47] (Δ3.00)
  - **Comprimento de Arestas (`.obj`):** mediana `0.1112` · máxima `0.514` (`4.62×` mediana) · **`16.95%` de arestas acima de 2× a mediana**
- **Cor Alvo Escolhida:** `#1A1A1A` (Tint Multiplicativo)
- **Material / Textura IA:** `leather` · Rugosidade `0.35` · Metálico `0.05` · PNG gerado: `textures/mh_assets/asset_1743_albedo.png`
- **Média do Difuso Original:** `#524B45` · RGB `[0.322, 0.295, 0.271]` (fonte: `png_pixels`)
- **Multiplicador RGB (Tint):** `[0.317, 0.346, 0.377]` → Godot: `Color(0.317, 0.346, 0.377, 1.0)`
- **Página NID:** https://www.makehumancommunity.org/node/1743
- **Arquivo `.mhclo`:** http://files.makehumancommunity.org/sites/default/files/clothes/1968/720949648/boots_ankle_male.mhclo
  - **SHA-256 (`.mhclo`):** `0143dbcfdac444a42af339bcc65352af8ad6d8d2519457aa1aff89a639dd554a`
- **Arquivo `.obj`:** http://files.makehumancommunity.org/sites/default/files/clothes/1968/1391865318/boots_ankle_male.obj
  - **SHA-256 (`.obj`):** `b23f306d072e5ec89b5958242111e647a76db374a8ff219b006010ff2e504294`
- **Arquivo `.mhmat`:** http://files.makehumancommunity.org/sites/default/files/clothes/1968/1532475373/boots_ankle_male.mhmat
  - **SHA-256 (`.mhmat`):** `0731fd75bc7333f83010e64d9d5ff7441a0067bc79e3baf489f9ec7abcb47aba`
- **Textura Difusa:** http://files.makehumancommunity.org/sites/default/files/clothes/1968/1408591338/BootsAnkleM.png
  - **SHA-256 (difuso):** `0e476df27c5ddebca2c55ce889abd46387ba405f34833de81db466d1a4b1ca5b`

#### Calça / Saia — M Trousers 01 (`NID: 746`)
- **Status do Target / Encaixe no Preview 3D:** **Encaixe OK ✓**
  - **Métricas Pós-Fit (metros):** BBox `0.57×1.13×0.25 m` · aresta med `3.16 cm` · máx `5.17 cm` · `>2×med: 0%` · penetração corpo `0%` · tris degenerados `0%`
- **Basemesh (selo informativo `.mhclo`):** `hm08`
- **Autor:** Mindfront · **Licença:** CC-BY · **z_depth:** `47`
- **Qualidade da Malha-Fonte (`.obj`):** **regular**
- **Estatísticas da Malha-Fonte (`.obj`):** `1719` vértices · `1618` faces · `3236` triângulos
  - **BBox (X/Y/Z em unidades `.obj`):** X:[-2.61, 2.62] (Δ5.23) · Y:[-7.66, 2.35] (Δ10.01) · Z:[-1.06, 1.41] (Δ2.48)
  - **Comprimento de Arestas (`.obj`):** mediana `0.258` · máxima `0.4541` (`1.76×` mediana) · **`0%` de arestas acima de 2× a mediana**
- **Cor Alvo Escolhida:** `#1A1A1A` (Tint Multiplicativo)
- **Material / Textura IA:** `denim` · Rugosidade `0.85` · Metálico `0.00` · PNG gerado: `textures/mh_assets/asset_746_albedo.png`
- **Média do Difuso Original:** `#FFFFFF` · RGB `[1, 1, 1]` (fonte: `mhmat_diffuse_color`)
- **Multiplicador RGB (Tint):** `[0.102, 0.102, 0.102]` → Godot: `Color(0.102, 0.102, 0.102, 1.0)`
- **Página NID:** https://www.makehumancommunity.org/node/746
- **Arquivo `.mhclo`:** http://files.makehumancommunity.org/sites/default/files/clothes/1422/2087198175/m_trousers_01.mhclo
  - **SHA-256 (`.mhclo`):** `8b0e1764cfe03d03eeec9d3a89326df99d446c0842f52c3def5c0f23dfe3d30f`
- **Arquivo `.obj`:** http://files.makehumancommunity.org/sites/default/files/clothes/1422/1010496328/m_trousers_01.obj
  - **SHA-256 (`.obj`):** `8866ae70637c11d6944738e50819609096749a4acb7d3ccef6533cc029607121`
- **Arquivo `.mhmat`:** http://files.makehumancommunity.org/sites/default/files/clothes/1422/851739405/m_trousers_01.mhmat
  - **SHA-256 (`.mhmat`):** `cc339e7c4094594264b4761f4ff7154e8c5e94c2d33529e355be6f68e2ab9d10`
- **Textura Difusa:** http://files.makehumancommunity.org/sites/default/files/clothes/1422/1050913196/M_Trousers_01.png
  - **SHA-256 (difuso):** `não disponível`

#### Acessório — Sagerfrog's Glasses 04 (`NID: 3334`)
- **Status do Target / Encaixe no Preview 3D:** **⚠ Distorção visível no preview** — Malha esticada no encaixe (aresta máx 2.9 cm · 11.0× mediana) · 35.1% das arestas > 2× mediana após fit (malha irregular)
  - **Métricas Pós-Fit (metros):** BBox `0.17×0.04×0.16 m` · aresta med `0.26 cm` · máx `2.86 cm` · `>2×med: 35.06%` · penetração corpo `0%` · tris degenerados `0%`
- **Basemesh (selo informativo `.mhclo`):** `hm08`
- **Autor:** spamrakuen · **Licença:** CC0 · **z_depth:** `50`
- **Qualidade da Malha-Fonte (`.obj`):** **⚠ malha suspeita — testar no preview** — Arestas gigantes no .obj (máx 0.235 · 12.4× mediana) · 37.8% das arestas > 2× a mediana (malha irregular)
- **Estatísticas da Malha-Fonte (`.obj`):** `890` vértices · `868` faces · `1736` triângulos
  - **BBox (X/Y/Z em unidades `.obj`):** X:[-0.75, 0.75] (Δ1.50) · Y:[7.14, 7.41] (Δ0.27) · Z:[0.16, 1.45] (Δ1.29)
  - **Comprimento de Arestas (`.obj`):** mediana `0.0189` · máxima `0.2347` (`12.42×` mediana) · **`37.79%` de arestas acima de 2× a mediana**
- **Cor Alvo Escolhida:** `#A8D8B9` (Tint Multiplicativo)
- **Material / Textura IA:** `glass` · Rugosidade `0.08` · Metálico `0.05` · Transmissão `0.88` · IOR `1.52`
- **Média do Difuso Original:** `#79726E` · RGB `[0.475, 0.448, 0.433]` (fonte: `png_pixels`)
- **Multiplicador RGB (Tint):** `[1.386, 1.891, 1.674]` → Godot: `Color(1.386, 1.891, 1.674, 1.0)`
- **Página NID:** https://www.makehumancommunity.org/node/3334
- **Arquivo `.mhclo`:** http://files.makehumancommunity.org/sites/default/files/clothes/6454/134083139/Sagerfrog's_Glasses_04.mhclo
  - **SHA-256 (`.mhclo`):** `0ae31f3ba7c9ae7588763fbec44120ebd7a6a83a63251333e8c5887746f66e05`
- **Arquivo `.obj`:** http://files.makehumancommunity.org/sites/default/files/clothes/6454/1765045086/Sagerfrog's_Glasses_04.obj
  - **SHA-256 (`.obj`):** `fb252b9cb90fb224281aa35c78f0c0aeb9c5859b04da8313d0568fc395be64bc`
- **Arquivo `.mhmat`:** http://files.makehumancommunity.org/sites/default/files/clothes/6454/188063466/Sagerfrog's_Glasses_04.mhmat
  - **SHA-256 (`.mhmat`):** `d873e80a87042da34428cc774fa96a8b5b5f7bb64e0f7cf5f583c960c77782cc`
- **Textura Difusa:** http://files.makehumancommunity.org/sites/default/files/clothes/6454/158720566/Sagerfrog's_Glasses_04.png
  - **SHA-256 (difuso):** `abdffba05114cdcaa040809dbe800d54b9de17af192ea4a9efefd5537fdc102f`

#### Acessório — Leather bracelet (`NID: 2552`)
- **Status do Target / Encaixe no Preview 3D:** **Encaixe OK ✓**
  - **Métricas Pós-Fit (metros):** BBox `0.06×0.06×0.05 m` · aresta med `0.07 cm` · máx `0.27 cm` · `>2×med: 1.42%` · penetração corpo `0%` · tris degenerados `0.8%`
- **Basemesh (selo informativo `.mhclo`):** `hm08`
- **Autor:** culturalibre · **Licença:** CC-BY · **z_depth:** `50`
- **Qualidade da Malha-Fonte (`.obj`):** **regular**
- **Estatísticas da Malha-Fonte (`.obj`):** `6442` vértices · `12884` faces · `12884` triângulos
  - **BBox (X/Y/Z em unidades `.obj`):** X:[-4.48, -4.04] (Δ0.43) · Y:[2.18, 2.63] (Δ0.45) · Z:[1.54, 1.93] (Δ0.38)
  - **Comprimento de Arestas (`.obj`):** mediana `0.005` · máxima `0.0203` (`4.05×` mediana) · **`1.61%` de arestas acima de 2× a mediana**
- **Cor Alvo Escolhida:** `#4A3525` (Tint Multiplicativo)
- **Material / Textura IA:** `leather` · Rugosidade `0.48` · Metálico `0.04` · PNG gerado: `textures/mh_assets/asset_2552_albedo.png`
- **Média do Difuso Original:** `#FFFFFF` · RGB `[1, 1, 1]` (fonte: `mhmat_diffuse_color`)
- **Multiplicador RGB (Tint):** `[0.29, 0.208, 0.145]` → Godot: `Color(0.290, 0.208, 0.145, 1.0)`
- **Página NID:** https://www.makehumancommunity.org/node/2552
- **Arquivo `.mhclo`:** http://files.makehumancommunity.org/sites/default/files/clothes/4881/1666825423/leather_bracelet.mhclo
  - **SHA-256 (`.mhclo`):** `d92c78ab3dd8379f6740530710f7f1ed6303835b160a06b41189b82dcb4b7272`
- **Arquivo `.obj`:** http://files.makehumancommunity.org/sites/default/files/clothes/4881/555351382/leather_bracelet.obj
  - **SHA-256 (`.obj`):** `9b580ebeee4ee954fa2af667215a1ee57319d71eb1bb3c3b298c358cbd265e07`
- **Arquivo `.mhmat`:** http://files.makehumancommunity.org/sites/default/files/clothes/4881/2125395251/leather_bracelet.mhmat
  - **SHA-256 (`.mhmat`):** `39b12702fe381070ffa47dc5a45ed954fd9fd7ed1a97ed51e233326a7cfa9981`
- **Textura Difusa:** http://files.makehumancommunity.org/sites/default/files/clothes/4881/78708877/tex_u1_v1.jpeg
  - **SHA-256 (difuso):** `eeb8d0b26dafb88ef397e750895d77915e2453a9a398284fa78f967517ec6c09`

#### Acessório — Elvs Multi Bangle Bracelet1 (`NID: 1433`)
- **Status do Target / Encaixe no Preview 3D:** **⚠ Distorção visível no preview** — 16.9% das arestas > 2× mediana após fit (malha irregular)
  - **Métricas Pós-Fit (metros):** BBox `0.09×0.09×0.09 m` · aresta med `0.34 cm` · máx `1.09 cm` · `>2×med: 16.91%` · penetração corpo `0%` · tris degenerados `0%`
- **Basemesh (selo informativo `.mhclo`):** `hm08`
- **Autor:** Elvaerwyn · **Licença:** CC-BY · **z_depth:** `50`
- **Qualidade da Malha-Fonte (`.obj`):** **regular**
- **Estatísticas da Malha-Fonte (`.obj`):** `10650` vértices · `10080` faces · `20160` triângulos
  - **BBox (X/Y/Z em unidades `.obj`):** X:[3.79, 4.55] (Δ0.76) · Y:[1.34, 2.05] (Δ0.71) · Z:[1.12, 1.84] (Δ0.72)
  - **Comprimento de Arestas (`.obj`):** mediana `0.0286` · máxima `0.0865` (`3.03×` mediana) · **`7.5%` de arestas acima de 2× a mediana**
- **Cor Alvo Escolhida:** `#2B2D2F` (Tint Multiplicativo)
- **Material / Textura IA:** `metal` · Rugosidade `0.25` · Metálico `0.90` · PNG gerado: `textures/mh_assets/asset_1433_albedo.png`
- **Média do Difuso Original:** `#3B372D` · RGB `[0.231, 0.218, 0.177]` (fonte: `png_pixels`)
- **Multiplicador RGB (Tint):** `[0.73, 0.811, 1.04]` → Godot: `Color(0.730, 0.811, 1.040, 1.0)`
- **Página NID:** https://www.makehumancommunity.org/node/1433
- **Arquivo `.mhclo`:** http://files.makehumancommunity.org/sites/default/files/clothes/2512/1378694495/multi_bangle1elv.mhclo
  - **SHA-256 (`.mhclo`):** `f4050efc142cf5f5a69a2640b97c488ac75b2e1534ce5cdc9c067227df222209`
- **Arquivo `.obj`:** http://files.makehumancommunity.org/sites/default/files/clothes/2512/1753289067/multi_bangle1elv.obj
  - **SHA-256 (`.obj`):** `c2442230805aab117a22a795b874386311736d1cc00fe55b204334882d4852ae`
- **Arquivo `.mhmat`:** http://files.makehumancommunity.org/sites/default/files/clothes/2512/1838230194/multi_bangle1elv.mhmat
  - **SHA-256 (`.mhmat`):** `510fb44434775dd7829476a00f9c57f2c35c6ec43fdb93ee46210d9469044da6`
- **Textura Difusa:** http://files.makehumancommunity.org/sites/default/files/clothes/2512/2133662132/bangle2_tex1.png
  - **SHA-256 (difuso):** `eff53952c4b331776d19a47694851a9b34804aeeff297f6ebe934c6a1ec00dc4`

## 5. Orçamento de Polígonos (Teto Godot 4.8: 10.000 tris)

- **Total de Triângulos (Peças MakeHuman Equipadas):** **`48.110 tris`** (`24.943` vértices)
- **Status do Orçamento:** **⚠ ACIMA DO TETO (+38.110 tris)** — aplicar modificador `Decimate (Collapse)` no Blender 5.3 antes de exportar o `.glb`.

| Peça | NID | Vértices | Faces | Triângulos | % do Teto (10k) | Decimate Sugerido (Blender) |
| :--- | :--- | ---: | ---: | ---: | ---: | :--- |
| Stylized Eyebrows A (espessa / reta toon — low-poly 3D) | `3459` | 204 | 200 | **400** | 4.0% | Manter `1.00` (sem decimate) |
| Elvs Maxwell Hair | `1639` | 765 | 1468 | **1468** | 14.7% | `ratio = 0.19` (→ ~279 tris) |
| Male Polo Shirt | `2909` | 2189 | 2053 | **4106** | 41.1% | `ratio = 0.19` (→ ~780 tris) |
| Ankle Boots Male | `1743` | 2084 | 2060 | **4120** | 41.2% | `ratio = 0.19` (→ ~783 tris) |
| M Trousers 01 | `746` | 1719 | 1618 | **3236** | 32.4% | `ratio = 0.19` (→ ~615 tris) |
| Sagerfrog's Glasses 04 | `3334` | 890 | 868 | **1736** | 17.4% | `ratio = 0.19` (→ ~330 tris) |
| Leather bracelet | `2552` | 6442 | 12884 | **12884** | 128.8% | `ratio = 0.19` (→ ~2448 tris) |
| Elvs Multi Bangle Bracelet1 | `1433` | 10650 | 10080 | **20160** | 201.6% | `ratio = 0.19` (→ ~3830 tris) |

## 6. Kits de Roupa & Acessórios do Projeto (Status de Malha)

> Regra de transparência do pipeline: todo item procedural do estúdio sem arquivo `.obj`/`.glb`/`.mhclo` externo é explicitamente marcado como **`sem malha — apenas nome/cor`** para evitar peças fantasmas no gerador.

_Nenhum acessório extra cadastrado neste projeto._

## 7. Morfologia Mapeada para o MPFB2 (Correspondência Real vs Decorativo)

### 7.1 Parâmetros Replicáveis no MPFB2 (`macrodetails` + Targets Anatômicos/Faciais)

| Parâmetro | Chave no Estúdio | Valor Estúdio | Tipo MPFB2 | Parâmetro / Target Real no MPFB2 | Valor MPFB2 Sugerido | Observação |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Gênero Anatômico | `gender` | `male` | Macro Slider | `macrodetails/Gender (0=female, 1=male)` | `1.00` | Slider macro principal do MPFB2 (hm09) |
| Altura Total (m) | `height_m` | `1.95` | Macro Slider | `macrodetails-height/Height` | `0.877 (195 cm)` | Mapeamento linear 1.45m..2.02m -> 0.0..1.0 no MPFB2 |
| Musculatura / Definição | `muscle_definition` | `0.82` | Macro Slider | `macrodetails-universal/Muscle` | `0.820` | Correspondência direta 1:1 com slider Muscle do MPFB2 |
| Peso / Gordura Corporal | `body_fat` | `0.14` | Macro Slider | `macrodetails-universal/Weight` | `0.305` | 0.50 = peso neutro MPFB2; ajustado com base em body_fat |
| Peito / Busto | `bust_volume` | `0.02` | Macro Slider | `breast/BreastSize (somente feminino)` | `0.000` | Aplicado quando gender=female; mantido em 0.0 para male |
| Comprimento das Pernas | `leg_length` | `1.12` | Macro Slider | `macrodetails-proportions/BodyProportions + legs/legs-scale-vert` | `0.632 (delta 0.43)` | Controla proporção torso/pernas no MPFB2 |
| Largura dos Ombros | `shoulder_width` | `1.22` | Target (.target) | `shoulders/shoulders-dist-decr|incr` | `0.524` | Negativo aplica decr, positivo aplica incr |
| Volume do Tórax | `chest_volume` | `1.1` | Target (.target) | `torso/torso-scale-horiz + torso/torso-scale-depth` | `0.222` | Expande/contrai caixa torácica |
| Largura da Cintura | `waist_width` | `0.88` | Target (.target) | `stomach/stomach-waist-decr|incr` | `-0.343` | Afina ou alarga a linha da cintura |
| Largura do Quadril | `hip_width` | `0.9` | Target (.target) | `hip/hip-scale-horiz-decr|incr` | `-0.357` | Ajuste horizontal da bacia |
| Volume dos Glúteos | `glute_volume` | `0.85` | Target (.target) | `buttocks/buttocks-volume-decr|incr` | `-0.429` | Projeção posterior dos glúteos |
| Comprimento dos Braços | `arm_length` | `1.08` | Target (.target) | `armslegs/upperarm-length + lowerarm-length` | `0.320` | Dividir igualmente entre upperarm e lowerarm |
| Espessura dos Braços | `arm_thickness` | `0.96` | Target (.target) | `armslegs/upperarm-scale-depth + lowerarm-scale-depth` | `-0.133` | Volume muscular/gordura dos braços |
| Espessura das Pernas | `leg_thickness` | `0.94` | Target (.target) | `armslegs/upperleg-scale-depth + lowerleg-scale-depth` | `-0.200` | Volume de coxas e panturrilhas |
| Tamanho das Mãos | `hand_scale` | `1.05` | Target (.target) | `armslegs/l-hand-scale + r-hand-scale` | `0.091` | Aplicar simetricamente em esquerda e direita |
| Tamanho dos Pés | `foot_scale` | `1.04` | Target (.target) | `armslegs/l-foot-scale + r-foot-scale` | `0.080` | Aplicar simetricamente em esquerda e direita |
| Comprimento do Pescoço | `neck_length` | `1.04` | Target (.target) | `neck/neck-scale-vert-decr|incr` | `0.114` | Altura cervical |
| Espessura do Pescoço | `neck_thickness` | `1.02` | Target (.target) | `neck/neck-scale-horiz + neck-scale-depth` | `0.050` | Diâmetro do pescoço |
| Escala da Cabeça | `head_scale` | `0.98` | Target (.target) | `head/head-scale-decr|incr` | `-0.091` | Escala global do crânio |
| Largura do Rosto | `face_width` | `0.96` | Target (.target) | `head/head-scale-horiz-decr|incr` | `-0.160` | Largura facial total |
| Largura do Maxilar | `jaw_width` | `1.12` | Target (.target) | `chin/chin-jaw-width-decr|incr` | `0.267` | Largura da mandíbula inferior |
| Angulosidade do Maxilar | `jaw_sharpness` | `0.88` | Target (.target) | `head/head-angular-in|out` | `0.760` | 0.5 = neutro; >0.5 rosto mais angular/quadrado |
| Comprimento do Queixo | `chin_length` | `1.02` | Target (.target) | `chin/chin-height-decr|incr` | `0.044` | Altura vertical do queixo |
| Maçã do Rosto | `cheekbone_prominence` | `1` | Target (.target) | `cheek/l-cheek-bones-decr|incr + r-cheek-bones` | `0.990` | Proeminência zigomática |
| Bochecha Funda (Noir) | `cheek_hollow` | `0.65` | Target (.target) | `cheek/l-cheek-inner-decr + r-cheek-inner-decr` | `-0.650` | Escava a região sub-zigomática |
| Arcada Superciliar | `brow_ridge` | `0.95` | Target (.target) | `forehead/forehead-trans-forward` | `0.825` | Projeção da testa/arcada |
| Tamanho dos Olhos | `eye_size` | `0.94` | Target (.target) | `eyes/l-eye-scale + r-eye-scale` | `-0.171` | Escala da órbita e globo ocular |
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
| Comprimento do Nariz | `nose_length` | `1.06` | Target (.target) | `nose/nose-scale-vert-decr|incr` | `0.125` | Altura vertical do nariz |
| Largura do Nariz | `nose_width` | `0.96` | Target (.target) | `nose/nose-scale-horiz-decr|incr` | `-0.114` | Largura das narinas |
| Ponte Nasal | `nose_bridge` | `1` | Target (.target) | `nose/nose-hump-decr|incr` | `1.000` | Curvatura/projeção do dorso nasal |
| Largura da Boca | `mouth_width` | `1` | Target (.target) | `mouth/mouth-scale-horiz-decr|incr` | `0.000` | Comprimento horizontal dos lábios |
| Volume dos Lábios | `lip_fullness` | `0.9` | Target (.target) | `mouth/mouth-upperlip-volume + mouth-lowerlip-volume` | `-0.133` | Espessura dos lábios superior e inferior |
| Tamanho das Orelhas | `ear_size` | `1` | Target (.target) | `ears/l-ear-scale + r-ear-scale` | `0.000` | Escala simétrica das orelhas |
| Orelha Pontuda | `ear_pointiness` | `0` | Target (.target) | `ears/l-ear-shape-pointed + r-ear-shape-pointed` | `0.000` | Deformação élfica/pontuda no topo da hélice |

### 7.2 Chaves Apenas Decorativas no Preview (Sem Correspondente Direto no MPFB2)

| Parâmetro | Chave no Estúdio | Valor | Status no Pipeline | Como Tratar no Blender/Godot |
| :--- | :--- | :--- | :--- | :--- |
| Postura / Curvatura | `posture_slouch` | `0.2` | **Decorativo (sem target MPFB2)** | Decorativo no preview; no Blender/Godot replicar via pose de Spine/Chest no Rig |
| Nanquim / Cavidades Noir | `noir_ink_crevice` | `0.85` | **Decorativo (sem target MPFB2)** | Somente preview/shader (bake de AO ou textura de pele no Blender) |
| Sombreamento de Barba (2D) | `facial_hair` | `0.1` | **Decorativo (sem target MPFB2)** | Somente preview; não gera malha no MPFB2 |
| Delineado Noir dos Olhos | `eyeliner_intensity` | `0.1` | **Decorativo (sem target MPFB2)** | Somente preview; replicar na textura difusa facial ou pack de maquiagem |
| Cicatriz Facial (Garras) | `facial_scar` | `0` | **Decorativo (sem target MPFB2)** | Somente preview; pintar no albedo/normal da cabeça no Blender |
| Roupa Íntima Base (Preview) | `underwear_style` | `none` | **Decorativo (sem target MPFB2)** | No MPFB2 usar peças reais .mhclo hm09 |
| Cabelo Procedural do Estúdio | `hair_style` | `bald` | **Decorativo (sem target MPFB2)** | Para replicar no MPFB2, equipar asset .mhclo hm09 de cabelo na aba Roupas |

## 8. Expressões Faciais, Iluminação & Animações

- **Expressões Faciais:** Piscar `0.00` · Tensão Sobrancelhas `0.35` · Raiva/Testa Franzida `0.25` · Boca Aberta `0.00` · Sorriso Irônico `0.00` · Sorriso `0.15` · Surpresa `0.00`
- **Iluminação da Cena (Preview):** Azimute `-52°` · Elevação `58°` · Intensidade `1.35` · Cor `#FFFFFF` · Ambiente `0.24`
- **Animação Ativa no Viewport:** `Idle_Breathing`
- **Clipes Selecionados para Exportação (21):** `Idle_Breathing`, `Walk_Cycle`, `Run_Cycle`, `Sprint_Panic_Flee`, `Crouch_Idle`, `Crouch_Walk`, `Jump_Action`, `Combat_Roll`, `Climb_Ladder`, `Climb_Wall_Ledge`, `Swim_Surface_Freestyle`, `Dive_Underwater_Swim`, `Combat_Ready`, `Melee_Punch_Combo`, `Pistol_Aim_Shoot`, `Rifle_Aim_Shoot`, `Blade_Slash_Combo`, `Drive_Car_Steer`, `Photo_Camera_Shoot`, `Smartphone_Inspect`, `Flashlight_Search`

## 9. Dados Estruturados (JSON Schema 2.1 para Importação Automática)

```json
{
  "schema_version": "2.1",
  "pipeline_target": "Blender 5.3 + MPFB2 + Godot 4.8 (gl_compatibility)",
  "exported_at": "2026-12-22T19:15:52.068Z",
  "fit_validation_summary": {
    "total_equipped": 8,
    "fit_ok_count": 6,
    "distorted_count": 2,
    "suspicious_source_mesh_count": 2,
    "basemesh_stats_informational": {
      "hm09": 0,
      "hm08": 8
    },
    "distorted_assets": [
      {
        "nid": 3334,
        "title": "Sagerfrog's Glasses 04",
        "status": "distorcao_visivel",
        "severity": "warning",
        "reasons": [
          "Malha esticada no encaixe (aresta máx 2.9 cm · 11.0× mediana)",
          "35.1% das arestas > 2× mediana após fit (malha irregular)"
        ]
      },
      {
        "nid": 1433,
        "title": "Elvs Multi Bangle Bracelet1",
        "status": "distorcao_visivel",
        "severity": "warning",
        "reasons": [
          "16.9% das arestas > 2× mediana após fit (malha irregular)"
        ]
      }
    ]
  },
  "polygon_budget": {
    "ceiling_tris": 10000,
    "total_asset_tris": 48110,
    "total_asset_verts": 24943,
    "within_budget": false,
    "suggested_decimate_ratio": 0.19
  },
  "character": {
    "project_id": "proj_1797966307566",
    "name": "LUIZ-NERO-V1",
    "gender": "male",
    "gender_label_pt": "Homem",
    "art_style": "realistic",
    "style_family": "noir_graphic",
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
    "skin_hex": "#E0B79B",
    "underwear_style": "none",
    "underwear_hex": "#222222",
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
        "hex": "#5A7285"
      },
      "right": {
        "mesh": "eye_r",
        "pack": "system_eye_materials01",
        "texture": "grey_steel_eye.png",
        "mhmat": "grey_steel_eye.mhmat",
        "hex": "#5A7285"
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
      "nid": 1639,
      "name": "Elvs Maxwell Hair",
      "basemesh": "hm08",
      "raw_basemesh": "hm08",
      "target_fit_status": "encaixe_ok",
      "target_fit_reasons": [],
      "source_mesh_stats": {
        "vertexCount": 765,
        "faceCount": 1468,
        "triCount": 1468,
        "edgeCount": 2232,
        "bbox": {
          "min": [
            -0.926,
            7.332,
            -0.502
          ],
          "max": [
            0.901,
            9.551,
            1.756
          ],
          "size": [
            1.828,
            2.219,
            2.258
          ]
        },
        "medianEdgeLength": 0.1204,
        "maxEdgeLength": 0.4053,
        "longEdgeRatioPct": 9.86,
        "maxToMedianRatio": 3.37,
        "isSuspiciousSourceMesh": false,
        "suspiciousReasons": []
      },
      "author": "Elvaerwyn",
      "license": "CC-BY",
      "chosen_color_hex": "#C8A16B",
      "multiplicative_tint_rgb": [
        1.635,
        4,
        4
      ],
      "material_spec": {
        "materialClass": "hair",
        "summaryPt": "Cabelo castanho claro quase loiro com mechas e luzes avermelhadas e alaranjadas, simulando fios estriados com brilho suave e efeito PBR otimizado.",
        "baseColorHex": "#C8A16B",
        "secondaryColorHex": "#8C3B14",
        "accentColorHex": "#E06D28",
        "roughness": 0.65,
        "metalness": 0.05,
        "transmission": 0,
        "ior": 1.5,
        "opacity": 1,
        "clearcoat": 0.2,
        "sheen": 0.75,
        "doubleSide": true,
        "weavePattern": "hair_strands",
        "patternScale": 32,
        "wearAmount": 0.05,
        "hasCustomEmblem": false,
        "emblemTitle": "",
        "emblemSubtitle": "",
        "emblemPlacement": "none",
        "emblemScale": 0.5,
        "emblemSvgMarkup": "",
        "mode": "ai_generated",
        "prompt": "CABELO CASTANHO CLARO QUASE LOIRO COM LUZES AVERMELHADAS E ALARANJADAS"
      },
      "exported_texture_path": "textures/mh_assets/asset_1639_albedo.png",
      "file_hashes_sha256": {
        "mhclo": "fff6f231faf78d8b7fe83452063433325bd62dd3b0456d3eb53b1192446cedd9",
        "obj": "c62a26b1cf6001dd0d682acb379f1adcad988f13a938c5ec27da7a42b8a3c188",
        "mhmat": "dfe817b16524d809002f89b358c1ee0f819870111338bb162c6c5061df147cae",
        "diffuse": "07c371cc0e9717ff1b0c6dec3ed782e1c91d8a100160264a1a805b424673d764"
      },
      "urls": {
        "pageUrl": "https://www.makehumancommunity.org/node/1639",
        "mhcloUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/2512/1954181530/maxwell_hair_mh.mhclo",
        "objUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/2512/1800781947/maxwell_hair_mh.obj",
        "mhmatUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/2512/653622773/maxwell_hair_mh.mhmat",
        "diffuseUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/2512/1333551463/maxhairtex6.png",
        "thumbUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/2512/1194764791/maxwell_hair_mh.thumb",
        "renderUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/2512/1832310824/maxh_opill.png"
      }
    }
  },
  "makehuman_assets": [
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
            -0.059,
            1.834,
            0.143
          ],
          "max": [
            0.06,
            1.847,
            0.171
          ],
          "size": [
            0.119,
            0.013,
            0.028
          ]
        },
        "fitted_median_edge_m": 0.0031,
        "fitted_max_edge_m": 0.0054,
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
      "chosen_color_hex": "#3D3027",
      "diffuse_avg_hex": "#808080",
      "diffuse_avg_rgb": [
        0.502,
        0.502,
        0.502
      ],
      "diffuse_avg_source": "mhmat_diffuse_color",
      "multiplicative_tint_rgb": [
        0.477,
        0.375,
        0.305
      ],
      "use_original_texture": false,
      "material_spec": null,
      "exported_texture_path": null,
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
      "nid": 1639,
      "name": "Elvs Maxwell Hair",
      "slot": "hair",
      "slot_label_pt": "Cabelo / Penteado",
      "raw_category": "Hair",
      "basemesh": "hm08",
      "raw_basemesh": "hm08",
      "author": "Elvaerwyn",
      "license": "CC-BY",
      "z_depth": 57,
      "target_fit_preview": {
        "status": "encaixe_ok",
        "label_pt": "Encaixe OK ✓",
        "severity": "ok",
        "reasons": [],
        "fitted_bbox_m": {
          "min": [
            -0.1,
            1.729,
            -0.062
          ],
          "max": [
            0.098,
            1.978,
            0.204
          ],
          "size": [
            0.198,
            0.249,
            0.266
          ]
        },
        "fitted_median_edge_m": 0.0135,
        "fitted_max_edge_m": 0.046,
        "fitted_long_edge_pct": 10.49,
        "penetration_pct": 0,
        "degenerate_tri_pct": 0,
        "out_of_bounds_m": 0
      },
      "source_mesh_stats": {
        "vertices": 765,
        "faces": 1468,
        "triangles": 1468,
        "edges": 2232,
        "bbox_obj_units": {
          "min": [
            -0.926,
            7.332,
            -0.502
          ],
          "max": [
            0.901,
            9.551,
            1.756
          ],
          "size": [
            1.828,
            2.219,
            2.258
          ]
        },
        "median_edge_length": 0.1204,
        "max_edge_length": 0.4053,
        "long_edge_ratio_pct_over_2x_median": 9.86,
        "max_to_median_ratio": 3.37,
        "is_suspicious_source_mesh": false,
        "suspicious_badge": null,
        "suspicious_reasons": []
      },
      "chosen_color_hex": "#C8A16B",
      "diffuse_avg_hex": "#7A0D0B",
      "diffuse_avg_rgb": [
        0.48,
        0.051,
        0.042
      ],
      "diffuse_avg_source": "png_pixels",
      "multiplicative_tint_rgb": [
        1.635,
        4,
        4
      ],
      "use_original_texture": false,
      "material_spec": {
        "materialClass": "hair",
        "summaryPt": "Cabelo castanho claro quase loiro com mechas e luzes avermelhadas e alaranjadas, simulando fios estriados com brilho suave e efeito PBR otimizado.",
        "baseColorHex": "#C8A16B",
        "secondaryColorHex": "#8C3B14",
        "accentColorHex": "#E06D28",
        "roughness": 0.65,
        "metalness": 0.05,
        "transmission": 0,
        "ior": 1.5,
        "opacity": 1,
        "clearcoat": 0.2,
        "sheen": 0.75,
        "doubleSide": true,
        "weavePattern": "hair_strands",
        "patternScale": 32,
        "wearAmount": 0.05,
        "hasCustomEmblem": false,
        "emblemTitle": "",
        "emblemSubtitle": "",
        "emblemPlacement": "none",
        "emblemScale": 0.5,
        "emblemSvgMarkup": "",
        "mode": "ai_generated",
        "prompt": "CABELO CASTANHO CLARO QUASE LOIRO COM LUZES AVERMELHADAS E ALARANJADAS"
      },
      "exported_texture_path": "textures/mh_assets/asset_1639_albedo.png",
      "file_hashes_sha256": {
        "mhclo": "fff6f231faf78d8b7fe83452063433325bd62dd3b0456d3eb53b1192446cedd9",
        "obj": "c62a26b1cf6001dd0d682acb379f1adcad988f13a938c5ec27da7a42b8a3c188",
        "mhmat": "dfe817b16524d809002f89b358c1ee0f819870111338bb162c6c5061df147cae",
        "diffuse": "07c371cc0e9717ff1b0c6dec3ed782e1c91d8a100160264a1a805b424673d764"
      },
      "urls": {
        "pageUrl": "https://www.makehumancommunity.org/node/1639",
        "mhcloUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/2512/1954181530/maxwell_hair_mh.mhclo",
        "objUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/2512/1800781947/maxwell_hair_mh.obj",
        "mhmatUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/2512/653622773/maxwell_hair_mh.mhmat",
        "diffuseUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/2512/1333551463/maxhairtex6.png",
        "thumbUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/2512/1194764791/maxwell_hair_mh.thumb",
        "renderUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/2512/1832310824/maxh_opill.png"
      }
    },
    {
      "nid": 2909,
      "name": "Male Polo Shirt",
      "slot": "top",
      "slot_label_pt": "Blusa / Camisa",
      "raw_category": "Shirt/T-shirt/Sweater",
      "basemesh": "hm08",
      "raw_basemesh": "hm08",
      "author": "namuhekam",
      "license": "CC0",
      "z_depth": 50,
      "target_fit_preview": {
        "status": "encaixe_ok",
        "label_pt": "Encaixe OK ✓",
        "severity": "ok",
        "reasons": [],
        "fitted_bbox_m": {
          "min": [
            -0.409,
            1.019,
            -0.116
          ],
          "max": [
            0.409,
            1.701,
            0.185
          ],
          "size": [
            0.818,
            0.682,
            0.301
          ]
        },
        "fitted_median_edge_m": 0.0261,
        "fitted_max_edge_m": 0.0847,
        "fitted_long_edge_pct": 3.15,
        "penetration_pct": 0,
        "degenerate_tri_pct": 0,
        "out_of_bounds_m": 0
      },
      "source_mesh_stats": {
        "vertices": 2189,
        "faces": 2053,
        "triangles": 4106,
        "edges": 4240,
        "bbox_obj_units": {
          "min": [
            -3.421,
            0.636,
            -1.137
          ],
          "max": [
            3.421,
            6.774,
            1.604
          ],
          "size": [
            6.842,
            6.138,
            2.741
          ]
        },
        "median_edge_length": 0.2004,
        "max_edge_length": 0.6242,
        "long_edge_ratio_pct_over_2x_median": 3.8,
        "max_to_median_ratio": 3.11,
        "is_suspicious_source_mesh": false,
        "suspicious_badge": null,
        "suspicious_reasons": []
      },
      "chosen_color_hex": "#121214",
      "diffuse_avg_hex": "#CCCCCC",
      "diffuse_avg_rgb": [
        0.8,
        0.8,
        0.8
      ],
      "diffuse_avg_source": "mhmat_diffuse_color",
      "multiplicative_tint_rgb": [
        0.088,
        0.088,
        0.098
      ],
      "use_original_texture": false,
      "material_spec": {
        "materialClass": "cloth",
        "summaryPt": "Camiseta polo de algodão preto com trama fina e estampa em vetor de uma caveira demoníaca de fogo da banda Fantasmas Corrompidos centralizada no peito.",
        "baseColorHex": "#121214",
        "secondaryColorHex": "#232328",
        "accentColorHex": "#FF4500",
        "roughness": 0.85,
        "metalness": 0,
        "transmission": 0,
        "ior": 1.5,
        "opacity": 1,
        "clearcoat": 0,
        "sheen": 0.35,
        "doubleSide": true,
        "weavePattern": "cotton_weave",
        "patternScale": 16,
        "wearAmount": 0.1,
        "hasCustomEmblem": true,
        "emblemTitle": "FANTASMAS CORROMPIDOS",
        "emblemSubtitle": "ROCK BAND",
        "emblemPlacement": "chest_center",
        "emblemScale": 1.1,
        "emblemRotationDeg": 0,
        "emblemAutoAlignUv": true,
        "emblemFlipX": false,
        "emblemSvgMarkup": "<g><path d=\"M256 60 C180 60 140 120 140 180 C140 230 170 260 190 280 L190 320 C190 330 200 340 210 340 L302 340 C312 340 322 330 322 320 L322 280 C342 260 372 230 372 180 C372 120 332 60 256 60 Z\" fill=\"#FF4500\" stroke=\"#FFA500\" stroke-width=\"8\"/><circle cx=\"216\" cy=\"170\" r=\"20\" fill=\"#121214\"/><circle cx=\"296\" cy=\"170\" r=\"20\" fill=\"#121214\"/><polygon points=\"256,190 240,230 272,230\" fill=\"#121214\"/><path d=\"M210 260 Q256 290 302 260 Q302 290 256 310 Q210 290 210 260 Z\" fill=\"#FFFFFF\"/><path d=\"M120 350 Q256 390 392 350 L370 410 Q256 440 142 410 Z\" fill=\"#FF2200\"/><text x=\"256\" y=\"475\" font-family=\"Arial, sans-serif\" font-weight=\"bold\" font-size=\"32\" fill=\"#FFFFFF\" text-anchor=\"middle\" letter-spacing=\"4\">FANTASMAS CORROMPIDOS</text></g>",
        "mode": "ai_generated",
        "prompt": "Camiseta de algodão preto  com o logo de uma caveira demoníaca de fogo da banda de rock Fantasmas Corrompidos"
      },
      "exported_texture_path": "textures/mh_assets/asset_2909_albedo.png",
      "file_hashes_sha256": {
        "mhclo": "1639239b0d6d16ef2ca98f1f5af1af447d1e9e6950cd0fad9ecf774fa597434b",
        "obj": "aaee5f49077a8bacb8b1077910e4b9cc7946d587c75e367273f4ecaf94abd627",
        "mhmat": "fb47735dab1f3aacf39b9aea7e9c8343ea47c39f8a13fab559ba505b7c28356c",
        "diffuse": null
      },
      "urls": {
        "pageUrl": "https://www.makehumancommunity.org/node/2909",
        "mhcloUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/4402/706596724/Polo_t-shirt.mhclo",
        "objUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/4402/1847474554/Polo_t-shirt.obj",
        "mhmatUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/4402/487786859/Polo_t-shirt.mhmat",
        "diffuseUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/4402/585503850/Polo_Base_Color.png",
        "thumbUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/4402/1161393644/grab_2021-06-16_17.30.33.thumb",
        "renderUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/4402/110103094/polo.png"
      }
    },
    {
      "nid": 1743,
      "name": "Ankle Boots Male",
      "slot": "footwear",
      "slot_label_pt": "Calçado / Botas",
      "raw_category": "Shoes/Boots/Socks",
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
            -0.294,
            -0.019,
            -0.06
          ],
          "max": [
            0.294,
            0.2,
            0.276
          ],
          "size": [
            0.588,
            0.219,
            0.336
          ]
        },
        "fitted_median_edge_m": 0.0154,
        "fitted_max_edge_m": 0.0683,
        "fitted_long_edge_pct": 11.72,
        "penetration_pct": 0,
        "degenerate_tri_pct": 0,
        "out_of_bounds_m": 0
      },
      "source_mesh_stats": {
        "vertices": 2084,
        "faces": 2060,
        "triangles": 4120,
        "edges": 4142,
        "bbox_obj_units": {
          "min": [
            -2.598,
            -8.329,
            -0.529
          ],
          "max": [
            2.598,
            -6.412,
            2.47
          ],
          "size": [
            5.195,
            1.917,
            2.999
          ]
        },
        "median_edge_length": 0.1112,
        "max_edge_length": 0.514,
        "long_edge_ratio_pct_over_2x_median": 16.95,
        "max_to_median_ratio": 4.62,
        "is_suspicious_source_mesh": true,
        "suspicious_badge": "malha suspeita — testar no preview",
        "suspicious_reasons": [
          "16.9% das arestas > 2× a mediana (malha irregular)"
        ]
      },
      "chosen_color_hex": "#1A1A1A",
      "diffuse_avg_hex": "#524B45",
      "diffuse_avg_rgb": [
        0.322,
        0.295,
        0.271
      ],
      "diffuse_avg_source": "png_pixels",
      "multiplicative_tint_rgb": [
        0.317,
        0.346,
        0.377
      ],
      "use_original_texture": false,
      "material_spec": {
        "materialClass": "leather",
        "summaryPt": "Couro de sapato preto e lustroso com granulação fina e acabamento envernizado.",
        "baseColorHex": "#1A1A1A",
        "secondaryColorHex": "#0D0D0D",
        "accentColorHex": "#404040",
        "roughness": 0.35,
        "metalness": 0.05,
        "transmission": 0,
        "ior": 1.5,
        "opacity": 1,
        "clearcoat": 0.4,
        "sheen": 0.1,
        "doubleSide": true,
        "weavePattern": "leather_grain",
        "patternScale": 16,
        "wearAmount": 0.1,
        "hasCustomEmblem": false,
        "emblemTitle": "",
        "emblemSubtitle": "",
        "emblemPlacement": "none",
        "emblemScale": 1,
        "emblemRotationDeg": 0,
        "emblemAutoAlignUv": true,
        "emblemFlipX": false,
        "emblemSvgMarkup": "",
        "mode": "ai_generated",
        "prompt": "couro de sapato preto e lustroso"
      },
      "exported_texture_path": "textures/mh_assets/asset_1743_albedo.png",
      "file_hashes_sha256": {
        "mhclo": "0143dbcfdac444a42af339bcc65352af8ad6d8d2519457aa1aff89a639dd554a",
        "obj": "b23f306d072e5ec89b5958242111e647a76db374a8ff219b006010ff2e504294",
        "mhmat": "0731fd75bc7333f83010e64d9d5ff7441a0067bc79e3baf489f9ec7abcb47aba",
        "diffuse": "0e476df27c5ddebca2c55ce889abd46387ba405f34833de81db466d1a4b1ca5b"
      },
      "urls": {
        "pageUrl": "https://www.makehumancommunity.org/node/1743",
        "mhcloUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/1968/720949648/boots_ankle_male.mhclo",
        "objUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/1968/1391865318/boots_ankle_male.obj",
        "mhmatUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/1968/1532475373/boots_ankle_male.mhmat",
        "diffuseUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/1968/1408591338/BootsAnkleM.png",
        "thumbUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/1968/484875862/boots_ankle_male.thumb",
        "renderUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/1968/1453876008/BootsAnkleM-PIC.png"
      }
    },
    {
      "nid": 746,
      "name": "M Trousers 01",
      "slot": "bottom",
      "slot_label_pt": "Calça / Saia",
      "raw_category": "Pants",
      "basemesh": "hm08",
      "raw_basemesh": "hm08",
      "author": "Mindfront",
      "license": "CC-BY",
      "z_depth": 47,
      "target_fit_preview": {
        "status": "encaixe_ok",
        "label_pt": "Encaixe OK ✓",
        "severity": "ok",
        "reasons": [],
        "fitted_bbox_m": {
          "min": [
            -0.283,
            0.059,
            -0.102
          ],
          "max": [
            0.286,
            1.189,
            0.146
          ],
          "size": [
            0.569,
            1.13,
            0.249
          ]
        },
        "fitted_median_edge_m": 0.0316,
        "fitted_max_edge_m": 0.0517,
        "fitted_long_edge_pct": 0,
        "penetration_pct": 0,
        "degenerate_tri_pct": 0,
        "out_of_bounds_m": 0
      },
      "source_mesh_stats": {
        "vertices": 1719,
        "faces": 1618,
        "triangles": 3236,
        "edges": 3333,
        "bbox_obj_units": {
          "min": [
            -2.606,
            -7.657,
            -1.064
          ],
          "max": [
            2.621,
            2.351,
            1.413
          ],
          "size": [
            5.226,
            10.008,
            2.477
          ]
        },
        "median_edge_length": 0.258,
        "max_edge_length": 0.4541,
        "long_edge_ratio_pct_over_2x_median": 0,
        "max_to_median_ratio": 1.76,
        "is_suspicious_source_mesh": false,
        "suspicious_badge": null,
        "suspicious_reasons": []
      },
      "chosen_color_hex": "#1A1A1A",
      "diffuse_avg_hex": "#FFFFFF",
      "diffuse_avg_rgb": [
        1,
        1,
        1
      ],
      "diffuse_avg_source": "mhmat_diffuse_color",
      "multiplicative_tint_rgb": [
        0.102,
        0.102,
        0.102
      ],
      "use_original_texture": false,
      "material_spec": {
        "materialClass": "denim",
        "summaryPt": "Jeans preto desgastado e desbotado nos joelhos, com trama twill marcante, aspecto áspero e costuras reforçadas.",
        "baseColorHex": "#1A1A1A",
        "secondaryColorHex": "#333333",
        "accentColorHex": "#555555",
        "roughness": 0.85,
        "metalness": 0,
        "transmission": 0,
        "ior": 1.5,
        "opacity": 1,
        "clearcoat": 0,
        "sheen": 0.1,
        "doubleSide": true,
        "weavePattern": "denim_twill",
        "patternScale": 16,
        "wearAmount": 0.75,
        "hasCustomEmblem": false,
        "emblemTitle": "",
        "emblemSubtitle": "",
        "emblemPlacement": "pants_side_left",
        "emblemScale": 1,
        "emblemRotationDeg": 0,
        "emblemAutoAlignUv": true,
        "emblemFlipX": false,
        "emblemSvgMarkup": "",
        "mode": "ai_generated",
        "prompt": "jeans preto desgastado  e desbotado nos joelhos"
      },
      "exported_texture_path": "textures/mh_assets/asset_746_albedo.png",
      "file_hashes_sha256": {
        "mhclo": "8b0e1764cfe03d03eeec9d3a89326df99d446c0842f52c3def5c0f23dfe3d30f",
        "obj": "8866ae70637c11d6944738e50819609096749a4acb7d3ccef6533cc029607121",
        "mhmat": "cc339e7c4094594264b4761f4ff7154e8c5e94c2d33529e355be6f68e2ab9d10",
        "diffuse": null
      },
      "urls": {
        "pageUrl": "https://www.makehumancommunity.org/node/746",
        "mhcloUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/1422/2087198175/m_trousers_01.mhclo",
        "objUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/1422/1010496328/m_trousers_01.obj",
        "mhmatUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/1422/851739405/m_trousers_01.mhmat",
        "diffuseUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/1422/1050913196/M_Trousers_01.png",
        "thumbUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/1422/582678707/m_trousers_01.thumb",
        "renderUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/1422/1538124875/M_Trousers_01_PIC.png"
      }
    },
    {
      "nid": 3334,
      "name": "Sagerfrog's Glasses 04",
      "slot": "accessory",
      "slot_label_pt": "Acessório",
      "raw_category": "Accessory",
      "basemesh": "hm08",
      "raw_basemesh": "hm08",
      "author": "spamrakuen",
      "license": "CC0",
      "z_depth": 50,
      "target_fit_preview": {
        "status": "distorcao_visivel",
        "label_pt": "⚠ Distorção visível no preview",
        "severity": "warning",
        "reasons": [
          "Malha esticada no encaixe (aresta máx 2.9 cm · 11.0× mediana)",
          "35.1% das arestas > 2× mediana após fit (malha irregular)"
        ],
        "fitted_bbox_m": {
          "min": [
            -0.084,
            1.807,
            0.015
          ],
          "max": [
            0.084,
            1.846,
            0.173
          ],
          "size": [
            0.167,
            0.039,
            0.158
          ]
        },
        "fitted_median_edge_m": 0.0026,
        "fitted_max_edge_m": 0.0286,
        "fitted_long_edge_pct": 35.06,
        "penetration_pct": 0,
        "degenerate_tri_pct": 0,
        "out_of_bounds_m": 0
      },
      "source_mesh_stats": {
        "vertices": 890,
        "faces": 868,
        "triangles": 1736,
        "edges": 1736,
        "bbox_obj_units": {
          "min": [
            -0.749,
            7.14,
            0.162
          ],
          "max": [
            0.75,
            7.413,
            1.454
          ],
          "size": [
            1.499,
            0.273,
            1.292
          ]
        },
        "median_edge_length": 0.0189,
        "max_edge_length": 0.2347,
        "long_edge_ratio_pct_over_2x_median": 37.79,
        "max_to_median_ratio": 12.42,
        "is_suspicious_source_mesh": true,
        "suspicious_badge": "malha suspeita — testar no preview",
        "suspicious_reasons": [
          "Arestas gigantes no .obj (máx 0.235 · 12.4× mediana)",
          "37.8% das arestas > 2× a mediana (malha irregular)"
        ]
      },
      "chosen_color_hex": "#A8D8B9",
      "diffuse_avg_hex": "#79726E",
      "diffuse_avg_rgb": [
        0.475,
        0.448,
        0.433
      ],
      "diffuse_avg_source": "png_pixels",
      "multiplicative_tint_rgb": [
        1.386,
        1.891,
        1.674
      ],
      "use_original_texture": false,
      "material_spec": {
        "materialClass": "glass",
        "summaryPt": "Vidro translúcido com tonalidade esverdeada para as lentes dos óculos, apresentando alta transmissão e índice de refração adequado.",
        "baseColorHex": "#A8D8B9",
        "secondaryColorHex": "#7AC194",
        "accentColorHex": "#D4F4E2",
        "roughness": 0.08,
        "metalness": 0.05,
        "transmission": 0.88,
        "ior": 1.52,
        "opacity": 0.55,
        "clearcoat": 1,
        "sheen": 0,
        "doubleSide": true,
        "weavePattern": "tinted_glass_gradient",
        "patternScale": 16,
        "wearAmount": 0.05,
        "hasCustomEmblem": false,
        "emblemTitle": "",
        "emblemSubtitle": "",
        "emblemPlacement": "none",
        "emblemScale": 1,
        "emblemRotationDeg": 0,
        "emblemAutoAlignUv": true,
        "emblemFlipX": false,
        "emblemSvgMarkup": "",
        "mode": "ai_generated",
        "prompt": "vidro translúcido esverdeado"
      },
      "exported_texture_path": null,
      "file_hashes_sha256": {
        "mhclo": "0ae31f3ba7c9ae7588763fbec44120ebd7a6a83a63251333e8c5887746f66e05",
        "obj": "fb252b9cb90fb224281aa35c78f0c0aeb9c5859b04da8313d0568fc395be64bc",
        "mhmat": "d873e80a87042da34428cc774fa96a8b5b5f7bb64e0f7cf5f583c960c77782cc",
        "diffuse": "abdffba05114cdcaa040809dbe800d54b9de17af192ea4a9efefd5537fdc102f"
      },
      "urls": {
        "pageUrl": "https://www.makehumancommunity.org/node/3334",
        "mhcloUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/6454/134083139/Sagerfrog's_Glasses_04.mhclo",
        "objUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/6454/1765045086/Sagerfrog's_Glasses_04.obj",
        "mhmatUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/6454/188063466/Sagerfrog's_Glasses_04.mhmat",
        "diffuseUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/6454/158720566/Sagerfrog's_Glasses_04.png",
        "thumbUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/6454/581976127/thumb04.thumb",
        "renderUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/6454/310895931/04.png"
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
            -0.595,
            1.182,
            0.209
          ],
          "max": [
            -0.54,
            1.238,
            0.259
          ],
          "size": [
            0.055,
            0.056,
            0.05
          ]
        },
        "fitted_median_edge_m": 0.0007,
        "fitted_max_edge_m": 0.0027,
        "fitted_long_edge_pct": 1.42,
        "penetration_pct": 0,
        "degenerate_tri_pct": 0.8,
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
      "chosen_color_hex": "#4A3525",
      "diffuse_avg_hex": "#FFFFFF",
      "diffuse_avg_rgb": [
        1,
        1,
        1
      ],
      "diffuse_avg_source": "mhmat_diffuse_color",
      "multiplicative_tint_rgb": [
        0.29,
        0.208,
        0.145
      ],
      "use_original_texture": false,
      "material_spec": {
        "materialClass": "leather",
        "summaryPt": "Couro envelhecido e texturizado para bracelete masculino, com granulação marcante, acabamento fosco-acetinado e nós rústicos.",
        "baseColorHex": "#4A3525",
        "secondaryColorHex": "#2E1F14",
        "accentColorHex": "#8C6A4F",
        "roughness": 0.48,
        "metalness": 0.04,
        "transmission": 0,
        "ior": 1.5,
        "opacity": 1,
        "clearcoat": 0.22,
        "sheen": 0,
        "doubleSide": true,
        "weavePattern": "leather_grain",
        "patternScale": 18,
        "wearAmount": 0.35,
        "hasCustomEmblem": false,
        "emblemTitle": "",
        "emblemSubtitle": "",
        "emblemPlacement": "none",
        "emblemScale": 1,
        "emblemRotationDeg": 0,
        "emblemAutoAlignUv": true,
        "emblemFlipX": false,
        "emblemSvgMarkup": "",
        "mode": "ai_generated",
        "prompt": "couro para bracelete masculino"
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
      "nid": 1433,
      "name": "Elvs Multi Bangle Bracelet1",
      "slot": "accessory",
      "slot_label_pt": "Acessório",
      "raw_category": "Jewelry",
      "basemesh": "hm08",
      "raw_basemesh": "hm08",
      "author": "Elvaerwyn",
      "license": "CC-BY",
      "z_depth": 50,
      "target_fit_preview": {
        "status": "distorcao_visivel",
        "label_pt": "⚠ Distorção visível no preview",
        "severity": "warning",
        "reasons": [
          "16.9% das arestas > 2× mediana após fit (malha irregular)"
        ],
        "fitted_bbox_m": {
          "min": [
            0.513,
            1.173,
            0.172
          ],
          "max": [
            0.602,
            1.266,
            0.259
          ],
          "size": [
            0.089,
            0.093,
            0.087
          ]
        },
        "fitted_median_edge_m": 0.0034,
        "fitted_max_edge_m": 0.0109,
        "fitted_long_edge_pct": 16.91,
        "penetration_pct": 0,
        "degenerate_tri_pct": 0,
        "out_of_bounds_m": 0
      },
      "source_mesh_stats": {
        "vertices": 10650,
        "faces": 10080,
        "triangles": 20160,
        "edges": 20724,
        "bbox_obj_units": {
          "min": [
            3.785,
            1.339,
            1.124
          ],
          "max": [
            4.548,
            2.054,
            1.839
          ],
          "size": [
            0.762,
            0.715,
            0.716
          ]
        },
        "median_edge_length": 0.0286,
        "max_edge_length": 0.0865,
        "long_edge_ratio_pct_over_2x_median": 7.5,
        "max_to_median_ratio": 3.03,
        "is_suspicious_source_mesh": false,
        "suspicious_badge": null,
        "suspicious_reasons": []
      },
      "chosen_color_hex": "#2B2D2F",
      "diffuse_avg_hex": "#3B372D",
      "diffuse_avg_rgb": [
        0.231,
        0.218,
        0.177
      ],
      "diffuse_avg_source": "png_pixels",
      "multiplicative_tint_rgb": [
        0.73,
        0.811,
        1.04
      ],
      "use_original_texture": false,
      "material_spec": {
        "materialClass": "metal",
        "summaryPt": "Multi-bracelete masculino combinando metal escovado e detalhes em couro texturizado.",
        "baseColorHex": "#2B2D2F",
        "secondaryColorHex": "#1F2022",
        "accentColorHex": "#C5A059",
        "roughness": 0.25,
        "metalness": 0.9,
        "transmission": 0,
        "ior": 1.5,
        "opacity": 1,
        "clearcoat": 0.2,
        "sheen": 0,
        "doubleSide": true,
        "weavePattern": "brushed_metal",
        "patternScale": 16,
        "wearAmount": 0.15,
        "hasCustomEmblem": false,
        "emblemTitle": "",
        "emblemSubtitle": "",
        "emblemPlacement": "none",
        "emblemScale": 1,
        "emblemRotationDeg": 0,
        "emblemAutoAlignUv": true,
        "emblemFlipX": false,
        "emblemSvgMarkup": "",
        "mode": "ai_generated",
        "prompt": "couro e metais para multi-bracelete masculino"
      },
      "exported_texture_path": "textures/mh_assets/asset_1433_albedo.png",
      "file_hashes_sha256": {
        "mhclo": "f4050efc142cf5f5a69a2640b97c488ac75b2e1534ce5cdc9c067227df222209",
        "obj": "c2442230805aab117a22a795b874386311736d1cc00fe55b204334882d4852ae",
        "mhmat": "510fb44434775dd7829476a00f9c57f2c35c6ec43fdb93ee46210d9469044da6",
        "diffuse": "eff53952c4b331776d19a47694851a9b34804aeeff297f6ebe934c6a1ec00dc4"
      },
      "urls": {
        "pageUrl": "https://www.makehumancommunity.org/node/1433",
        "mhcloUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/2512/1378694495/multi_bangle1elv.mhclo",
        "objUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/2512/1753289067/multi_bangle1elv.obj",
        "mhmatUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/2512/1838230194/multi_bangle1elv.mhmat",
        "diffuseUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/2512/2133662132/bangle2_tex1.png",
        "thumbUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/2512/136385033/multi_bangle1elv.thumb",
        "renderUrl": "http://files.makehumancommunity.org/sites/default/files/clothes/2512/465434002/bangle2elv_opill.png"
      }
    }
  ],
  "project_accessories": [],
  "morphology_studio": {
    "gender": "male",
    "height_m": 1.95,
    "head_scale": 0.98,
    "neck_length": 1.04,
    "neck_thickness": 1.02,
    "shoulder_width": 1.22,
    "chest_volume": 1.1,
    "bust_volume": 0.02,
    "waist_width": 0.88,
    "hip_width": 0.9,
    "glute_volume": 0.85,
    "arm_length": 1.08,
    "arm_thickness": 0.96,
    "leg_length": 1.12,
    "leg_thickness": 0.94,
    "hand_scale": 1.05,
    "foot_scale": 1.04,
    "muscle_definition": 0.82,
    "body_fat": 0.14,
    "posture_slouch": 0.2,
    "face_width": 0.96,
    "jaw_width": 1.12,
    "jaw_sharpness": 0.88,
    "chin_length": 1.02,
    "cheekbone_prominence": 1,
    "cheek_hollow": 0.65,
    "brow_ridge": 0.95,
    "eye_size": 0.94,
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
    "nose_length": 1.06,
    "nose_width": 0.96,
    "nose_bridge": 1,
    "mouth_width": 1,
    "lip_fullness": 0.9,
    "ear_size": 1,
    "ear_pointiness": 0,
    "skin_hex": "#E0B79B",
    "hair_hex": "#30221C",
    "hair_accent_hex": "#3E332D",
    "hair_highlight_pattern": "mechas",
    "hair_highlight_intensity": 0.75,
    "hair_style": "bald",
    "hair_volume": 1,
    "eye_left_hex": "#5A7285",
    "eye_right_hex": "#5A7285",
    "eye_left_pack": "system_eye_materials01",
    "eye_left_texture": "grey_steel_eye.png",
    "eye_right_pack": "system_eye_materials01",
    "eye_right_texture": "grey_steel_eye.png",
    "eye_iris_disc_pct": 52,
    "underwear_hex": "#222222",
    "underwear_style": "none",
    "facial_scar": 0,
    "facial_hair": 0.1,
    "eyeliner_intensity": 0.1,
    "noir_ink_crevice": 0.85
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
      "studio_value": 1.95,
      "status": "mpfb_macro",
      "mpfb_parameter": "macrodetails-height/Height",
      "mpfb_value": "0.877 (195 cm)"
    },
    {
      "studio_key": "muscle_definition",
      "studio_value": 0.82,
      "status": "mpfb_macro",
      "mpfb_parameter": "macrodetails-universal/Muscle",
      "mpfb_value": "0.820"
    },
    {
      "studio_key": "body_fat",
      "studio_value": 0.14,
      "status": "mpfb_macro",
      "mpfb_parameter": "macrodetails-universal/Weight",
      "mpfb_value": "0.305"
    },
    {
      "studio_key": "bust_volume",
      "studio_value": 0.02,
      "status": "mpfb_macro",
      "mpfb_parameter": "breast/BreastSize (somente feminino)",
      "mpfb_value": "0.000"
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
      "studio_value": 1.22,
      "status": "mpfb_target",
      "mpfb_parameter": "shoulders/shoulders-dist-decr|incr",
      "mpfb_value": "0.524"
    },
    {
      "studio_key": "chest_volume",
      "studio_value": 1.1,
      "status": "mpfb_target",
      "mpfb_parameter": "torso/torso-scale-horiz + torso/torso-scale-depth",
      "mpfb_value": "0.222"
    },
    {
      "studio_key": "waist_width",
      "studio_value": 0.88,
      "status": "mpfb_target",
      "mpfb_parameter": "stomach/stomach-waist-decr|incr",
      "mpfb_value": "-0.343"
    },
    {
      "studio_key": "hip_width",
      "studio_value": 0.9,
      "status": "mpfb_target",
      "mpfb_parameter": "hip/hip-scale-horiz-decr|incr",
      "mpfb_value": "-0.357"
    },
    {
      "studio_key": "glute_volume",
      "studio_value": 0.85,
      "status": "mpfb_target",
      "mpfb_parameter": "buttocks/buttocks-volume-decr|incr",
      "mpfb_value": "-0.429"
    },
    {
      "studio_key": "arm_length",
      "studio_value": 1.08,
      "status": "mpfb_target",
      "mpfb_parameter": "armslegs/upperarm-length + lowerarm-length",
      "mpfb_value": "0.320"
    },
    {
      "studio_key": "arm_thickness",
      "studio_value": 0.96,
      "status": "mpfb_target",
      "mpfb_parameter": "armslegs/upperarm-scale-depth + lowerarm-scale-depth",
      "mpfb_value": "-0.133"
    },
    {
      "studio_key": "leg_thickness",
      "studio_value": 0.94,
      "status": "mpfb_target",
      "mpfb_parameter": "armslegs/upperleg-scale-depth + lowerleg-scale-depth",
      "mpfb_value": "-0.200"
    },
    {
      "studio_key": "hand_scale",
      "studio_value": 1.05,
      "status": "mpfb_target",
      "mpfb_parameter": "armslegs/l-hand-scale + r-hand-scale",
      "mpfb_value": "0.091"
    },
    {
      "studio_key": "foot_scale",
      "studio_value": 1.04,
      "status": "mpfb_target",
      "mpfb_parameter": "armslegs/l-foot-scale + r-foot-scale",
      "mpfb_value": "0.080"
    },
    {
      "studio_key": "neck_length",
      "studio_value": 1.04,
      "status": "mpfb_target",
      "mpfb_parameter": "neck/neck-scale-vert-decr|incr",
      "mpfb_value": "0.114"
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
      "studio_value": 0.98,
      "status": "mpfb_target",
      "mpfb_parameter": "head/head-scale-decr|incr",
      "mpfb_value": "-0.091"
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
      "studio_value": 1.12,
      "status": "mpfb_target",
      "mpfb_parameter": "chin/chin-jaw-width-decr|incr",
      "mpfb_value": "0.267"
    },
    {
      "studio_key": "jaw_sharpness",
      "studio_value": 0.88,
      "status": "mpfb_target",
      "mpfb_parameter": "head/head-angular-in|out",
      "mpfb_value": "0.760"
    },
    {
      "studio_key": "chin_length",
      "studio_value": 1.02,
      "status": "mpfb_target",
      "mpfb_parameter": "chin/chin-height-decr|incr",
      "mpfb_value": "0.044"
    },
    {
      "studio_key": "cheekbone_prominence",
      "studio_value": 1,
      "status": "mpfb_target",
      "mpfb_parameter": "cheek/l-cheek-bones-decr|incr + r-cheek-bones",
      "mpfb_value": "0.990"
    },
    {
      "studio_key": "cheek_hollow",
      "studio_value": 0.65,
      "status": "mpfb_target",
      "mpfb_parameter": "cheek/l-cheek-inner-decr + r-cheek-inner-decr",
      "mpfb_value": "-0.650"
    },
    {
      "studio_key": "brow_ridge",
      "studio_value": 0.95,
      "status": "mpfb_target",
      "mpfb_parameter": "forehead/forehead-trans-forward",
      "mpfb_value": "0.825"
    },
    {
      "studio_key": "eye_size",
      "studio_value": 0.94,
      "status": "mpfb_target",
      "mpfb_parameter": "eyes/l-eye-scale + r-eye-scale",
      "mpfb_value": "-0.171"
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
      "studio_value": 1.06,
      "status": "mpfb_target",
      "mpfb_parameter": "nose/nose-scale-vert-decr|incr",
      "mpfb_value": "0.125"
    },
    {
      "studio_key": "nose_width",
      "studio_value": 0.96,
      "status": "mpfb_target",
      "mpfb_parameter": "nose/nose-scale-horiz-decr|incr",
      "mpfb_value": "-0.114"
    },
    {
      "studio_key": "nose_bridge",
      "studio_value": 1,
      "status": "mpfb_target",
      "mpfb_parameter": "nose/nose-hump-decr|incr",
      "mpfb_value": "1.000"
    },
    {
      "studio_key": "mouth_width",
      "studio_value": 1,
      "status": "mpfb_target",
      "mpfb_parameter": "mouth/mouth-scale-horiz-decr|incr",
      "mpfb_value": "0.000"
    },
    {
      "studio_key": "lip_fullness",
      "studio_value": 0.9,
      "status": "mpfb_target",
      "mpfb_parameter": "mouth/mouth-upperlip-volume + mouth-lowerlip-volume",
      "mpfb_value": "-0.133"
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
      "studio_value": 0.2,
      "status": "studio_only",
      "mpfb_parameter": "— (sem target MPFB2)",
      "mpfb_value": "N/A"
    },
    {
      "studio_key": "noir_ink_crevice",
      "studio_value": 0.85,
      "status": "studio_only",
      "mpfb_parameter": "— (sem target MPFB2)",
      "mpfb_value": "N/A"
    },
    {
      "studio_key": "facial_hair",
      "studio_value": 0.1,
      "status": "studio_only",
      "mpfb_parameter": "— (usar asset .mhclo hm09 ou textura de pele)",
      "mpfb_value": "N/A"
    },
    {
      "studio_key": "eyeliner_intensity",
      "studio_value": 0.1,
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
    "smile": 0.15,
    "frown_anger": 0.25,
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
    "viewport_brightness": 1.5,
    "sculpt_deltas": {}
  },
  "scene_light": {
    "azimuthDeg": -52,
    "elevationDeg": 58,
    "intensity": 1.35,
    "color": "#ffffff",
    "ambientIntensity": 0.24,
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
# Exemplo Godot 4.8 (GDScript) — Aplicar uuh_noir_toon.gdshader + contorno em luiz_nero_v1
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
