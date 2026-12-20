# Project Branch: CS2 Lite Edition

Uma engine leve para jogar no estilo do Counter-Strike 2 em PCs modestos. Projeto de fãs, em desenvolvimento.

![Menu principal](imagens/menu.jpg)

## O que já tem

- Partida contra bots nos modos competitivo, curto e mata-mata
- 19 mapas do CS2, e você escolhe quais instalar
- Escolha de equipe ao entrar na partida, como no CS2
- Partida em LAN, com os bots completando os times
- Inventário local com skins, float e pattern à sua escolha
- Modo `-low` para PCs fracos

| | |
|---|---|
| ![Mirage](imagens/mirage.jpg) | ![Inferno](imagens/inferno.jpg) |

## Download

1. Tenha o **Counter-Strike 2** instalado pela Steam (é gratuito). Os arquivos dele não são alterados.
2. Baixe o zip em **Releases** e extraia tudo numa pasta sua, num disco com 40 GB livres.
3. Abra `CS2 Lite.exe`, clique em **MONTAR JOGO** e escolha os mapas. É feito uma vez só: com 4 mapas, num PC com 16 GB de RAM, levou 1h25. Depois, em **Escolher mapas**, dá para adicionar ou remover sem refazer o resto. Feche os outros programas antes, porque a leitura dos mapas chega a usar 10 GB de memória. Se parar no meio, clique de novo: continua de onde estava.
4. Clique em **JOGAR**.

![Launcher](imagens/launcher.jpg)

> Mapas, modelos e sons são da Valve e não são distribuídos aqui: o launcher os converte do CS2 instalado no seu PC.

## Atualizar

A partir da versão 0.4, o jogo se atualiza sozinho: quando sai versão nova, o menu avisa, baixa só o que mudou (é preciso entrar com o Discord) e pede para reiniciar. Se a versão trouxer conteúdo novo do CS2, o menu mostra **MONTAR**, que monta só essas partes.

Quem tem a 0.1, 0.2 ou 0.3 precisa baixar a 0.4 por aqui uma vez: feche o jogo e o launcher e extraia o zip por cima da mesma pasta (a que contém `CS2 Lite.exe`), aceitando substituir. O conteúdo já montado continua valendo.

## Requisitos

- Windows 10 ou 11, 64 bits
- Placa de vídeo com DirectX 10 ou mais nova
- Counter-Strike 2 instalado, para montar o conteúdo

## Problemas

Abra uma *issue* com a descrição e anexe `bin/lite_log.txt` e `bin/lite_erro.txt`. Antes de anexar, confira se o caminho da pasta que aparece neles não mostra seu nome.

## Aviso

O código-fonte não está neste repositório. Projeto sem fins lucrativos e sem ligação com a Valve. Counter-Strike, CS2 e seus conteúdos pertencem à Valve Corporation. Usa [quickjs-ng](https://github.com/quickjs-ng/quickjs), [Source 2 Viewer](https://github.com/ValveResourceFormat/ValveResourceFormat), Python, numpy, Pillow e a fonte Barlow; as licenças estão no zip.
