# TITLE / MODULAR KIT: Sistema Modular de Pontes Rodoviárias sobre Rio (Modelo: UUH_BridgeKit_Road_River_01 — Padrão "Lego" para Carros, Motos e Caminhões)

## 1. VISÃO GERAL, ESCALA E PADRÃO DE ENCAIXE (GRID "LEGO")
- **Objetivo:** Conjunto de módulos 3D pré-fabricados que permitem ao agente de IA montar pontes rodoviárias retas de comprimentos variáveis sobre rios, vales e desníveis profundos, apenas encaixando peças pelo eixo longitudinal `Z` (ou `X`, conforme convenção da engine).
- **Tráfego Alvo:** Carros, motos e caminhões (sem trilhos de trem).
- **Largura Total Padrão do Tabuleiro (`L`):** **12,00 m**
  - Pista de rolamento dupla (mão e contramão): **7,60 m** (`3,80 m` por faixa, comportamento confortável para caminhões).
  - Faixas de acostamento/sarjeta lateral: `0,20 m` cada lado (`0,40 m` total).
  - Calçadas elevadas para pedestres (estilo `image_bfb06d.png`): `1,50 m` cada lado (`3,00 m` total, altura `+0,22 m` acima do asfalto).
  - Guarda-corpos/parapeitos estruturais: `0,50 m` de espessura em cada borda externa (`1,00 m` total).
- **Cota do Piso da Pista (`Y = 0,00 m`):** Todas as peças têm a superfície da pista exatamente em `Y = 0,00 m` para encaixe contínuo sem degraus.
- **Pilares Longos (Enterráveis):** Todos os módulos de apoio vertical têm altura excessiva proposital (**24,0 m a 32,0 m abaixo do tabuleiro**), permitindo ao agente ajustar a altura real da ponte simplesmente enterrando a base do pilar no terreno/leito do rio sem deixar pés flutuando.
- **Estilo Arquitetônico:** Engenharia viária brutalista-neoclássica brasileira dos anos 1950–1970 (mistura de viadutos/pontes de concreto armado de SP com arcos parabólicos monumentais, pedra rústica de revestimento em arcos secundários, guarda-corpos balaustrado vazados e postes metálicos clássicos de iluminação dupla).

---

## 2. CATÁLOGO DE MÓDULOS 3D (PEÇAS "LEGO")

### MÓDULO 01 — `BRG_Abutment_StartEnd` (Encontro / Cabeceira de Ligação com a Terra)
- **Função:** Conecta a pista da estrada/avenida em terra firme ao primeiro segmento da ponte (usar 1 em cada extremidade, espelhando o segundo em `180°`).
- **Dimensões:** `12,00 m (largura) × 10,00 m (comprimento) × 20,00 m (profundidade do maciço/ala de contenção)`.
- **Geometria e Detalhes:**
  - Rampas laterais inclinadas (muros de ala em concreto/pedra) que seguram o talude da margem.
  - Junta de dilatação metálica serrilhada (`0,35 m`) exatamente na face de encaixe frontal.
  - 2 pedestais ornamentais robustos nas extremidades do guarda-corpo (`0,90 m × 0,90 m × 1,55 m` acima da calçada) para marcar a entrada da ponte (inspirados nos marcos de pedra de `image_bda76c.png` e `image_bfb06d.png`).
  - Calçada chanfrada descendo ao nível do asfalto fora da ponte.

### MÓDULO 02 — `BRG_Deck_Straight_12m` (Vão Reto Curto / Repetidor)
- **Função:** Peça coringa para aumentar o comprimento da ponte em múltiplos de `12,00 m` sobre margens ou trechos contínuos.
- **Dimensões:** `12,00 m (largura) × 12,00 m (comprimento) × 1,60 m (espessura da laje/viga caixão)`.
- **Geometria e Detalhes:**
  - Pista asfáltica com leve abaulamento central (`+0,04 m` para drenagem de chuva) e faixa dupla amarela desbotada.
  - Calçadas em paralelepípedo/cimento ranhurado com meio-fio de granito e grelhas de drenagem metálicas a cada `6,00 m`.
  - Guarda-corpo lateral pré-moldado em concreto com vãos retangulares em arco abatido/balaustrada (`1,10 m` de altura acima da calçada, espessura `0,50 m`).
  - **Subestrutura:** 2 vigas longitudinais em "I" profundas sob o tabuleiro (`1,20 m` de altura) + transversinas a cada `4,00 m`.

### MÓDULO 03 — `BRG_Span_ArchMain_36m` (Vão Central de Arco Parabólico Monumental)
- **Função:** Peça protagonista da ponte sobre a calha principal do rio (referência direta de `image_bbf0da.png` e `image_bfe67f.png`).
- **Dimensões:** `12,00 m (largura) × 36,00 m (comprimento) × 22,00 m (flecha do arco abaixo do tabuleiro)`.
- **Geometria e Detalhes:**
  - **Arco Duplo Parabólico:** Dois arcos paralelos em concreto armado (`1,40 m` de largura × `1,80 m` de espessura na base, afinando para `1,10 m` no topo/fecho).
  - **Pilares Esbeltos de Transferência (Spandrel Columns):** Colunas verticais retangulares (`0,55 m × 0,55 m`) a cada `4,00 m` ligando o arco ao tabuleiro, travadas horizontalmente e com contraventamentos em "X" nas áreas mais altas (como em `image_bbf0da.png`).
  - **Passarela de Inspeção Inferior:** Pequena viga transversal e grade metálica enferrujada sob o fecho do arco central.
  - Guarda-corpo reforçado com **2 baias/recuos de observação** no centro do vão (`+0,60 m` para fora em cada lado) com pedestais para postes duplos.

### MÓDULO 04 — `BRG_Span_LowArch_18m` (Vão Secundário de Arco Abatido / Viaduto)
- **Função:** Usado entre o vão central e as cabeceiras em rios largos (referência `image_be69bb.png` e `image_bfb06d.png`).
- **Dimensões:** `12,00 m (largura) × 18,00 m (comprimento) × 7,50 m (altura do arco)`.
- **Geometria e Detalhes:**
  - Arco pleno/abatido em concreto com aduelas marcadas em relevo (simulando cantaria/pedra lavrada nos planos laterais).
  - Borda inferior do arco com friso projetado de `0,18 m`.
  - Mesmo perfil de pista, calçada e guarda-corpo do `BRG_Deck_Straight_12m` para continuidade perfeita.

### MÓDULO 05 — `BRG_Pier_Tall_Monumental` (Pilar Alto Maciço / Torre de Apoio do Arco)
- **Função:** Inserido sob as emendas do `BRG_Span_ArchMain_36m` ou entre dois `BRG_Span_LowArch_18m`.
- **Dimensões:** `13,80 m (largura, mais largo que a pista) × 4,20 m (comprimento no eixo Z) × 30,00 m (altura abaixo da pista — enterrável no leito do rio)`.
- **Geometria e Detalhes:**
  - Corpo maciço em concreto nervurado com reentrâncias verticais (nichos) nas laterais e **talha-mar (cutwater)** triangular apontado para o fluxo do rio na parte inferior.
  - **Contrafortes / Marcos Superiores:** O pilar sobe `1,65 m` acima da pista como um bloco de pedra/concreto chanfrado (`1,20 m × 1,20 m`) em cada lado da calçada, servindo de base para postes altos ou ornamentos pesados (ecos de `image_bda76c.png`).
  - **Aberturas de Manutenção:** Pequenas janelas retangulares de inspeção (`0,80 m × 1,20 m`) na face frontal do pilar próximo ao nível do arco.

### MÓDULO 06 — `BRG_Pier_ThinFrame_30m` (Pilar Esbelto em Pórtico para Vãos Retos)
- **Função:** Sustenta emendas entre peças `BRG_Deck_Straight_12m` sobre barrancos altos ou margens secas (referência direita de `image_bbf0da.png`).
- **Dimensões:** `10,80 m (largura) × 1,40 m (espessura) × 28,00 m (altura — enterrável)`.
- **Geometria e Detalhes:**
  - 2 colunas verticais robustas (`0,90 m × 0,90 m`) levemente inclinadas para dentro no topo, conectadas por vigas transversais horizontais a cada `7,00 m` formando um pórtico rígido.
  - Capitel/berço superior (`1,20 m` de altura) onde se apoiam as vigas "I" do tabuleiro.

### MÓDULO 07 — `BRG_Prop_LampPost_Double` (Poste Duplo de Iluminação — Encaixe Modular)
- **Função:** Prop instanciável (`MultiMeshInstance3D`) posicionado sobre os pedestais dos módulos a cada `12,00 m` (referência `image_bfb06d.png`).
- **Dimensões:** `0,45 m (base) × 1,60 m (largura dos braços) × 4,80 m (altura total)`.
- **Geometria:** Base fundida octagonal, fuste cônico de ferro escuro, dois braços curvos com lanternas metálicas sextavadas e vidros foscos (com opção de lâmpada intacta/amarelada ou quebrada para o clima de Tapera).

### MÓDULO 08 — `BRG_Prop_ExpansionJoint` (Junta de Dilatação e Placa de Limite)
- **Função:** Encaixe opcional sobre qualquer emenda entre dois módulos de pista para quebrar repetição visual.
- **Dimensões:** `7,60 m × 0,40 m × 0,02 m` (grade de aço serrilhado no nível do asfalto).

---

## 3. REGRAS DE MONTAGEM (RECEITAS PARA O AGENTE DE IA)
Todas as peças têm o pivô no centro da **pista (`X = 0, Y = 0`)** na face de entrada (`Z = 0`) ou centro (`Z = comprimento/2`).

- **Ponte Curta sobre Riacho (~44 m):**
  `Abutment(10m) + LowArch(18m) + Pier_Tall + LowArch(18m) + Abutment(10m)` *(encurtar/enterrar pilares conforme o vale).*
- **Ponte Média Urbana (~72 m):**
  `Abutment(10m) + Deck_12m + Pier_Thin + Span_ArchMain(36m) + Pier_Tall (nos apoios do arco) + Deck_12m + Abutment(10m)`
- **Ponte Monumental sobre Rio Largo (~116 m):**
  `Abutment(10m) + Deck_12m + Pier_Thin + LowArch(18m) + Pier_Tall + Span_ArchMain(36m) + Pier_Tall + LowArch(18m) + Pier_Thin + Deck_12m + Abutment(10m)`

---

## 4. LISTA DE TEXTURAS PBR NECESSÁRIAS (512×512 Tileáveis + Detalhe Cartoon Noir)
1. **`tex_bridge_concrete_weathered`**: Concreto armado cinza-esverdeado envelhecido, marcas de fôrmas de madeira, escorrimento vertical negro de chuva ácida, manchas de ferrugem vindas da armadura interna e hachuras sutis nas sombras.
2. **`tex_bridge_asphalt_road`**: Asfalto cinza-chumbo desgastado por caminhões, com agregado aparente, trincas seladas com piche preto, manchas de óleo no centro das faixas, marcas de pneu e pintura viária amarela/branca descascada.
3. **`tex_bridge_cobble_sidewalk`**: Calçada em paralelepípedo/cimento ranhurado cinza-claro, rejuntes escuros com limo e pequenas ervas daninhas nascendo nas bordas do guarda-corpo.
4. **`tex_bridge_granite_stone`**: Pedra lavrada/cantaria em blocos retangulares (para arcos secundários, pedestais e cabeceiras), superfície porosa, bordas lascadas e variação sutil de tom entre blocos cinza e ocre.
5. **`tex_bridge_iron_rusted`**: Ferro fundido escuro/preto oxidado (postes duplos, juntas de dilatação, grelhas de drenagem e passarelas de inspeção), com crostas de ferrugem laranja-avermelhada nos parafusos e juntas.
6. **`tex_bridge_pier_waterline`**: Variação específica para a base dos pilares submersos/próximos ao rio: concreto escuro saturado de água (roughness baixo/brilhante na linha d'água), faixa espessa de musgo verde-escuro, lodo e depósitos de sedimentos.
7. **`tex_bridge_lamp_glass`**: Vidro sujo/fosco em tom âmbar-pálido para as lanternas dos postes duplos (com mapa de emissão suave opcional para cenas noturnas em Tapera/Osasco).
