# KOKŌ — THE CLIMBER
## Documento de Arquitetura Técnica & Limites Modulares (Fase B)

### 1. Visão Geral da Arquitetura
O jogo opera em um único arquivo autônomo (`index.html`) sem dependências locais adicionais além dos assets 3D (`k2.glb`). Para preservar a portabilidade completa de arquivo único e garantir manutenibilidade profissional, o código é estruturado em 6 blocos modulares estritamente delimitados via tags `<script>`.

```mermaid
graph TD
    A[Bloco 1: Core Engine & Gameplay Loop] --> B[Bloco 2: Cinematics & Summit Engine]
    B --> C[Bloco 3: Narrativa, Áudio Sintético & QTE]
    C --> D[Bloco 4: Sistema de Caminhada & Flashbacks]
    D --> E[Bloco 5: Personagens PBR, Detalhes & Dyno]
    E --> F[Bloco 6: Módulo K2 3D Real, Raycaster & Câmera]
```

---

### 2. Especificação dos Módulos

#### Módulo 1: Core Engine, Renderer & Base Climbing (`<script>` 1)
- **Responsabilidade**: Configuração do WebGLRenderer, Scene, PerspectiveCamera principal, iluminação base, loop `requestAnimationFrame` principal, física básica de agarras e sistema de save/CRUD (Supabase/localStorage).
- **Entidades Principais**: `scene`, `cam`, `R`, `world`, `body`, `hand`, `holds`, `cur`, `stam`, `state`, `CH`, `ORDER`.
- **Contratos de Interface**:
  - `startChapter(c)`: Inicializa parâmetros e constrói o cenário.
  - `move(dx, dy)`: Executa deslocamento para a agarra mais favorável no ângulo de entrada.
  - `placePlayer(h)`: Posiciona as mãos e tronco na agarra de referência.
  - `loop()`: Ticker mestre a 60 FPS com delta timing (`clk.getDelta()`).

#### Módulo 2: Motor Cinematográfico & Cume (`<script>` 2)
- **Responsabilidade**: Controle de planos de câmera, interpolações GSAP, enquadramentos dinâmicos de FOV/lookAt, sequências de cume e eventos dramáticos de perda de parceiros.
- **Entidades Principais**: `lookT`, `shot(s)`, `beginCine()`, `endCine()`, `summit()`, `fig(col)`.
- **Contratos de Interface**:
  - `shot({ p, l, d, f, who, t, e })`: Interpola simultaneamente posição (`p`), lookAt (`l`), FOV (`f`) e subtítulo/diálogo.
  - `beginCine()` / `endCine()`: Alterna estado com barras pretas cinematográficas e preservação do estado de origem (`state`).

#### Módulo 3: Narrativa, Sintetizador de Áudio Web Audio & QTE (`<script>` 3)
- **Responsabilidade**: Síntese procedural de áudio (vento senoidal/ruído branco com filtro passa-banda, batimento cardíaco subgrave de 52 Hz), sistema de diálogos interativos com escolhas morais (`talk()`), prólogo da delegacia e evento QTE de avalanche.
- **Entidades Principais**: `AC` (AudioContext), `wg` (Wind Gain), `thump(v)`, `heart(ms)`, `talk(lines)`, `qte(ms)`.
- **Contratos de Interface**:
  - `audio()`: Inicialização procedural sob primeiro toque do usuário.
  - `talk(lines)`: Renderização de caixas de diálogo tipográficas com pausa e escolhas.

#### Módulo 4: Sistema de Caminhada & Psicologia de Altitude (`<script>` 4)
- **Responsabilidade**: Exploração em terceira pessoa sobre o terreno inicial de cada montanha, sistema de cairns, delírios hipóxicos, flashbacks de memória e progressão visual de vestimentas (`OUT` table).
- **Entidades Principais**: `buildWalk(c)`, `enterWalk(c)`, `endWalk()`, `flashback(lines)`, `delirio()`, `voto()`.
- **Contratos de Interface**:
  - `enterWalk(c)`: Ativa câmera de exploração e controles axiais WASD/Setas.
  - `endWalk()`: Transiciona suavemente para a parede de escalada.

#### Módulo 5: Anatomia Detalhada, Micro-Expressões & Dyno (`<script>` 5)
- **Responsabilidade**: Montagem anatômica procedural dos personagens (rosto com olhos expressivos, sobrancelhas, nariz, lábios, arnês, capacetes, óculos de neve, cordas, botas com grampões), anéis holográficos de agarras e salto de impulso (`dyno`).
- **Entidades Principais**: `detail(...)`, `P` (dicionário de modelos procedurais), `rings`, `dyno(dx, dy)`.

#### Módulo 6: Módulo Dedicado K2 3D Real (`<script>` 6)
- **Responsabilidade**: Integração da geometria real `k2.glb`, pivô e transformações calibradas, raycasting vertical com cache de 4cm para walking no ridge, geração de agarras na Face Leste, câmera contínua em coordenadas esféricas locais e HUD de diagnóstico técnico (`F2`).
- **Entidades Principais**: `loadK2GLB()`, `getK2Surface(x, z)`, `generateK2Holds(mesh, H)`, `updateK2Camera(dt, T)`, `triggerK2ClimbingTransition()`.

---

### 3. Cadeias de Envolvimento (Wrap Chains) & Regras de Não-Regressão
As funções centrais foram estendidas através de encapsulamento funcional sequencial. Qualquer modificação futura deve obrigatoriamente respeitar esta ordem de execução:

1. **`buildChapter(c)`**:
   `K2 buildChapter` → `_b4` (Módulo 5: seracs, rings, crew K2) → `_b3` (Módulo 4: dress) → `_b2` (Módulo 3: prologo check) → `_build` (Módulo 2: crew Chap 7) → `original buildChapter` (Módulo 1: world.clear, sky, mesh wall, holds).
2. **`startChapter(c)`**:
   `K2 startChapter` → `_s4` (Módulo 5: intro/wallLook Chap 1) → `_bg` (Módulo 4: enterWalk) → `_sc` (Módulo 3: sketchfab brief) → `original startChapter` (Módulo 1).
3. **`enterWalk(c)`**:
   `K2 enterWalk` (com guard e intro específica) → `_ew0` (Módulo 5: intro genérica) → `original enterWalk` (Módulo 4).
4. **`endWalk()`**:
   `_ew1` (Módulo 5: wallLook) → `original endWalk` (Módulo 4). Com salvaguarda estrita para o Capítulo 6 (`if(chap&&chap.id===6)return;`).

---

### 4. Diretrizes de Desenvolvimento para as Próximas Fases
- Todas as melhorias visuais (sombras, atmosfera, pós-processamento, partículas) e mecânicas devem ser inseridas cirurgicamente nos módulos correspondentes.
- O K2 é um ambiente contínuo e não deve ter suas transformações físicas (`scale = 0.082742`, rotação e translações) alteradas.
- O jogo permanece 100% contido em `index.html`.
