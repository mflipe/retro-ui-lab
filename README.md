# Retro UI Lab

Estudo interativo de menus de jogos clássicos: simulações navegáveis, análise de
UI/UX e biblioteca de componentes reutilizáveis. O objetivo é documentar como
esses menus funcionavam, o que eles ensinaram ao design de interfaces e o que
envelheceu mal — e reconstruir a experiência com código próprio.

## Protótipo: Menu de Pausa 3D

O primeiro protótipo simula o menu de pausa de *Ocarina of Time* (Nintendo 64,
1998): um cubo com quatro faces — Itens, Mapa, Equipamento e Missão — visto
**por dentro**, com a câmera no centro do cubo. Girar o menu é virar-se para a
parede ao lado.

- **Tecnologia:** Three.js (vendado em `vendor/`, sem depender de CDN), Web Audio API
- **Navegação:** toque (deslize, abas e toque direto nas paredes do cubo),
  teclado e gamepad
- **Design:** Apple HIG, Liquid Glass, ícones no estilo SF Symbols e Atomic Design
- **Tema:** Automático (segue o aparelho), Claro e Escuro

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
