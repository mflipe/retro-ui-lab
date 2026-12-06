# Retro UI Lab

Estudo interativo de menus de jogos clássicos: simulações navegáveis, análise de
UI/UX e biblioteca de componentes reutilizáveis. O objetivo é documentar como
esses menus funcionavam, o que eles ensinaram ao design de interfaces e o que
envelheceu mal — e reconstruir a experiência com código próprio.

## Protótipo: Menu de Pausa 3D

O primeiro protótipo simula o menu de pausa de *Ocarina of Time* (Nintendo 64,
1998) — e o site **é** o próprio menu: tela cheia, sem rolagem, com a câmera
**dentro** do cubo. Cada face é um menu por categoria — **O Menu, Legado,
Remake 3D e Vozes & Livros** — e cada item abre uma subpágina (em folha
modal) com um deep dive pesquisado sobre aquele menu: o Kaleido Scope, a
linhagem nos Zeldas seguintes, o remake de 3DS que abandonou o cubo, falas
verificadas dos desenvolvedores e os artbooks. Onde não há fonte, o site diz
que não se sabe, em vez de inventar.

- **Tecnologia:** Three.js (vendado em `vendor/`, sem depender de CDN), Web Audio API
- **Navegação:** toque (deslize, abas e toque direto nas paredes do cubo),
  teclado e gamepad
- **Design:** Apple HIG, Liquid Glass, ícones no estilo SF Symbols e Atomic Design
- **Tema:** Automático (segue o aparelho), Claro e Escuro
- **Conteúdo:** 24 subpáginas com selo de certeza (Verificado / Via índice /
  Não verificado) e fontes com URLs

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
  quatro faces, o cursor, a navegação) foram recriados — padrões funcionais,
  não expressão protegida.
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
