# Project Branch: CS2 Lite Edition

[English](README.md) | **Português**

Uma engine leve para jogar no estilo do Counter-Strike 2 em PCs modestos. Projeto de fãs, ainda em teste.

![Menu principal](imagens/menu.jpg)

## O que já tem

- Partidas contra bots: competitivo, curto e mata-mata
- Bots que conversam no chat e seguem a call que você escreve
- 19 mapas do CS2, e você escolhe quais instalar
- Partidas online com código de sala, direto de um PC ao outro, e partidas em LAN. Os bots completam os times
- Chat de voz entre os jogadores da partida
- Seleção de time, apresentação e loja com agentes em 3D
- Lista de amigos com código e convites
- Nível e XP, caixas, skins, adesivos e chaveiros guardados na sua conta
- Launcher que abre direto num mapa, ajusta o vídeo, confere e repara o programa
- Render leve para PCs fracos (**PC fraco** no launcher)
- Atualização pelo launcher e pelo menu do jogo

A partir da versão 26.12.26, o jogo pede login com o Discord para abrir. Só a primeira entrada precisa de internet; depois dá para jogar contra bots e em LAN sem conexão.

| | |
|---|---|
| ![Painel JOGAR](imagens/play.jpg) | ![Equipamento](imagens/loadout.jpg) |
| ![Seleção de time](imagens/team_select.jpg) | ![Apresentação do time](imagens/intro.jpg) |
| ![Loja](imagens/buy_menu.jpg) | ![Inferno](imagens/inferno.jpg) |

![Anubis](imagens/anubis.jpg)

*Fotos do jogo: versão 22.12.26.*

## Download

1. Tenha o **Counter-Strike 2** instalado pela Steam (é gratuito). Os arquivos dele não são alterados.
2. Baixe o zip em [**Releases**](https://github.com/oliedevofc/CS2-Lite/releases) e extraia tudo numa pasta sua, num disco com 40 GB livres.
3. Abra `CS2 Lite.exe`. Num PC fraco, ligue antes **PC fraco** em **Vídeo**. Clique em **MONTAR** e escolha os mapas.
4. Quando terminar, clique em **JOGAR**.

A montagem é feita uma vez só e pode passar de uma hora: 4 mapas levaram 1h25 num PC com 16 GB de RAM, antes de existir a montagem mais leve para PC fraco. Feche os outros programas, porque a leitura dos mapas chega a usar 10 GB de memória. Se parar no meio, clique de novo: continua de onde estava. Em **Mapas** dá para pôr ou tirar depois.

| | |
|---|---|
| ![Launcher](imagens/launcher.jpg) | ![Escolha dos mapas](imagens/launcher_maps.jpg) |

> Mapas, modelos e sons são da Valve e não são distribuídos aqui: o launcher os converte do CS2 instalado no seu PC.

## Atualizar

Quando sai uma versão nova, o launcher avisa, e o botão **Atualizar** baixa só o que mudou. Para isso, é preciso ter entrado com o Discord no jogo uma vez. O menu do jogo também oferece a atualização. Se a versão precisar de conteúdo novo do CS2, aparece **MONTAR**, que monta só essas partes.

O launcher até a 26.12.26 só abre a página do download. Quem está nela pode atualizar pelo menu do jogo ou extrair o zip novo por cima da pasta. Daí em diante, o launcher atualiza sozinho com um clique.

As versões 0.1 a 0.3 não se atualizam sozinhas: feche o jogo e o launcher e extraia o zip novo por cima da mesma pasta (a que contém `CS2 Lite.exe`), aceitando substituir. O conteúdo já montado continua valendo.

## Requisitos

- Windows 10 ou 11, 64 bits
- Placa de vídeo com DirectX 10 ou mais nova
- Counter-Strike 2 instalado, para montar o conteúdo

## Limites conhecidos

- **Online:** algumas conexões, como a de celular, não conseguem se ligar direto, e o jogo avisa. Na partida direta, o PC de um vê o endereço IP do outro.
- **Aviso do Windows:** o programa não tem assinatura digital, então o Windows pode avisar, e o Defender já acusou algumas versões por engano. O SHA-256 de cada zip está nas notas da versão, para você conferir se baixou o original.

## Problemas

Abra uma *issue* contando o que aconteceu e anexe `bin/lite_log.txt` e `bin/lite_erro.txt`. Copie os dois logo depois do problema, porque eles recomeçam cada vez que o jogo abre. Antes de anexar, confira se o caminho da pasta que aparece neles não mostra seu nome.

## Aviso

O código-fonte não está neste repositório. Projeto sem fins lucrativos e sem ligação com a Valve. Counter-Strike, CS2 e seus conteúdos pertencem à Valve Corporation. Usa [quickjs-ng](https://github.com/quickjs-ng/quickjs), [Opus](https://opus-codec.org), [Source 2 Viewer](https://github.com/ValveResourceFormat/ValveResourceFormat), Python, numpy, Pillow e a fonte Barlow; as licenças estão no zip.
