# Cadê o Bruce?

Jogo de plataforma em pixel art: o Bruce saiu de casa atrás de uma borboleta e a Fátima vai atrás dele
pelo jardim, pelo parque e pelo bosque. Funciona no celular (botões de toque) e no computador (setas + espaço).

É um site estático: um único `index.html`, sem instalar nada e sem build.

## Jogar no computador
Dê dois cliques em `index.html` para abrir no navegador.

## Subir para o GitHub (sem usar terminal)
1. Entre em https://github.com/new, dê o nome `cade-o-bruce` e clique em **Create repository**.
2. Na página do repositório novo, clique em **uploading an existing file**.
3. Arraste **todo o conteúdo desta pasta** (não a pasta em si) para a página e clique em **Commit changes**.
   A pasta `.claude` começa com ponto e pode ficar escondida: no Mac aperte `Cmd + Shift + .` para vê-la;
   no Windows, ative "Itens ocultos" no menu Exibir. Ela só guarda os agentes; o jogo funciona sem ela.

### Ou pelo terminal
```bash
cd cade-o-bruce
git init
git add .
git commit -m "Cadê o Bruce: primeira versão"
git branch -M main
git remote add origin https://github.com/SEU-USUARIO/cade-o-bruce.git
git push -u origin main
```

## Publicar na Vercel
1. Entre em https://vercel.com e faça login com sua conta do GitHub.
2. Clique em **Add New… → Project** e escolha o repositório `cade-o-bruce` (**Import**).
3. Em **Framework Preset** deixe **Other**. Não precisa mudar mais nada. Clique em **Deploy**.
4. Em menos de um minuto a Vercel mostra o link (algo como `cade-o-bruce.vercel.app`). Abra no celular!

Toda vez que você enviar uma mudança para o GitHub, a Vercel publica a nova versão sozinha.

## Estrutura
- `index.html`: o jogo inteiro (HTML, CSS e JavaScript).
- `CLAUDE.md`: como o projeto é organizado e como a equipe de agentes trabalha.
- `.claude/agents/`: os subagentes (game-designer, roteirista, pixel-artist, level-designer, game-dev, sound-designer, qa-mobile).
