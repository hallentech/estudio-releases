# Estúdio 1.0 (rascunho das notas)

O Estúdio é o app da Hallen Tech para produzir vídeos com inteligência artificial, no Mac, no Windows e no Linux, ou num servidor. Você escreve o pedido, a IA (Claude Code ou Abacus, com a sua conta) faz o trabalho no repositório do projeto e para nas etapas que importam para você aprovar. Os arquivos ficam no seu computador ou no seu servidor.

## O que o Estúdio faz

### Início
- O Estúdio abre numa tela com todos os projetos: o que precisa de você, as conversas trabalhando agora, as próximas publicações, cada projeto com as produções e a etapa, e os números do mês.

### Pedido e portões de aprovação
- Cada pedido vira uma conversa com a IA, ligada a uma produção do projeto; peça ajustes a qualquer momento.
- Portões com o material na tela: lista item a item (fica ou sai, com o motivo, e aviso de item repetido de outro vídeo), perguntas do roteiro com opções para clicar, amostras de pronúncia, narração, cortes tomada por tomada e vídeo final.
- Revisão: tudo o que espera por você, de todos os projetos, numa tela, com aprovação em lote.
- Pedidos salvos com variáveis, @ para consultar outro projeto, fila com prioridade, pausa e limite por projeto.
- Anexos na conversa: imagens, vídeos, PDFs e outros arquivos pelo clipe, arrastando ou colando um print.

### Arquivos e git de cada projeto
- Um gerenciador de arquivos por projeto: ver, editar, criar, renomear, mover, enviar e baixar (pasta inteira em .zip), com lixeira própria.
- Git sem terminal: o que mudou, o diff de cada arquivo, commit com push, pull, branches, histórico e stash; o que pode perder trabalho pede confirmação.

### Narração
- Voz clonada do ElevenLabs, áudio do próprio vídeo gravado ou sem narração, escolhido por pedido.
- Antes de gastar crédito, o Estúdio confere o roteiro (números que sairiam em inglês, pronúncias aprovadas escritas de outro jeito, o mesmo nome dito de dois jeitos).
- Ao ouvir, pause e comente no ponto: a IA recebe o instante e o trecho. As pronúncias escolhidas ficam guardadas no projeto.

### Montagem: Remotion ou HyperFrames
- A ferramenta de vídeo vale por projeto, por tipo de pedido ou no próprio pedido; o preview do HyperFrames abre dentro do app.
- Galeria 3D: peças animadas em Three.js pedidas por texto, aprovadas pela prévia e usadas em qualquer projeto, com a lista de onde cada uma é usada.
- HyperFrames é o padrão para projetos novos; o render mostra o desempenho e pode usar a GPU.
- Avatar do HeyGen: a IA pede um trecho com o avatar da conta ou com uma foto animada; cada pedido passa por um portão com o custo antes de gastar, e o fundo verde sai recortado.

### Cortes
- De uma live, aula ou podcast longo, a IA transcreve e propõe cortes curtos com gancho, avisando se aparece dado pessoal. Cada corte é aprovado antes da montagem; o original não é alterado.
- Também pelo MCP do Estúdio, a partir de outra conversa do Claude.

### Marcas e redes sociais
- Uma ficha por marca: cores, fontes, tom de voz, regras de escrita, hashtags e contas do Postiz, com a prévia de cada formato.
- Post, carrossel, story ou o lote da semana para Instagram, Facebook, TikTok, LinkedIn e YouTube, aprovados num portão; depois, enviados ao Postiz como rascunho, agendados ou publicados na hora.

### Agenda e publicação
- Agenda em grade por rede e por dia, com o que deu erro ou não saiu no horário em destaque.
- Envio ao YouTube pela conta escolhida em cada projeto; lembretes do que fazer depois de publicar (comentário fixado, título B, vídeo relacionado); comentários novos e Desempenho (views, horas assistidas e inscritos).
- Gastos por produção e por projeto, com o consumo do Claude, do Abacus e do ElevenLabs na barra lateral.

### Celular e servidor
- Servidor com Docker ou pacote para Linux com systemd, acessado pelo navegador ou pelo app, que troca entre o computador e os servidores sem reiniciar. Guia em estudio.hallentech.com/docs.
- Portões pelo Telegram, com os botões de aprovar, pedir ajuste, escolher itens e pronúncias.
- No navegador do celular, a tela se ajusta; com HTTPS, dá para instalar como app na tela inicial.
- Chaves do MCP por lugar (completa ou só leitura), revogáveis.
- Render no seu computador: com o Estúdio no servidor, o render pode rodar no Mac conectado, sem deixar o Mac dormir. O botão Testar confere o Mac antes; se o render falhar por causa do computador, ele volta sozinho para o servidor e o Mac fica fora dos renders por 30 minutos.
- Links públicos temporários para mandar um arquivo ao Postiz direto do servidor.

### Backup
- Destinos em disco, SFTP, rsync, Amazon S3, Cloudflare R2, Google Cloud Storage, Google Drive e OneDrive, cifrados pelo restic, com rotinas, retenção e restauração para uma pasta nova. Igual no app e no servidor.

### Telemetria anônima, opcional
- Desde a 0.20.0, uma contagem de uso por dia, no máximo: um código sorteado na instalação, a versão, o sistema e se é app ou servidor. Nada de nome, e-mail, projeto, arquivo ou dados do computador; o IP não é guardado. Desligue em Ajustes → Preferências (no servidor, também com `ESTUDIO_TELEMETRIA=0`); ao desligar, o código é apagado.

## O que mudou desde a 0.20

Uma revisão da interface inteira, no computador e no celular, e as novidades da 0.22 à 0.26: Início, Arquivos e git, anexos na conversa, avatar do HeyGen e render no seu computador (descritos acima).

**Configuração do projeto**
- "Configurar projeto" abre do Painel ou da barra lateral, só com o projeto atual. Ajustes → Projetos continua listando e adicionando projetos.
- As alterações ficam num rascunho: um ponto marca a aba alterada, uma barra fixa mostra "Alterações não gravadas" com Gravar e Descartar, e trocar de projeto, de aba ou de tela com algo não gravado pergunta antes.
- Em cada aba, o essencial à vista e um bloco "Avançado" recolhido com expressões, portas, pastas e a lista de comandos liberados. Se um campo de dentro tem erro, o bloco abre sozinho.

**Fechamento**
- Os itens mudam de ordem arrastando pela alça, com mouse, toque ou teclado, com anúncios para leitor de tela e o número da ordem à vista.
- As etapas em que cada item roda viram opções para marcar (todas, lista, roteiro, narração, vídeo, publicação), compatíveis com o formato gravado antes.
- Remover tem Desfazer; projeto sem fechamento começa com sugestões prontas; a prévia "O que o Claude recebe" fica recolhida; um selo mostra se o item é feito pelo Claude ou pelo Estúdio.

**Novo pedido**
- O texto do pedido vem primeiro. As opções (tipo, destino, quando, narração, ferramenta, motor e produção) ficam num bloco com o resumo do que vale; uma escolha com uma opção só aparece como texto fixo, e "Quando" some quando o destino é só local.

**Painel e estados vazios**
- No Painel, cada produção é uma linha clicável com a etapa e "Abrir".
- Revisão, Conversas e o gasto do Painel, quando vazios, dizem o que falta e trazem o botão do próximo passo.

**Celular**
- Menu lateral que rola sozinho, com Ajustes sempre à vista; abas que rolam de lado; Ajustes → Projetos como lista e detalhe, com "Adicionar projeto" numa folha própria.
- Atalhos de teclado escondidos, alvos de toque maiores e texto de ajuda com mais contraste.

**Outros ajustes**
- Preferências sem o campo da pasta passando da borda e com as colunas alinhadas.
- Acessos com um estado só por serviço, "Tentar de novo" quando não há conexão, textos longos encurtados com "Saiba mais" e "Gravar as vozes" desligado até escolher uma voz.
- Telas vazias (Agenda, Comentários, Desempenho, Galeria 3D, Marcas, Avatares) dizem o que falta e trazem o botão do próximo passo.
