# KOKŌ — THE CLIMBER
## AUDITORIA TÉCNICA, ARTÍSTICA E NARRATIVA DE DESENVOLVIMENTO (DEFINITIVE EDITION)

**Data da Auditoria:** 30 de Novembro de 2026  
**Equipe Responsável:** Núcleo Multidisciplinar de Desenvolvimento (Direção Criativa, Arte Técnica, Engenharia Three.js/WebGL, Game Design, Animação, Áudio, Narrativa e UX)  
**Obra de Referência:** *The Climber* (*Kokou no Hito* — 孤高の人), por Shinichi Sakamoto e Jirō Nitta  
**Arquivo Principal Analisado:** `index.html` (1.590 linhas, ~119 KB)  
**Ativos 3D e Gráficos Auditados:** `k2.glb` (13,8 MB), `k2.jpg` (212 KB)  
**Branch de Trabalho:** `main` (alinhado com `fix/k2-critical-fixes`)  

---

## 1. ESTADO ATUAL DO JOGO

O projeto *Kokō — The Climber* é um jogo web 3D/2.5D construído como uma aplicação de arquivo único (`index.html`), integrando HTML5, CSS3, Three.js (r128), GLTFLoader, GSAP (v3.12.2) e Supabase JS SDK (com fallback para `localStorage`).

O jogo busca traduzir a jornada ascética e existencial de **Buntarō Mori**, retratando desde seu primeiro contato impulsivo com a escalada na parede de sua escola até as expedições extremas de alta montanha nos Alpes Japoneses, Nanga Parbat e na Face Leste virgem do K2.

### 1.1. Arquitetura Estrutural do Código
O arquivo `index.html` está dividido em seções funcionais:
* **Estilos CSS (linhas 1–44):** Layout em viewport fixa (`touch-action: none`), vinheta escura radial, HUD com barra de estamina e altímetro, menus em modal, canvas secundário para cinemáticas (`#vein`), tipografia serif clássica (Georgia) com tons desbotados e elementos cinemáticos de letterbox (`.cb.t`, `.cb.b`).
* **Bloco JS 1 — Núcleo de Simulação e Dados (linhas 49–216):**
  * Configuração Supabase / `localStorage` (CRUD unificado `db.list`, `db.ins`, `db.upd`, `db.del`).
  * Definição canônica dos 8 arcos narrativos no array `CH` ordenados via `ORDER = [1, 2, 7, 3, 4, 5, 8, 6]`.
  * Criação da cena Three.js (`scene`, `world`, `cam`, `R` com `ACESFilmicToneMapping`).
  * Iluminação base (`HemisphereLight`, `DirectionalLight`).
  * Construção geométrica procedural de capítulos clássicos (`buildChapter`, malha plana com ruído para parede e silhuetas de montanhas com `fbm`).
  * Loop de renderização principal (`loop()` em `requestAnimationFrame`).
* **Bloco JS 2 — Direção de Cena e Cinemáticas (linhas 217–293):**
  * Vetor de mira suave `lookT`, timelines GSAP para tomadas de câmera (`shot`).
  * Sistema de enquadramento com letterbox e controle de FOV dinâmico (`beginCine`, `endCine`).
  * Cinemáticas dramáticas da Travessia dos Alpes (queda de Kaneda, perda de Kase, abrigo na cabana).
* **Bloco JS 3 — Narrativa, Diálogos e Áudio Procedural (linhas 294–445):**
  * Síntese de áudio via Web Audio API (ruído branco filtrado por passa-banda para vento; oscilador senoidal para batimentos cardíacos).
  * Diálogos com máquina de escrever (`type`), escolhas de narrativa (`choose`) e QTE interativo (`qte`).
* **Bloco JS 4 — Progressão, Roupas e Trilha a Pé (linhas 446–540):**
  * Tabela de indumentária progressiva `OUT` (jaquetas, capacetes, gorros, óculos, mochilas, machado de gelo, camadas de geada).
  * Sistema de caminhada prévia em terreno senoidal `buildWalk` / `enterWalk` para montanhas convencionais.
  * Flashbacks, delírios e votos de sobrevivência.
* **Bloco JS 5 — Detalhamento de Personagens e Agarras Dinâmicas (linhas 541–762):**
  * Função `detail()` montando anatomia proporcional, feições faciais, cabelo estilizado e roupas usando primitivas 3D (esferas, cilindros, caixas, cones).
  * Sistema de anéis de destaque de agarras (`RingGeometry`) coloridos de verde a vermelho pelo alcance.
  * Salto de impulso (*dyno*) com física de arco parabólico e custo proporcional de estamina.
* **Bloco JS 6 — Módulo Real 3D do K2 — Face Leste (linhas 763–1585):**
  * Pipeline do modelo fotogramétrico real `k2.glb` (13,8 MB, 36.516 triângulos).
  * Matriz de posicionamento, pivô e escala calibrada para o cume em $Y=70.0$, base em $Y=28.2$.
  * Raycasting vertical com cache de alta performance para detecção precisa da superfície da crista.
  * Geração de 155 agarras na rocha real seguindo as normais da geometria tridimensional.
  * Câmera contínua dedicada para caminhada e escalada no K2.
  * Transição suave da caminhada da crista para o primeiro ponto de escalada sem teletransporte.
  * Modo de diagnóstico visual com acionamento por tecla `F2`.

---

## 2. FUNCIONALIDADES EXISTENTES

| Sistema | Implementação Atual | Avaliação de Eficácia |
|---|---|---|
| **Renderização Base** | Three.js WebGLRenderer com Tone Mapping ACESFilmic | Funcional e limpa, porém sem sombras dinâmicas, oclusão ambiental ou pós-processamento WebGL |
| **Terreno K2 (Capítulo 6)** | Modelo 3D real importado via GLTFLoader (`k2.glb`) com normal maps e relevo real | Excelente fidelidade topográfica; escalada ancorada na rocha com normais calculadas |
| **Terreno Capítulos 1–5, 7, 8** | Planos procedurais deformados por seno/ruído com blocos de agarras aleatórios | Funcional no escopo 2.5D, mas visualmente artificial e desconectado da escala monumental da obra |
| **Sistema de Personagens** | Modelagem paramétrica baseada em primitivas compostas e indumentária progressiva | Reconhecível e expressivo para arte estilizada procedural, porém sem rigging/esqueleto e sem deformação contínua de malha |
| **Locomoção a Pé** | Crista real no K2; plano senoidal nos outros arcos. Suporte a WASD, teclado, touch e mouse | Fluida no K2; controles responsivos com inclinação de acordo com a normal do solo |
| **Mecânica de Escalada** | Seleção direcional de agarras, gasto de estamina, descanso no espaço, salto *dyno* | Mecânica sólida e estratégica; ring highlights facilitam a leitura do trajeto |
| **Cinemáticas e Câmera** | Câmera dirigida com GSAP, planos abertos, close-ups e diálogos com escolha | Boa carga dramática nos momentos chave da obra; sistema de câmera do K2 opera em 3D contínuo |
| **Áudio** | Síntese procedural no navegador (vento por ruído filtrado + batimento cardíaco) | Leve e sem dependências de arquivos de som, mas carente de fidelidade, profundidade e ambiência realista |
| **Interface e HUD** | HTML/CSS minimalista, barra de estamina, altímetro numérico, painel de saves | Clara e direta, mas com aparência de protótipo acadêmico; tipografia e layout merecem acabamento editorial |
| **Sistema de Saves** | Suporte dual Supabase + `localStorage` com múltiplos slots e rastreamento de progresso | Totalmente estável e resiliente; dados do jogador preservados |

---

## 3. PROBLEMAS ENCONTRADOS

### 3.1. Gráficos, Iluminação e Atmosfera
1. **Ausência de Sombras Dinâmicas:** Nem o renderer nem as luzes possuem `castShadow` ou `shadowMap.enabled` ativados em tempo de execução, resultando em personagens e montanhas flutuando visualmente sem sombra de contato no solo ou nas fendas da rocha.
2. **Iluminação Plana nos Capítulos 1 a 5, 7 e 8:** A luz direcional é estática e não simula o espalhamento atmosférico (Rayleigh/Mie), fazendo com que as montanhas de fundo pareçam recortes de cartolina ao invés de picos colossais cobertos de névoa e ar rarefeito.
3. **Paredes de Escalada Artificiais nos Capítulos 1 a 5 e 7:** Enquanto o K2 usa geometria 3D autêntica, os outros capítulos usam uma parede vertical perfeitamente retangular (`PlaneGeometry(16, H+10)`), contrastando fortemente com a proposta de imersão realista da obra.
4. **Partículas de Neve Rudimentares:** As partículas de nevasca utilizam pontos em um `BufferGeometry` com deslocamento linear rígido, sem turbulência de vento, sem interação com a luz da cena e sem variação de escala ou profundidade de campo.
5. **Efeitos de Pós-Processamento Limitados a Filtros CSS:** O desfoque, sépia e gradação de cor são feitos através de `filter: blur(...)` no elemento `<canvas>`, o que causa perda de nitidez na interface ou lentidão de repintura do DOM, em vez de passes de pós-processamento WebGL dedicados via `EffectComposer`.

### 3.2. Animação e Presença Corporal de Mori
1. **Rigging Inexistente (Bone/Skeleton):** O corpo de Mori é composto por grupos hierárquicos separados (`Group` -> `tor`, `head`, `arms`, `kn`, etc.). Não há um esqueleto unificado com skinning de vértices, gerando descontinuidades nas articulações (joelhos e cotovelos abrem frestas durante rotações acentuadas).
2. **Braços Cilíndricos Elásticos:** Na escalada, os braços utilizam cilindros escalonados por `quaternion.setFromUnitVectors` do ombro até a agarra. Embora funcional para manter as mãos presas, o movimento parece mecânico e não transmite o esforço muscular, flexão do cotovelo ou a tensão dos tendões de Mori.
3. **Animação de Caminhada Baseada em Seno Simples:** O ciclo de caminhada no K2 oscila a altura com `Math.sin(performance.now() / 160) * 0.08`, sem rotação coordenada das pernas, tronco e botas. Mori parece deslizar sobre o terreno em vez de fincar os crampons e botas na neve.
4. **Falta de Reações Físicas:** Não há animações de cansaço postural (arfar curvado na rocha, tremer de frio extremo, olhar para o vazio abismal, sacudir as mãos para reaquecer os dedos).

### 3.3. Gameplay e Mecânicas de Montanhismo
1. **Disposição Aleatória de Agarras nos Primeiros Capítulos:** A distribuição de agarras é puramente matemática (`Math.random() > 0.62`), gerando caminhos que por vezes não possuem linhas de fendas lógicas ou características geológicas reais (chaminés, arestas, diedros).
2. **Dinâmica de Queda Simplificada:** A queda após estamina zerada executa um tween linear para baixo com retorno forçado ao início do capítulo, sem simular o pânico do momento, a perda progressiva de aderência ou um checkpoint intermediário em patamares seguros da rocha.
3. **Escalada em 2D vs. Mundo 3D:** Nos capítulos 1 a 5, o jogador é confinado a um plano $Z=0$, perdendo a sensação tridimensional de volume da montanha.

### 3.4. Paisagem Sonora e Design de Áudio
1. **Somente Duas Frequências Sintetizadas:** Toda a paisagem sonora do jogo consiste em ruído branco a 450 Hz e um pulso senoidal a 52 Hz.
2. **Ausência de Efeitos Foley:** Não há sons de botas rangendo na neve fofa, arranhão de borracha na rocha granítica, estalo de gelo sob peso, vento sibilando nas cordas e mosquetões, ou a respiração ofegante e solitária de Mori através da balaclava.
3. **Sem Silêncio Dramático:** No mangá, o silêncio absoluto no topo da montanha é uma das linguagens mais marcantes da arte de Sakamoto. No jogo, o zumbido do sintetizador permanece constante.

### 3.5. Interface e Experiência do Usuário (UX/UI)
1. **Layout Tipográfico e Visual Utilitário:** O HUD utiliza fontes padrão e blocos de cor sólidos que lembram ferramentas de debug em vez de uma obra de arte interativa.
2. **Dispositivos Móveis:** Embora o direcional virtual funcione, os botões têm espaçamento apertado em telas menores e o feedback tátil (vibração háptica) não está implementado.
3. **Transições Entre Telas:** A passagem do menu para o jogo e entre capítulos tem cortes secos ou dependentes de timers síncronos.

---

## 4. ELEMENTOS QUE PRECISAM SER MELHORADOS

1. **Iluminação e Sombras Realistas:** Ativação de `PCFSoftShadowMap`, luz solar com direção congruente às montanhas e contato de oclusão nos pés e apoios de Mori.
2. **Composição e Atmosfera do Céu:** Substituição de gradientes estáticos de 2 cores por cúpulas celestes com dispersão atmosférica, gradientes de altitude e horizonte recortado com profundidade de névoa (`FogExp2` ou névoa em camadas).
3. **Geometria dos Capítulos Anteriores:** Elevação dos cenários dos Capítulos 1 a 5, 7 e 8 para ambientes com relevo e profundidade tangíveis, alinhados à qualidade implementada no K2.
4. **Sistema de Animação de Mori:**
   * Ciclos de caminhada verossímeis com balanço de pernas e botas.
   * Posicionamento crível das mãos com articulação de cotovelos (cinemática inversa simplificada ou rotações coordenadas de antebraço).
   * Microexpressões corporais (ofegar de frio, tremores por hipóxia, postura de exaustão).
5. **Efeitos Ambientais Narrativos:**
   * Partículas tridimensionais de nevasca com turbulência orientada pelo vento do capítulo.
   * Condensação da respiração de Mori em altitudes elevadas ($>5.000\text{ m}$).
   * Efeito de geada e cristais de gelo se acumulando progressivamente na roupa e óculos de proteção.
6. **Design de Áudio Profissional:**
   * Camadas sonoras ambientais dinâmicas: vento grave de montanha, rajadas sibilantes na crista, eco distante de rochas soltas.
   * Sistema de passos responsivo à superfície (neve crocante, rocha sólida, gelo vítreo).
   * Efeitos de respiração sincronizados com o nível de estamina e frio.
   * Momentos de silêncio contemplativo puro ao atingir cumes ou contemplar a imensidão.
7. **Refinamento de UX/UI:**
   * HUD limpo e imersivo com tipografia cinematográfica inspirada nas edições japonesas e ocidentais de *The Climber*.
   * Indicadores de apoio elegantes, integrados ao mundo 3D sem poluição visual.
   * Menu de capítulos com transições suaves e atmosfera contemplativa.

---

## 5. RECURSOS QUE PODEM E DEVEM SER PRESERVADOS

1. **Topografia e Matrizes do K2 (`k2.glb`):** A escala auditada ($k = 0,082742$), o pivô calibrado e o modelo 3D original são o coração da Face Leste e funcionam com precisão matemática milimétrica.
2. **Caminhada Inicial da Crista:** O trecho de aproximação do K2 de $Z=60$ até $Z=1.5$ estabelece a escala psicológica monumental e prepara o jogador para a escalada vertical. **Esta caminhada é intocável.**
3. **Detecção de Superfície com Cache de Alta Performance:** O algoritmo `getK2Surface` com verificação de deslocamento quadrático ($<0,0016\text{ m}^2$) opera em 0 ms e garante 60 FPS estáveis mesmo com a malha densa do GLB.
4. **Narrativa e Estrutura dos Arcos (`CH` e `ORDER`):** A cronologia dos 8 arcos narrativos e as cenas canônicas (acampamento da Travessia, caverna de gelo com Niimi, traição de Miyamoto, perda de Takemura na Face Leste, delírios e asas no cume) são o pilar dramático que conecta o jogo à obra de Shinichi Sakamoto.
5. **Sistema de Saves Dual (Supabase / LocalStorage):** A persistência de dados é robusta, resiliente a falhas de rede e multi-slot.
6. **Mecânica Estratégica de Estamina e Dyno:** O gerenciamento de energia com descanso ativo e cálculo de salto de impulso dá peso técnico ao montanhismo.
7. **Modo de Diagnóstico Visual (Tecla `F2`):** A ferramenta de telemetria em tempo real é essencial para inspeção contínua de contato físico e depuração de câmera.

---

## 6. PLANO DE EVOLUÇÃO E ROADMAP POR FASES

O plano de evolução segue uma metodologia profissional e incremental, sem reescritas destrutivas:

```mermaid
flowchart TD
    FA["Fase A: Auditoria Técnica Completa (Atual)"] --> FB["Fase B: Arquitetura e Fundação Modular"]
    FB --> FC["Fase C: Fundação Visual e Iluminação PBR"]
    FC --> FD["Fase D: Mori — Anatomia, Animação e Expressão"]
    FD --> FE["Fase E: Gameplay e Mecânica de Escalada Refinada"]
    FE --> FF["Fase F: Direção Cinematográfica e Narrativa Visual"]
    FF --> FG["Fase G: Paisagem Sonora e Áudio Imersivo"]
    FG --> FH["Fase H: Interface, HUD e Experiência Mobile"]
    FH --> FI["Fase I: Otimização de Performance e Memória"]
    FI --> FJ["Fase J: Validação Integral dos 8 Capítulos"]
```

### Detalhamento das Próximas Fases:

* **Fase B — Arquitetura de Código:** Organização lógica interna sem quebrar a portabilidade do arquivo único, estruturando módulos com responsabilidades claras (Render, Physics, Character, Gameplay, Audio, Story, UI).
* **Fase C — Fundação Visual:** Implementação de sombras dinâmicas suaves (`PCFSoftShadowMap`), materiais PBR aprimorados para rocha, neve e gelo, iluminação solar direcional física e névoa atmosférica gradual.
* **Fase D — Personagem Mori:** Refinamento anatômico com articulações orgânicas, cinemática de membros aprimorada na escalada, ciclo de passadas verossímil e microanimações de respiração e frio.
* **Fase E — Gameplay de Escalada:** Distribuição geológica coerente de agarras, transições fluidas de apoio, física de atrito com a rocha e leitura clara de riscos climáticos.
* **Fase F — Cinematografia:** Refinamento dos enquadramentos de câmera, planos contemplativos que destacam a solidão de Mori contra o horizonte e polimento visual das transições.
* **Fase G — Áudio e Foley:** Criação de um motor de áudio Web Audio aprimorado com síntese avançada de foley (passos na neve, fricção de tecido técnico, estalos de gelo, respiração de esforço e silêncio de cume).
* **Fase H — Interface Minimalista:** Redesenho completo do HUD com tipografia elegante, barras translúcidas, indicadores integrados e controles touch confortáveis.
* **Fase I — Otimização:** Gerenciamento rigoroso de memória, descarte de geometrias/texturas não utilizadas entre capítulos, estabilização de framerate a 60 FPS em desktop e mobile.
* **Fase J — Validação:** Teste unitário e de gameplay em todos os 8 capítulos, garantindo ausência de erros no console e preservação dos saves existentes.

---

## 7. RISCOS DE REGRESSÃO E MATRIZ DE MITIGAÇÃO

| Risco Identificado | Impacto | Probabilidade | Estratégia de Mitigação |
|---|---|---|---|
| **Perda de alinhamento com a malha do K2** | Crítico | Baixa | Bloqueio estrito de qualquer alteração na matriz de escala ($k=0,082742$) e no pivô do `k2.glb`. Validação contínua com a telemetria `F2`. |
| **Queda de performance com sombras dinâmicas** | Alto | Média | Utilização de frustum de sombra restrito ao raio jogável de Mori ($15\text{ m}$), com shadow map resolution balanceado ($1024\times 1024$) e bias calibrado para evitar shadow acne. |
| **Corrupção de Saves Existentes** | Crítico | Muito Baixa | A estrutura do banco de dados e do `localStorage` (`save_games`, `runs`) permanece inalterada; novos campos serão estritamente opcionais com valores padrão. |
| **Incompatibilidade em Navegadores Mobile** | Alto | Média | Manutenção de fallbacks leves para dispositivos com WebGL de menor precisão, sem exigir extensões não suportadas universalmente. |
| **Descaracterização da Identidade de *Kokou no Hito*** | Crítico | Baixa | Revisão de cada elemento estético e textual sob o prisma da direção de arte do mangá: a montanha como espaço de silêncio, superação e introspecção, e não como parque de diversões. |

---

## 8. CONCLUSÃO DA AUDITORIA

O projeto possui uma base mecânica e narrativa surpreendentemente rica, com o clímax no K2 já ancorado na geometria de alta precisão do modelo 3D real. O salto de qualidade de "protótipo" para uma "obra de padrão profissional" reside na sofisticação da iluminação, na credibilidade da animação física de Mori, no acabamento cinematográfico das cenas, na paisagem sonora e no refinamento elegante da interface.

A equipe multidisciplinar recomenda a aprovação desta auditoria e o avanço controlado para a **Fase B (Arquitetura) e Fase C (Fundação Visual e Iluminação)**.
