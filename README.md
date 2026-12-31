**Português (Brasil)** · [English](README.en.md)

# Carta em código

Uma carta romântica interativa em um único `index.html`: envelope de papel sobre fundo noir, coração feito de caracteres de código que explode ao toque, carta digitada em tempo real e, no fim, tudo se dissolve em milhares de partículas que se reagrupam numa rosa desabrochando — com elogios passando em rodízio.

Feita para abrir no celular, tocar e controlar o ritmo. Sem build, sem dependências de rede.

## A sequência

1. **Envelope** — papel marfim em camadas (fundo, forro vinho, bolso, aba com dobra 3D verdadeira) lacrado por um coração denso de glifos monoespaçados pequeninos em vermelho veludo, com código Python discreto no rodapé.
2. **Abertura** — ao tocar, o coração comprime e explode nos próprios caracteres, a aba abre em 3D e a carta sobe do bolso.
3. **Carta** — texto em serifada digitando caractere a caractere, com pausas naturais; tocar na carta completa de uma vez.
4. **Florescer** — carta e envelope se dissolvem em onda diagonal e as partículas viajam em arcos com stagger e easing até formar a rosa.
5. **Rosa** — pétalas em anéis sobrepostos com espiral central, sépalas, caule com espinhos e folhas, frase final e elogios em fade lento. Replay restaura tudo sem resíduo.

## Técnica

- **WebGL puro** (`gl.POINTS` com shader próprio, sem biblioteca): atributos das partículas sobem uma vez; por frame a CPU só atualiza uniforms. A rosa assentada é o último frame do morph — sem troca de camada, sem piscada.
- **Máscara de partículas**: a forma-alvo da rosa é desenhada em canvas offscreen, amostrada por alpha e atribuída às partículas por proximidade, com scatter senoidal no meio do voo e cor migrando durante a viagem.
- **Coração de glifos**: grade fina de caracteres com rampa de densidade e tons de vinho; a explosão usa velocidade radial, drag exponencial e rotação por glifo.
- **Performance mobile**: cap de DPR, zero alocação por frame, cores pré-computadas, pré-construção em idle enquanto a carta é lida, clamp de dt e fallback Canvas 2D se WebGL falhar.
- **Fontes OFL embutidas** (Cormorant Garamond e IBM Plex Mono), então o encaixe da carta não depende de CDN.
- **Acessibilidade**: `prefers-reduced-motion` respeitado, textos alternativos e foco visível.

## Como rodar

Abra o `index.html` no navegador ou sirva a pasta:

```bash
python3 -m http.server 8000
# http://localhost:8000
```

## Como personalizar

- **Texto da carta**: edite `LETTER_PARAS` no `index.html`.
- **Nome no envelope e na frase final**: procure por `para você`.
- **Elogios em rodízio**: edite a lista de elogios no script.
- **Música (opcional)**: coloque um arquivo seu em `assets/musica.mp3`. Ela começa só no toque que abre o envelope, em volume baixo de fundo, com dinâmica por fase e botão de som. Sem o arquivo, a experiência roda em silêncio, sem erro. Use apenas áudio que você tem direito de usar — nenhuma música acompanha este repositório.

## Licença

Código sob licença MIT (ver `LICENSE`). As fontes embutidas são OFL. Nenhum arquivo de música é distribuído aqui.


---
Experiência de portfólio · **Voiden**. Vitrine genérica, sem a versão pessoal da carta.
