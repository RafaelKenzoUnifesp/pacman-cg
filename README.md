# Pac-Man 3D — Computação Gráfica

![Three.js](https://img.shields.io/badge/Biblioteca-Three.js%20r128-black?style=flat-square&logo=threedotjs)
![WebGL](https://img.shields.io/badge/Render-WebGL2-990000?style=flat-square&logo=webgl)
![JavaScript](https://img.shields.io/badge/Linguagem-JavaScript%20ES6-F7DF1E?style=flat-square&logo=javascript&logoColor=black)

Releitura tridimensional em primeira pessoa (POV) do clássico **Pac-Man**, desenvolvida com **Three.js** e **WebGL**. O projeto consolida todos os conceitos trabalhados na disciplina de Computação Gráfica: modelagem hierárquica por grafo de cena (`THREE.Group`), transformações geométricas 3D, dupla projeção perspectiva com múltiplos viewports (`scissor test`), iluminação dinâmica com neblina atmosférica, mapeamento UV com conjuntos de texturas PBR em PNG e mecânicas completas de jogo.

> **Universidade Federal de São Paulo (UNIFESP)** — Instituto de Ciência e Tecnologia (ICT - SJC)  
> **Unidade Curricular:** Computação Gráfica — Profa. Dra. Ana Luísa Dine Martins Lemos

---

## Sumário

1. [Visão Geral e Mecânicas](#visão-geral-e-mecânicas)
2. [Arquitetura e Estrutura de Arquivos](#arquitetura-e-estrutura-de-arquivos)
3. [Câmeras, Iluminação e Texturas PBR](#câmeras-iluminação-e-texturas-pbr)
4. [Controles do Jogador](#controles-do-jogador)
5. [Como Executar](#como-executar)
6. [Integrantes do Grupo](#integrantes-do-grupo)

---

## Visão Geral e Mecânicas

O labirinto tridimensional (`26 × 23` células, `TILE = 3`) é gerado proceduralmente a partir da matriz `MAZE_MAP`, combinando exploração em primeira pessoa com auxílio tático no minimapa superior:

* **Coleta e Pontuação:** Pontos comuns (*Pac-Dots*, `10 pts`), esferas especiais (*Power Pellets*, `50 pts`) e cereja bônus em posição aleatória livre (`100 pts`). Coletar todos os pontos e esferas conclui a fase (`FASE CONCLUÍDA!`).
* **Comportamento dos Fantasmas:** **Blinky**, **Pinky**, **Inky** e **Clyde** são liberados progressivamente pela fila da `GhostHouse` (por contagem de pontos coletados ou tempo de inatividade) e alternam entre fases de dispersão (`scatter`) e perseguição (`chase`), além da aceleração *Cruise Elroy* de Blinky no fim da partida.
* **Modo Vulnerável (*Power Pellet*):** Ativa o estado `frightened` temporário — aumentando a velocidade do jogador e deixando os fantasmas azuis, mais lentos e com movimentação aleatória (piscando nos segundos finais). Capturá-los rende pontuação progressiva (`200 → 400 → 800 → 1600 pts`) e os envia de volta à casa central.
* **Vida Única:** Qualquer contato com um fantasma ativo fora do modo vulnerável encerra imediatamente a partida (`GAME OVER`), podendo recomeçar com `F5`.

---

## Arquitetura e Estrutura de Arquivos

```text
pacman-cg/
├── index.html          # Ponto de entrada HTML, HUD e ordem de carregamento dos módulos
├── transformacoes.js   # Conversão matricial (tile <-> mundo), vetores de direção e deslocamento
├── texturas_dados.js   # Espelho Base64 dos PNGs para fallback automático sem servidor (file://)
├── texturas.js         # Módulo TextureAssets: carregamento PBR (.png) e ajuste UV (applyBoxUVScale)
├── maze.js             # Matriz discreta do labirinto (MAZE_MAP 26x23)
├── sceneObject.js      # Grafo de cena base (SceneObject), construção do Maze e classe Player
├── ghostHouse.js       # Fila de liberação dos fantasmas por contador de dots e timer
├── cereja.js           # Modelo hierárquico 3D da cereja bônus + marcador exclusivo na layer 1
├── fantasma.js         # Modelo hierárquico 3D dos fantasmas, IA de navegação, estados e luzes
├── camera.js           # Câmeras perspectivas: PovCamera (1ª pessoa) e TopCamera (minimapa)
├── renderer.js         # Renderização multi-viewport com setViewport() e setScissor()
├── gameplay.js         # Regras de coleta, pontuação, colisões, vitória e game over
├── scene.js            # Orquestração da cena, iluminação, neblina e loop requestAnimationFrame
├── main.js             # Inicialização encapsulada em IIFE
├── texturas/           # 15 arquivos PNG 512x512 (5 conjuntos PBR: _diff, _normal e _rough)
└── README.md           # Documentação técnica do projeto
```

---

## Câmeras, Iluminação e Texturas PBR

* **Duplo Ponto de Vista (`PerspectiveCamera`):**
  1. **Câmera Subjetiva (`PovCamera`):** FOV `75°`, posicionada na altura dos olhos (`y = 1.4`), acompanhando posição e ângulo `yaw` do jogador.
  2. **Câmera Superior (`TopCamera`):** FOV `50°` no canto superior direito com máscara de camada (`layers.enable(1)`) para exibir o sprite animado do Pac-Man, arestas do labirinto e marcador da cereja com vinheta de visibilidade local.
* **Iluminação e Profundidade:** Combinação de `AmbientLight` tênue, `PointLight` ao redor do jogador, lanterna direcional `SpotLight` acoplada à visão POV, `PointLight` colorida em cada fantasma e atenuação atmosférica via `THREE.Fog` (*Depth Cueing*).
* **Materiais e Mapeamento UV:** Cinco conjuntos de texturas PBR em PNG (`512 × 512`, mapas difuso, normal e rugosidade) aplicados a paredes, piso (`RepeatWrapping` `26 × 23`), porta da casa dos fantasmas (UV proporcional via `applyBoxUVScale`), fantasmas e cereja.

---

## Controles do Jogador

| Tecla / Comando | Ação |
| :---: | :--- |
| <kbd>W</kbd> ou <kbd>&uarr;</kbd> | Mover para frente (na direção da visão) |
| <kbd>S</kbd> ou <kbd>&darr;</kbd> | Mover para trás |
| <kbd>A</kbd> ou <kbd>&larr;</kbd> | Girar câmera para a esquerda |
| <kbd>D</kbd> ou <kbd>&rarr;</kbd> | Girar câmera para a direita |
| <kbd>R</kbd> ou <kbd>F5</kbd> | Reiniciar partida após Game Over ou Vitória |

---

## Como Executar

O projeto funciona tanto abrindo diretamente o `index.html` no navegador (graças ao fallback Base64 automático em `texturas_dados.js` para contornar bloqueios de CORS em `file://`) quanto via servidor HTTP local carregando diretamente os arquivos `texturas/*.png`:

1. **Execução direta:** abra `index.html` em qualquer navegador moderno com suporte a WebGL2 (Chrome, Edge ou Firefox).
2. **Ou via servidor HTTP local (recomendado):**
   ```bash
   cd pacman-cg
   python -m http.server 8123 --bind 127.0.0.1
   ```
   E acesse `http://127.0.0.1:8123`. *(É necessária conexão com a internet para carregar o `three.min.js` via CDN).*

---

## Integrantes do Grupo

| Nome do(a) Integrante | RA |
| :--- | :---: |
| **Celine Kazumi Miyajima** | 176209 |
| **Lucas Vinicius Gonçalves** | 163924 |
| **Lucas Yuji Sapia Furukawa** | 176581 |
| **Rafael Kenzo Sato Pires** | 169240 |
