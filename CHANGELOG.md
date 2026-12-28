# Changelog

Todas as mudanças relevantes do Snoopy Code ficam registradas aqui. O formato segue o [Keep a Changelog](https://keepachangelog.com/pt-BR/1.1.0/) e as versões usam [versionamento semântico](https://semver.org/lang/pt-BR/).

Os instaladores e o SHA-256 de cada versão estão em [Releases](https://github.com/nuno1227/snoopy-code/releases). Este histórico foi montado a partir das notas que o README trouxe em cada versão.

## [1.16.0] - 2026-12-28

### Adicionado

- Cérebro na lateral do Snoopy Code e em Ctrl+Shift+M, com as notas de todos os projetos e da biblioteca global.
- Vista de cérebro 3D, com uma região para cada tipo de nota.
- Vista em grafo, com as citações entre notas e os assuntos parecidos, inclusive entre projetos.
- Escolha do projeto ao criar uma nota.

### Alterado

- O Cérebro do Agents Hotel usa a mesma tela e abre no projeto atual.
- A busca acende as notas encontradas no cérebro e no grafo.

## [1.15.0] - 2026-12-25

### Adicionado

- Maestro no Agents Hotel: lê o pedido, responde sozinho quando é conversa ou dúvida e chama só os especialistas necessários.
- Memória única por projeto, usada pelo chat e pelo Hotel, com regras, decisões e lições. Uma decisão nova substitui a antiga, e dá para desfazer o que um agente anotou.
- Agente revisor no chat, para conferir uma mudança sem editar arquivos.

### Alterado

- Correções voltam para a mesma conversa do especialista, em vez de começar outra.
- O revisor do Hotel roda os testes do projeto no modo Editar original.
- Cada critério do pedido precisa de evidência. O que falta é cobrado uma vez e depois fica como pendente.
- A busca nas notas acha pelo assunto, mesmo com outras palavras.
- As anotações por andar deram lugar ao Cérebro. As antigas continuam guardadas, sem uso, e podem ser apagadas.

### Corrigido

- Salvar uma equipe ou um agente apagava o resto do `opencode.json` do projeto quando o arquivo tinha comentários.
- Decisões que citavam palavras como "senha" ou "token" não eram guardadas. Credenciais continuam bloqueadas.

## [1.14.5] - 2026-12-25

### Corrigido

- Trocar o tema com os efeitos de animação do Windows desligados podia travar a janela por vários segundos quando havia uma conversa grande aberta. Agora a cor muda na hora.

### Alterado

- A troca de tema com o círculo faz menos trabalho e continua com o mesmo visual.
- A opção "Reduzir movimento" do app agora também vale para a troca de tema.

## [1.14.4] - 2026-12-24

### Alterado
- O app inteiro usa menos de 400 MB alguns segundos depois de assentar, inclusive com o Agents Hotel aberto. As funções e o visual são os mesmos.
- O servidor local guarda os dados mais juntos na memória, e o pacote ficou sem bibliotecas que nunca eram usadas.

### Adicionado
- Quando você para de mexer, o app solta caches e devolve ao Windows a memória que não está em uso.

### Corrigido
- O prédio do Agents Hotel não guarda mais uma cópia do arquivo inteiro enquanto está aberto.

## [1.14.3] - 2026-12-23

### Alterado
- Abrir o app usa bem menos memória para quem tem muitas conversas: só os projetos que você abre são carregados, não mais o de cada conversa recente.
- A memória usada na abertura volta para o Windows assim que o app termina de abrir.

## [1.14.2] - 2026-12-23

### Alterado
- O servidor local usa menos memória: a lista de modelos ocupa um décimo do espaço e não é mais relida do zero a cada mudança.
- Abrir um projeto ficou mais rápido.

### Adicionado
- Depois de meio minuto sem trabalho, o servidor local devolve ao Windows a memória que sobrou das tarefas.

## [1.14.1] - 2026-12-23

### Alterado
- Snoopy Code mais leve enquanto a IA pensa ou responde: o ícone de atividade e o brilho do texto têm ritmo próprio e deixam de refazer a janela na taxa do monitor.
- Agents Hotel mais leve: o prédio só desenha o que mudou, na região em que ele está, e diminui o ritmo quando ninguém está mexendo ou quando o Snoopy Code fica atrás de outra janela. A aparência é a mesma.

## [1.14.0] - 2026-12-23

### Alterado
- O prédio do Agents Hotel agora é em 3D. No tema Escuro é noite, no Claro é dia, e a chuva, a neblina e a neve de dezembro aparecem na cidade inteira.
- Clicar em um andar leva a câmera para dentro da sala. A sala em pixel continua em **Editar sala**, onde ficam os móveis.
- **Esc** dentro de um andar volta ao prédio em vez de fechar o Hotel.

### Adicionado
- A equipe anda pelo prédio: chega de elevador, entra na sala, senta para trabalhar e vai ao café ou ao descanso nas pausas.
- Barra para pedir algo direto para o andar aberto.
- Setas e **Enter** escolhem e abrem um andar.
- A qualidade do 3D se ajusta à placa de vídeo. Sem suporte a 3D, o prédio em pixel aparece no lugar.

## [1.13.4] - 2026-12-22

### Adicionado
- O gateway local oferece também os modelos de imagem e de decisão, e os provedores configurados dentro dos projetos.

## [1.13.3] - 2026-12-22

### Alterado
- Revisão de acabamento nos dois temas e cerca de 900 textos traduzidos para o português.

## [1.13.2] - 2026-12-22

### Alterado
- Quando a cota gratuita acaba, a conversa mostra o aviso com o prazo e mantém o modelo escolhido.

## [1.13.1] - 2026-12-21

### Alterado
- O gateway acompanha o catálogo de conversa do Snoopy Code, incluindo os modelos gratuitos da OpenCode.

## [1.13.0] - 2026-12-21

### Adicionado
- Gateway local em Configurações → Gateway. Ele libera os modelos conectados no Snoopy Code para outros programas do mesmo computador, nos formatos da OpenAI e da Anthropic, com endereço e chave próprios.

### Limitações
- Os modelos da OpenCode só aparecem com conta ou chave própria.
- Os modelos do Claude Agent aceitam só texto pelo gateway.

## [1.12.0] - 2026-12-20

### Alterado
- Cada projeto tem um único chat "Agents Hotel". Cada pedido fica dentro dele, e os agentes que trabalharam ficam dentro do pedido. A lista de conversas ganha uma linha por projeto, não uma por pedido.
- Um pedido feito de dentro de uma conversa continua nela. Se o chat do projeto for arquivado ou apagado, o próximo pedido cria outro.

### Documentação
- README mais curto e atual, sem a lista de novidades por versão (agora neste arquivo).

## [1.11.0] - 2026-12-20

### Alterado
- Dois temas feitos à mão, **Escuro** (tinta) e **Claro** (papel), no lugar da galeria de temas.

### Adicionado
- Botão com sol e lua na barra lateral para trocar o tema. A cor nova entra num círculo que nasce do próprio botão.
- As salas do Hotel ganharam janelas art déco que mostram a cidade e o canal na hora certa do dia.

## [1.10.0] - 2026-12-20

### Alterado
- O prédio do Hotel virou art déco: pilastras de pedra, coroa com antena, neon "HOTEL" na lateral e marquise dourada.
- O Hotel fica num cais à beira de um canal, com a cidade e uma ponte iluminada refletidas na água. O cenário muda do dia para a noite.

## [1.9.0] - 2026-12-19

### Adicionado
- O painel de cada andar do Hotel lista as últimas tarefas que passaram por ele: resultado, tempo, testes, quando terminou e modelo.
- Um clique numa tarefa do histórico abre ela na aba **Tarefas**.

## [1.8.0] - 2026-12-19

### Alterado
- A sala do Hotel abre com o maior zoom que cabe na tela e usa a fonte do editor, sem vinheta nas bordas.
- Sofás e piso xadrez seguem a paleta, e o destaque é papel e tinta. O vermelho fica para alertas.

### Adicionado
- Um andar sem tarefas mostra o retrato e o nome de quem trabalha ali.

## [1.7.0] - 2026-12-19

### Alterado
- Os controles da sala interativa (Editar sala, Ajustes, zoom e rádio) usam as cores do editor e estão em português.

### Removido
- Opções que não valiam para o Hotel saíram das Ajustes da sala, junto com a etiqueta "v0.7.5".

## [1.6.0] - 2026-12-19

### Adicionado
- O Hotel avisa pelo Windows quando uma tarefa termina, falha ou pede aprovação, só se você estiver em outra janela. A permissão é pedida no primeiro clique no Hotel.

### Corrigido
- Personagens de cabelo escuro ganharam contorno suave e não somem mais no fundo escuro.

## [1.5.0] - 2026-12-19

### Alterado
- Personagens do Agents Hotel repaginados: olhos grandes com brilho, bochechas e contorno suave. São 24 figuras, com homens e mulheres de vários tons de pele, cabelos e roupas.
- As salas interativas seguem o tom do prédio.

### Adicionado
- Quando mais de um especialista trabalha no mesmo andar, entram variações da função, como o dev e a dev.
- Em **Hotel e IA → Andares**, a Aparência mostra o retrato e o nome de cada figura.

## [1.4.0] - 2026-12-19

### Adicionado
- Personagens próprios para cada função: Maestro de fraque, Dev de moletom com fone, Qualidade de jaleco com lupa, DevOps de colete, Arquiteta com planta azul, Analista com tablet, Planejadora com prancheta e carregador na Recepção.
- O prédio reage ao trabalho: fogos ao lado do telhado quando todos os testes passam, andar piscando em vermelho quando um teste falha e um hóspede na porta para cada pedido na fila.

### Removido
- A aba **Equipes**. A equipe automática continua escolhendo quem trabalha em cada etapa.

### Corrigido
- Os nomes dos modelos voltaram a aparecer sem o nome do workspace na frente.

## [1.3.0] - 2026-12-19

### Adicionado
- O prédio do Agents Hotel mostra o estado: o andar com trabalho acende, o que precisa de você ganha um balão vermelho e os parados escurecem.
- Cada função tem a sua sala desenhada, e clicar num andar leva a câmera para dentro dela. Em dezembro, decoração de Natal e neve fina.

### Alterado
- A aba **Equipes** do Hotel ficou oculta.

## [1.2.0] - 2026-12-18

### Alterado
- Visual novo, chamado **Nanquim**: tinta e papel, cantos redondos e títulos em serifa. O vermelho da coleira do Snoopy marca só o que está ativo.
- A tela inicial cumprimenta pelo horário e traz um cartão para continuar a última conversa. A área de trabalho é uma folha flutuante e o campo de pedido é uma cápsula.
- O Agents Hotel integrado usa as mesmas cores e fontes, sem dourado. Os temas claro e escuro seguem a mesma lógica.

## [1.1.0] - 2026-12-17

### Adicionado
- A tela inicial reúne a última sessão, a busca e os projetos.
- O resumo da entrega separa o que foi feito do que ainda precisa ser testado.
- O Hotel identifica o gerenciador de pacotes e pede confirmação se um script de verificação mudar.

### Alterado
- **Atualizar** baixa e verifica o instalador antes de pedir confirmação para fechar e reiniciar. Dá para escolher **Continuar trabalhando**.
- A navegação do Hotel se adapta à largura disponível e respeita a preferência por menos movimento.
- A abertura do aplicativo, o preparo do motor e operações pesadas, como comparar arquivos e criar cópias para os agentes, passaram para Rust. A interface continua em Electron, com o motor do OpenCode.

## [1.0.9] - 2026-12-17

### Adicionado
- O Agents Hotel pode dividir pedidos complexos entre agentes que trabalham ao mesmo tempo. Em **Ajustes da execução → Limite por projeto**, escolha de 1 a 8 agentes (padrão 4).
- Planejamento com dependências entre tarefas, desenvolvimento em cópias temporárias e revisão local de cada parte antes da integração. Alterações fora do escopo ou concorrentes bloqueiam a integração.

## [1.0.8] - 2026-12-17

### Corrigido
- O Agents Hotel reconhece os dez papéis internos em projetos novos, mesmo sem `opencode.json`. Resolve a falha `Agent not found: "torre-analista"` no início da análise.

## [1.0.7] - 2026-12-17

### Corrigido
- O Agents Hotel volta a abrir. O catálogo de skills passou a ser consultado sob demanda.
- O instalador corrige o atalho antigo do Snoopy Code na barra de tarefas.

### Alterado
- **Atualizar** consulta a versão mais recente no GitHub na hora do clique, sem precisar instalar versões intermediárias. Depois da confirmação, o editor fecha, instala em segundo plano e reabre.
- A tela de erro aponta para o [GitHub Issues](https://github.com/nuno1227/snoopy-code/issues).

## [1.0.6] - 2026-12-17

### Adicionado
- Skills no prompt: digite `/` no Agents Hotel e filtre por nome ou descrição. Dá para combinar várias.
- Ações estruturadas mostram o alvo e o risco, com **Ver detalhes** e **Adicionar nota**.

### Corrigido
- O engenheiro encaminha pedidos de autorização ao painel do Hotel mesmo em projetos sem `opencode.json`.

## [1.0.5] - 2026-12-17

### Adicionado
- Terminal no Agents Hotel: em **Editar original**, o agente de desenvolvimento pode executar comandos e conferir o resultado.
- Decisões durante a tarefa: o painel da equipe permite autorizar ou recusar ações.
- Login assistido na Vercel ou Cloudflare, com retomada da tarefa depois do login.
- Vault do Obsidian por projeto, com nível de acesso configurável em **Ajustes**.

## [1.0.4] - 2026-12-17

### Adicionado
- Retomada de tarefas: ao reabrir um projeto, o Hotel verifica quais agentes continuam trabalhando e reaproveita entregas confirmadas.
- Painel compacto com agente, atividade e tempo total numa linha.

### Alterado
- O Hotel reutiliza resumos de etapas concluídas para esperar menos.

## [1.0.3] - 2026-12-16

### Adicionado
- O editor procura atualizações no GitHub 30 segundos depois de abrir e a cada 6 horas. **Lembrar-me mais tarde** adia o aviso por 24 horas.

### Alterado
- Nova marca e novas capturas de tela. Quem vem do NZ Code ou do Snoopy Code 1.0.2 precisa atualizar manualmente; o perfil é mantido.

## Antes da 1.0.3 - 2026-12-14 a 2026-12-16

- **2026-12-16:** o projeto passa a se chamar **Snoopy Code** (antes NZ Code), com instalador `Snoopy-Code-Setup-x64.exe` que mantém o perfil da instalação anterior.
- **2026-12-15:** Agents Hotel 1.7.0 integrado, com Workspace, Estúdio, Maestro e verificações em navegador.
- **2026-12-14:** primeira distribuição do **NZ Code** para Windows x64, baseado no OpenCode, com Agents Hotel 1.5.0 (Cidade, Diretor, Consumo e Memória) e os temas Maré e Ink.

[1.16.0]: https://github.com/nuno1227/snoopy-code/releases/tag/v1.16.0-build.20261228194658028
[1.13.0]: https://github.com/nuno1227/snoopy-code/releases/tag/v1.13.0-build.20261221214956991
[1.12.0]: https://github.com/nuno1227/snoopy-code/releases/tag/v1.12.0-build.20261220150833889
[1.11.0]: https://github.com/nuno1227/snoopy-code/releases/tag/v1.11.0-build.20261220141550700
[1.10.0]: https://github.com/nuno1227/snoopy-code/releases/tag/v1.10.0-build.20261220131944405
[1.9.0]: https://github.com/nuno1227/snoopy-code/releases/tag/v1.9.0-build.20261219232300477
[1.8.0]: https://github.com/nuno1227/snoopy-code/releases/tag/v1.8.0-build.20261219184429548
[1.7.0]: https://github.com/nuno1227/snoopy-code/releases/tag/v1.7.0-build.20261219175719644
[1.6.0]: https://github.com/nuno1227/snoopy-code/releases/tag/v1.6.0-build.20261219172733573
[1.5.0]: https://github.com/nuno1227/snoopy-code/releases/tag/v1.5.0-build.20261219152809290
[1.4.0]: https://github.com/nuno1227/snoopy-code/releases/tag/v1.4.0-build.20261219145555122
[1.3.0]: https://github.com/nuno1227/snoopy-code/releases/tag/v1.3.0-build.20261219141000114
[1.2.0]: https://github.com/nuno1227/snoopy-code/releases/tag/v1.2.0-build.20261218153211030
[1.1.0]: https://github.com/nuno1227/snoopy-code/releases/tag/v1.1.0-build.20261217230335021
[1.0.9]: https://github.com/nuno1227/snoopy-code/releases/tag/v1.0.9-build.20261217152118634
[1.0.8]: https://github.com/nuno1227/snoopy-code/releases/tag/v1.0.8-build.20261217131611869
[1.0.7]: https://github.com/nuno1227/snoopy-code/releases/tag/v1.0.7-build.20261217122505724
[1.0.6]: https://github.com/nuno1227/snoopy-code/releases/tag/v1.0.6-build.20261217030838708
[1.0.5]: https://github.com/nuno1227/snoopy-code/releases/tag/v1.0.5-build.20261217015120074
[1.0.4]: https://github.com/nuno1227/snoopy-code/releases/tag/v1.0.4-build.20261216234814367
[1.0.3]: https://github.com/nuno1227/snoopy-code/releases/tag/v1.0.3-build.20261216202556258
