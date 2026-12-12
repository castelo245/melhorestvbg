# Melhores TV

App web leve para assistir canais de TV públicos do mundo inteiro, separados por país e categoria, com busca e favoritos.

## Como usar
Abra `index.html` em um servidor web (GitHub Pages, Netlify ou similar). O app carrega `public/channels.json` e reproduz os canais em HLS no navegador.

## Lista M3U
A lista completa está em `public/playlist.m3u` e pode ser aberta em VLC, Kodi, TiviMate e outros players compatíveis.

## Dados
Os links de transmissão vêm do projeto aberto [iptv-org](https://github.com/iptv-org/iptv), que reúne streams publicamente disponíveis. Este projeto não hospeda vídeo; os canais pertencem aos seus respectivos proprietários. Canais fora do ar ou com restrição geográfica podem não reproduzir.

## Publicar no GitHub Pages
1. Crie um repositório no GitHub (ex.: `melhores-tv`).
2. Envie todos os arquivos deste projeto para o repositório.
3. Em **Settings → Pages**, escolha a branch `main` e a pasta raiz `/`.
4. O site ficará em `https://SEU-USUARIO.github.io/melhores-tv/`.
