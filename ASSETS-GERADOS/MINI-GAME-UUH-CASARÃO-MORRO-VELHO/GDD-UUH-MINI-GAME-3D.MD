# PROJETO TÉCNICO & GDD REDUZIDO — *UUH: O Casarão do Morro Velho* (Edição Web / AI Studio)

> **INSTRUÇÃO MESTRE PARA O AGENTE (GOOGLE AI STUDIO):**
> 1. Este arquivo é a **Fonte Única da Verdade (Single Source of Truth)** do projeto *Urbex Underground Hunters: O Casarão do Morro Velho*.
> 2. **REGRA ANTI-AMNÉSIA (OBRIGATÓRIA):** Na **primeira execução**, crie o arquivo `STATUS.md` e `PATCH-LOG.md` na raiz do projeto usando os templates da Seção 8.
> 3. **EXECUÇÃO ATÔMICA:** Nunca tente implementar um Sprint inteiro de uma vez. Execute **apenas 1 a 3 Micro-Tarefas Atômicas (`MT-XX.YY`) por turno**, valide se o projeto compila e renderiza sem erros no console (`npm run build` / Preview) e **atualize `STATUS.md` ao final de cada turno**.
> 4. **RETOMADA DE SESSÃO:** Se a sessão cair por internet ou limite de tokens, ao retornar leia **primeiro** `STATUS.md` e retome exatamente da primeira micro-tarefa com status `[ ]` ou `[EM ANDAMENTO]`.
> 5. **ESCOPO TRAVADO:** Não implemente outras zonas do jogo completo (Estação Ferroviária, Catacumbas, Usina Atlântica), não implemente os outros 6 personagens e não implemente o sistema de Trio com IA. Foque 100% em tornar **esta amostra completa, polida e jogável do início ao fim**.

---

## 1. VISÃO GERAL & GDD REDUZIDO

### 1.1. Conceito da Amostra Jogável
* **Título:** *Urbex Underground Hunters — O Casarão do Morro Velho* (`UUH-MV`)
* **Gênero:** Exploração Urbana (Urbex) 3D em 3ª Pessoa (*Over-the-Shoulder*) + Modo Câmera em 1ª Pessoa, Sobrevivência Sistêmica, Mistério Investigativo e Horror Psicológico.
* **Escopo Geográfico (2 Áreas Conectadas):**
  1. **Zona Segura — Bairro do Morro Velho (Mini-Hub):** Recorte urbano noturno inspirado em Osasco-SP (edifícios decorativos de fundo + **Locais Jogáveis**: *Loja de Suprimentos & Equipamentos*, *Pousada/Hospedagem Econômica*, *Banca/Terminal de Bairro* e *Rua de Acesso ao Morro*).
  2. **Zona de Exploração — Casarão do Morro Velho (`Z02`):** Quintal/mata cercada por neblina densa + Casarão gótico decadente de 2 pavimentos + cômodo selado/porão.
* **Personagens Selecionáveis (3):**
  1. **Clara Lopez** (*Dark Cities Brasil* — Investigação/Ocultismo/Áudio)
  2. **Dimitri Guerra** (*Caçador/Bushcraft* — Rastreamento/Força/Risco Lunar)
  3. **Mamba_Black** (*Grafiteiro/Urbex Punk* — Parkour/Pé-de-cabra/Lanterna UV)

### 1.2. Core Loop Completo (Início, Meio e Fim)
1. **Abertura:** Reprodução do vídeo introdutório (`intro.mp4`) -> Menu Principal -> Seleção de Personagem (Clara, Dimitri ou Mamba_Black).
2. **Preparação no Bairro (Dia/Entardecer/Noite):**
   * Interagir com NPCs do bairro (conversar, **espiar**, **subornar** ou **intimidar** para obter dicas e códigos).
   * Comprar suprimentos na Loja (pilha, lanterna, água, comida, remédio, garrafa d'água/extintor, máscara comum, café/anti-stress).
   * Dormir na Pousada (recupera fisiologia, avança tempo Dia -> Noite e altera a **Fase da Lua**).
3. **Incursão no Casarão do Morro Velho:**
   * Entrar pelo portão principal ou rota alternativa (ex.: muro/janela com parkour ou tábuas com pé-de-cabra).
   * Sobreviver aos perigos físicos (**piso podre** que cede e causa sangramento/mancar; **curto-circuito elétrico** que inicia incêndio apagável gerando fumaça/tosse; **escuridão** exigindo gestão de bateria).
   * Lidar socialmente com o **Morador de Rua** escondido no local (abordagem hostil vs. pacífica).
   * Entrar em **Modo Câmera (1ª Pessoa)** e capturar fotos reais da cena (`canvas` WebGL) dos troféus e documentos (`TR-02`, `TR-08` e pistas exclusivas do personagem).
4. **Retorno & Fórum UUH (Smartphone):**
   * Abrir o Smartphone (`TAB` ou `P`), acessar o **Fórum UUH**, ler postagens/dicas dos outros 2 exploradores, publicar as fotos capturadas como **Troféus** e receber **Estrelas (`★`)** + **Dinheiro (`R$`)**.
5. **Fechamento da Campanha (Condição de Conclusão):**
   * Ao **sobreviver a uma noite no Casarão** (ou até o amanhecer/saída segura após registrar o **Troféu Clássico das 3 Fotos**: *Quadro da Mulher de Vestido Branco*, *Ossada* e *Faca dos Anos 70* + opcionalmente desvendar a pista exclusiva do personagem), o jogador pode encerrar a expedição no Fórum/Pousada e desbloquear a **Tela de Encerramento do Caso** (com epílogo dinâmico baseado no personagem, relação com o morador de rua e `★` acumuladas).

---

## 2. DIREÇÃO DE ARTE & DESEMPENHO WEBGL (PC NÃO-GAMER)

* **Identidade Visual ("3D Semi-Realista Graphic Novel / Cartoon Noir + Neon + Gótico Tropical"):**
  * **Bairro Seguro:** Asfalto escuro e molhado, sombras profundas em preto quase absoluto, contrastando com pontos de luz **neon vibrante** (ciano, magenta, âmbar) em letreiros da Loja, Pousada e postes.
  * **Casarão do Morro Velho:** Neblina volumétrica densa (`THREE.FogExp2`) escondendo os limites do mapa (reduz *draw calls*), paleta tropical sombria (verdes musgo escuros, madeira podre, alvenaria descascada), iluminado quase exclusivamente pela **lanterna do jogador** e **clarões de curto-circuito/fogo**.
  * **Acabamento Noir (Leve para GPU Integrada):**
    * Iluminação contrastada com `AmbientLight` muito baixa (`0.12–0.20`), luz de recorte (*rim light*) fria nos personagens e `SpotLight` para a lanterna.
    * Overlay CSS/Shader sutil de vinheta noir + granulação leve (com opção de desligar no Menu de Opções).
* **Metas de Performance:**
  * Alvo mínimo: **`>= 45 FPS`** em vídeo integrado (ex.: Intel Iris Xe / UHD).
  * Apenas **1 a 2 luzes com `castShadow = true`** simultâneas no máximo (prioridade para a lanterna ou poste principal); demais luzes usam iluminação sem sombra ou emissivo.
  * Opção no menu de **Escala de Resolução (`100%`, `85%`, `70%`)** ajustando `renderer.setPixelRatio()`.

---

## 3. ARQUITETURA TÉCNICA (`React + TypeScript + Vite + Three.js`)

> **Decisão Arquitetural:** Utilizar **Three.js puro encapsulado em módulos TypeScript (`src/engine/`)** montado em um `<canvas>` gerenciado por React, enquanto **toda a interface 2D (Intro, Menu, HUD, Smartphone/Fórum, Loja, Pousada, Diálogo Social, Câmera Viewfinder)** roda em **React + Tailwind CSS (`src/ui/`)**, sincronizados por um store reativo (**Zustand** em `src/systems/`). Isso garante 60 FPS sem re-renders do React durante o loop 3D e captura precisa do framebuffer para as fotos.

### 3.1. Estrutura Oficial de Pastas
```text
raiz/
├── STATUS.md                          # Checkpoint atômico (1º arquivo lido em toda sessão)
├── PATCH-LOG.md                       # Log de bugs corrigidos e regras preventivas
├── package.json
├── vite.config.ts
├── index.html
├── public/
│   └── assets/
│       ├── video/
│       │   └── intro.mp4              # Vídeo introdutório enviado pelo usuário
│       ├── audio/
│       │   ├── music/                 # bgm_menu.ogg/.mp3, bgm_bairro.ogg, bgm_casarao.ogg, bgm_tensao.ogg
│       │   └── sfx/                   # step_wood, step_stone, wood_crack, fire_loop, spark, camera_shutter, cough, heartbeat, ui_click, phone_notify
│       ├── scenes/
│       │   ├── neighborhood_map.json  # Mapa do bairro extraído pelo usuário (layout + POIs)
│       │   ├── buildings/             # Projetos JSON do GOBLIN-SCENE-STUDIO (.json) e/ou .glb exportados
│       │   └── casarao_morro_velho.json / .glb
│       └── characters/
│           ├── clara.glb              # Exportados do GOBLIN-MODEL-STUDIO
│           ├── dimitri.glb
│           ├── mamba.glb
│           ├── morador_rua.glb
│           └── npc_bairro.glb
└── src/
    ├── main.tsx
    ├── App.tsx
    ├── types/
    │   ├── game.types.ts              # Tipos de estado, personagens, itens, troféus, saves
    │   ├── scene-studio.types.ts      # Tipos do parser JSON do GOBLIN-SCENE-STUDIO
    │   └── animation.types.ts         # Estados da máquina de animação contextual
    ├── data/
    │   ├── characters.data.ts         # Clara, Dimitri, Mamba_Black (stats, kit, monetização)
    │   ├── items.data.ts              # Catálogo da loja & itens de sobrevivência/troféu
    │   ├── trophies.data.ts           # Troféus TR-02, TR-08 e exclusivos por personagem
    │   ├── forum-posts.data.ts        # Posts iniciais do Fórum UUH & respostas dinâmicas
    │   └── dialogues.data.ts          # Árvores de diálogo do Bairro & Morador de Rua
    ├── systems/
    │   ├── useGameStore.ts            # Estado global (Zustand) + persistência localStorage
    │   ├── EventBus.ts                # Comunicação desacoplada Engine <-> UI
    │   ├── PhysiologySystem.ts        # HP, Estamina, Fome, Sede, Sangramento, Tosse, Humor
    │   ├── TimeLunarSystem.ts         # Dia/Entardecer/Noite/Madrugada + Fases da Lua (Lua Cheia)
    │   ├── ForumEconomySystem.ts      # Postagem de fotos, cálculo R$ / ★ / Rank, Loja, Pousada
    │   ├── PhotoValidationSystem.ts   # Raycast/Frustum check do alvo fotografado + captura PNG
    │   └── AudioDirector.ts           # Gerenciador de trilha adaptativa + SFX + fallback WebAudio
    ├── engine/
    │   ├── GameEngine.ts              # Loop principal, WebGLRenderer (preserveDrawingBuffer), Fog, Resize
    │   ├── SceneReconstructor.ts      # Reconstrutor de JSON (GOBLIN-SCENE-STUDIO) + GLTFLoader + Colliders
    │   ├── NeighborhoodBuilder.ts     # Monta Bairro (decorativos vs. jogáveis) e conecta ao Casarão
    │   ├── CasaraoInteractables.ts    # Piso podre, curto-circuito/incêndio, portas, alvos de foto, pistas UV
    │   ├── CharacterAnimController.ts # Máquina de animação avançada (crossfade + contexto ambiental)
    │   ├── PlayerController.ts        # Movimento 3D, colisão, gravidade, câmera OTS 360° + 1ª pessoa
    │   └── NPCController.ts           # NPCs do bairro (patrulha/parado/espiável) + IA do Morador de Rua
    └── ui/
        ├── IntroVideoScreen.tsx       # Player de intro.mp4 + Pular + fallback
        ├── MainMenu.tsx               # Novo Jogo / Continuar / Opções
        ├── CharacterSelectModal.tsx   # Seleção dos 3 personagens + preview/ficha
        ├── OptionsModal.tsx           # Volume, sensibilidade, resolução (100%/85%/70%), flashes
        ├── PlayerHUD.tsx              # Minimalista: HP, Estamina, Fome/Sede, Humor, Bateria, Relógio/Lua, Prompt [E]
        ├── CameraViewfinder.tsx       # Overlay 1ª Pessoa da câmera fotográfica/microfone/UV
        ├── SmartphoneForumUI.tsx      # Fórum UUH (Posts, Upload de Troféus, Dicas, Loja/Saldo, Status)
        ├── ShopModal.tsx              # Interface da Loja do Bairro
        ├── InnModal.tsx               # Interface da Pousada (Dormir / Avançar Tempo & Lua)
        ├── DialogueSocialUI.tsx       # Conversar, Espiar, Subornar, Intimidar, Doar Item
        ├── InventoryModal.tsx         # Mochila (usar comida, água, remédio, máscara, anti-stress)
        └── CaseSummaryScreen.tsx      # Tela final de campanha / epílogo por personagem
```

---

## 4. CONTRATOS DE INTEGRAÇÃO DE ASSETS DO USUÁRIO

### 4.1. Contrato `GOBLIN-SCENE-STUDIO` (Mapa do Bairro & Prédios)
O usuário exportará arquivos de cenário do seu gerador **`GOBLIN-SCENE-STUDIO`** (em formato `.json` arquitetônico e/ou `.glb` já compilado) junto com o mapa de distribuição do bairro (`neighborhood_map.json`).

* **Regra de Reconstrução (`SceneReconstructor.ts`):**
  1. **Suporte Híbrido:** O carregador deve aceitar tanto **modelos `.glb`** quanto **projetos arquitetônicos `.json`**.
  2. **Inspeção Obrigatória de Schema:** Como a estrutura exata do JSON exportado pelo usuário será fornecida quando ele inserir o arquivo em `public/assets/scenes/`, o `SceneReconstructor.ts` deve implementar um **adaptador modular** com um parser de primitivas arquitetônicas (`walls`, `floors`, `roofs`, `doors`, `windows`, `props`, `lights`, `materials`, `boxes`/`meshes` com posição, rotação, escala e cor/material) **E** deve ter um modo de **Fallback Procedural** caso os arquivos em `public/assets/scenes/` ainda não estejam presentes durante o desenvolvimento inicial.
  3. **Classificação de Prédios no Mapa (`playable` vs `backdrop`):**
     * `backdrop`: Casas e prédios apenas visuais (recebem apenas colisão simples externa `Box3` para impedir o jogador de atravessar paredes).
     * `playable`: Locais com interior ou interação acoplada:
       * `loja_bairro` (Ponto de interação na entrada/balcão -> abre `ShopModal`)
       * `pousada_bairro` (Ponto de entrada/recepção -> abre `InnModal`)
       * `casarao_morro_velho` (Interior completo explorável com piso térreo, andar superior/sótão, escadas/rampas, portas interativas, piso podre, curto-circuito e gatilhos de troféu).
  4. **Ferramenta de Debug de Mapa:** Tecla `F9` (modo dev) exibe caixas de colisão e marcadores de POI (`Shop`, `Inn`, `CasaraoEntry`, `Spawn`) para o usuário alinhar coordenadas rapidamente após importar seu JSON.

### 4.2. Contrato `GOBLIN-MODEL-STUDIO` (Personagens & Máquina de Animação Avançada)
Os 3 personagens jogáveis + NPCs serão importados em `.glb` gerados no **`GOBLIN-MODEL-STUDIO`**.

* **Máquina de Animação Contextual (`CharacterAnimController.ts`):**
  * Deve encapsular `THREE.AnimationMixer` com **transições suaves por `crossFadeTo(nextAction, fadeDuration, true)`** (`0.15s` a `0.35s`), mantendo estado atual, estado anterior e *weights* contínuos.
  * **Mapeamento Flexível de Clipes:** Ao carregar um `.glb`, o controller lê `gltf.animations` e faz o *matching* automático por palavras-chave case-insensitive (ex.: `idle`, `walk`, `run`, `flee`/`sprint`, `sneak`/`crouch`, `parkour`/`vault`/`climb`/`jump`, `interact`/`use`, `talk`/`npc`, `aim`/`camera`, `limp`/`injured`, `cough`, `beast`/`howl`), com fallback seguro caso algum clipe falte no `.glb` (usando velocidade ajustada ou pose procedural suave no esqueleto/grupo, sem nunca dar crash).
  * **Transições Automáticas Baseadas no Contexto ao Redor:**
    * **Proximidade de Perigo / Fuga (`Flee`):** Quando perseguido (Morador de Rua hostil ou surto/ameaça) + correndo -> transita de `Run` para `Flee` (postura inclinada, velocidade +15%, FOV da câmera abre levemente).
    * **Obstáculos Baixos / Muros / Janelas (`Parkour`):** Ao pressionar `Espaço` próximo a um obstáculo marcado como `parkour_vault` ou `climb_ledge` (especialmente Mamba_Black em muros/andaimes ou pulo sobre vão do piso podre) -> dispara `Parkour` com deslocamento suave em curva (*root-motion assistido*) até o outro lado.
    * **Aproximação Silenciosa (`Sneak`):** Ao pressionar `C`/`Ctrl` ou ao se aproximar com lanterna desligada da área do Morador de Rua / NPC em conversa -> transita suavemente para `Sneak` (reduz raio de detecção sonora em 65%).
    * **Interação com Objetos (`InteractObject`):** Ao apertar `E` em portas, gavetas, extintor/água para apagar fogo, ou moldura do quadro -> orienta o personagem para o objeto e executa `InteractObject` antes de retornar ao `Idle`.
    * **Interação com NPCs (`InteractNPC`):** Durante diálogos sociais (ou gestos no bairro) -> transição suave para postura conversacional (`InteractNPC`).
    * **Estados Fisiológicos Sobrepostos:** Se `bleeding == true`, troca o ciclo base de caminhada para `InjuredLimp`; se exposto à fumaça sem máscara, dispara `Cough` (interrompendo brevemente e emitindo pulso de ruído); no **Modo Lua Cheia (Dimitri)**, ativa postura `FullMoonBeast` (mais agressiva/veloz).

### 4.3. Contrato de Vídeo Introdutório & Áudio do Usuário
* **Vídeo Introdutório:**
  * Arquivo esperado: `public/assets/video/intro.mp4` (com suporte opcional a `.webm`).
  * Comportamento: Ao abrir o jogo (após primeiro clique se o navegador bloquear autoplay com som, exibindo um botão elegante *"Iniciar Experiência"* se necessário), reproduz `intro.mp4` em tela cheia com botão discreto *"Pular [ESC / Espaço]"* após `1.5s`. Se o arquivo não existir (ex.: erro 404 durante testes iniciais), pula suavemente para o `MainMenu` com aviso discreto em log.
* **Trilha Sonora & SFX (`AudioDirector.ts`):**
  * **Camadas de Música (Crossfade Suave de `1.5s`):**
    1. `menu` (`bgm_menu.ogg` / `.mp3`): Tema misterioso do Menu e Seleção.
    2. `bairro` (`bgm_bairro.ogg` / `.mp3`): Clima urbano noturno/cyberpunk leve.
    3. `casarao` (`bgm_casarao.ogg` / `.mp3`): Drone atmosférico sombrio + ruídos ambientais.
    4. `tensao` (`bgm_tensao.ogg` / `.mp3`): Entra em crossfade quando há incêndio ativo, Morador de Rua hostil perto, Pânico alto ou Lua Cheia do Dimitri.
  * **Efeitos Sonoros (SFX):** Passos (`madeira`, `pedra/asfalto`, `vidro/escombro`), `wood_crack` (aviso de piso podre), `short_circuit` & `fire_loop`, `camera_shutter` + flash, `cough`, `heartbeat` (HP baixo ou Pânico), `phone_notify` / `ui_click`.
  * **Fallback WebAudio:** Enquanto o usuário não subir os arquivos reais, `AudioDirector` sintetiza tons/clicks sutis opcionais via `AudioContext` sem lançar exceções de rede.

---

## 5. ESPECIFICAÇÃO DETALHADA DAS MECÂNICAS

### 5.1. Os 3 Personagens Jogáveis (Fichas Técnicas Reduzidas)
| ID | Nome | Dinheiro Inicial | Habilidade / Equipamento Exclusivo | Monetização no Fórum UUH | Regra Especial |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `clara_lopez` | **Clara Lopez** | `R$ 250` | **Flash Tático + Microfone Direcional** (detecta e grava anomalias sonoras / sussurros no Casarão) | Canal *Dark Cities Brasil*: `+35%` de ganho em fotos sobrenaturais/coloniais (`TR-02`) e áudios EVP. | Pode fotografar/gravar manifestação da *"Mulher de Vestido Branco"* com bônus de evidência. |
| `dimitri_guerra` | **Dimitri Guerra** | `R$ 200` | **Rastreamento de Pegadas + Força Bruta** (empurra armário bloqueando passagem sem precisar de pé-de-cabra) | Relatórios de campo & amostras da mata/quintal. | **Lua Cheia:** Ao dormir na Pousada e cair na noite de Lua Cheia, entra em **Estado Bestial** (sentidos aguçados, enxerga no escuro, velocidade alta, **mas** não opera câmera fotográfica com precisão e ataca/assusta NPCs automaticamente ao chegar perto — **regra de amnésia: troféus obtidos durante o surto NÃO contam ao amanhecer**, exigindo retorno sóbrio!). |
| `mamba_black` | **Mamba_Black** | `R$ 180` | **Pé-de-Cabra + Lanterna UV (`F` alterna Normal/UV) + Parkour Ágil** | Mapas clandestinos & saque de cômodos lacrados. | Consegue abrir tábuas pregadas/portas travadas, usar rotas de parkour no muro/andaime lateral e enxergar **tags UV escondidas de Laura** nas paredes do Casarão. |

### 5.2. Controles & Câmera Híbrida
* `W A S D`: Mover relativo à câmera | `Shift`: Correr / Fugir | `C` ou `Ctrl`: Agachar / Furtivo (`Sneak`)
* `Espaço`: Pular / Executar **Parkour** próximo a obstáculos marcados
* `Mouse` (Pointer Lock resiliente ao clicar na tela + fallback arraste): Girar câmera **360°** (*Over-the-Shoulder* sobre o ombro direito)
* `F`: Ligar/desligar Lanterna (Mamba alterna Normal -> UV -> Desligada)
* `Botão Direito (segurar)`: **Modo Câmera / Inspeção (1ª Pessoa)** — oculta a malha do jogador, ativa `CameraViewfinder` com zoom e mira reticular
* `Botão Esquerdo` (em Modo Câmera): **Tirar Foto** (dispara flash, captura imagem PNG real do canvas WebGL e valida alvos no enquadramento!)
* `E`: Interagir / Espiar conversa / Apagar fogo (com água/extintor equipado) / Abrir porta
* `M`: Equipar/remover **Máscara Comum** (filtra fumaça/mofo e oculta rosto contra vigia noturno)
* `TAB` ou `P`: Abrir/fechar **Smartphone (Fórum UUH)**
* `I`: Abrir/fechar **Inventário / Mochila**
* `ESC`: Pausa / Opções (libera cursor do mouse)

### 5.3. Fisiologia, Humor & Perigos
* **Medidores:** `HP` (`0–100`), `Estamina` (`0–100`), `Fome` (`0–100`), `Sede` (`0–100`), `Bateria da Lanterna` (`0–100`).
* **Condições:**
  * `Sangramento / Mancar`: Ativado ao cair através de um piso podre quebrado; reduz velocidade e drena HP lentamente até usar **Remédio/Curativo**.
  * `Fumaça / Tosse`: Ficar perto do incêndio elétrico sem **Máscara** dispara tosse periódica a cada `4–6s` (alerta o Morador de Rua e drena estamina).
* **Humor (3 Estados):** `Estável` -> `Tenso` -> `Pânico`. Cai no escuro sem lanterna, ao ouvir ruídos/sustos ou perder muito HP. Em `Pânico`, o visor da câmera fotográfica treme (dificultando enquadrar troféus) e ouve-se batimento cardíaco. Recupera usando **Café / Bolinha Anti-Stress** (item na mão ou inventário), descansando ou em zona iluminada no Bairro.

### 5.4. Bairro Seguro (RPG Social, Loja, Pousada & Ronda Noturna)
* **Loja de Esquina (NPC Atendente):** Vende Pilha (`R$ 20`), Água (`R$ 15`), Lanche (`R$ 25`), Curativo/Remédio (`R$ 45`), Extintor Portátil (`R$ 80`), Máscara Respiratória Comum (`R$ 60`), Café/Anti-Stress (`R$ 20`).
* **Pousada Econômica:** Alugar diária (`R$ 50`) para dormir — restaura `HP/Fome/Sede`, reseta `Humor` para `Estável` e avança o ciclo (`Dia` -> `Entardecer` -> `Noite` -> `Madrugada`) + avança o calendário lunar (`Nova` -> `Crescente` -> `Cheia` -> `Minguante`).
* **RPG Social (NPCs do Bairro):** Diálogos com opções: **Conversar**, **Espiar** (ficar agachado perto de 2 NPCs conversando sem chamar atenção revela a dica de onde fica a fresta/chave do Casarão), **Subornar (`R$`)** ou **Intimidar** (bônus para Dimitri/Mamba).
* **Ronda Noturna (Proibição Simplificada Nível 0–1):** Se o jogador causar incêndio grande sem apagar ou andar sem máscara quando a ronda passar no portão externo à noite, recebe **Advertência** e depois **Multa de `R$ 150`** (usar **Máscara** evita identificação!).

### 5.5. O Casarão do Morro Velho (Eventos & Troféus)
* **Planta Lógica do Casarão:**
  1. **Quintal & Entrada (Externo):** Portão principal (trancado à noite ou com passagem lateral), muro baixo escalável via **Parkour** (Mamba), marcas de pegadas no barro (Dimitri) e **Poste/Caixa de Luz**.
  2. **Hall & Sala de Estar (Térreo):** Escada para o 2º andar, tábuas no chão (**1º Piso Podre** com aviso de estalo antes de ceder), **Quadro "A Mulher de Vestido Branco"** coberto parcialmente por pano/tábuas.
  3. **Cozinha / Corredor dos Fundos (Térreo):** Fiação exposta que entra em **Curto-Circuito** após um evento/tempo, iniciando um **Incêndio** que bloqueia o corredor e gera fumaça até ser apagado com **Água** ou **Extintor**.
  4. **Cômodo do Morador de Rua (2º Andar - Ala Leste):**
     * Se o jogador entrar com **lanterna ligada** ou **correndo/barulho**, o Morador de Rua fica **Hostil** e avança/expulsa o jogador.
     * Se entrar **agachado (`Sneak`) + lanterna apagada** e interagir com `[E]`, pode **doar Água/Comida/Remédio**: ele vira **Pacífico/Aliado**, conta sobre a faca e destranca o acesso ao cômodo selado (e permite fotografar seu pequeno altar intacto sem agressão!).
  5. **Cômodo Selado / Sótão (2º Andar - Ala Oeste):** Acessível pela chave/ajuda do Morador de Rua, pela força de **Dimitri**, ou pelo pé-de-cabra de **Mamba_Black**. Contém a **Ossada Antiga**, a **Faca dos Anos 70** e a **Lista de Compras Suspeita**.

* **Lista Fechada de Troféus & Evidências (Mapeados do GDD):**
| ID | Troféu / Evidência | Como Obter | ★ | Quem Coleta | Valor Base |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `TR02-01` | Foto *"A Mulher de Vestido Branco"* | Fotografar o quadro no Hall | 3★ | Todos (`+35%` Clara) | `R$ 180` |
| `TR02-02` | Pergaminho Colonial da Moldura | Interagir atrás da moldura após fotografar | 3★ | Todos | `R$ 200` |
| `TR08-01` | Lista de Compras Suspeita | Coletar documento na mesa do cômodo selado | 3★ | Todos | `R$ 150` |
| `TR08-02` | Foto da Faca dos Anos 70 | Fotografar a faca no cômodo selado | 3★ | Todos | `R$ 220` |
| `TR08-03` | Foto da Ossada | Fotografar os restos mortais no cômodo selado | 3★ | Todos | `R$ 250` |
| `TR08-06` | Foto do Altar Intacto | Fotografar altar após tornar o Morador Pacífico | 2★ | Todos | `R$ 140` |
| `EXC-CLARA` | Gravação EVP *"Voz Colonial"* | Usar modo inspeção/microfone na sala à meia-noite | 4★ | **Clara** | `R$ 300` |
| `EXC-DIMITRI` | Molde/Foto Pegada da Besta no Quintal | Rastrear e fotografar pegada oculta na mata lateral | 4★ | **Dimitri** (sóbrio) | `R$ 280` |
| `EXC-MAMBA` | Foto da Tag UV de Laura | Iluminar parede oculta com Lanterna UV e fotografar | 4★ | **Mamba_Black** | `R$ 290` |

---

## 6. PLANO DE EXECUÇÃO POR SPRINTS E MICRO-TAREFAS ATÔMICAS

> **Regra para o AI Studio:** Trabalhe estritamente na ordem abaixo. Só marque `[x]` em uma `MT` após validar que o código compila sem erros TypeScript (`tsc --noEmit` / `vite build`) e funciona no Preview.

### SPRINT 01 — Fundação, Anti-Amnésia, Vídeo Intro & Engine Base
* **MT-01.01:** Criar `STATUS.md` e `PATCH-LOG.md` a partir dos templates da Seção 8; configurar estrutura de pastas `src/{types,data,systems,engine,ui}` e `public/assets/{video,audio,scenes,characters}`.
  * *Aceite:* Arquivos criados e listados sem erro de importação.
* **MT-01.02:** Instalar/configurar dependências necessárias (`three`, `@types/three`, `zustand`, `lucide-react`) e criar `src/types/game.types.ts` + `src/systems/EventBus.ts` + `src/systems/useGameStore.ts` (com persistência em `localStorage`).
  * *Aceite:* Store inicializa com personagem, saldo, inventário, ciclo lunar e salva/carrega no `localStorage`.
* **MT-01.03:** Implementar `src/engine/GameEngine.ts` (WebGLRenderer com `preserveDrawingBuffer: true` para fotos, `FogExp2` ajustável, iluminação base Noir, resize responsivo e loop `requestAnimationFrame` com `delta` limitado a `0.05s`).
  * *Aceite:* Canvas 3D renderiza cena de teste limpa com FPS estável e zero erros no console.
* **MT-01.04:** Implementar `src/systems/AudioDirector.ts` (suporte a `public/assets/audio/music/*` e `sfx/*` + crossfade por estado `menu/bairro/casarao/tensao` + fallback WebAudio silencioso/sintético se arquivos não existirem).
  * *Aceite:* Troca de estado musical funciona sem erro 404 fatal.
* **MT-01.05:** Implementar `src/ui/IntroVideoScreen.tsx`, `MainMenu.tsx`, `OptionsModal.tsx` (volumes, sensibilidade mouse, escala de resolução `100%/85%/70%`, reduzir flashes) e `CharacterSelectModal.tsx` (Clara, Dimitri, Mamba_Black com fichas).
  * *Aceite:* Fluxo completo `Intro (com Pular e fallback) -> Menu -> Seleção -> Entrada no Mundo` navegável.

### SPRINT 02 — Carregador de Cenário (`GOBLIN-SCENE-STUDIO`) & Bairro Seguro Base
* **MT-02.01:** Criar `src/types/scene-studio.types.ts` e `src/engine/SceneReconstructor.ts` capaz de carregar `.glb` e reconstruir projetos arquitetônicos `.json` (paredes, pisos, luzes, caixas, portas e materiais), gerando `Box3` colliders automáticos + Debug Overlay na tecla `F9`.
  * *Aceite:* Engine carrega um JSON de exemplo (ou fallback embutido) e gera geometria 3D + colisões sólidas.
* **MT-02.02:** Criar `src/engine/NeighborhoodBuilder.ts` para ler `public/assets/scenes/neighborhood_map.json` (com layout fallback caso o arquivo do usuário ainda não esteja na pasta), instanciar prédios `backdrop` e `playable` (Loja, Pousada, Portão do Casarão) com estética Osasco Neon Noir (postes frios/neon e asfalto escuro).
  * *Aceite:* Bairro 3D navegável visualmente com diferenciação clara entre prédios de cenário e locais jogáveis.
* **MT-02.03:** Implementar triggers interativos no Bairro (`Loja`, `Pousada`, `Portão do Casarão`) exibindo prompt `[E]` no `PlayerHUD`.
  * *Aceite:* Aproximar das entradas exibe o prompt contextual e dispara eventos no `EventBus`.

### SPRINT 03 — Personagens (`GOBLIN-MODEL-STUDIO`), Animação Avançada & Câmera Híbrida
* **MT-03.01:** Criar `src/types/animation.types.ts` e `src/engine/CharacterAnimController.ts` com `THREE.AnimationMixer`, mapeamento flexível de clipes dos `.glb` e `crossFadeTo` suave entre `Idle`, `Walk`, `Run`, `Flee`, `Sneak`, `Parkour`, `InteractObject`, `InteractNPC`, `AimCamera`, `InjuredLimp`, `Cough` e `FullMoonBeast` (com fallback procedural caso falte algum clipe).
  * *Aceite:* Trocas de estado fazem transição fluida sem travar ou dar *T-pose*.
* **MT-03.02:** Implementar `src/engine/PlayerController.ts` com câmera **3ª Pessoa Over-the-Shoulder 360°** (Pointer Lock resiliente ao clicar + fallback por arraste), colisão contra paredes do `SceneReconstructor`, giro suave do modelo na direção do movimento e lanterna `SpotLight` acoplada (alternando Normal/UV no Mamba_Black).
  * *Aceite:* Jogador anda, corre, agacha e gira a câmera 360° sem atravessar paredes.
* **MT-03.03:** Conectar transições contextuais automáticas no `PlayerController`: `Parkour` em obstáculos baixos (`Espaço`), `Flee` ao correr perto de ameaça, `Sneak` (`C`/`Ctrl`), `InjuredLimp` quando sangrando e `InteractObject` (`E`).
  * *Aceite:* Todas as transições contextuais respondem visualmente e no estado do jogo.
* **MT-03.04:** Implementar o **Modo Câmera / Inspeção em 1ª Pessoa** (`Botão Direito` segurado): oculta a malha do jogador, aproxima a câmera para os olhos, ativa `src/ui/CameraViewfinder.tsx` (com tremor se `Humor == Pânico`) e restaura a 3ª pessoa ao soltar.
  * *Aceite:* Transição 3ª <-> 1ª pessoa suave, sem *clipping* da própria cabeça do modelo.

### SPRINT 04 — Fisiologia, Ciclo Dia/Noite/Lua Cheia, Economia & RPG Social no Bairro
* **MT-04.01:** Implementar `src/systems/PhysiologySystem.ts` (HP, Estamina, Fome, Sede, Bateria da Lanterna, Sangramento, Tosse, Humor `Estável/Tenso/Pânico` e Máscara `M`) + `src/ui/PlayerHUD.tsx` + `src/ui/InventoryModal.tsx` (`I`).
  * *Aceite:* Correr gasta estamina, usar água/lanche/remédio/pilha/café no inventário atualiza status em tempo real.
* **MT-04.02:** Implementar `src/systems/TimeLunarSystem.ts` (avanço contínuo ou por descanso de `Dia/Entardecer/Noite/Madrugada` e fases da Lua) + UI da Pousada (`src/ui/InnModal.tsx`) e Loja (`src/ui/ShopModal.tsx`) + `src/data/items.data.ts`.
  * *Aceite:* Jogador compra itens na Loja gastando `R$` e dorme na Pousada avançando o dia e a fase lunar.
* **MT-04.03:** Implementar **Estado Bestial de Lua Cheia do Dimitri** (noite de Lua Cheia ativa `FullMoonBeast`, visão noturna e velocidade maior, bloqueia uso preciso de câmera fotográfica e suprime registro oficial de troféus via `canRecordProgress() == false` com mensagem narrativa ao amanhecer).
  * *Aceite:* Regra de amnésia e bloqueio de registro na Lua Cheia testadas e funcionando.
* **MT-04.04:** Implementar `src/engine/NPCController.ts` para NPCs do Bairro + `src/ui/DialogueSocialUI.tsx` (`src/data/dialogues.data.ts`) suportando **Conversar**, **Espiar à distância** (escuta conversa secreta agachado), **Subornar (`R$`)** e **Intimidar**, além da **Ronda Noturna** (aplica advertência/multa se sem máscara em alerta).
  * *Aceite:* Todas as 4 ações sociais funcionam e desbloqueiam dicas reais sobre o Casarão.

### SPRINT 05 — Casarão do Morro Velho (`Z02`), Perigos Físicos & Morador de Rua
* **MT-05.01:** Montar a cena jogável do **Casarão do Morro Velho** (carregando arquivo do `GOBLIN-SCENE-STUDIO` se presente ou planta arquitetônica fallback fiel de 2 andares + quintal + escada + cômodo selado) com neblina gótica densa e troca de área Bairro <-> Casarão pelo portão.
  * *Aceite:* Transição Bairro <-> Casarão sem perda de inventário ou travamento de FPS.
* **MT-05.02:** Implementar `src/engine/CasaraoInteractables.ts`:
  * **Piso Podre:** range/estala ao pisar; se correr ou ficar > `1.5s`, quebra, causa dano e ativa `Sangramento/Mancar`.
  * **Curto-Circuito & Incêndio:** faíscas disparam fogo na cozinha/corredor com fumaça (causa `Tosse` sem máscara) e pode ser apagado com `[E]` usando Água ou Extintor.
  * **Rotas Exclusivas:** Muro lateral `Parkour` + tábuas quebráveis com pé-de-cabra + parede de tag UV (Mamba); escombros empurráveis + pegadas no quintal (Dimitri); ponto de anomalia sonora EVP (Clara).
  * *Aceite:* Todos os perigos e acessos exclusivos funcionam e disparam os SFX correspondentes.
* **MT-05.03:** Implementar IA e Máquina Social do **Morador de Rua** no Casarão (`Hostil` se detectar luz/corrida próxima -> persegue jogador ativando contexto `Flee`; `Desconfiado/Pacífico` se aproximar agachado com lanterna desligada e doar Água/Comida/Remédio -> libera chave/dica e permite fotografar o Altar).
  * *Aceite:* Ambos os desfechos (confronto/fuga e aliança pacífica) jogáveis e persistidos.

### SPRINT 06 — Fotografia Real WebGL, Smartphone & Fórum UUH + Fechamento
* **MT-06.01:** Implementar `src/systems/PhotoValidationSystem.ts` e `src/data/trophies.data.ts`: ao clicar `Botão Esquerdo` no `CameraViewfinder`, dispara flash, captura imagem PNG do `<canvas>`, verifica via Raycast/Frustum se algum alvo de troféu está visível e dentro da distância, e salva a foto na galeria do Smartphone (permitindo repetir se saiu tremida/fora de foco).
  * *Aceite:* Fotos reais aparecem na galeria com identificação do troféu capturado (`TR02-01`, `TR08-02`, `TR08-03`, etc.).
* **MT-06.02:** Implementar `src/systems/ForumEconomySystem.ts`, `src/data/forum-posts.data.ts` e `src/ui/SmartphoneForumUI.tsx` (`TAB`/`P`): feed do Fórum UUH com postagens dos outros 2 personagens reagindo, aba **Publicar Troféu** (envia foto capturada, soma `★` e paga `R$` com bônus da especialidade do personagem) e visualização de pistas coletadas.
  * *Aceite:* Postar foto no Fórum atualiza saldo `R$`, estrelas `★` e desbloqueia respostas no feed.
* **MT-06.03:** Implementar `src/ui/CaseSummaryScreen.tsx` + fluxo de conclusão da expedição (após sobreviver à noite / conquistar os 3 troféus clássicos do Casarão e retornar à Pousada/Fórum), gerando epílogo personalizado e botão para jogar novamente com outro personagem.
  * *Aceite:* Loop completo jogável do vídeo introdutório até a tela final de conclusão.

### SPRINT 07 — Polimento Noir, Auditoria de Qualidade & Integração Final de Assets
* **MT-07.01:** Ajustar iluminação Noir final, contraste, neblina, balanço econômico (`R$` inicial vs. preços da loja vs. recompensa dos troféus) e checar todos os slots de drop-in (`intro.mp4`, músicas, SFX, `.glb`s, `.json`s).
  * *Aceite:* Nenhuma textura quebrada, nenhum erro no console do navegador.
* **MT-07.02:** Realizar checklist completo de regressão jogando 1 run curta com cada um dos 3 personagens (Clara, Dimitri com teste de Lua Cheia, Mamba_Black com UV + Parkour), validar FPS `>= 45` e preparar build estático (`npm run build`) pronto para publicação no **Itch.io**.
  * *Aceite:* `npm run build` conclui limpo em `dist/` e todas as mecânicas principais validadas.

---

## 7. GUIA DE ASSETS PARA O USUÁRIO SUBIR NO PROJETO
Quando quiser substituir os fallbacks pelos seus arquivos definitivos, basta colocá-los nestes caminhos exatos:
* **Vídeo Intro:** `public/assets/video/intro.mp4`
* **Trilha & SFX:** `public/assets/audio/music/{bgm_menu,bgm_bairro,bgm_casarao,bgm_tensao}.ogg` (ou `.mp3`) e `public/assets/audio/sfx/*.ogg`
* **Cenário (`GOBLIN-SCENE-STUDIO`):** `public/assets/scenes/neighborhood_map.json` + arquivos `.json`/`.glb` em `public/assets/scenes/buildings/` e `public/assets/scenes/casarao_morro_velho.json` (ou `.glb`)
* **Personagens (`GOBLIN-MODEL-STUDIO`):** `public/assets/characters/{clara,dimitri,mamba,morador_rua,npc_bairro}.glb`

> **IMPORTANTE:** Assim que você subir os primeiros `.json` do `GOBLIN-SCENE-STUDIO` ou `.glb` do `GOBLIN-MODEL-STUDIO`, avise o AI Studio com o comando:
> *"Inspecione os arquivos reais recém-adicionados em `public/assets/` e ajuste o `SceneReconstructor.ts` e o `CharacterAnimController.ts` para ler exatamente o schema e os nomes de animação desses arquivos, atualizando `STATUS.md`."*

---

## 8. TEMPLATES OBRIGATÓRIOS (`STATUS.md` & `PATCH-LOG.md`)

### Template de `STATUS.md`
```markdown
# STATUS.MD — Checkpoint de Continuidade (UUH: O Casarão do Morro Velho)

* **Última Atualização:** YYYY-MM-DD HH:MM
* **Sprint Ativo:** SPRINT-01
* **Micro-Tarefa Atual:** MT-01.01
* **Status da Build (`npm run build`):** OK / PENDENTE / ERRO

## Progresso das Micro-Tarefas
- [ ] MT-01.01 ...
- [ ] MT-01.02 ...
(... manter lista completa atualizada ...)

## Arquivos Criados / Modificados no Último Turno
- ...

## Próxima Ação Exata ao Retomar
- Executar MT-XX.YY: <descrição objetiva>
```

### Template de `PATCH-LOG.md`
```markdown
# PATCH-LOG.MD — Registro de Correções

## [PATCH-001] YYYY-MM-DD — Título curto do problema
* **Sintoma:** ...
* **Causa Raiz:** ...
* **Correção Aplicada:** ...
* **Regra Preventiva:** ...
```