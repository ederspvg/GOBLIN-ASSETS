# Tarefa: Gerador de Portas Modulares Low-Poly (Godot 4.8 — Estilo Cartoon Noir)

Atue como artista técnico 3D e programador de ferramentas para Blender / Godot 4.8. Com base nas 5 imagens de referência enviadas (`1.jpg` a `5.jpg`), crie uma coleção de **portas modulares** que **não** sejam um retângulo chapado único, mas sim um conjunto leve de **5 a 6 elementos (sub-malhas)** que dão profundidade real às almofadas, batentes e vidros.

## 1. Arquitetura Modular (Limite: 5 a 6 Elementos por Porta)
Mantenha cada porta leve e bem organizada na hierarquia (`MeshInstance3D` separados ou `Material Slots` nomeados) para permitir troca independente de texturas e cores na Godot 4.8:

1. **`Batente_Guarnicao` (Frame):** Moldura externa e marco fixo na parede (com leve chanfro para pegar luz no *Toon Shading*).
2. **`Folha_Base` (Door Leaf):** Estrutura principal da folha (montantes e travessas) já com o vão recortado quando o modelo tiver vidro.
3. **`Almofadas_Molduras` (Panels/Bevels):** Painéis inferiores ou centrais em baixo/alto-relevo (ex.: 2 painéis verticais, 4 ou 6 almofadas clássicas como em `BA001`–`BA004` ou arco superior como `BA005`/`BA006`).
4. **`Vidro` (Glass Pane):** Plano ou volume fino dentro do vão superior/central/oval (`FC12`, `FC32`, `FC80`, `BAG001`–`BAG004`). Deve aceitar material translúcido ou fosco separado.
5. **`Ferragens` (Hardware):** Maçaneta, espelho/fechadura e dobradiças simplificadas (latão envelhecido, bronze escuro ou ferro fosco).
6. **`Grade_ou_Divisor` (Muntins/Grille — Opcional):** Divisórias de madeira dos vidros (grade 2×2 como em `3.jpg`, 3×3 como em `2.jpg`, leque/raio como `FC23`) **ou** grade ornamental de ferro forjado (`1.jpg`).

## 2. Catálogo de Variantes a Gerar (Baseado nas Referências)
Gere os modelos mantendo dimensões padrão (ex.: folha de **0,80m ou 0,90m × 2,10m**, espessura de **0,04m–0,05m**):

* **Modelo A — Clássica Almofadada (Ref. `4.jpg`: `BA001` a `BA007`):** Sem vidro (ou com vidro opcional), foco em almofadas em relevo (2, 4 ou 6 quadros, retos ou arqueados).
* **Modelo B — Meia-Vidraça Colonial com Grade de Madeira (Ref. `2.jpg` e `3.jpg`):** 2 almofadas verticais embaixo + janela superior dividida por `muntins` em **2×2** ou **3×3**.
* **Modelo C — Clássica com Grade de Ferro Forjado (Ref. `1.jpg`):** 2 almofadas inferiores + vidro superior em 6 gomos com arabesco de ferro (`Grade_ou_Divisor`).
* **Modelo D — Contemporânea / Luz Vertical (Ref. `5.jpg`: `FC12`, `FC32`, `FC62`, `2000`):** Folha lisa ou com 2 almofadas baixas + grande painel de vidro retangular único ou fresta lateral (`sidelight`: `FC12SL`/`FC32SL`).
* **Modelo E — Destaque / Bandeira em Arco ou Oval (Ref. `5.jpg`: `FC23`, `FC80`):** 4 almofadas + arco radial no topo (`FC23`) ou recorte oval central (`FC80`).

## 3. Sistema de Materiais e Troca de "Pintura" (Godot 4.8)
Configure as UVs (escala métrica consistente, sem esticar madeira nos montantes) para que **apenas os slots de madeira** (`Batente_Guarnicao`, `Folha_Base`, `Almofadas_Molduras` e divisórias de madeira) recebam troca de material via **3 presets** na Godot:

1. **Madeira Natural Envernizada:** Textura de madeira quente/castanha (veios verticais nas laterais, horizontais nas travessas).
2. **Pintura Nova / Sólida:** Cor fosca dessaturada (ex.: verde-petróleo colonial, cinza-grafite ou off-white *cartoon noir*) mantendo o `Normal Map` dos veios por baixo.
3. **Pintura Desbotada / Descascada:** Shader ou textura de desgaste expondo partes da madeira crua nas bordas, cantos e base da porta (`Roughness` entre `0.80` e `0.95`).

## 4. Regras de Exportação e Desempenho
* Exporte em `.glb` / `.gltf` com o **ponto de pivô (Origin)** da `Folha_Base` e seus filhos (`Almofadas`, `Vidro`, `Ferragens`, `Grade`) posicionado **no eixo das dobradiças**, facilitando a animação de abrir/fechar na Godot.
* Mantenha `Batente_Guarnicao` separado da rotação da folha.
* Evite malhas excessivamente subdivididas: use chanfros de 1 segmento nas quinas para manter a silhueta rica sem pesar na cena.
* Nomeie os arquivos como `porta_[modelo]_[variante].glb` (ex.: `porta_colonial_2x2_vidro.glb`, `porta_classica_4almofadas.glb`).
