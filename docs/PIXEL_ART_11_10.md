# PIXEL_ART_11_10 — o mundo em pixel art

Data: 2026-12-16 · Branch: `feat/rewind-expansion-3` · Pedido: "o mundo, o jogo vai ser em pixel art"

## O que mudou

- **REWIND — mundo:** as 5 cenas (sala, escadaria, manutenção, câmara da luz,
  exterior) são desenhadas em buffer 480×270 ampliado ×4 sem suavização
  (`painter.js` reescrito). Primitivas: discos por scanline, dithering em
  tabuleiro, bandas de luz ditheradas. `RECTS`, `PAL` e API exportados
  preservados — hotspots, testes e saves intactos.
- **REWIND — personagens:** motor `src/environment/pixels.js` com fonte 3×5,
  rostos de diálogo da Vela (calmo/tensão/barganha) e "O QUARTO" (janela com
  chuva), sprites top-down da Vela (2 frames por postura) e foto "V. & M."
  em pixel art com verso raspado ("V. &" à unha) e apagões em blocos de 8px.
- **LINHA MORTA:** relógio pixelado parado em 02:59 (rects SVG, fonte 3×5),
  fios em degraus de circuito, `shape-rendering: crispEdges`, scanlines CRT,
  splash em pixel art.
- **Portal:** capas coverRewind/coverLinha regeneradas como grades de rects
  SVG por `scripts/gen_pixel_svg.js` (merge horizontal+vertical, XML válido).
- **CSS:** `image-rendering: pixelated` (canvases, retrato, polaroid) e
  scanlines sutis no palco e no quadro.

## Regras respeitadas

- AUD-09: zero binário no repositório — toda a pixel art é código textual
  (buffers de pixels, fontes 3×5, rects SVG) ou PNG gerado em runtime.
- QA `tests/verify_repo.sh`: 7/7 verdes (37 JS, 35/35 REWIND, 26/26 LINHA
  MORTA, 5/5 SVGs XML OK, zero placeholders).
- Smoke Chromium: 3/3 componentes sem erro de console. Playtest interativo:
  prólogo, 14 hotspots, 3 fichas, screenshots das 5 cenas — limpo.
- `main` intocada; sem merge; sem force-push.
