# Guia de Importação e Ajuste de Assets — Mansão Híbrida (Tapera)

**Engine:** Godot 4.8 | **Estética:** Cartoon Noir (*The Wolf Among Us*)

Este guia orienta a configuração de cada textura, *alpha card* e *decal* gerado para extrair o melhor resultado visual no pipeline *toon/cel-shading*, preservando a leitura das linhas em nanquim preto e evitando repetição artificial.

---

## 1. Regras Gerais de Importação (Aba *Import* na Godot 4.8)

Antes de configurar os materiais, aplique este padrão ao importar as texturas:

* **Compressão (`Compress -> Mode`):** Use `VRAM Compressed` (ou `Lossless` se notar borramento nas linhas finas de nanquim preto em assets próximos da câmera).
* **Mipmaps (`Mipmaps -> Generate`):** Ative (`true`) para pisos, paredes e telhados grandes para evitar *shimmering* (cintilação) à distância.
* **Decals e Alpha Cards (`cobogó`, `brise`, `grafite`, `pichação`, `janelas`, `palmeiras`):** Ative **`Fix Alpha Border`** se o recorte apresentar halo branco nas bordas transparentes.

---

## 2. Configuração por Categoria de Material (`StandardMaterial3D` / Toon Shader)

### A. Telhados e Estruturas Superiores (Tileables)

| Asset | Ajustes Recomendados na Godot 4.8 |
| :--- | :--- |
| **`telhado_colonial_capa_canal_ref01.png`** | **`UV1 Scale`:** Ajuste proporcional à malha (ex.: `4x4` ou `6x6` por água de telhado). **`Normal Map`:** Reforce a profundidade entre a capa (alta) e o canal (rebaixado) para recortar bem a sombra sob luar ou postes. **`Roughness`:** Entre `0.80` e `0.95` (argila fosca envelhecida), deixando áreas de musgo levemente menos ásperas. |
| **`telhado_laje_paineis_solares_ref01.png`** | **`Roughness`:** Separe a resposta de luz — mantenha a laje de concreto fosca (`0.85+`) e os vidros dos painéis mais lisos (`0.20` a `0.35`) se gerar mapa de *Roughness* derivado. **`UV1 Scale`:** Alinhe os módulos para não cortar fileiras de placas pela metade na borda da laje. |
| **`madeira_escura_tesouras_sotao_ref01.png`** | **`Normal Map`:** Destaque os veios profundos e nós da madeira maciça nas vigas/cachorros. **`Roughness`:** `0.80` a `0.92` (madeira bruta envelhecida e empoeirada). **`UV1 Scale`:** Alinhe o sentido das fibras no mesmo eixo das vigas e tesouras do sótão. |

### B. Pisos e Áreas Externas (Tileables)

| Asset | Ajustes Recomendados na Godot 4.8 |
| :--- | :--- |
| **`piso_deck_cumaru_ref01.png`** | **`Normal Map`:** Destaque as frestas entre as réguas e os parafusos. **`Roughness`:** `0.65` a `0.80` (madeira externa envernizada/envelhecida). Se o deck estiver molhado perto da piscina, use um `Decal` de poça ou reduza o *Roughness* localmente via *Vertex Color*. |
| **`piso_pedra_sao_tome_ref01.png`** | **`Roughness`:** `0.85` a `0.95` (pedra porosa fosca). **`Normal Map`:** Moderado nas juntas de argamassa. Evite usar brilho especular alto para não parecer cerâmica escorregadia. |
| **`piso_basalto_piscina_ref01.png`** | **`Roughness`:** `0.75` a `0.90` (basalto seco); reduza para `0.25–0.40` se aplicar próximo à lâmina d'água. **`UV1 Scale`:** Mantenha os blocos retangulares alinhados ao perímetro da piscina e do espelho d'água. |
| **`piso_quadra_poliesportiva_ref01.png`** | **`Normal Map`:** Bem sutil (apenas nas trincas e pontos descascados). **`Roughness`:** `0.80` a `0.95` para manter o aspecto de tinta esportiva desgastada pelo sol. |
| **`piso_concreto_garagem_rampa_ref01.png`** | **`Normal Map`:** Moderado para destacar as marcas de pneu, trincas e porosidade da rampa. **`Roughness`:** `0.80` a `0.92` no concreto seco; reduza localmente para `0.25–0.40` nas manchas de óleo. **`UV1 Scale`:** Alinhe a direção das marcas de pneu ao eixo de entrada da garagem oeste. |
| **`chao_grama_terra_jardim_ref01.png`** | **`Roughness`:** `0.85` a `0.95` (terra e grama bem foscas e naturais). **`UV1 Scale`:** Varie levemente ou quebre a repetição com *Vertex Color* (misturando áreas mais escuras/úmidas perto das palmeiras e mais secas na borda da passarela). |
| **`agua_piscina_espelho_ref01.png`** | **Shader de Água:** Use como textura base (`Albedo`) em um `ShaderMaterial` com **UV Scrolling lento** em duas camadas (uma somada em direção oposta e mais transparente). Combine com `Transparency: Alpha` (`0.70–0.85`) e leve distorção para deixar o fundo escuro da piscina visível. |

### C. Fachadas Vazadas e Brises (Alpha / Cutout)

| Asset | Ajustes Recomendados na Godot 4.8 |
| :--- | :--- |
| **`parede_cobogo_concreto_alpha_ref01.png`** | **`Transparency`:** Configure como **`Alpha Scissor`** (não use `Alpha Blend` comum). **`Alpha Scissor Threshold`:** Ajuste entre `0.40` e `0.60`. Isso permite que a Godot recorte os vãos com bordas nítidas e **projete sombras geométricas reais** no chão e nas paredes internas. **`Cull Mode`:** Defina como `Disabled` se aplicado em um plano simples (`PlaneMesh`) visível dos dois lados. |
| **`brise_cumaru_vertical_ref01.png`** | **`UV1 Scale`:** Ajuste para manter a espessura das ripas proporcional ao pé-direito da varanda da suíte master. **`Alpha Scissor`:** Caso remova o fundo escuro entre as ripas para vazar luz real, ative `Transparency: Alpha Scissor` (`Threshold: 0.40–0.60`) e `Cull Mode: Disabled`. **`Roughness`:** `0.65` a `0.80`. |

### D. Props e Vegetação em Recorte (Não Tileables / Alpha Cards)

| Asset | Ajustes Recomendados na Godot 4.8 |
| :--- | :--- |
| **`prop_janela_guilhotina_colonial_01.png`** | **Aplicação:** Use em um `PlaneMesh` levemente destacado da parede (ou dentro de um vão recuado da alvenaria) na fachada sul e laterais. **Canal Alfa:** Remova o fundo branco e ative **`Alpha Scissor`** (`Threshold: 0.50`). **`Normal Map`:** Opcional, mas ajuda a destacar o relevo da moldura de pedra e da grade de ferro forjado sob a luz da rua. |
| **`alpha_folhagem_palmeira_01.png`** | **Aplicação:** Monte usando planos cruzados (*cross-billboards*) ou leques curvos para dar volume 3D às palmeiras nativas do jardim. **`Transparency`:** Use **`Alpha Scissor`** (`Threshold: 0.40–0.55`) para gerar sombras recortadas das folhas no chão sem problemas de ordenação de transparência. **`Cull Mode`:** `Disabled`. **`Roughness`:** `0.70` a `0.85` (folhagem fosca com leve toque acetinado). |

---

## 3. Decals de Narrativa e Grafite (Não Tileables)

Aplica-se a **`decal_grafite_caveira_01.png`**, **`decal_pichacao_paulista_01.png`** e **`decal_pichacao_pista_morrovelho_01.png`**:

1. **Nó correto:** Crie um nó **`Decal`** na cena (nunca use em `StandardMaterial3D` de uma parede *tileable*).
2. **Canal Alfa:** Garanta que o fundo branco foi removido para transparência total antes de ligar o PNG no campo **`Textures -> Albedo`**.
3. **Projeção e Relevo:** Posicione a caixa do `Decal` atravessando apenas a face externa da parede limpa (reduza o `Extents.y` no eixo de projeção para não vazar para o lado interno do cômodo). O nó `Decal` herda automaticamente o `Normal Map` do tijolo/concreto por baixo.
4. **Integração no Cenário:**
   * Em **`Parameters -> Normal Fade`:** Deixe em torno de `0.3` a `0.5` para evitar esticamento em quinas.
   * Em **`Modulate`:** Reduza levemente o alfa (`0.75` a `0.90`) para dar aspecto de tinta absorvida e desbotada pelo tempo.
5. **Regra da Pista (`decal_pichacao_pista_morrovelho_01.png`):** Como contém o anagrama **`MRLOVEHORO`**, o número **`5`** e o horário **`235932`**, deve existir **uma única instância** desse nó no mapa inteiro.

---

## 4. Status do Checklist de Assets (12/12 Concluídos)

* \[x\] **1.** `piso_deck_cumaru_ref01.png` *(Deck de madeira cumaru)*
* \[x\] **2.** `piso_pedra_sao_tome_ref01.png` *(Pedra São Tomé)*
* \[x\] **3.** `piso_basalto_piscina_ref01.png` *(Borda de basalto)*
* \[x\] **4.** `piso_quadra_poliesportiva_ref01.png` *(Piso da quadra poliesportiva)*
* \[x\] **5.** `agua_piscina_espelho_ref01.png` *(Água estilizada / espelho d'água)*
* \[x\] **6.** `parede_cobogo_concreto_alpha_ref01.png` *(Cobogó geométrico de concreto)*
* \[x\] **7.** `brise_cumaru_vertical_ref01.png` *(Brise-soleil vertical de cumaru)*
* \[x\] **8.** `madeira_escura_tesouras_sotao_ref01.png` *(Madeira escura pesada — cachorros e tesouras)*
* \[x\] **9.** `prop_janela_guilhotina_colonial_01.png` *(Janela guilhotina verde-petróleo + grade)*
* \[x\] **10.** `piso_concreto_garagem_rampa_ref01.png` *(Concreto áspero de garagem e rampa)*
* \[x\] **11.** `chao_grama_terra_jardim_ref01.png` *(Grama e terra úmida de jardim)*
* \[x\] **12.** `alpha_folhagem_palmeira_01.png` *(Folhagem de palmeiras nativas)*