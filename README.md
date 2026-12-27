<div align="center">

<img src="docs/icone.png" alt="" width="96">

# Estúdio

**Peça o vídeo, aprove cada etapa e receba pronto.**
App da Hallen Tech para produzir vídeos com inteligência artificial, do material gravado ao corte final.

[**Baixar a versão mais nova**](https://github.com/hallentech/estudio-releases/releases/latest)

Para Mac, Windows e Linux, e também em servidor · [Site](https://estudio.hallentech.com) · [Guia do servidor](https://estudio.hallentech.com/docs/)

<img src="docs/telas/portao-cortes.png" alt="Aprovação dos cortes tomada por tomada, com o player do trecho e o ajuste de início e fim" width="900">

</div>

## O que é

O Estúdio junta, numa janela só, tudo o que acontece numa produção de vídeo feita com IA. Você escreve o pedido
("corte de 30 s da receita de bolo para o Reels"), solta os vídeos gravados e a música, e a IA trabalha no seu computador:
transcreve, escolhe as tomadas, corta, monta, coloca a música por baixo da fala e legenda. Em cada etapa importante
ela para e espera a sua aprovação, com o material na tela para você conferir.

A IA roda pelo **Claude Code** ou pelo **Abacus**, com a sua própria conta. Os vídeos, os projetos e as conversas
ficam no seu computador ou no seu servidor.

## Por dentro

### Decidir: tudo o que espera por você

A lista de um lado e a aprovação completa do outro, de todos os projetos. Dá para comentar num ponto do vídeo: a IA
recebe o instante, o texto e a imagem.

<img src="docs/telas/decidir.png" alt="Tela Decidir com três aprovações na lista e, ao lado, o corte final com o player e os botões Aprovar e Pedir ajuste" width="900">

### Painel de cada projeto

Conversas, custo e cada produção com a etapa em que está.

<img src="docs/telas/painel.png" alt="Painel do projeto com os totais e a lista de produções, cada uma com a etapa" width="900">

### Novo pedido

Escreva o que você quer e envie. Tipo, destino, narração (voz clonada, áudio do próprio vídeo ou sem narração),
ferramenta de vídeo e motor de IA ficam recolhidos em "Opções do pedido". Os vídeos brutos e a música entram arrastando.

<img src="docs/telas/novo-pedido.png" alt="Novo pedido com o texto e o bloco Opções do pedido recolhido" width="900">

<p align="center"><img src="docs/telas/material.png" alt="Área para soltar os vídeos brutos e a música do pedido" width="520"></p>

### Aprovação tomada por tomada

A IA propõe os cortes e o Estúdio mostra cada tomada com o player do trecho, a duração e o que é falado. Você aprova,
descarta ou ajusta o início e o fim (com o ponto do player), vê a montagem antes de aprovar, e a decisão volta para a
IA com a lista final.

<p align="center"><img src="docs/telas/portoes.png" alt="Portão de cortes aprovado: 2 tomadas aprovadas, 1 descartada, 1 ajustada" width="500"></p>

### A conversa com a IA

Cada pedido vira uma conversa: o que a IA fez, os comandos que rodou, as decisões das etapas e o que vem em seguida.
Dá para pedir ajustes a qualquer momento, também de dentro da produção.

<img src="docs/telas/conversa.png" alt="Conversa da produção com o pedido, a aprovação dos cortes e a próxima etapa" width="900">

<p align="center"><img src="docs/telas/conversas-da-producao.png" alt="Conversas e material dentro da tela da produção" width="380"></p>

## Destaques

- **Primeira abertura guiada:** seu nome, a pasta dos projetos, o motor de IA (com a situação do login) e as
  ferramentas do computador, e o primeiro projeto já pronto a partir do modelo "Cortes e montagens".
- **Etapas com aprovação:** cortes, narração e vídeo final esperam o seu OK, mesmo com o app fechado no meio.
- **Avisos do sistema e no Telegram:** quando a IA precisa de você, o aviso leva direto para a conversa que está esperando.
- **⌘K para buscar e fazer** e tema claro ou escuro conforme o sistema.
- **@ para citar outro projeto** no pedido, para a IA consultar materiais de lá sem misturar as regras.
- **Gastos por produção:** o custo de cada vídeo, somando a IA e a voz.
- **Aviso de queda:** quando um vídeo fica com menos da metade do normal para o formato, o Estúdio avisa.
- **Mensagem do WhatsApp pronta** quando o vídeo sai, para copiar ou abrir; quem envia é você.
- **Pendências depois de publicar:** monetização, comentário fixado e teste A/B, com o link da página certa.
- **Editor do HyperFrames** dentro do app, para o vídeo, os shorts e as thumbnails.

## Instalar

Os pacotes estão na [versão mais nova](https://github.com/hallentech/estudio-releases/releases/latest).

- **Mac (Apple Silicon ou Intel):** abra o `.dmg` e arraste o **Estúdio** para **Aplicativos**. É assinado com o
  Developer ID da Hallen Tech e notarizado pela Apple: abre direto.
- **Windows 10 e 11 (64 bits):** abra o instalador `-setup.exe`. Ele ainda não tem a assinatura da Microsoft: se
  aparecer "O Windows protegeu o computador", clique em **Mais informações** e em **Executar assim mesmo**.
- **Linux (x86_64):** use o `.AppImage` (com `chmod +x`) ou o `.deb` (`sudo apt install ./Estudio-*.deb`).
- **Servidor:** imagem Docker `hallentech/estudio` ou pacote `.tar.gz`, pelo
  [guia do servidor](https://estudio.hallentech.com/docs/).

Na primeira abertura, siga o passo a passo. Você vai precisar do **Claude Code** ou do **Abacus CLI** com login na sua
conta, e do **ffmpeg**; no Windows e no Linux, também do **Node.js**. O Estúdio mostra os comandos de instalação.

## Atualizações

A partir da 0.2.0, o Estúdio se atualiza sozinho: quando sai uma versão nova, ele avisa em Ajustes → Sistema e instala
com um clique. Cada pacote é assinado; o app só aceita atualizações com a assinatura da Hallen Tech. Seus projetos,
conversas e preferências não são tocados pela atualização.

## Sobre este repositório

Aqui ficam os pacotes de cada versão (Mac, Windows, Linux e servidor), os arquivos da atualização automática e o site
[estudio.hallentech.com](https://estudio.hallentech.com), na pasta `docs/`. O código-fonte do Estúdio não é público.

<div align="center"><sub>Feito pela <a href="https://hallentech.com">Hallen Tech</a>.</sub></div>
