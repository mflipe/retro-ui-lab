# Retro UI Lab

Estudo interativo de menus de jogos clássicos: simulações navegáveis, análise de
UI/UX e biblioteca de componentes reutilizáveis. O objetivo é documentar como
esses menus funcionavam, o que eles ensinaram ao design de interfaces e o que
envelheceu mal — e reconstruir a experiência com código próprio.

## Protótipo: Menu de Pausa 3D

O primeiro protótipo simula o menu de pausa de *Ocarina of Time* (Nintendo 64,
1998) — e o site **é** o próprio menu: tela cheia, sem rolagem, com a câmera
**dentro** do cubo. O site não tem cabeçalho nem rodapé: tudo vive dentro do
menu.

- **Cinco faces:** cada face é um menu por categoria — **O Menu, Legado,
  Remake 3D, Vozes & Livros** e **Sistema**. A sala 3D é pentagonal.
- **Grade 4×6:** cada face tem 24 espaços, como no original. Os itens de
  conteúdo ocupam a primeira fileira; os 18 espaços restantes ficam vazios,
  como itens ainda não obtidos (tocar num espaço vazio responde com som de
  erro e o aviso "Espaço vazio").
- **Ícones, não cards:** cada item é um emblema vetorial próprio, sem título
  nem descrição dentro da célula. O cursor é os quatro cantos amarelos do
  original; cada face tem a barra de título no topo (estilo "SELECT ITEM") e
  a barra inferior mostra somente o título do item selecionado. As faces
  vizinhas aparecem nas bordas laterais.
- **Sistema:** a quinta face reúne o que ficava fora do menu — seleção de
  tema (Automático / Claro / Escuro), os nomes das faces, ligar/desligar os
  sons, Como usar (a antiga mensagem do rodapé), Sobre este site e Fontes e
  método.
- **Tela cheia por dispositivo:** o palco ocupa 100% da viewport (100dvw /
  100dvh), com as áreas seguras aplicadas por dentro, nos elementos, e a
  câmera recalculando o campo de visão conforme a proporção do aparelho.
  Artefatos mantidos dentro da viewport (sem nada vazando para fora da tela
  no Safari) e rotações com easing mais suave.
- **Câmera em órbita (Kaleido Scope):** as faces ficam fixas e é o "olho" da
  câmera que orbita o centro para encarar cada face — como no código original
  do jogo (`PauseContext`, `pageSwitchTimer`, documentado no item
  "PauseContext e o RegEditor", selo Verificado, fonte DeepWiki) — em vez
  da sala girar. Cada fundo de face é montado como grade 3×5 de 15 quads
  texturizados (`PAGE_BG_QUADS = 15`), e o cursor tem comportamento distinto
  por página: grade 6×4 na face O Menu e navegação por nós nas demais faces.
- **Subpáginas:** cada item abre uma subpágina (em folha modal) com um deep
  dive pesquisado sobre aquele menu: o Kaleido Scope, a linhagem nos Zeldas
  seguintes, o remake de 3DS que abandonou o cubo, falas verificadas dos
  desenvolvedores e os artbooks. Onde não há fonte, o site diz que não se
  sabe, em vez de inventar.
- **Tecnologia:** Three.js (vendado em `vendor/`, sem depender de CDN), Web Audio API
- **Navegação:** toque (deslize, abas e toque direto nas paredes do cubo),
  teclado e gamepad
- **Design:** Apple HIG, Liquid Glass, ícones no estilo SF Symbols e Atomic Design
- **Conteúdo:** 30 itens com subpáginas e selo de certeza (Verificado / Via
  índice / Não verificado), com fontes e URLs

Abra `index.html` num navegador ou sirva a pasta com qualquer servidor estático:

```bash
python3 -m http.server 8000
# abrir http://localhost:8000
```

## Abordagem clean-room (sem assets originais)

Nada aqui foi extraído do jogo:

- **Nenhum asset da Nintendo:** sem sprites, ícones, retratos, texturas, músicas
  ou sons originais. Itens, nomes e arte são genéricos, desenhados do zero.
- **Sons sintetizados:** todos os efeitos sonoros são gerados com Web Audio API.
- **Lógica recriada:** só a estrutura e o comportamento do menu (o cubo, as
  faces, a grade 4×6, o cursor, a navegação) foram recriados — padrões
  funcionais, não expressão protegida.
- **Sem afiliação:** projeto de estudo independente, sem qualquer vínculo com a
  Nintendo. *Ocarina of Time*, *Zelda* e Nintendo são marcas de seus
  respectivos detentores.

## Estrutura

```
index.html            Protótipo do menu de pausa 3D
vendor/three.min.js   Three.js r160 (vendado localmente)
README.md
LICENSE
```

## Licença

MIT — veja [LICENSE](LICENSE).
