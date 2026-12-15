# Presente: "Cadê o Bruce?"

Jogo de plataforma 2D em pixel art com visual de sandbox 2D (terra texturizada, camada de pedra com minérios, casa em corte) (sem copiar personagens ou itens de jogos existentes) (HTML + JavaScript puro, um único arquivo) sobre a Fátima,
uma garota, filha do Pai João, que procura o cachorro Bruce (husky com pitbull, todo preto, olhos azuis), que fugiu atrás de uma borboleta.

- Código do jogo: `index.html` (canvas 256x144, escalado com `image-rendering: pixelated`).
- Idioma de todo texto do jogo e da equipe: português do Brasil.
- Alvo principal: celular (botões de toque, deitado ou em pé). Teclado no computador.
- Tudo é original: personagens, sprites, fases e músicas. Nada de recriar jogos existentes.

## Elenco
Fátima, Bruce, Pai João e Mãe Cícera (em casa), Irmão João Carlos tocando violão (fase 1), Irmão Hygor e Samira, Diego com o Anubis (fase 2), Irmão Alex e Thais com o Sherlock (fase 3). No final todos voltam juntos para casa e a Mãe Cícera chama para o café.

## Como a equipe trabalha

A sessão principal faz o papel de **diretora do jogo**: entende o pedido, divide em tarefas
e chama os subagentes em `.claude/agents/`. Ordem típica para uma novidade:

1. `game-designer` escreve a ideia (mecânica, regras, números de física, dificuldade).
2. `roteirista` escreve falas e cartões de história.
3. `pixel-artist` desenha sprites e cenários em pixel; `level-designer` monta as fases.
4. `sound-designer` cria música e efeitos com WebAudio.
5. `game-dev` integra tudo no `index.html`.
6. `qa-mobile` testa e devolve uma lista de bugs; volta ao passo 5 até ficar limpo.

Tarefas independentes (arte, som, falas) podem rodar em paralelo.

## Convenções do código

- Sprites são arrays de strings; cada caractere é uma cor da paleta, `.` é transparente. `outl()` adiciona contorno escuro de 1 px.
- Fases são montadas com a API `L.ground / L.water / L.plat / L.box / L.e / L.d` (ver `LEVELS`).
- Física: gravidade 900 px/s², pulo 335 px/s (sobe ~3,7 blocos), corrida 88 px/s.
  Vãos de até 3 blocos no mesmo nível; plataformas no máximo 3 blocos acima do chão.
- Sem bibliotecas externas além da fonte Pixelify Sans do Google Fonts.
